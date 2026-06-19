# Homelander POV: Good Little Sister

这是一个基于 HTML/JS 制作的沉浸式音频播放页面。

## 如何预览或部署

由于涉及到读取本地的 `subtitles.json` 文件（CORS 跨域限制），**不能直接双击打开 index.html**。请使用以下方法之一：

### 方法一：使用 Python 快速启动本地服务器（推荐测试用）
如果你有安装 Python，在终端中进入当前目录，运行：
```bash
python3 -m http.server 8000
```
然后在浏览器访问 `http://localhost:8000`

### 方法二：部署到 GitHub Pages（发布用）
你现在的整个文件夹结构已经完全符合 GitHub Pages 的要求。
1. 将当前 `homelander_pov_web` 文件夹作为根目录推送到你的 GitHub 仓库。
2. 在仓库的 Settings -> Pages 中，选择从 `main` 或是你的发布分支的 `/(root)` 目录构建。
3. 几分钟后即可通过你的 github.io 域名直接在线访问。

## 目录结构
- `index.html`: 主播放器逻辑和 UI。
- `subtitles.json`: 解析好的双语字幕。
- `assets/`: 存放视觉元素（背景图）。
- `audio/`: 存放切片好的 mp3 音频文件（包含 main、dom、sub 三个分支）。
