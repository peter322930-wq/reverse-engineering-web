# 可暫停的自動輪播（記住剩餘時間＋圓環進度）

- **出處**：figma.com 首頁主視覺輪播（2026-12-28 拆）
- **類別**：UI／計時器
- **示範**：[demo.html](demo.html)（單檔、無依賴）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/pausable-autoplay-ring/demo.html)

![預覽](preview.jpg)

## 它在做什麼

首頁最上面是一排卡片自動輪播，每 8 秒換一張；中間浮著一個「提示框」，用打字的方式打出這張卡對應的一句話；底下有個播放鍵，外圈一條細線慢慢畫滿＝下一張的倒數。

一般的自動輪播用 `setInterval`，一暫停就只能「整個重來」。figma 這支把暫停做對了：

1. **暫停時記下剩餘毫秒**：開始計時記 `startedAt`；暫停時 `remaining -= now - startedAt`，清掉計時器。
2. **繼續時先補剩下的**：`setTimeout(下一張, remaining)`，跑完才換回 `setInterval(下一張, 8000)`。
3. **暫停原因不只一個**：滑鼠移到提示框（觸控裝置 `pointer: coarse` 不算）、分頁切到背景（`visibilitychange`）、手指按住拖曳、使用者按暫停鍵。任一成立就暫停，全部解除才繼續。
4. **圓環用 CSS 動畫，不用每幀 JS**：圓的 `stroke-dasharray` 設成周長，`@keyframes` 把 `stroke-dashoffset` 從周長跑到 0，時間＝換張間隔。暫停只改 `animation-play-state: paused`，圓環就停在原地，跟計時器的剩餘時間自然對得上。換張時靠 `key` 重新掛載元件把動畫重播。
5. **使用者偏好減少動態**（`prefers-reduced-motion`）時預設不自動播放、打字直接顯示整句。

另外兩個小細節：

- **環狀最短距離**：無限循環時，第 6 張對第 1 張的距離算成 -1 而不是 5（`d > N/2 ? d - N : d`），所以中間那張 scale 1、隔壁 0.8、再遠 0.7，左右兩邊再往中間「擠」一點（位移跟卡片寬度成比例）。
- **打字框不會跳**：在框裡放一個 `visibility:hidden` 的量測元素裝「整句」，先量出最終高度設成 `min-height`，字一個一個打出來時框的高度不會一直變。

## 拆出來的關鍵

- 原站用 Embla Carousel 做拖曳和循環，上面自己包了一層 autoplay hook：`pause` 時 `remaining = max(0, remaining - (Date.now() - startedAt))`；`resume` 時如果 `remaining !== delay` 就先 `setTimeout(remaining)`。
- 圓環元件：`strokeDasharray: 周長`、keyframes `from { strokeDashoffset: 周長 } to { strokeDashoffset: 0 }`，`style.animationPlayState` 跟著播放狀態切換。

## 我們可以怎麼用

- 創意廣場首頁的「精選作品」輪播：玩家滑鼠停在介紹文字上時停住，不會讀到一半被換掉；切到別的分頁回來也不會已經跳了好幾張。
- 深淵房間的「下一波倒數」「技能冷卻」圓環：暫停遊戲時只要切 `animation-play-state`，不用每幀重畫。
- 任何有「暫停→繼續」的倒數（教學提示、限時活動橫幅）都可以套「記剩餘毫秒」這招。

## 和原站的差別

- 沒用 Embla，自己寫一個最小的循環輪播（浮點位置往目標靠、拖曳換算張數）。
- 卡片縮放在拖曳時統一變 0.95（原站也這樣做），其他時候照原站的 1／0.8／0.7。
- 原站換張靠 React 重新掛載圓環；示範改成「拿掉動畫 → 強制重排 → 裝回去」重播。
- 原站在「減少動態」時預設不自動播放；示範只做到不滑動動畫、打字直接整句，自動換張照常。
- 底下多一行狀態列，即時顯示剩幾秒、為什麼暫停，方便看效果。
