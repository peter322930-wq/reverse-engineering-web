# neal.fun/deep-sea（The Deep Sea）

- **日期**：2026-12-15
- **技術棧**：Nuxt 2（Vue 2，靜態產生，`/_nuxt/` 下 6 個 JS chunk）＋regl（WebGL 包裝）＋多語系字串直接打包進 JS
- **怎麼拆的**：用 curl 抓首頁只拿到 Cloudflare 的「Just a moment」頁，所以改用一般瀏覽器正常打開（沒有手動過任何驗證）
  → 在開發者工具的網路面板列出 JS → 從頁面內 `fetch` 同一批檔案存下來 → 搜尋 `scrollY`／`uniform`／`depth`
  → 找到約 170KB 的頁面 chunk，排版後讀背景元件的兩組 shader 和 `setDepth`

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 捲動深度海洋 | 捲動量當 shader 參數畫水面和光線衰減，海雪粒子記住出生時的捲動位置做視差；版面用 grid 列號當深度 | [scroll-depth-ocean](../techniques/scroll-depth-ocean/) |

## 其他觀察（沒做成示範）

- 深度數字：`scrollY / 50 * 3 - 12`，也就是每 50px 等於 3 公尺，上限 10,924 公尺。
- 4 個 `.ocean` grid 各 999 列（最後一個 642 列），每列 50px；生物資料是一張 `{key, y}` 表，按 `y` 分到對應的 grid。
- 深潛器「的里雅斯特號」圖用 `position: sticky` 停在畫面 40% 高度，配上下浮動的 CSS 動畫。
- 背景 shader 在深度超過 12 個螢幕高之後直接輸出黑色（`if (depth > 12.)`），省掉後面幾萬像素高度的雜訊運算。
- 雜訊函式註解標明出自 Morgan McGuire 在 Shadertoy 的公開範例。
- 12 種語言的字串全部打進同一個 chunk（`JSON.parse('…')`），沒有另外載語言檔。
