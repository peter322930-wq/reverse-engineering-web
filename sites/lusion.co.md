# lusion.co

- **日期**：2026-12-24 下載、2026-12-25 整理
- **技術棧**：Astro（腳本合成一支 `/_astro/hoisted.*.js`，約 1.25 MB）、three.js r158（打包在同一支裡）、自家的 fboHelper／scrollManager／input 等模組
- **怎麼拆的**：curl 抓首頁 HTML → 下載 hoisted.js 和 CSS → js-beautify 排版 → 搜 `uniform sampler2D`、`dissipation`、`curl` → 找到設定表裡 `screenPaint*` 一組參數和 ScreenPaint 類別（shader 字串、render target 尺寸、update 流程）

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 滑鼠塗抹流動貼圖 | 1/4 解析度的乒乓貼圖存速度＋兩種濃度，每格順速度往回取樣、衰減、沿滑鼠線段補新速度；推的方向讀 1/8 模糊版；最後畫面順速度多次取樣＋RGB 錯開 | [mouse-paint-flow](../techniques/mouse-paint-flow/) |

## 其他觀察（沒做成示範）

- 所有效果參數集中在一個 `properties` 設定物件（塗抹的推力、半徑、三種衰減、旋度、扭曲量、彩邊…），各模組讀同一份，調參很方便。
- 手機上預設要「按住拖曳」才畫（`needsMouseDown || isMobile`），避免手指捲動時一直畫。
- 捲動時把滑鼠位置加上捲動量×3 再畫，所以就算滑鼠沒動、只是在捲，也會在畫面上留下流動。
- 有一個 `upscalerAmount` 設定，推測是先用較低解析度算 3D 再放大。
