# discord.com

- **日期**：2026-12-30
- **技術棧**：**Webflow** 做的官網（jQuery＋Webflow 的 ix2 互動引擎＋lottie），再疊一批自己寫的小腳本 `/webflow-scripts/*.js`；登入、下載等共用部分是另一包 1.5 MB 的 `index-consolidated.js`
- **怎麼拆的**：curl 抓首頁 → 從 `<script src>` 挑 `/webflow-scripts/` 底下的檔 → 排版後讀最新的首頁腳本 `homepageOct2026.js`（13 KB）

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 遮罩預先烤進圖片＋全影格預跑 | 機器人彩蛋開播前，把不會動的貝茲遮罩合成進貼圖、圖片先解碼、每一格先走一遍 | [mask-bake-prewarm](../techniques/mask-bake-prewarm/) |

## 其他觀察（沒做成示範）

- **機器人彩蛋**：7 段 Lottie 疊在同一個位置，用 `visibility` 切換，點一次播下一段並配一個音效，最後一段冒煙後不能再點。第一段用 SVG 畫、其他用 canvas 畫；canvas 解析度會算上 CSS 放大倍率，上限 4 倍。
- **減少動態**：系統開了「減少動態效果」時，凍結所有 Lottie、把影片換成靜態圖，還會改 Webflow 的互動資料，只留點擊類的互動再重新啟動。使用者中途切換設定就重新整理頁面。
- **影片分語言**：首頁 4 段影片各有 6 種語言版本，切換語言時換 `src`，沒有的語言用英文。
- **改版留檔**：`newHomepage`、`homepageRefreshLatest`、`homepageOct2026` 三代首頁腳本同時載入。
