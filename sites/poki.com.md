# poki.com（網頁遊戲入口站首頁）

- **日期**：2026-12-16
- **技術棧**：伺服器端先輸出完整 HTML（遊戲磚是 `<a data-static-tile>` 純連結＋`<img srcset>`）→ 再載入 React／Redux 的 client 分包（約 50 支小 JS，用 `data-chunk` 標記），圖片走 Cloudflare 圖片轉換（`/cdn-cgi/image/q=78,width=94,...,f=auto`），影片在 `v.poki-cdn.com`
- **怎麼拆的**：curl 抓首頁（77 萬字元，幾乎所有磚塊都已經在 HTML 裡）→ 下載同頁的 JS／CSS 一次 → 搜 `data-video-url`、`tile-id` → 發現兩個重點：最先載入的 4KB 小腳本 `tail~*.js`（曝光追蹤），和主程式裡的 hover 影片建立函式

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 遊戲磚曝光＋停留追蹤 | 露出 80% 才算看過、看過後停 2 秒才算停留、去重後 10 秒批次送出、切分頁立刻送 | [tile-viewability-tracker](../techniques/tile-viewability-tracker/) |
| 滑過才建立的影片預覽 | 滑鼠移入才 `createElement('video')`，依磚塊寬度挑 1x1／2x2／3x3 檔，三個 `<source>` 讓瀏覽器挑編碼，移出就刪 | [hover-video-preview](../techniques/hover-video-preview/) |

## 其他觀察（沒做成示範）

- **框架還沒載完就能點**：點擊用 `document.addEventListener('click')` 委派，抓到 `[data-static-tile]` 就自己走單頁路由；所以使用者在 React 接手前點磚塊也有反應。
- 影片網址規則：`<基礎網址>.<1x1|2x2|3x3>.<vp9|h265|h264>.mp4`，三種編碼都包在 mp4 容器裡，`<source type>` 寫完整 codecs 字串讓瀏覽器挑。
- 觸控裝置（`(hover: hover) and (pointer: fine)` 不成立）完全不掛 hover 監聽、不追蹤停留。
- 只有首屏 1 張背景 SVG 用 `<link rel=preload fetchpriority=high>`，其餘縮圖全 `loading="lazy" decoding="async"` 而且寫死 `width/height`（不會跳版面）。
- 換頁時有 `gameTileViewabilityPageWillChange()`／`PageDone()` 兩個全域鉤子：先 `takeRecords()` 把還沒回報的觀察收完送出，再重置。
