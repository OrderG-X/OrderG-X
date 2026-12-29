<div align="center">

# Hi, I'm OrderG-X 👋

**开源 AI 设计工作台、MCP 工具与 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 插件作者**<br>Building open-source AI design workbenches, MCP servers & DSH plugins

<p>
  <a href="https://orderg-x.github.io"><img src="https://img.shields.io/badge/Website-orderg--x.github.io-4D6BFE?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/OrderG-X/dsh-design-studio/releases/latest"><img src="https://img.shields.io/badge/Design_Studio-v3.0.0-4D6BFE?style=flat-square" alt="Design Studio v3.0.0" /></a>
  <a href="https://x.com/OrderG_X"><img src="https://img.shields.io/badge/X-@OrderG__X-111111?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://awesome-dsh-plugin.com"><img src="https://img.shields.io/badge/DSH_Market-Plugins-10B981?style=flat-square" alt="DSH Market" /></a>
</p>

</div>

---

## 🎨 [dsh-design-studio](https://github.com/OrderG-X/dsh-design-studio) · 设计工作台 Design Studio

> **开源 AI 设计工作台（`v3.0.0` 正式版）**：脱离 DSH 独立运行，一行命令接入 **Codex、Claude Code、Cursor、OpenCode、VS Code、Windsurf、Antigravity 与通用 MCP**，同时完整兼容 **DeepSeek Harness（DSH 0.1–0.4）** 插件模式。一句话出三方向并排对比、直接把现有前后端旧项目改好看（右侧登录一次复用、改前滑块对比、弹窗安全体检）、支持页面/修复便签，内置/配套 **130 套模板**、**54 张离线风格卡**、**168 个离线交互组件**、**199 件克利夫兰艺术博物馆 CC0 真素材**、**1,506 个单色图标**、**14 套设计规范**，支持中英俄三语、多格式导出与 9 种代码目标逐屏像素比对。
>
> *Open-source AI design workbench (**`v3.0.0` GA**) for **Codex, Claude Code, Cursor, OpenCode, VS Code, Windsurf, Antigravity & any MCP agent**, fully compatible with **DSH (0.1–0.4)**. Explore 3 directions side by side, restyle existing projects behind a login with Before/After diff and safe dialog checks, with 130 templates, 54 offline style cards, 168 offline components, 199 CC0 museum artworks, 1,506 icons, 14 design guidelines, ZH/EN/RU UI, multi-format export & pixel-checked code handoff across 9 targets.*

<div align="center">
  <a href="https://github.com/OrderG-X/dsh-design-studio">
    <img src="https://raw.githubusercontent.com/OrderG-X/dsh-design-studio/main/assets/hero.jpg" alt="dsh-design-studio canvas" width="820" />
  </a>
</div>

| 130 套全品类模板库 · Templates | 14 种设计载体 · 多画幅并排 |
| :---: | :---: |
| <a href="https://github.com/OrderG-X/dsh-design-studio"><img src="https://raw.githubusercontent.com/OrderG-X/dsh-design-studio/main/assets/market/templates-100.jpg" alt="Templates" width="400" /></a> | <a href="https://github.com/OrderG-X/dsh-design-studio"><img src="https://raw.githubusercontent.com/OrderG-X/dsh-design-studio/main/assets/market/new-kinds.jpg" alt="Dashboard Resume Documents" width="400" /></a> |

- **独立版 3.0（无需 DSH）**：`npx -y dsh-design-studio install codex`（把 `codex` 换成 `claude` / `cursor` / `opencode` / `vscode` / `windsurf` / `antigravity` / `generic`）
- **DSH 插件**：DSH「插件」→「添加插件」→ 输入 `dsh-design-studio` → 点「**立即启用**」（无需重启）
- 更多见 [产品官网](https://orderg-x.github.io) · [v3.0.0 正式发布](https://github.com/OrderG-X/dsh-design-studio/releases/latest) · [v2.12.3 老版归档](https://github.com/OrderG-X/dsh-design-studio/releases/tag/v2.12.3) · [公共设计库](https://github.com/OrderG-X/dsh-design-gallery)

---

## 🧩 开源插件生态 · Open-Source Plugin Suite

全部 MIT 开源，均已上架 [awesome-dsh-plugin](https://awesome-dsh-plugin.com) 市场：

| 插件 · Plugin | 包名 · Package | 一句话介绍 · What it does |
| :--- | :--- | :--- |
| **[dsh-design-studio](https://github.com/OrderG-X/dsh-design-studio)** | `dsh-design-studio` | AI 设计工作台（3.0 正式版：支持 Codex / Claude Code / Cursor 等 7 大宿主与 MCP，同时完整兼容 DSH），改旧项目、199 件博物馆真素材、一键导出与转代码 · *AI design canvas for MCP agents & DSH* |
| **[dsh-chrome-bridge](https://github.com/OrderG-X/dsh-chrome-bridge)** | `dsh-chrome-bridge` | 让 AI 直接操作你正在用的 Chrome（Native Messaging + CDP，免端口免配置，已上架 Chrome 商店）· *Drive your real Chrome via native CDP* |
| **[dsh-mobile](https://github.com/OrderG-X/dsh-mobile)** | `@orderg-x/dsh-mobile` | 扫二维码在手机浏览器远程看电脑上的 DSH 任务，随时审批和追问（内置 Cloudflare 隧道与 Web Push）· *Control DSH from your phone via QR* |
| **[dsh-pages](https://github.com/OrderG-X/dsh-pages)** | `@orderg-x/dsh-pages` | 让模型把回答变成嵌在对话里的可交互网页（10 种模板含脑图/路线图，支持版本与导出）· *Interactive generative UI pages inline* |
| **[dsh-video-preview](https://github.com/OrderG-X/dsh-video-preview)** | `@orderg-x/dsh-video-preview` | 对话内流式播放本地音视频 + `look_video` 让模型自己抽帧看画面、查音轨和手机兼容性 · *Inline media player & video inspection* |
| **[dsh-mac-computer-use](https://github.com/OrderG-X/dsh-mac-computer-use)** | `dsh-mac-computer-use` | *(已归档 / Archived)* 视觉优先 macOS 桌面操控；DSH 0.3+ 请改用官方 `@deepseek-ai/dsh-cua-bundle` |

---

## 🛠️ 其他开源项目 · Other Open-Source Projects

- **[StoryEngine](https://github.com/OrderG-X/StoryEngine)** — 你来写，AI 管账：100% 本地长篇小说桌面写作软件，逐章记账、查前后矛盾与设定本 · *Local-first AI novel writing studio with story bible & continuity checks*
- **[kimi-quota-statusline](https://github.com/OrderG-X/kimi-quota-statusline)** — Kimi Code CLI 状态栏插件：实时官方额度（5h/7d）、Token 花费、TPS 与 Swarm 动效 · *Live quota, cost & TPS statusline for Kimi Code CLI*
- **[dsh-design-gallery](https://github.com/OrderG-X/dsh-design-gallery)** — 设计工作台公共设计库源码（130 套模板 + 54 张风格卡 + 14 套设计规范，支持社区投稿）· *Community gallery & catalog powering Design Studio*
