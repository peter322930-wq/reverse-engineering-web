# Worker 算圖、傳點陣圖回主執行緒

- **出處**：vercel.com 首頁主視覺（發光三角形）（2026-12-24 下載、2026-12-25 整理）
- **類別**：效能／Worker／WebGL
- **示範**：[demo.html](demo.html)（單檔、無依賴，worker 用 Blob 網址建）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/worker-bitmap-bridge/demo.html)

![預覽](preview.jpg)

## 它在做什麼

Vercel 首頁那顆會發光、點了會換色的三角形，shader 很重（從參數名看是 radiance cascades 類的光照：`probeDensity`、`cascadeCount`）。它沒有讓主執行緒去畫，而是：

1. **整個 WebGL2／WebGPU 跑在 module Worker 裡的 `OffscreenCanvas`**。主執行緒只有一張普通的 2D 畫布。
2. **Worker 每算好一格就送一張 `ImageBitmap` 回來**（`{type:"frame", bitmap}`），主執行緒用 `drawImage` 貼上去（`globalCompositeOperation = "copy"`、照 cover 比例置中），**貼完一定 `bitmap.close()`**，不然記憶體一直漲。
3. **訊息協定很完整**：主 → worker 有 `init`（尺寸、像素比、主題、目標 fps）、`lifecycle`（active／paused）、`pointer`、`click`、`settings`、`dispose`；worker → 主 有 `ready`、`firstFrame`、`frame`、`unsupported`、`error`、`disposed`。
4. **`ready` 之前改的設定先排隊**，ready 一到才補送（不會丟）。
5. **第一格出來才淡入**：畫布一開始 `opacity:0`，收到 `firstFrame` 才設 1；等 `transitionend`，萬一沒觸發 1.3 秒後也當作完成。底下先放靜態圖當備案。
6. **事前檢查，一項不過就用靜態圖**：沒有 Worker、沒有 OffscreenCanvas、WebGL2 缺 `EXT_color_buffer_float`、或使用者開了「減少動態效果」。網址參數 `?heroRenderer=webgpu|webgl|static` 可以強制切換，`?heroDebug` 印彩色除錯紀錄，`?heroBench=300` 跑基準測試。
7. **點擊判斷在主執行緒**：pointermove 時用三個外積同號判斷「點在不在三角形裡」，在裡面就把游標改成手指；worker 只收座標。
8. **關閉時先送 `dispose`，等 250ms 再 `terminate()`**，讓 worker 有機會釋放 GPU 資源。手機上像素比上限 1.5。

好處：主執行緒卡住（React 水合、載圖）時，動畫不會跟著掉格；主執行緒真的沒空時頂多少貼幾張圖。

## 我們可以怎麼用

- 深淵房間或創意廣場作品的背景特效、粒子：丟進 worker 算，主遊戲迴圈不受影響。
- 「第一格出來才淡入＋靜態圖備案＋事前檢查」這套流程，任何重特效都能直接套，手機或舊電腦不會看到黑框。
- 協定的 `ready` 排隊、`dispose` 延遲 terminate，可以抄成我們共用庫的 worker 小工具。

## 和原站的差別

- 原站 worker 裡是 WebGL2／WebGPU 的光照 shader；示範在 worker 裡用 OffscreenCanvas 2D 畫一個發光三角形，重點放在橋接協定。
- 示範多了「主執行緒卡住 600ms」「worker 每格多算 25ms」按鈕和統計，看得出兩邊互不拖累；捲出畫面送 paused、捲回來送 active。
- 示範加了「主執行緒還沒貼完上一張就不收下一張」的略過計數（原站有沒有做背壓沒追到）。
- 程式全部重寫，沒有用到原站程式碼。
