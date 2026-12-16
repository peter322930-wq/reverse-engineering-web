# 邊框光束掃過

- **出處**：linear.app 首頁（2026-12-16 拆）
- **類別**：CSS／UI 特效
- **示範**：[demo.html](demo.html)（單檔、無依賴）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/border-shine-sweep/demo.html)

![預覽](preview.jpg)

## 它在做什麼

卡片邊框上有一小段光沿著邊跑。做法：

1. 卡片裡疊一層 `.shine`：`position:absolute; inset:0`，只有一圈比較亮的 border，中間透明。
2. 給它 `mask-image: radial-gradient(ellipse 200px 200px at var(--mx) var(--my), #000 0%, #0009 30%, #0003 50%, #0000 70%)`：只有遮罩中心附近的邊框看得到。
3. 關鍵：用 `@property --mx { syntax: "<length-percentage>"; inherits: false; initial-value: 0% }` 註冊型別。沒註冊的自訂屬性在動畫裡只會「跳」，註冊後瀏覽器才知道怎麼補間，所以 `@keyframes` 可以直接動 `--mx/--my`。
4. 原站用在進場：光從左上掃到右上就停（`introShineSweep`），再配一條透明度閃一下的動畫。

## 我們可以怎麼用

- 深淵房間：稀有道具卡、選中的技能卡繞框光束；新解鎖成就進場掃光。
- 無界網站按鈕 hover：用 JS 只寫兩個變數（滑鼠位置），畫面交給 CSS。
- 比 canvas 或每幀 JS 省：沒有任何持續執行的腳本。

## 和原站的差別

- 示範做了三種：進場掃光（原站用法）、繞框無限循環、跟著滑鼠，後兩種是延伸。
- 原站光束長度 200px、用設計系統的邊框色；示範自訂顏色。
