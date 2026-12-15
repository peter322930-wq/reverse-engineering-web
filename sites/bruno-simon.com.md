# bruno-simon.com（2025 版 3D 作品集）

- **日期**：2026-12-15
- **技術棧**：Vite＋three.js r187（WebGPU 為主、不支援時退回 WebGL，材質用 TSL 寫）＋Rapier（物理，WASM，動態載入）＋Howler.js（音效）＋gsap
- **授權**：作者在主控台訊息裡寫明原始碼以 MIT 公開（GitHub brunosimon/folio-2025），連 Blender 檔都有；伺服器程式不公開
- **怎麼拆的**：curl 抓首頁 → 一支 3.8MB 的主程式（three.js 整包打進去）→ 排版後 11 萬多行
  → 找 `class` 定義，遊戲本體在最後幾千行（`Game`、`Inputs`、`Cycles`、`Respawns`…）→ 讀 `Game.init` 的載入順序和幾個系統類別

## 抽出的技術

| 技術 | 說明 | 整理 |
|---|---|---|
| 關鍵影格時間循環 | 世界時鐘算進度，預設集用關鍵影格混合，區間／單點事件，覆寫漸變 | [keyframe-day-cycle](../techniques/keyframe-day-cycle/) |
| 輸入動作分情境 | 鍵盤／手把／觸控綁到同名動作，用情境過濾，多鍵同時按要全放開才結束 | [input-action-contexts](../techniques/input-action-contexts/) |

## 其他觀察（沒做成示範）

- **兩段式載入**：先載 4 個小資源（重生點、星空、聲音圖、調色盤）就開始渲染和片頭；Rapier 的 WASM 和 40 多個模型、貼圖**同時**在背景載，進度條接在片頭上。
- 貼圖幾乎全用 KTX2 壓縮、模型用 `-compressed.glb`（Draco／Meshopt），網址加 `?cb=1` 當快取版本號。
- `PreRenderer`：開場時把所有隱藏物件暫時打開、用一台 32px 的 CubeCamera 渲染一次，讓 GPU 先把所有 shader 編譯好，之後走到新區域不會卡一下。
- `Ticker` 的事件有**優先順序數字**（輸入 0、時間循環 8、地圖 14…），決定每幀誰先更新。
- 地圖：世界座標 ÷ 地形大小 + 0.5 → 0～1 的百分比，直接當 CSS `left/top`；夜晚區間開始時換成夜晚版地圖圖片。
- 原始碼裡留了一大段給「偷看原始碼的開發者」的主控台訊息（技術棧、debug 模式 `#debug`、授權）。
