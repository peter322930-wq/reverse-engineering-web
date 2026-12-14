# agar.io（吃細胞多人遊戲）

- **日期**：2026-12-14
- **技術棧**：遊戲本體是 C++ 用 Emscripten 編成的 WebAssembly（`agario.core.wasm`，用 `instantiateStreaming` 載入）；外層 UI 是 webpack 打包的大 bundle（`mc/agario.js` 約 4.6MB，廣告、登入、商店）。
- **怎麼拆的**：抓首頁 HTML → 下載 `agario.core.js`（WASM 的 JS 膠水層，約 65KB）→ js-beautify 排版 → 讀 Emscripten 的 `ASM_CONSTS`（WASM 呼叫 JS 的那一張函式表）。WASM 本體沒有反組譯，只看 JS 這邊提供了哪些能力。

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| Canvas 編號橋接＋文字快取 | WASM 只拿整數編號操作畫布，空位重複利用；名字畫進小畫布後每幀貼圖 | [canvas-handle-bridge](../techniques/canvas-handle-bridge/) |

## 其他觀察（沒做成示範）

- WebSocket 訊息先 `_malloc` 複製進 WASM 記憶體、推進事件佇列，再叫 WASM 自己來拿，網路不會在一幀中間改遊戲狀態。
- 皮膚動畫有 Spine（`cp5.spineAnimations`），也是透過編號給 WASM 用。
- 等 `Ubuntu` 字型載入完成才畫文字（`FontDetect.isFontLoaded`），避免名字快取到備用字型。
- 有 `globalCompositeOperation = "lighter"`，用在發光效果。
- 外層 bundle 很大但跟遊戲畫面無關，首屏先載入的是 WASM 跟一小段膠水程式。
