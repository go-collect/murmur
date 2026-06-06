# 私人助手 · 零成本自建 AI 聊天

一个纯前端、单文件的 H5 聊天界面，对接任何 **OpenAI 兼容协议** 的大模型 API。手机、Pad、电脑浏览器都能用，零服务器成本。

![预览](https://img.shields.io/badge/single--file-✓-6366f1) ![零依赖构建](https://img.shields.io/badge/build-无-10b981) ![PWA 友好](https://img.shields.io/badge/PWA-friendly-f97316)

## ✨ 特性

- **零成本部署**：单 HTML 文件，可放在 GitHub Pages / Vercel / Netlify / 腾讯云 COS / Cloudflare Pages 等任意静态托管
- **手机优先设计**：底部输入栏、键盘弹出不遮挡、安全区适配、长按消息弹出操作
- **流式打字机输出**：边生成边显示，可随时停止
- **多会话历史**：本地持久化，支持新建/切换/删除/重命名
- **Markdown 渲染 + 代码高亮**：支持 20+ 编程语言，代码块可一键复制
- **系统角色预设**：内置 5 个常用角色（默认/翻译/编程/写作/角色扮演），可自定义新增
- **3 套配色主题**：靛蓝 / 薄荷 / 落日 × 浅色 / 深色 / 跟随系统
- **数据可导入导出**：JSON 备份与恢复
- **完全离线可用**：除首次加载 CDN 资源外，所有数据保存在 localStorage

## 🚀 快速开始

### 方式 1：本地双击打开（最快）

直接双击 `index.html`，浏览器即可运行。**注意**：少数浏览器对 `file://` 协议下的 `fetch` 有跨域限制，如遇 CORS 报错请用方式 2。

### 方式 2：本地起一个静态服务器（推荐）

任选一种：

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# Go（先安装 github.com/lukasbob/serv：go install ...，或直接用 npx serve 替代）

# 然后访问 http://localhost:8080
```

### 方式 3：部署到云端（手机也能用）

**GitHub Pages**（最简单）：
1. 把 `index.html` 推到 GitHub 仓库
2. Settings → Pages → 选择 `main` 分支根目录
3. 几分钟后访问 `https://<username>.github.io/<repo>/`

**Vercel / Netlify / Cloudflare Pages**：
直接拖拽文件夹到控制台，1 分钟上线。

**腾讯云 COS / 阿里云 OSS**：
开启静态网站托管，把 `index.html` 传上去。

## ⚙️ 配置 API

首次打开会自动引导你进入设置页。填入：

| 字段 | 说明 | 示例 |
|---|---|---|
| **API Base URL** | 兼容 OpenAI 协议的端点，路径 `/v1/chat/completions` 自动追加 | `https://api.openai.com` / `https://api.deepseek.com` / 自建 |
| **API Key** | 你的密钥 | `sk-...` |
| **模型** | 任意模型名 | `gpt-3.5-turbo` / `deepseek-chat` / `claude-3-5-sonnet-20241022` |
| **温度** | 0~2，越低越确定 | 0.7 |
| **最大 Tokens** | 单次回复上限 | 2048 |
| **流式输出** | 关闭则一次性返回 | ✓ 开启 |

### 常用服务 Base URL

| 服务 | Base URL |
|---|---|
| OpenAI | `https://api.openai.com` |
| DeepSeek | `https://api.deepseek.com` |
| 月之暗面 Moonshot | `https://api.moonshot.cn` |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas` |
| 阿里 DashScope (OpenAI 模式) | `https://dashscope.aliyuncs.com/compatible-mode` |
| 自建 vLLM / Ollama / OneAPI | `http://your-server:port` |

## 🔒 注意事项

### 关于 API Key 安全

- ✅ Key **只保存在你的浏览器 localStorage**，不上传到任何第三方
- ⚠️ 但因为是浏览器直连 API，**任何能看到这个网页的人都能拿到你的 Key**
- 💡 建议使用「有额度上限的子 Key」，或在云函数中转请求

### 关于 CORS 跨域

- 大多数主流服务（OpenAI、DeepSeek、Moonshot、智谱）已开启 CORS，可直接浏览器调用
- 自建服务需在反向代理（Nginx / Caddy）中加：
  ```nginx
  add_header Access-Control-Allow-Origin *;
  add_header Access-Control-Allow-Headers "Authorization, Content-Type";
  ```
- 若服务不支持 CORS，请用 [Cloudflare Worker](https://workers.cloudflare.com/) 写一个 5 行中转

### 关于流式输出

- 流式依赖 Server-Sent Events，部分代理（如某些 Cloudflare 配置）可能需要额外开启
- 遇到不流式的情况，可在设置里关闭「流式输出」开关

## ⌨️ 快捷键

| 快捷键 | 功能 |
|---|---|
| `Enter` | 发送消息 |
| `Shift + Enter` | 换行 |
| `Cmd/Ctrl + ,` | 打开设置 |
| `Cmd/Ctrl + Shift + O` | 新建对话 |
| `Esc` | 关闭弹层 |

## 📱 装到手机桌面

**iOS Safari**：分享 → 添加到主屏幕
**Android Chrome**：菜单 → 添加到主屏幕

之后可以从桌面图标启动，体验接近原生 App。

## 🛠️ 技术栈

- **零构建**：单 HTML 文件，所有 JS / CSS 内联
- **第三方库**（通过 CDN 引入）：
  - [marked](https://github.com/markedjs/marked) - Markdown 渲染
  - [DOMPurify](https://github.com/cure53/DOMPurify) - XSS 净化
  - [highlight.js](https://highlightjs.org/) - 代码高亮
- **存储**：浏览器 `localStorage`
- **无后端**：纯静态

## 📦 备份你的数据

设置页 → 数据管理 → 导出，会下载一个 JSON 文件，包含所有会话、角色、设置。换设备时导入即可。

## 🎨 自定义

### 修改默认角色

设置 → 系统角色 → 选中内置角色 → 编辑（会创建为副本）。

### 修改主题色

`index.html` 顶部 `<style>` 中找到 `--accent-500` 等变量，全局替换即可。

### 添加 CDN 库 / 自定义功能

所有 JS 在 `index.html` 末尾的 `<script>` 标签内，搜索 `// ===` 注释快速定位模块。

## 📄 License

MIT - 随便用，喜欢的话点个 ⭐
