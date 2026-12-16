# linear.app（產品官網首頁）

- **日期**：2026-12-16
- **技術棧**：Next.js（資源在 `static.linear.app/web/_next/`），CSS Modules（類別名像 `vJC9Aa_frame`）＋一部分原子化 CSS（`sx-xxxx`），首頁 51 支 CSS
- **怎麼拆的**：curl 抓首頁 → 只下載 CSS 和 `<script src>`（預載清單 300 多支不抓）→ 搜 `animation-timeline`、`@property`、`mask-image`、`steps(` → 動畫幾乎全在 CSS，JS 很少

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 捲動收合畫框 | `animation-timeline: scroll(root)`＋`animation-range`，用 `clip-path: inset(... round ...)` 讓內容區從圓角卡片攤成滿版；同元素再疊時間動畫 | [scroll-settle-frame](../techniques/scroll-settle-frame/) |
| 邊框光束掃過 | 用 `@property` 把遮罩中心座標註冊成有型別的變數，動畫放射狀遮罩，只露出一段邊框 | [border-shine-sweep](../techniques/border-shine-sweep/) |

## 其他觀察（沒做成示範）

- `@property --px`：整站用 `calc(48 * var(--px, 1px))` 寫尺寸，改一個變數就能整體縮放某個區塊（例如產品截圖縮小版）。
- 大量 `@media (prefers-reduced-motion: no-preference)` 包住動畫（56 處），沒動畫也能正常讀。
- `steps(54, end)`／`steps(75, end)`：精靈圖逐格動畫（圖示動畫），不用 GIF。
- 用 `color-mix(in srgb, 色 94%, transparent)` 一段一段手調漸層透明度，做出比線性漸層柔和的光暈。
- `view-transition` 有 14 處：頁面切換用瀏覽器內建轉場。
