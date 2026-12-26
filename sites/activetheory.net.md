# activetheory.net

- **日期**：2026-12-26
- **技術棧**：自家框架 Hydra（`Class`／`Inherit`／`Component` 寫法、自己的 Render 迴圈、Thread＝Web Worker 包裝），自家 WebGL 引擎，單支 `app.<時間戳>.js` 約 1.8 MB；另外一份 `uil.<時間戳>.json`（約 220 KB）是自家視覺編輯工具調出來的參數
- **怎麼拆的**：curl 抓首頁 HTML → 內嵌腳本裡找到主程式路徑 → 下載排版 → 搜 `UNMASKED_RENDERER`、`GPU`、`Tier` → 找到 Device（裝置偵測）和 GPU（分級）兩個類別

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 顯示卡分級 → 自動畫質 | 讀顯示卡名稱、抓型號數字比門檻，分桌機／手機各 0～5 級；大螢幕＋低階卡鎖 1 倍解析度；用更新率和「靜音小影片能不能自動播放」偵測省電模式再降級；`?gpu=` 強制指定 | [gpu-tier-quality](../techniques/gpu-tier-quality/) |

## 其他觀察（沒做成示範）

- HTML 一開頭用 `eval("let obj = {}; obj?.prop")` 測瀏覽器支不支援新語法，不支援就直接轉到 `unsupported.html`，不讓舊瀏覽器載 1.8 MB 才當掉。
- 主程式用 `<link rel=preload>`＋async script 一起插入，檔名帶時間戳當快取版本。
- 每個元件的繪製迴圈（`startRender`）每格往上檢查父層，只要有一層隱藏就跳過、並觸發 `onInvisible`，看不到的東西不花效能。
- 有監聽 `webglcontextlost`，建 context 時就先檢查 `isContextLost()`，失敗就整個關掉 WebGL 功能。
- 作品縮圖影片的對照表直接寫在 HTML 的 `window.VIDEO_PREVIEWS`（檔名 → 帶雜湊的預覽檔）。
