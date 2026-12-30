# windows93.net

- **日期**：2026-12-30
- **技術棧**：沒有前端框架，全部是原生 ES module（自家的 `/42/` 函式庫），直接送出沒壓縮、有註解的原始碼；用 Service Worker 快取整套系統，可以離線開機
- **怎麼拆的**：curl 抓首頁和它引用的 6 支腳本（共約 30 KB）→ 直接讀，重點是 `core.js`

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| iframe 小程式的系統混音器 | 用 Proxy 換掉 `AudioContext` 和 `Audio`，把 `destination` 蓋成推桿，每個小程式的聲音都進系統混音器 | [iframe-audio-mixer](../techniques/iframe-audio-mixer/) |

## 其他觀察（沒做成示範）

- **開機畫面＝錯誤畫面**：黑底綠字的開機紀錄是真的 log。開機完成前有任何沒接住的錯誤，就印出紅字 `FATAL ERROR`，點一下畫面或按任意鍵會清除所有資料再重開。
- **三段降級**：`<noscript>` 顯示訊息、`nomodule` 載入 `fail.js`、再用 `new Function` 試跑一次動態 `import()`，不支援也載入 `fail.js`。
- **開機順序**：樣式先載入，桌面主程式放在 `requestIdleCallback` 裡，啟動動畫同時播；兩邊都好了才移除開機畫面。重新整理時跳過啟動動畫，更新檢查也延到桌面出現之後。
- **滑桿都能調變**：`core.js` 用 `MutationObserver` 監看頁面，每個 `<input type="range">` 會自動變成可以被音訊訊號控制的參數，也能對應到 MIDI 控制器。
- **聖誕節版**：拆的這天首頁多了一段下雪程式，舊版用 `setTimeout(10ms)`，新版改用 `requestAnimationFrame` 並依實際間隔換算速度，間隔設上限，切回分頁時雪花不會瞬間掉到底。
