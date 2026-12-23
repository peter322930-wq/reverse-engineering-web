# 透明影片支援偵測

- **出處**：apple.com/airpods-pro（2026-12-23 拆）
- **類別**：媒體／功能偵測
- **示範**：[demo.html](demo.html)（單檔、無依賴）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/alpha-video-probe/demo.html)

![預覽](preview.jpg)

## 它在做什麼

「背景透明的影片」每家瀏覽器支援的格式不一樣（Chrome／Firefox 是 WebM VP9 帶 alpha，Safari 是 HEVC 帶 alpha 的 .mov），而且沒有任何 API 可以直接問「你能不能播透明影片」。`canPlayType()` 只回答編碼，不回答透明度。

原站的做法是**實際播一次看看**：

1. 把一支極小的透明測試片直接用 `data:` 網址寫在程式裡（不用多一次網路請求）。Safari 給 .mov、其他給 .webm。
2. 建一個不掛到頁面上的 `<video>`，等 `loadeddata`。
3. 把畫面 `drawImage` 到 canvas，讀左上角一個像素的 alpha。是 0 ＝透明有被保留＝支援；不是 0（通常是 255，透明變成黑底）＝不支援。
4. `error`、`stalled`、`abort` 一律算不支援。
5. 測完把 `src` 拿掉再 `load()`，把解碼器還回去。

結果是一個 Promise，網頁用它決定走「完整版」還是「基本版」。

## 我們可以怎麼用

- 深淵房間／無界官網要放角色或特效的透明影片（比 GIF 小很多、比逐格圖省記憶體）時，先偵測再決定：支援就放影片，不支援改放靜態圖或 CSS 動畫，不會出現一塊黑底。
- 同一招可以套到別的「API 問不出來」的功能：先用最小的素材實際跑一次，再看結果。
- 示範的 `probeVideoAlpha()` 約 25 行，另外多加了逾時（預設 3 秒）。

## 和原站的差別

- 測試片是用 ffmpeg 自己產生的（16×16、0.2 秒、701 bytes），沒有用原站的檔案。
- 示範只帶 WebM（VP9 alpha）這一支。**Safari 那條路（HEVC alpha 的 .mov）沒做、未驗證**：這台電腦產不出那種檔案。在 Safari 上示範會判定成不支援並走替代動畫，行為是安全的，但不代表 Safari 真的不支援。
- 多放了一支不透明的對照片，確認「讀到 0」不是因為什麼都沒畫上去。
- 只在 Chrome 實測過。
