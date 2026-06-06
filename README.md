# murmur · 私人助手

> 零成本自建 AI 聊天界面 / A zero-cost, self-hosted AI chat UI

![single-file](https://img.shields.io/badge/single--file-✓-6366f1) ![no-build](https://img.shields.io/badge/build-none-10b981) ![PWA](https://img.shields.io/badge/PWA-friendly-f97316) ![MIT](https://img.shields.io/badge/license-MIT-blue)

一个纯前端、单文件的 H5 聊天界面，对接任何 **OpenAI 兼容协议** 的大模型 API。手机 / Pad / 电脑浏览器都能用，零服务器成本。

A pure-frontend, single-file H5 chat UI that talks to any **OpenAI-compatible** LLM API. Works on phone, tablet, and desktop. Zero server cost.

---

## ✨ 特性 / Features

| 🇨🇳 中文 | 🇬🇧 English |
|---|---|
| **零成本部署**：单 HTML 文件，可放在 GitHub Pages / Vercel / Netlify / Cloudflare Pages 等任意静态托管 | **Free to deploy**: single HTML file, hostable on GitHub Pages / Vercel / Netlify / Cloudflare Pages / any static host |
| **手机优先设计**：底部输入栏、键盘弹出不遮挡、安全区适配、长按消息弹操作 | **Mobile-first**: bottom composer, keyboard-aware, safe-area aware, long-press for actions |
| **流式打字机输出**：边生成边显示，可随时停止 | **Streaming output**: typewriter-style, stoppable at any time |
| **多会话历史**：本地持久化，支持新建 / 切换 / 删除 / 重命名 | **Multi-session history**: persisted locally, create / switch / delete / rename |
| **Markdown 渲染 + 代码高亮**：支持 22 种编程语言，代码块一键复制 | **Markdown + code highlight**: 22 languages, one-click copy on code blocks |
| **系统角色预设**：内置 5 个常用角色（默认 / 翻译 / 编程 / 写作 / 角色扮演），可自定义新增 | **System role presets**: 5 built-in (default / translator / coder / writer / roleplay), fully customisable |
| **3 套配色 × 3 主题**：靛蓝 / 薄荷 / 落日 × 浅色 / 深色 / 跟随系统 | **3 accents × 3 themes**: indigo / mint / sunset × light / dark / auto |
| **数据可导入导出**：JSON 备份与恢复 | **Import / export**: JSON backup & restore |
| **完全离线可用**：除首次加载 CDN 资源外，所有数据保存在 localStorage | **Fully offline-capable**: all data in localStorage, only first load hits CDN |

---

## 🚀 快速开始 / Quick Start

### 方式 1 · 本地双击打开（最快） / Method 1 · Double-click (fastest)

直接双击 `index.html`，浏览器即可运行。
> 注意：少数浏览器对 `file://` 协议下的 `fetch` 有跨域限制，如遇 CORS 报错请用方式 2。

Just double-click `index.html` and open it in a browser.
> Note: some browsers restrict `fetch` under the `file://` protocol. If you hit CORS, use Method 2.

### 方式 2 · 本地起一个静态服务器（推荐） / Method 2 · Local static server (recommended)

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# 然后访问 / then visit http://localhost:8080
```

### 方式 3 · 部署到云端（手机也能用） / Method 3 · Deploy to the cloud (mobile-friendly)

**GitHub Pages**（最简单 / simplest）：
1. 把代码推到 GitHub 仓库 / push to a GitHub repo
2. Settings → Pages → 选择 `main` 分支根目录 / select `main` branch root
3. 几分钟后访问 / visit `https://<username>.github.io/<repo>/`

**Vercel / Netlify / Cloudflare Pages**：
直接拖拽文件夹到控制台，1 分钟上线。
Drag-and-drop the folder to the dashboard — live in 1 minute.

**腾讯云 COS / 阿里云 OSS / Tencent COS / Aliyun OSS**：
开启静态网站托管，把 `index.html` 传上去。
Enable static website hosting and upload `index.html`.

---

## ⚙️ 配置 API / API Configuration

首次打开会自动引导你进入设置页。填入：
On first open, you'll be guided to the settings page. Fill in:

| 字段 / Field | 说明 / Description | 示例 / Example |
|---|---|---|
| **API Base URL** | OpenAI 兼容端点，路径 `/v1/chat/completions` 自动追加<br/>OpenAI-compatible endpoint, `/v1/chat/completions` appended automatically | `https://api.openai.com` |
| **API Key** | 你的密钥 / your key | `sk-...` |
| **模型 / Model** | 任意模型名 / any model name | `gpt-3.5-turbo` |
| **温度 / Temperature** | 0~2，越低越确定 / 0~2, lower = more deterministic | `0.7` |
| **最大 Tokens / Max tokens** | 单次回复上限 / per-response cap | `2048` |
| **流式输出 / Stream** | 关闭则一次性返回 / off = one-shot response | ✓ 开启 / on |

### 常用服务 / Common Services

| 服务 / Service | Base URL |
|---|---|
| OpenAI | `https://api.openai.com` |
| DeepSeek | `https://api.deepseek.com` |
| 月之暗面 / Moonshot | `https://api.moonshot.cn` |
| 智谱 / Zhipu GLM | `https://open.bigmodel.cn/api/paas` |
| 阿里 DashScope (OpenAI 模式 / OpenAI mode) | `https://dashscope.aliyuncs.com/compatible-mode` |
| 自建 vLLM / Ollama / OneAPI / Self-hosted | `http://your-server:port` |

---

## 🔒 注意事项 / Security & Caveats

### API Key 安全 / API Key Safety
- ✅ Key **只保存在你的浏览器 localStorage**，不上传任何第三方 / Key is stored only in your browser's `localStorage`
- ⚠️ 但浏览器直连 API，**任何能看到这个网页的人都能拿到你的 Key** / Direct browser → API calls mean **anyone with access to the page can read your key**
- 💡 建议使用「有额度上限的子 Key」，或在云函数中转请求 / Use a sub-key with a spending cap, or proxy through a serverless function

### CORS 跨域 / CORS
- 大多数主流服务（OpenAI / DeepSeek / Moonshot / 智谱 / Zhipu）已开启 CORS，可直接浏览器调用 / Most major services have CORS enabled out of the box
- 自建服务需在反向代理（Nginx / Caddy）中加 / For self-hosted, add to your reverse proxy:
  ```nginx
  add_header Access-Control-Allow-Origin *;
  add_header Access-Control-Allow-Headers "Authorization, Content-Type";
  ```
- 若服务不支持 CORS，可用 [Cloudflare Worker](https://workers.cloudflare.com/) 写一个 5 行中转 / If your service doesn't support CORS, use a Cloudflare Worker as a 5-line proxy

### 流式输出 / Streaming
- 流式依赖 Server-Sent Events，部分代理可能需要额外开启 / Streaming depends on SSE; some proxies may need extra config
- 不流式时可在设置里关闭「流式输出」开关 / If streaming fails, toggle "Stream" off in settings

---

## ⌨️ 快捷键 / Shortcuts

| 快捷键 / Keys | 功能 / Action |
|---|---|
| `Enter` | 发送 / Send |
| `Shift + Enter` | 换行 / Newline |
| `Cmd/Ctrl + ,` | 打开设置 / Open settings |
| `Cmd/Ctrl + Shift + O` | 新建对话 / New chat |
| `Esc` | 关闭弹层 / Close overlays |

---

## 📱 装到手机桌面 / Install to Home Screen

- **iOS Safari**：分享 → 添加到主屏幕 / Share → Add to Home Screen
- **Android Chrome**：菜单 → 添加到主屏幕 / Menu → Add to Home Screen

之后从桌面图标启动，体验接近原生 App / Launch from the home-screen icon for a near-native feel.

---

## 🛠️ 技术栈 / Tech Stack

- **零构建** / **No build step**: 单 HTML 文件，所有 JS / CSS 内联 / single HTML file, all JS / CSS inlined
- **第三方库 / Third-party libs** (via CDN):
  - [marked](https://github.com/markedjs/marked) — Markdown 渲染 / Markdown rendering
  - [DOMPurify](https://github.com/cure53/DOMPurify) — XSS 净化 / XSS sanitisation
  - [highlight.js](https://highlightjs.org/) — 代码高亮 / code highlighting (22 languages)
- **存储 / Storage**: 浏览器 `localStorage`
- **无后端** / **No backend**: 纯静态 / pure static

---

## 📦 备份你的数据 / Back up your data

设置页 → 数据管理 → 导出，会下载一个 JSON 文件，包含所有会话、角色、设置。换设备时导入即可。
Settings → Data → Export downloads a JSON file with all sessions, roles, and settings. Import it on another device.

---

## 🎨 自定义 / Customisation

### 修改默认角色 / Edit default roles
设置 → 系统角色 → 选中内置角色 → 编辑（会创建为副本）。
Settings → Roles → select a built-in role → Edit (creates a copy).

### 修改主题色 / Change accent color
`index.html` 顶部 `<style>` 中找到 `--accent-500` 等变量，全局替换即可。
Find `--accent-500` etc. in the `<style>` block at the top of `index.html`.

### 添加 CDN 库 / 自定义功能 / Add libs or features
所有 JS 在 `index.html` 末尾的 `<script>` 标签内，搜索 `// ===` 注释快速定位模块。
All JS lives in the `<script>` at the bottom of `index.html` — search for `// ===` to navigate modules.

---

## 📄 License

[MIT](LICENSE) — 随便用，喜欢的话点个 ⭐ / Use freely. Star if you like it.
