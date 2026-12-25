# vercel.com（首頁）

- **日期**：2026-12-24 下載、2026-12-25 整理
- **技術棧**：Next.js（Turbopack 打包，chunk 掛在 `TURBOPACK_remote_chunk_loading_global_vercel-marketing`）、React；CSS 一支約 1 MB；主視覺是發光三角形，WebGL2／WebGPU 跑在 module Worker 的 OffscreenCanvas
- **怎麼拆的**：curl 抓首頁 HTML → 下載 HTML 裡列出的 JS／CSS（40 多支）→ js-beautify 排版 → 搜 `OffscreenCanvas`、`new Worker`、`ImageBitmap` → 找到主視覺那支（`HeroGraphic`），讀它的訊息處理和啟動流程。worker 本體是另外動態載入的，沒有下載

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| Worker 算圖、傳點陣圖回主執行緒 | 重 shader 放 Worker＋OffscreenCanvas，每格送 ImageBitmap 回主執行緒貼到 2D 畫布並 close；ready 前設定排隊、第一格才淡入、事前檢查不過用靜態圖、dispose 等 250ms 才 terminate | [worker-bitmap-bridge](../techniques/worker-bitmap-bridge/) |

## 其他觀察（沒做成示範）

- 網址參數當開發開關：`?heroRenderer=webgpu|webgl|static` 強制切換、`?heroDebug` 依類別（Machine／Lifecycle／Shader）印不同顏色的除錯訊息、`?heroBench=<格數>` 跑完把結果存在 `globalThis.__triangleLed4BenchResult`。正式網站留著這些很方便現場查問題。
- 手機判斷不只看視窗寬度：往上找第一個有 `container-type` 的父元素，用它的寬度判斷（元件放進窄欄也會切到手機版）。
- 點三角形換色會送 `homepage_hero_triangle_clicked` 事件做數據；點到連結、按鈕、輸入框不算。
- `prefers-reduced-motion: reduce` 直接不啟動 worker。
