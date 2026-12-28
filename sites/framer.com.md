# framer.com

- **日期**：2026-12-28
- **技術棧**：Framer 自家網站產生器（React＋Framer Motion），用 rolldown 打包成幾十支 `.mjs` 放 `framerusercontent.com`，HTML 用 `modulepreload` 一次列出；頁面上的特殊效果是一支支「程式碼元件」（code component），檔名就是元件名（`ImageWheel`、`GenBorder`、`TextShimmer`、`ProTypewriter`、`AgentDotAnimation`…）
- **怎麼拆的**：curl 抓首頁 HTML → 從 modulepreload 清單挑出「大寫開頭、看得出名字」的元件檔 → 下載 8 支小檔（每支 2～15 KB）→ 排版逐支讀

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 捲動加速的橢圓環形輪播 | 一圈卡片的位置、縮放、側轉、淡出、前後順序全由 `depth = (sin a + 1)/2` 推出；捲動量變成會衰減的速度加成，拖曳有慣性；閒置時停掉 rAF | [scroll-boost-orbit](../techniques/scroll-boost-orbit/) |
| 負延遲相位波 | 點陣共用一條 `@keyframes`，每顆點的 `animation-delay` 是依位置或雜湊算出的負數，一載入就是波浪、每幀 0 行 JS | [negative-delay-wave](../techniques/negative-delay-wave/) |

## 其他觀察（沒做成示範）

- `GenBorder`：「AI 生成中」的邊框，一團光沿著圓角矩形繞圈。做法是自己算圓角矩形的**弧長參數化**（直線段＋四個四分之一圓），讓光點等速繞；畫法還是 `mask-image: radial-gradient(...)` 蓋在一層邊框上，跟本 repo 的 [border-shine-sweep](../techniques/border-shine-sweep/) 同一招，所以沒有另做。值得記的是它每幀只在字串有變時才寫 style（先跟上一次比對），以及 `mix-blend-mode: plus-lighter` 讓光疊上去更亮。
- 每個元件都帶一份 `addPropertyControls` 設定（型別、範圍、預設值、何時隱藏），Framer 編輯器靠它自動長出設定面板。我們的工具如果要給非工程師調參數，可以學這種「一份描述同時當預設值和 UI」的寫法。
- 幾乎每個動畫元件都檢查「是不是在編輯器畫布裡」（`RenderTarget.canvas`），在畫布裡就不跑動畫，只顯示最終樣子，省編輯器效能。
- 也都有 `IntersectionObserver` 的「畫面外暫停」選項，而且預設開。
