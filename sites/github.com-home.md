# github.com/home（首頁）

- **日期**：2026-12-23
- **技術棧**：React（伺服器先算好 HTML，`<react-app app-name="landing-pages">`），CSS Modules（類別名像 `Cell__TqfqAY`）＋ Primer Brand 元件；首頁邏輯在一支 `landing-pages-*.js`（約 2.3 MB，裡面包了 WebGL 函式庫和時間軸動畫函式庫）；頁面上 3 個 `<canvas>` 是吉祥物 Mona 的 3D 畫面
- **怎麼拆的**：curl 抓 `/home`（不登入）→ 下載 `landing-pages` 的 JS 和 module CSS、`home` CSS → js-beautify 排版 → 搜 `getContext`、`gl_FragColor`、`IntersectionObserver` 和 HTML 裡的類別名（`Canvas__`、`DataMarquee__`、`MonaHead__`）→ 讀 MonaCanvas、MonaDividerGrid 兩個元件

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 座標雜湊裝飾格子 | 25×8 格子的顏色、延遲、底紋全用欄列座標的整數式子算（不用亂數，伺服器和瀏覽器算出來一樣），寫進 CSS 變數；亮得快暗得慢，再留 20 格拖尾 | [coord-hash-grid](../techniques/coord-hash-grid/) |

## 其他觀察（沒做成示範）

- **3D 畫面看得到夠多才建立**：Mona 的 WebGL 場景不是載入就建，而是等外框露出的面積超過一個門檻才建（外框比視窗大時，改用「可見面積 ÷ 自己面積」算）。建立時像素比上限 1.75。
- **看不到時降到 1/20**：畫布離開視窗後迴圈沒有完全停，而是每 20 幀才更新一次；滑鼠移動事件在看不到時只記最後一筆，回到畫面再補送。（類似主題已有 [adaptive-frame-skip](../techniques/adaptive-frame-skip/)，所以沒另外做）
- **開場動畫手動推進**：時間軸建成暫停狀態，由繪圖迴圈每幀把經過的時間加上去再設定進度。好處是畫布沒在畫的時候動畫也不會偷跑，跑完自己銷毀。
- **吉祥物的上色**：片段著色器裡用 simplex 雜訊混兩個顏色、兩盞很集中的高光（50 次方）、最後轉到 HSV 依受光量調飽和度和亮度，三種配色用 `#if defined(...)` 切。
- 跑馬燈（DataMarquee）有一顆暫停按鈕；首頁影片都是 `preload="metadata"`，展示影片的檔名標著 AV1。
- `prefers-reduced-motion` 會傳進 3D 場景，CSS 那邊也包在 `no-preference` 裡。
