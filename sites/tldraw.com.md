# tldraw.com

- **日期**：2026-12-27
- **技術棧**：React＋Vite（rolldown）打包，切成幾十個 modulepreload 小檔；編輯器核心一支約 1.7 MB；自家 signals 狀態管理（`@tldraw/state`）；登入用 Clerk；空間索引用 RBush
- **怎麼拆的**：curl 抓首頁 HTML → 列出 modulepreload 清單 → 下載入口和幾支 `src-*.js` → 用關鍵字數量找出編輯器核心那支 → 排版 → 搜 `Culled`、`spatialIndex`、`debouncedZoom`、`cameraState`

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| DOM 無限畫布：視窗裁切＋縮放延後 | 世界只有一層 transform；視窗外的圖形 `display:none` 且只切換有變的；鏡頭移動中沿用舊縮放值，停 64ms 才重算（超過 500 個圖形才啟用） | [dom-cull-debounced-zoom](../techniques/dom-cull-debounced-zoom/) |

## 其他觀察（沒做成示範）

- 編輯器預設設定集中在一個物件：`cameraMovingTimeoutMs: 64`、`debouncedZoomThreshold: 500` 等，調效能只要改這裡。
- 「視窗外的圖形」計算結果跟上一次一樣時回傳同一個 Set，避免 signals 往下觸發重算。
- 有專門的文字量測器（`textMeasure`）和字型管理器，文字圖形的大小在 DOM 外先量好。
- 首頁 HTML 帶了幾十個 `modulepreload`，把打開編輯器一定會用到的模組一次預載，避免一層一層 import 的瀑布延遲。
