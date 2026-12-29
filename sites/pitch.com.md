# pitch.com

- **日期**：2026-12-29
- **技術棧**：**Framer** 做的官網（React＋Framer Motion，rolldown 打包成幾十支 `.mjs` 放 `framerusercontent.com`），1.2 MB 的 HTML 是預先渲染好的整頁
- **怎麼拆的**：curl 抓首頁 → 從 `modulepreload` 清單挑「大寫開頭、看得出名字」的自訂元件（`Counter_FX`、`PromptBox`、`ScrollGradient`）→ 只下載這 3 支（各 4～19 KB）→ 排版逐支讀

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 里程表數字滾輪 | 每位數一條數字帶（跨 9→0 繞圈），只動 `translateY`；有在捲的格子加上下淡出遮罩；可綁捲動進度倒轉 | [odometer-digit-roll](../techniques/odometer-digit-roll/) |

## 其他觀察（沒做成示範）

- `ScrollGradient`：Hero 圖片用 `transformOrigin: 50% 0` 從 `rotateX(90deg)`（平躺）隨捲動轉到 0（立起來），捲動進度用 Framer Motion 的 `useScroll({offset:["start end","end start"]})`＋`useTransform`。原理跟本 repo 的 [scroll-position-expressions](../techniques/scroll-position-expressions/) 一樣，沒另做。
- `PromptBox`：首頁那個「輸入一句話生成簡報」的輸入框，預設 placeholder 是一句範例提示，用 `setTimeout` 做狀態切換；沒有細讀送出後去哪。
- 跟 framer.com 一樣，每個元件都帶 `addPropertyControls`，一份描述同時當預設值和編輯器的設定面板。
- 這是第二個 Framer 站了，之後佇列裡如果再看到 Framer 站（HTML 有 `framerusercontent.com`），直接讀大寫開頭的元件最快。
