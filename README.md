# 著色器遊樂場 Shader Playground

在瀏覽器裡即時編寫 GLSL fragment shader 的靜態網站，單一 `index.html`、無外部相依，使用 WebGL1。

## 功能

- 程式碼編輯器：行號欄（與捲動同步）、Tab 縮排、Ctrl+Enter 快速編譯
- 編譯錯誤解析：顯示錯誤行號、行號欄紅色標記，點錯誤訊息跳到該行
- 五種預設範例：
  - 電漿 Plasma（正弦波干涉色盤）
  - 光線行進球體 Raymarch（SDF 球體＋地面、漫反射＋高光、滑鼠環繞）
  - 碎形 Fractal（Julia 集，滑鼠控制參數 c）
  - 波紋 Waves（多波源干涉，滑鼠為波源）
  - Voronoi 細胞（動畫細胞邊界）
- Uniform：`u_time`（秒）、`u_resolution`（畫布像素）、`u_mouse`（滑鼠像素座標，左下原點）；編輯器下方即時列出偵測到的 uniform
- 播放／暫停、時間歸零、全螢幕畫布、即時 FPS 計量
- 分享連結：整段程式碼以 base64url 編進網址 `#s=...`，開啟連結自動載入，不經伺服器
- 匯出 PNG 快照
- WebGL 不可用時顯示友善提示，仍可編輯與分享程式碼
- 手機優先響應式版面、繁體中文介面、免責聲明頁尾（含光敏感提醒）

## 使用

直接以瀏覽器開啟 `index.html`，或部署到任何靜態網站主機（GitHub Pages 等）。
需要支援 WebGL1 的瀏覽器才能即時預覽。

## 測試

jsdom 測試位於 `~/workspace/tests-tmp/test-shader-playground.js`，涵蓋預設完整性、
分享連結 hash 編解碼往返（含中文）、編譯錯誤訊息解析／格式化、uniform 偵測，
以及 WebGL 不可用時的優雅降級。WebGL 在 jsdom 中不可用，程式已做 null 防護。
