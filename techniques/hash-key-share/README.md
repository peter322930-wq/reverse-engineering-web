# 網址井號藏金鑰的加密分享

- **出處**：excalidraw.com（2026-12-27）
- **類別**：資安／分享連結
- **示範**：[demo.html](demo.html)（單檔、無依賴）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/hash-key-share/demo.html)

![預覽](preview.jpg)

## 它在做什麼

Excalidraw 的「分享連結」和「多人協作房間」都長這樣：`https://excalidraw.com/#json=<編號>,<金鑰>`、`#room=<房間>,<金鑰>`。重點是金鑰放在 `#` 後面：

- 瀏覽器發請求時**不會把 `#` 之後的字送到伺服器**（也不會出現在伺服器日誌、Referer 裡）。
- 所以伺服器只存一包加密過的亂碼，拿到資料庫也看不懂內容；只有拿到完整連結的人能解開。

流程：

1. 資料轉成 JSON → 壓縮（原站用 pako 的 deflate）。
2. `crypto.subtle.generateKey({name:'AES-GCM', length:128})` 產生金鑰，匯出成 JWK，取其中的 `k` 欄位（一段 base64url，22 個字左右）放進網址。
3. 每次加密都抽新的 12 位元組 `iv`。
4. 打包成一個 buffer：**明文標頭**（`{version, compression, encryption}`）＋ iv ＋ 密文，每段前面放長度。標頭不加密，以後換格式時舊連結還認得出來。
5. 上傳到後端拿回一個編號 → 組成 `#json=<編號>,<金鑰>`。
6. 打開連結時用正規表示式解析 `location.hash`，下載、解密、解壓。AES-GCM 自帶驗證，金鑰錯一個字就直接解密失敗，不會解出一堆亂碼。

## 我們可以怎麼用

- 深淵房間／創意廣場的「分享存檔、分享作品」：後端只存亂碼，就算資料庫被偷也不會外流玩家內容。
- 異世界人生重開模擬器之類的「分享我的結果」：小資料甚至可以不上傳，直接把整包加密資料塞進 `#` 後面（網址長度要注意，建議 2KB 以內）。
- 不用裝任何套件：Web Crypto（`crypto.subtle`）和 `CompressionStream` 都是瀏覽器內建。

## 和原站的差別

- 壓縮改用瀏覽器內建的 `CompressionStream('deflate')`，不用 pako。
- 「伺服器」用 `localStorage` 假裝，所以示範產生的連結只能在同一台電腦、同一個瀏覽器打開。
- 打包格式（4 位元組長度＋內容）是自己定的簡化版。
- 程式是自己重寫的，沒有用到原站程式碼。

## 注意

- `crypto.subtle` 只能在 https（或 localhost／本機檔案）下用。
- 金鑰在網址裡 = 連結就是鑰匙：貼到公開地方就等於公開。瀏覽器歷史紀錄也會留著。
- 這個做法保護的是「後端看不到」，不保護「連結被轉傳」。要撤銷只能刪掉後端那包資料。
