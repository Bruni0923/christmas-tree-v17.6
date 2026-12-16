# christmas-tree-v17.6

单文件版「Grand Luxury Tree v17.6.5」圣诞树页面（Three.js 粒子树 + UnrealBloom 泛光 + MediaPipe 手势控制 + 背景音乐/照片上传）。

## 打开方式

- 线上访问：开启 GitHub Pages 后访问 `https://bruni0923.github.io/christmas-tree-v17.6/`
- 本地：直接双击 `index.html`（摄像头手势需要 https 或 localhost，建议用 `python -m http.server` 之类起个本地服务）

## 玩法

- `Space` 聚合为圣诞树，`Z` 散开成星云，`X` 抓取照片特写，`H` 隐藏界面
- 左侧面板可改祝福语、字体、粒子与雪花密度，并可上传照片、背景音乐（存在浏览器 IndexedDB 里）
- 右上角「全屏显示」进入全屏；摄像头打开后挥手即可切换形态

## 说明

- 首次打开需联网加载 three.js / mediapipe 的 CDN 资源
- 页面来源：Hwescon/christmas-tree-v17.6（Grand Luxury Tree v17.6.5）
