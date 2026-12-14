# stripe.com（首頁）

- **日期**：2026-12-14
- **技術棧**：Next.js（約 90 個 JS chunk，放在 `b.stripecdn.com`）＋three.js（首頁 3D／WebGL 用）
- **怎麼拆的**：抓首頁 HTML → 列出所有 `<script src>` → 下載後搜尋 `gl_FragColor`／`uniform`／`getContext("webgl")`
  → 找到放自訂 shader 的 chunk（約 83KB）→ 用 js-beautify 排版 → 讀 shader 字串和渲染迴圈

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 扭轉絲帶 Shader | 平面靠頂點著色器扭成流動絲帶，條紋粗細用導數補償 | [twisted-ribbon-shader](../techniques/twisted-ribbon-shader/) |
| 自適應降幀 | 自動量更新率、掉幀就跳幀繪製、分頁切走就停 | [adaptive-frame-skip](../techniques/adaptive-frame-skip/) |

## 其他觀察（沒做成示範）

- shader 用 `#ifndef` 守衛，把雜湊、雜訊、塑形函式拆成可重複 include 的小模組（類似 C 的 header）。
- 後製 pass 有「角度模糊」「隨機取樣模糊」「顆粒抖動」，用深度圖決定哪裡糊。
- 雜湊用 xxhash 的整數版（`floatBitsToUint`），比常見的 `fract(sin())` 穩定，不會在某些 GPU 上出現條紋。
- shader 註解裡有標出處（Inigo Quilez 的塑形函式、Stefan Gustavson 的 simplex noise），大公司也是站在這些公開資料上。
