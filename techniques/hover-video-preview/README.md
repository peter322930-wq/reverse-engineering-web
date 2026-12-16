# 滑過才建立的影片預覽

- **出處**：poki.com 首頁（2026-12-16 拆）
- **類別**：媒體／效能
- **示範**：[demo.html](demo.html)（單檔、無依賴；預覽影片是開頁時用 canvas＋MediaRecorder 當場錄的）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/hover-video-preview/demo.html)

![預覽](preview.jpg)

## 它在做什麼

首頁上百個遊戲磚，如果每格都放 `<video>`，光解碼器和網路就會爆。Poki 的做法：

1. HTML 裡只有靜態縮圖，磚塊上掛 `data-video-url`（沒有副檔名的基礎網址）。
2. 整頁只掛一個 `mouseover`（capture）監聽器做事件委派；滑進某格**那一刻**才 `createElement('video')`。
3. 依磚塊實際寬度挑檔案大小：小格 `1x1`、中格 `2x2`、大格 `3x3`，不讓小格去下載大影片。
4. 一次塞三個 `<source>`：vp9 → h265 → h264，各寫完整 `type='video/mp4; codecs="..."'`，瀏覽器自己挑第一個能播的，不用 JS 判斷。
5. `muted`＋`autoplay`＋`playsInline`＋`loop`：靜音才允許自動播放；playsInline 讓 iPhone 不跳全螢幕。
6. 已經在播的格子再滑進來就 `currentTime = 0` 重頭；離開時 `pause()` 再 `remove()`，解碼器馬上釋放。
7. 觸控裝置整個不啟用（`matchMedia('(hover: hover) and (pointer: fine)')`）。

示範另外加了：影片觸發 `playing` 後才淡入，避免黑一格。

## 我們可以怎麼用

- 無界介紹網站的遊戲列表、深淵房間的職業／Boss 圖鑑：滑過播 2 秒小動畫。
- 「依容器大小挑解析度」的規則也可以用在圖片（配合 `srcset` 或手動挑）。

## 和原站的差別

- 原站影片在 CDN、三種編碼都是 mp4；示範用瀏覽器當場錄的 webm，所以只放得出能播的那個 `<source>`，並印出 `canPlayType` 結果說明挑選邏輯。
- 原站移除影片在另一個函式（給列表切換用）；示範改成 `mouseout` 離開格子就刪。
