# apple.com/airpods-pro（產品頁）

- **日期**：2026-12-23
- **技術棧**：Apple 自家的前端框架（一支 `main.built.js` 約 880 KB、一支 CSS 約 1 MB，模組用雜湊字串當名字）；動畫系統用 HTML 的 `data-anim-*` 屬性和設定物件驅動；全站分「完整版（enhanced）」和「基本版」兩種體驗
- **怎麼拆的**：curl 抓頁面 → 下載該頁自己的 `head.built.js`、`main.built.js`、`overview.built.css`（共用的導覽列、統計腳本不抓）→ js-beautify 排版 → 搜 `currentTime`、`drawImage`、`getContext`、`vh` → 讀 VideoScrub、AlphaVideoUnsupported、斷點換片三個類別

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 捲動位置運算式 | 動畫起終點寫成 `a0b - (100vh + 0.3 * css(--scroll-height))` 這種運算式，編譯一次、改視窗大小才重算；進度拿去推影片時間，先捨去到小數兩位 | [scroll-position-expressions](../techniques/scroll-position-expressions/) |
| 透明影片支援偵測 | 播一支內嵌的極小透明測試片，畫到 canvas 讀一個像素的 alpha，判斷瀏覽器能不能播透明影片 | [alpha-video-probe](../techniques/alpha-video-probe/) |

## 其他觀察（沒做成示範）

- **換斷點不從頭播**：視窗寬度跨過斷點時要換成另一個解析度的影片檔，它記下目前播到第幾秒，新網址後面接 `#t=秒數`（媒體片段語法），載完從同一個時間點繼續，原本在播就接著播。
- **影片檔名規則**：`基底路徑/斷點名稱[_2x].副檔名`，高解析螢幕加 `_2x`；Safari 用 mp4（要透明的用 mov），其他瀏覽器用 webm。
- **捲動影片不讓它自己播**：監聽 `play` 事件，一播就馬上 `pause()`，時間完全由捲動決定。
- **提早載入**：影片的載入是一個獨立的關鍵影格，預設從區塊頂端前兩個螢幕高就觸發；HTML 裡還有 64 個 `data-download-area-keyframe`，圖片也是用同一套「捲到附近才下載」。
- **功能不夠就整頁降級**：一串檢查（透明影片、WebGL 等）各自回報「要不要退回基本版」和原因字串，任何一項不過就不啟用完整版動畫。
- 有一段把 `<video>` 每幀畫到 canvas 再當 WebGL 貼圖的程式（影片當材質）。
