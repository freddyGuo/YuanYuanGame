# 源源大冒险 · 4 岁宝宝的快乐棋盘

面向低龄儿童设计的本地热座糖果大富翁小游戏：点一次大按钮即可游玩，不用认字、不用算数，支持手机、平板和电脑浏览器直接打开。

## 特色亮点

- **零门槛交互**：超大按钮、糖果配色与清晰图标，适合 4 岁宝宝和家长一起玩。
- **语音播报**：内置浏览器 Web Speech API 中文语音提示，读出每一步事件与互动小任务。
- **自定义头像**：支持上传宝宝/家人照片作为棋子头像，自动裁剪压缩并保存在本地 IndexedDB。
- **纯前端零依赖**：单文件 HTML + CSS + JS，无需后端服务器，打开即玩。

## 目录结构

```text
yuangame/
├── index.html                  # 游戏主文件（HTML / CSS / JS）
├── start.png                   # 首页背景图（压缩版）
├── start.orig.png              # 首页原始背景图（仅备份，部署无需上传）
├── gif-preview/
│   ├── *.gif                   # 原始事件动图（仅备份）
│   └── compressed/*.webp       # 压缩后的事件动图（页面默认加载）
├── dist/                       # 精简发布目录（约 556KB，可直接部署）
└── README.md
```

## 本地运行

方式一：直接用浏览器双击打开 `index.html`。

方式二：在项目根目录或 `dist/` 目录启动本地静态服务（方便同一 Wi-Fi 下手机/iPad 扫码或输入局域网 IP 访问）：

```bash
cd dist
python3 -m http.server 8080
```

然后在浏览器访问 `http://localhost:8080`（手机端访问 `http://<本机局域网IP>:8080`）。

## 打包与部署

修改 `index.html` 后，可重新同步 `dist/` 发布目录：

```bash
rm -rf dist && mkdir -p dist/gif-preview/compressed
cp index.html start.png dist/
cp gif-preview/compressed/*.webp dist/gif-preview/compressed/
```

将 `dist/` 目录直接上传至任意静态托管平台即可上线（如 GitHub Pages、Cloudflare Pages 等）。
