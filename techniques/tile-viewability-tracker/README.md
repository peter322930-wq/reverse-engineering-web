# 遊戲磚曝光＋停留追蹤

- **出處**：poki.com 首頁（2026-12-16 拆）
- **類別**：數據／效能
- **示範**：[demo.html](demo.html)（單檔、無依賴）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/tile-viewability-tracker/demo.html)

![預覽](preview.jpg)

## 它在做什麼

入口站要知道「哪款遊戲被看到幾次、有人想點但沒點幾次」，才能算點擊率、排首頁。Poki 用一支只有 4KB、比框架更早載入的小腳本做這件事：

1. **曝光**：`IntersectionObserver` 門檻設 `0.8`，磚塊露出 80% 以上才算看過一次；達標後立刻 `unobserve`，不再浪費效能。
2. **停留**：只有「看過」的磚塊才掛 `mouseenter/mouseleave`；滑鼠停滿 2 秒才記一次，移開就取消計時。觸控裝置不做。
3. **去重**：同一頁、同一款遊戲、同一個列表只記一次（key 是 `JSON.stringify([遊戲id, 列表名])`）。
4. **批次送出**：事件先累加在 Map 裡，第一筆進來時排一個 10 秒計時器，時間到一次送出；每列是 `[id, 列表, 曝光數, 停留數]`，比逐筆送小很多。
5. **不漏送**：`visibilitychange` 變成 `hidden`（手機切 App 也會觸發）和 `pagehide` 時立刻送。
6. **動態內容**：`MutationObserver` 看根節點，框架後來插入的磚塊自動接上，被移除的自動取消。
7. **單頁換頁**：換頁前 `takeRecords()` 收完、送出、暫停；換完再整個重置。

## 我們可以怎麼用

- 深淵房間的社區頁／無界網站的遊戲列表：算「看到 → 停留 → 點進去」的漏斗，知道哪張縮圖不吸引人。
- 送出端改成 `navigator.sendBeacon`，接 VPS 現有的數據服務（記得排除主人裝置）。

## 和原站的差別

- 原站送到 Google Tag Manager；示範只顯示在右邊面板和 console。
- 原站還追蹤「神秘磚」另一種格式，示範省略。
- 示範程式全部自己重寫，變數命名和結構不同。
