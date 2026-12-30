# iframe 小程式的系統混音器

- **出處**：windows93.net 的 `/42/core.js`（網頁作業系統，2026-12-30 拆）
- **類別**：音訊／iframe 架構
- **示範**：[demo.html](demo.html)（單檔、無依賴，會發出聲音）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/iframe-audio-mixer/demo.html)

![預覽](preview.jpg)

## 它在做什麼

Windows93 裡每個小程式都是一個 iframe，很多是別人寫的，各自播各自的聲音。系統卻有一個混音器，可以個別調每個程式的音量，而小程式不用為此改寫聲音的程式碼，只要在開頭載入 `core.js`：

1. **換掉建構子**：`window.AudioContext = new Proxy(原本的, { construct })`。小程式照常 `new AudioContext()`，實際拿到的是桌面建立的那一個。用 Proxy 而不是自己寫類別，靜態屬性和 `instanceof` 都不會壞。
2. **蓋掉喇叭**：在這個實例上用 `Object.defineProperty` 把 `destination` 換成一個 `GainNode`，它再接到真正的喇叭。小程式寫 `connect(ctx.destination)`，以為接到喇叭，其實接到混音器的推桿。
3. **`<audio>` 也接**：`window.Audio` 同樣包一層，再用 `MutationObserver` 抓後來加進頁面的 `<audio>`／`<video>`，用 `MediaElementAudioSourceNode` 改道。一個元素只能接一次，所以用 `WeakMap` 記住接過的。
4. **自動播放限制**：瀏覽器要使用者操作過才准出聲。桌面和每個 iframe 都聽點擊和按鍵，任何一處有操作就把所有被暫停的 context 叫醒。
5. **關窗收尾**：iframe 的 `pagehide` 觸發時，由桌面關掉它的 context，不會留下沒人管的聲音。

## 我們可以怎麼用

- 創意廣場：作品如果用 iframe 嵌在站內播放，可以有統一的音量和靜音，不用每個作品各改一次。
- 無界引擎：遊戲的音效、音樂各拿一個假的 `destination`，就能分開調音量，原本的播放程式不用動。
- 玩家社區的積木模組：別人寫的模組有聲音時，主程式仍然管得到音量，關掉模組就一起停。

## 實測

三個小程式同時播，量推桿之後的波形峰值：靜音鼓機後鼓機歸零、其他不變；獨奏琶音器後另外兩個歸零；總音量從 0.6 拉到 0.3，三軌都約減半；關掉視窗後它的 context 變成 `closed`；沒注入的視窗不會出現在混音器的輸出裡。只在 Chrome 測過，Safari 和 Firefox 未驗證。

## 和原站的差別

- 原站還處理「同一個 `<audio>` 被接到第二個 context」：用 `MediaStream` 節點搭橋。示範沒做，重複接會直接略過。
- 原站會跳出「Start audio」按鈕請使用者點；示範的小程式本來就要按播放，所以省略。
- 原站的滑桿還能接 MIDI 控制器、錄下動作；示範只做音量、靜音、獨奏和音量表。
- 示範用 `srcdoc` 注入，原站是小程式自己在 HTML 裡引用 `core.js`。

## 限制

- 只對**同源**的 iframe 有效。跨網域或加了 `sandbox` 而沒有 `allow-same-origin` 的，拿不到桌面的物件（原站遇到這種也只印警告）。
- 攔截程式一定要比小程式先執行，不然它已經拿到原本的 `AudioContext`。
- 這是方便管理，不是安全隔離：同源的小程式想繞過還是繞得過。
