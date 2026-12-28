# figma.com

- **日期**：2026-12-28
- **技術棧**：Next.js（App Router）＋Emotion（CSS-in-JS），內容來自 Sanity CMS；輪播是 Embla Carousel；主視覺卡片是 Vimeo 影片（`<vimeo-video>` 自訂元素，先放海報圖）；部分小動畫用 Rive（載了一支約 480 KB 的 `rive.wasm`）
- **怎麼拆的**：curl 抓首頁 HTML → 發現輪播內容是 `BAILOUT_TO_CLIENT_SIDE_RENDERING`（伺服器只給外殼）→ 用瀏覽器開發者工具看實際 DOM：每張卡的內層有 `translateX(...rem) scale(0.7)` → 搜 `data-slide-content`、`scrollProgress`、`enableTypewriter` 找到輪播元件那支 chunk → 排版讀

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 可暫停的自動輪播（記住剩餘時間＋圓環進度） | 暫停時記下剩幾毫秒、繼續先補剩下的；暫停原因有 hover／分頁背景／拖曳／按鍵；圓環用 `stroke-dashoffset` 的 CSS 動畫，暫停只切 `animation-play-state`；附環狀最短距離縮放和不會跳高度的打字框 | [pausable-autoplay-ring](../techniques/pausable-autoplay-ring/) |

## 其他觀察（沒做成示範）

- 提示框 hover 時外框變成藍綠漸層、`background-size: 300%` 慢慢流動（`background-position` 0%→100%→0%），是很便宜的「AI 感」外框。
- 每個斷點的欄寬用 `cols(n)` 函式產生（12/14/20/26 欄），卡片寬度用 CSS 變數 `--slide-size` 交給 Embla 讀。
- 觸控裝置（`pointer: coarse`）不觸發 hover 暫停，避免手機點一下就永遠停住。
- 首頁 HTML 有 2 MB，大部分是 Next.js 的 RSC 資料（`self.__next_f.push`），真正的 HTML 不多。
