# 逆向工程網頁（reverse-engineering-web）

每天拆 2 個公開網站的前端，把它們**最關鍵的技術**看懂、用自己的程式重寫成可以直接打開的小示範，再寫一份白話筆記。

- `techniques/<技術>/`：一個技術一個資料夾，裡面有 `README.md`（原理、拆出來的關鍵、能怎麼用）和 `demo.html`（自己重寫的可執行示範）
- `sites/<網站>.md`：每個網站拆了什麼、怎麼拆的、其他觀察
- [`METHOD.md`](METHOD.md)：拆網站的步驟和規則

## 技術總表

| 技術 | 類別 | 出處 | 日期 | 線上試玩 |
|---|---|---|---|---|
| [扭轉絲帶 Shader](techniques/twisted-ribbon-shader/) | WebGL／Shader | stripe.com | 2026-12-14 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/twisted-ribbon-shader/demo.html) |
| [自適應降幀](techniques/adaptive-frame-skip/) | 效能 | stripe.com | 2026-12-14 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/adaptive-frame-skip/demo.html) |
| [伺服器修正平滑＋斷線減速](techniques/correction-offset-buffer/) | 多人連線 | slither.io | 2026-12-14 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/correction-offset-buffer/demo.html) |
| [Canvas 編號橋接＋文字快取](techniques/canvas-handle-bridge/) | WASM／Canvas 2D | agar.io | 2026-12-14 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/canvas-handle-bridge/demo.html) |
| [捲動深度海洋](techniques/scroll-depth-ocean/) | WebGL／捲動敘事 | neal.fun/deep-sea | 2026-12-15 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/scroll-depth-ocean/demo.html) |
| [關鍵影格時間循環](techniques/keyframe-day-cycle/) | 遊戲系統 | bruno-simon.com | 2026-12-15 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/keyframe-day-cycle/demo.html) |
| [輸入動作分情境](techniques/input-action-contexts/) | 輸入／遊戲系統 | bruno-simon.com | 2026-12-15 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/input-action-contexts/demo.html) |
| [遊戲磚曝光＋停留追蹤](techniques/tile-viewability-tracker/) | 數據／效能 | poki.com | 2026-12-16 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/tile-viewability-tracker/demo.html) |
| [滑過才建立的影片預覽](techniques/hover-video-preview/) | 媒體／效能 | poki.com | 2026-12-16 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/hover-video-preview/demo.html) |
| [捲動收合畫框](techniques/scroll-settle-frame/) | CSS／捲動動畫 | linear.app | 2026-12-16 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/scroll-settle-frame/demo.html) |
| [邊框光束掃過](techniques/border-shine-sweep/) | CSS／UI 特效 | linear.app | 2026-12-16 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/border-shine-sweep/demo.html) |
| [捲動位置運算式](techniques/scroll-position-expressions/) | 捲動動畫／動畫系統 | apple.com/airpods-pro | 2026-12-23 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/scroll-position-expressions/demo.html) |
| [透明影片支援偵測](techniques/alpha-video-probe/) | 媒體／功能偵測 | apple.com/airpods-pro | 2026-12-23 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/alpha-video-probe/demo.html) |
| [座標雜湊裝飾格子](techniques/coord-hash-grid/) | CSS／程序化裝飾 | github.com/home | 2026-12-23 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/coord-hash-grid/demo.html) |
| [Worker 算圖、傳點陣圖回主執行緒](techniques/worker-bitmap-bridge/) | 效能／Worker／WebGL | vercel.com | 2026-12-25 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/worker-bitmap-bridge/demo.html) |
| [滑鼠塗抹流動貼圖](techniques/mouse-paint-flow/) | WebGL／互動特效 | lusion.co | 2026-12-25 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/mouse-paint-flow/demo.html) |
| [冰裂場景轉場](techniques/ice-cut-transition/) | WebGL／轉場特效 | igloo.inc | 2026-12-26 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/ice-cut-transition/demo.html) |
| [顯示卡分級→自動畫質](techniques/gpu-tier-quality/) | 效能／裝置偵測 | activetheory.net | 2026-12-26 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/gpu-tier-quality/demo.html) |
| [網址井號藏金鑰的加密分享](techniques/hash-key-share/) | 資安／分享連結 | excalidraw.com | 2026-12-27 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/hash-key-share/demo.html) |
| [版本號＋隨機數的多人合併](techniques/version-nonce-merge/) | 多人連線／資料同步 | excalidraw.com | 2026-12-27 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/version-nonce-merge/demo.html) |
| [DOM 無限畫布：視窗裁切＋縮放延後](techniques/dom-cull-debounced-zoom/) | 效能／無限畫布 | tldraw.com | 2026-12-27 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/dom-cull-debounced-zoom/demo.html) |
| [可暫停的自動輪播（記住剩餘時間＋圓環進度）](techniques/pausable-autoplay-ring/) | UI／計時器 | figma.com | 2026-12-28 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/pausable-autoplay-ring/demo.html) |
| [捲動加速的橢圓環形輪播](techniques/scroll-boost-orbit/) | 動畫／互動 | framer.com | 2026-12-28 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/scroll-boost-orbit/demo.html) |
| [負延遲相位波](techniques/negative-delay-wave/) | CSS 動畫／效能 | framer.com | 2026-12-28 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/negative-delay-wave/demo.html) |
| [斜紋玻璃折射（＋中間亮度顆粒、抖動）](techniques/fluted-glass-refraction/) | WebGL／後製特效 | raycast.com | 2026-12-29 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/fluted-glass-refraction/demo.html) |
| [里程表數字滾輪](techniques/odometer-digit-roll/) | UI／數字動畫 | pitch.com | 2026-12-29 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/odometer-digit-roll/demo.html) |
| [遮罩預先烤進圖片＋全影格預跑](techniques/mask-bake-prewarm/) | 效能／Canvas 2D | discord.com | 2026-12-30 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/mask-bake-prewarm/demo.html) |
| [iframe 小程式的系統混音器](techniques/iframe-audio-mixer/) | 音訊／iframe 架構 | windows93.net | 2026-12-30 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/iframe-audio-mixer/demo.html) |
| [從音樂串流裡即時讀歌名](techniques/icy-title-sync/) | 音訊／串流解析 | poolsuite.net | 2026-12-31 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/icy-title-sync/demo.html) |
| [用人眼色差幫顏色取名字](techniques/perceptual-color-naming/) | 色彩／演算法 | coolors.co | 2026-12-31 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/perceptual-color-naming/demo.html) |
| [表面編號描線](techniques/surface-id-outline/) | WebGL／後製特效 | messenger.abeto.co | 2027-01-01 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/surface-id-outline/demo.html) |
| [小星球走路](techniques/tiny-planet-walk/) | 遊戲系統／3D 數學 | messenger.abeto.co | 2027-01-01 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/tiny-planet-walk/demo.html) |
| [對話泡泡貼合文字](techniques/bubble-shrink-wrap/) | CSS／UI | codepen.io | 2027-01-01 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/bubble-shrink-wrap/demo.html) |
| [高斯潑濺：近處排得比較細](techniques/gaussian-splat-sort/) | WebGL／3D 渲染 | playcanvas.com | 2027-01-02 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/gaussian-splat-sort/demo.html) |
| [X 光透視鏡頭](techniques/xray-lens/) | CSS／互動 | spline.design | 2027-01-02 | [打開](https://peter322930-wq.github.io/reverse-engineering-web/techniques/xray-lens/demo.html) |

## 已拆網站

| 網站 | 抽出技術數 | 筆記 |
|---|---|---|
| stripe.com | 2 | [sites/stripe.com.md](sites/stripe.com.md) |
| slither.io | 1 | [sites/slither.io.md](sites/slither.io.md) |
| agar.io | 1 | [sites/agar.io.md](sites/agar.io.md) |
| neal.fun/deep-sea | 1 | [sites/neal.fun-deep-sea.md](sites/neal.fun-deep-sea.md) |
| bruno-simon.com | 2 | [sites/bruno-simon.com.md](sites/bruno-simon.com.md) |
| poki.com | 2 | [sites/poki.com.md](sites/poki.com.md) |
| linear.app | 2 | [sites/linear.app.md](sites/linear.app.md) |
| apple.com/airpods-pro | 2 | [sites/apple.com-airpods-pro.md](sites/apple.com-airpods-pro.md) |
| github.com/home | 1 | [sites/github.com-home.md](sites/github.com-home.md) |
| vercel.com | 1 | [sites/vercel.com.md](sites/vercel.com.md) |
| lusion.co | 1 | [sites/lusion.co.md](sites/lusion.co.md) |
| igloo.inc | 1 | [sites/igloo.inc.md](sites/igloo.inc.md) |
| activetheory.net | 1 | [sites/activetheory.net.md](sites/activetheory.net.md) |
| excalidraw.com | 2 | [sites/excalidraw.com.md](sites/excalidraw.com.md) |
| tldraw.com | 1 | [sites/tldraw.com.md](sites/tldraw.com.md) |
| figma.com | 1 | [sites/figma.com.md](sites/figma.com.md) |
| framer.com | 2 | [sites/framer.com.md](sites/framer.com.md) |
| raycast.com | 1 | [sites/raycast.com.md](sites/raycast.com.md) |
| pitch.com | 1 | [sites/pitch.com.md](sites/pitch.com.md) |
| discord.com | 1 | [sites/discord.com.md](sites/discord.com.md) |
| windows93.net | 1 | [sites/windows93.net.md](sites/windows93.net.md) |
| poolsuite.net | 1 | [sites/poolsuite.net.md](sites/poolsuite.net.md) |
| coolors.co | 1 | [sites/coolors.co.md](sites/coolors.co.md) |
| messenger.abeto.co | 2 | [sites/messenger.abeto.co.md](sites/messenger.abeto.co.md) |
| codepen.io | 1 | [sites/codepen.io.md](sites/codepen.io.md) |
| playcanvas.com | 1 | [sites/playcanvas.com.md](sites/playcanvas.com.md) |
| spline.design | 1 | [sites/spline.design.md](sites/spline.design.md) |

## 原則

- 只看任何人用瀏覽器都看得到的公開前端（HTML、JS、CSS、shader）。不碰伺服器、不繞過登入或付費。
- 示範程式都是**看懂原理後自己重寫的**，不放原站的程式碼；筆記裡頂多引用幾行說明用的片段。
- 原站的商標、圖片、文案都屬於原作者。這裡只整理技術。

## 授權

示範程式和筆記：MIT（見 [LICENSE](LICENSE)）。

---

*English: Every day I study the public front-end of two websites, pick out their key techniques, and re-implement each one from scratch as a small runnable demo with notes (in Traditional Chinese). No original site code is redistributed.*
