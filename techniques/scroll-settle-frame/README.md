# 捲動收合畫框

- **出處**：linear.app 首頁（2026-12-16 拆）
- **類別**：CSS／捲動動畫
- **示範**：[demo.html](demo.html)（單檔、純 CSS，附 JS 備援）｜[線上試玩](https://peter322930-wq.github.io/reverse-engineering-web/techniques/scroll-settle-frame/demo.html)

![預覽](preview.jpg)

## 它在做什麼

首頁最上面是一塊預告區，下面的主內容一開始像一張「左右內縮、上方圓角的卡片」，往下捲的時候慢慢攤成滿版直角，蓋過預告區。整段**沒有 scroll 事件監聽**：

```css
animation: frameSettle linear backwards;
animation-timeline: scroll(root);
animation-range: 0 var(--takeover-height);
```

- `scroll(root)`：用整頁捲動位置當動畫時間。
- `animation-range: 0 X`：捲 0～X 像素對應動畫 0%～100%，之後停在終點。
- 關鍵影格改 `clip-path: inset(上 右 下 左 round 圓角)`：只是裁切，不會重新排版，比改 width／margin 順。
- 同一個元素可以逗號分隔多條動畫，`animation-timeline: scroll(root), auto, auto`——第一條跟捲軸，後兩條是一般時間動畫（進場）。
- 全部包在 `prefers-reduced-motion: no-preference` 裡。

## 我們可以怎麼用

- 無界介紹網站首頁：預告影片在上面，遊戲列表從卡片攤開蓋上去，零 JS。
- 深淵房間的說明頁、更新公告頁，用捲動做簡單敘事。

## 和原站的差別

- 原站的變數還加了「過度捲動」補償（`--takeover-overscroll`），示範省略。
- 示範多了 `@supports` 判斷和 JS 備援（不支援的瀏覽器用 rAF 節流算進度寫進 `--p`），以及預告文字的淡出模糊。
