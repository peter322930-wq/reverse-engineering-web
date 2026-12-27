# excalidraw.com

- **日期**：2026-12-27
- **技術棧**：React 19＋Vite 打包，主程式一支約 2 MB；手繪風線條是 Rough.js（用每個物件固定的 `seed` 讓每次重畫的抖動都一樣），自由筆刷是 perfect-freehand；協作走 WebSocket＋Firebase 存檔
- **怎麼拆的**：curl 抓首頁 HTML → 下載 `assets/index-*.js` → 排版 → 搜 `AES-GCM`、`#room=`、`versionNonce`、`reconcile` → 找到加密打包函式、分享連結的正規表示式、合併規則

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 網址井號藏金鑰的加密分享 | 資料壓縮＋AES-GCM 加密後才上傳，金鑰放在 `#` 後面，伺服器永遠拿不到 | [hash-key-share](../techniques/hash-key-share/) |
| 版本號＋隨機數的多人合併 | 每個物件帶 version 和 versionNonce，同版本比隨機數，兩邊用同一條規則所以必定收斂 | [version-nonce-merge](../techniques/version-nonce-merge/) |

## 其他觀察（沒做成示範）

- 加密打包的明文標頭寫 `{version: 2, compression: "pako@1", encryption: "AES-GCM"}`，格式有版本號，舊連結能繼續開。
- 可以把整個場景嵌進匯出的 PNG／SVG 裡（SVG 用 `<!-- payload-start -->`…`<!-- payload-end -->` 註解包起來），匯出的圖再拖回來就能繼續編輯。
- 物件順序用「分數索引」字串（fractional index），插入兩個物件中間不用重編全部的順序；有 `window.DEBUG_FRACTIONAL_INDICES` 除錯開關。
- 原始碼本身是開源的（MIT），但這裡照規則只看部署出來的前端。
