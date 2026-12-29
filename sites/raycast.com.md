# raycast.com

- **日期**：2026-12-29
- **技術棧**：Next.js（Turbopack 打包，`/_next/static/immutable/chunks/`）、three.js r186 **WebGPURenderer＋TSL**（Hero 背景）、Sentry、Vercel Analytics
- **怎麼拆的**：curl 抓首頁 HTML 和 36 支首屏 chunk → 搜不到任何 GLSL（因為是 TSL）→ 用瀏覽器開首頁，看到 canvas 上 `data-engine="three.js r186 webgpu"` → 在頁面內把已載入的 chunk 逐支 fetch、搜 `Im3ovG`（Hero 容器的 CSS module class 名）→ 找到動態載入的 12 KB 小 chunk，就是整個 Hero 特效

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 斜紋玻璃折射 | 1/4 解析度畫彩色方塊 → 全螢幕後製把畫面切成斜向圓柱條紋，用折射定律算取樣偏移＋RGB 分開取樣做色散；再加只在中間亮度出現的顆粒和 ±1/255 抖動 | [fluted-glass-refraction](../techniques/fluted-glass-refraction/) |

## 其他觀察（沒做成示範）

- **TSL 讓 shader 藏在 JS 裡**：three.js 新的節點著色語言是用 JS 呼叫鏈寫的（`uv().sub(.5).mul(res)`），同一份可以編成 WGSL（WebGPU）或 GLSL（WebGL2 備援）。拆這種站搜 `gl_FragColor` 會撲空，要改搜 `WebGPURenderer`、`data-engine`、容器 class 名。
- **雜湊不用 sin**：顆粒和抖動用的是整數位元運算的雜湊（`x | y<<16` 再跟常數 XOR），而不是傳統的 `fract(sin(dot(...))*43758)`；在 GPU 上更穩定、不會在大座標出現花紋。
- 動畫累積跑滿 200 秒就自己停（背景特效不會一直燒電）；畫面外、`prefers-reduced-motion` 也停。已寫進技術筆記。
- Hero 特效整支是 `dynamic import`，首屏 JS 不含 three.js（700 KB 的 three.js WebGPU 版和 380 KB 的核心都是之後才載）。
- 參數（條紋數、角度、折射率…）全部寫成一個物件，resize 時用 `條紋數 × 寬高比` 重新換算，所以手機直式和桌機寬螢幕的條紋寬度看起來一樣。
