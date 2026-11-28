# 香港六合彩 3D 攪珠模擬器
# Hong Kong Mark Six 3D Draw Simulator

非官方的瀏覽器視覺模擬，只供教育與娛樂。它不是香港賽馬會或任何官方機構的工具，不能用來預測中獎號碼，也不會連接或顯示真實攪珠結果。

Unofficial in-browser visual simulation for education and entertainment. It is not a Hong Kong Jockey Club (HKJC) tool or an official product, it cannot predict winning numbers, and it does not connect to or display real draw results.

## 線上版本 / Live site

https://ssbbmmlui.github.io/mark-six-simulator/

## 本機開啟 / Run locally

不需安裝套件。用瀏覽器直接開啟 `index.html`。頁面會先顯示繁體中文說明；按下「進入模擬器」後先看到靜止的攪珠機，再按「開始攪珠」才會落球。Three.js 與 Tailwind 由 CDN 載入，開啟時需要網絡。

No install step. Open `index.html` in a browser. A Traditional Chinese instruction screen appears first. After 「進入模擬器」, the machine stays idle until you press 「開始攪珠」. Three.js and Tailwind load from a CDN, so the page needs a network connection.

若要在本機以網站方式預覽，可在此資料夾執行：

To preview it as a site, from this folder run:

```bash
python3 -m http.server 8080
```

然後開啟 <http://localhost:8080/>。

Then open <http://localhost:8080/>.

## 模擬內容 / What the simulation does

49 顆編號 1 至 49 的彩球先分五列排在存球架。開始後落入攪珠艙並被攪動，先抽出 6 個正選號碼，再抽出 1 個特別號碼。號碼在彩球到達展示位時才顯示。

Forty-nine balls numbered 1–49 start on the loader in five columns. After the draw begins they drop into the chamber. The simulation then draws 6 main numbers and 1 special number. A number appears only when that ball reaches the display.

## 操作 / Controls

- 滑鼠拖曳，或單指滑動：轉動鏡頭。Drag, or one finger, to orbit.
- 滾輪，或兩指開合：縮放。Mouse wheel, or a pinch, to zoom.
- 方向鍵微調角度，`+` 與 `−` 縮放。Arrow keys orbit; `+` and `−` zoom.
- 「重設視角」回到正面。「旁白」開關廣東話報號，「音效」開關機械聲。Reset view, Cantonese call, and mechanical audio are separate buttons.
- 「再攪一次」要等今次攪完才可按。Redraw is available only after the current draw finishes.
