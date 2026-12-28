---
title: "Chatbox：把 GPT、Claude、Gemini 和本地模型收进同一个桌面客户端"
description: "Chatbox 是 GPL-3.0 开源的多模型 AI 客户端：可订阅 Chatbox AI、自带 API Key，或连接 Ollama 与 LM Studio。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2026-12-28T09:05:32+08:00
tags: [开源软件, 效率工具, 工具]
---

![Chatbox 官方欢迎页：选择场景模板，或直接在下方输入问题](/GitBoy/images/chatbox-ai-desktop-client-review/01-welcome.jpg)

用 AI 这件事，大多数人最后都会变成「同时开好几个窗口」：ChatGPT 一个网页、Claude 一个、Gemini 一个，遇到国产模型或本地开源模型再各装一个客户端。入口一多，麻烦跟着来——聊天记录散在各处，上次写了一半的方案找不到；同一个文件要反复上传；几个订阅叠在一起，每月账单比想象中高。对普通人来说，真正缺的不是更强的模型，而是一个能把这些模型收在一起的窗口。

**Chatbox** 是一个开源的多模型 AI 客户端。它提供 Windows、macOS、Linux 桌面版以及 iOS、Android 和网页版，把 ChatGPT、Claude、Gemini、DeepSeek 等云端模型与 Ollama、LM Studio 本地模型放进同一个界面；既可以订阅官方的 Chatbox AI 服务开箱即用，也可以填入自己的 API Key，或者完全离线地连接本机模型。对话记录、设置和 API Key 都保存在本地设备上。仓库 `chatboxai/chatbox` 以 GPL-3.0 许可开源，目前有 42,876 Star、4,453 Fork、87 位贡献者、约 2,147 次提交，最新版本 v1.25.2 发布于 2026-12-25。

> 本文属于资料型评价：内容依据 Chatbox 官方 GitHub 仓库、官网与中文用户指南、v1.25.0–v1.25.2 发布说明整理，配图取自官方文档与官网素材，另有两张结构示意图为自绘。本文没有在作者电脑上实际安装运行，功能细节、价格与平台限制均以官方页面和最新版本为准。

## 一、核心功能

### 1. 三种接入方式：订阅、自带 API Key 与本地模型

官方文档把使用方式分成三条路径，三条路可以在同一个客户端里并存、按需切换。

**Chatbox AI 订阅**：登录账号后直接使用官方托管的模型服务，不需要自己申请 API Key，客户端里一个订阅就能调用 GPT、Claude、Gemini、Grok、DeepSeek、Kimi、千问、混元等模型。这是为不想折腾配置的人准备的路径；高级模型和内置联网搜索都依赖这项服务，其中高级模型需要 Pro 及以上套餐。

**自带 API Key（BYOK）**：在「设置 → 模型提供方」里添加自己的服务，文档列出了 OpenAI、Anthropic Claude、Google Gemini、OpenRouter，以及 DeepSeek、Kimi、MiniMax、GLM、腾讯混元、小米 MiMo 等配置指南。费用按服务商的用量结算，请求从客户端直接发往服务商。

**本地模型**：连接在本机或局域网运行的 Ollama 与 LM Studio。Ollama 默认地址是 `http://localhost:11434`，LM Studio 默认是 `http://localhost:1234/v1`（API Key 可以留空或随意填写）。v1.25.0 桌面端还新增了「本地模型」设置页，可以自动发现 Ollama 和 LM Studio 里已下载的模型并直接发起对话。官方文档也说明手机 App 可以连到电脑上运行的本地服务，但提醒不要将端口直接暴露到公网。

![自绘示意图：Chatbox 的三种接入方式——Chatbox AI 订阅、自带 API Key、本地模型，可在同一客户端内并存](/GitBoy/images/chatbox-ai-desktop-client-review/06-access-ways.jpg)

价格方面，官方中文指南给出的是美元口径：免费套餐每天提供 1 万计算点数，另有 5 个图片点数（用完后不重置），支持试用工作模式，领取时需在官网登录并完成手机号验证；Lite 为每月 $3.99（年付 $41.99），每月 200 万计算点数和 25 张图片点数；Pro 为每月 $19.99（年付 $199.99），每月 1200 万点数、100 张图片，并解锁高级模型；Pro+ 为每月 $39.99（年付 $399.99），每月 3000 万点数、200 张图片。每个付费许可证最多可同时在 5 台设备上使用；付费点数按月重置、上期未用完不累积；点数不够时可以另购扩展包，有效期 3 个月。App Store 与 Google Play 的套餐和价格可能因地区而异。

### 2. 对话模式与工作模式：从聊天到调用工具干活

这一版 Chatbox 最值得说清楚的设计，是把「聊天」和「干活」拆成了两种模式。输入框工具栏中间有一个机器人图标，悬停后会弹出控制面板，最上方就是「对话模式」与「工作模式」两个按钮。

![官方界面标注：输入框工具栏上方是模式切换，展开后可设置联网搜索、记忆、代码执行、技能、MCP、知识库与工作目录](/GitBoy/images/chatbox-ai-desktop-client-review/03-control-panel.jpg)

对话模式是轻上下文、省 Token 的纯文本对话，适合问答、写作、翻译、解释和头脑风暴，不向模型注入任何工具；联网搜索、记忆和知识库仍可按需开关。工作模式则给 AI 装上一整套工具：代码执行（在本地沙箱中运行 Node.js 或 Bash，配有读取、写入、编辑、搜索文件和导出文件的能力）、联网搜索、MCP、技能（Skills）、知识库与工作目录。执行过程以「工具名 · 摘要 · 耗时」的步骤时间线实时显示，完成后折叠成一条「工作了 xx 秒」的总结条。

![自绘示意图：对话模式与工作模式的区别——是否注入工具，以及审批、暂停与工作目录等限制](/GitBoy/images/chatbox-ai-desktop-client-review/07-two-modes.jpg)

工作模式有几个明确的安全边界：代码默认在本地沙箱里运行，只有写沙箱外的绝对路径才需要批准；审批分「始终询问」「智能批准（默认）」「完全访问」三级；连续执行 25 步工具调用后会自动暂停，等你确认方向；发出第一条消息后模式即锁定，想换模式只能新建会话。如果拿不准该用哪种，对话模式下默认开启的「智能切换」会在首条消息时让 AI 判断任务是否需要工作模式，需要的话弹出一张建议卡片，由你一键决定，而不是擅自切换。另外，工作模式目前只在桌面端（Windows、macOS、Linux）可用，网页版与移动端只提供普通对话，并且需要所选模型支持工具调用。

![官方功能展示：工作模式下 AI 先联网搜索相关资料，再按主题整理并生成幻灯片](/GitBoy/images/chatbox-ai-desktop-client-review/05-work-mode.jpg)

### 3. 文件问答、联网搜索与本地知识库

「读懂文件和图片」是首页放在第一位的功能。官方文档说明，PDF、Word 文档、图片、代码片段都可以作为附件交给 Chatbox，让它总结要点、回答问题或提取信息；在设置里可以分别为聊天、标题生成、OCR、文档解析、知识检索、联网搜索和图像生成指定默认模型。

联网搜索的提供方有好几档：Chatbox AI（需付费许可证）、Bing Search（免费，受微软限制可能变动）、Tavily、BoCha、Querit（这三家需自备 API Key）和 SearXNG（需填写自建实例地址）。其中只有 Chatbox AI 与 Tavily 能额外读取网页正文；使用 Chatbox AI 模型的新会话默认开启联网搜索，其他模型默认关闭，开关按会话保存。

知识库（官方称 Personal Knowledge Base）则是把本地资料变成「第二大脑」：创建知识库时需要指定嵌入模型，重排模型、视觉模型和文档解析器（可接 MinerU 等）为可选项；支持 PDF、DOCX、TXT、MD、RTF、PPTX、XLSX、CSV、EPUB 等格式，添加文件后自动向量化。v1.25.0 桌面端加入了可下载运行的本地嵌入模型；v1.25.2 又补上了同一对话绑定多个知识库、点击引用查看原文上下文、关键词加语义的混合检索，以及更换嵌入模型无需重新导入文档。需要注意，官方文档写明 Windows ARM64 设备因 libsql 限制不支持知识库，网页版与移动端的本地文件解析仅限文本格式。

### 4. 图片生成与日常使用体验

点击侧边栏的「生成图片」会进入图片生成器：输入描述后，可以选择生图模型（官方文档截图里列出了 Nano Banana、GPT Image、Seedream 等）、画幅比例（1:1、3:2、2:3 或自动），也可以上传参考图。计费上优先消耗图片点数，付费套餐用完图片点数后可以用计算点数继续绘图，免费套餐则不支持用点数绘图。

![官方文档截图：中文界面的图片生成器，左侧是历史创作记录，底部可选择模型与画幅比例](/GitBoy/images/chatbox-ai-desktop-client-review/04-image-creator.jpg)

日常使用上，侧边栏把新对话、搜索、生成图片、我的搭档（预置的 AI 助手与 System Prompt）、置顶、项目和对话列表分开管理，归档的对话可以在设置里恢复或删除。聊天区支持 Markdown、LaTeX、Mermaid 图表渲染和代码块，回复支持多分支话题，可以随时切回历史话题；输入框旁会给出 Token 用量估算，并支持自动压缩长对话或手动压缩。v1.25.0 还增加了语音输入（可选本机识别或云端转写）、代码实时语法高亮和 MCP 工具按需加载；v1.25.1 新增了聊天记录检索开关、按模型或服务商统计的 Token 用量、把导出的对话文件拖回输入框继续对话；v1.25.2 加入了「查找当前对话」并高亮关键词。

![官方文档标注：侧边栏集中了新对话、搜索、生成图片、我的搭档、置顶、项目、归档与设置入口](/GitBoy/images/chatbox-ai-desktop-client-review/02-sidebar.jpg)

### 5. 技能、MCP 与近三个版本的更新节奏

工作模式扩展能力里的「技能（Skills）」是给 AI 看的专家说明书，基于 agentskills.io 规范，兼容 Claude Code 技能，Chatbox 还会自动发现 `~/.claude/skills` 与 `~/.agents/skills` 目录里的内容。MCP 方面，内置了 Fetch、Sequential Thinking、EdgeOne Pages、arXiv、Context7 等云端服务（官方标注需 Premium），也支持自定义服务器：远程 http/sse 类型跨平台可用，本地 stdio 类型仅桌面端可用，保存前要先点「测试」验证连通。

从版本节奏看，Chatbox 进入 12 月后几乎是每周一更：v1.25.0（12 月 11 日发布）带来语音输入、本地模型页、内置本地嵌入模型和 MCP 按需加载；v1.25.1（12 月 18 日）补上聊天记录检索与 Token 用量统计；v1.25.2（12 月 25 日）集中打磨知识库。一个每月都在发小版本的客户端，至少说明功能还在持续迭代，而不是停留在「开源一个旧版」的状态。

## 二、适合哪些使用场景？

- **同时用多家模型的人**：一个客户端里切换 GPT、Claude、Gemini 或国产模型，不必在几个网页和 App 之间来回登录。
- **不想折腾 API 的新手**：登录领取免费套餐或订阅 Chatbox AI，装好客户端就能开始对话。
- **已有 API Key 的重度用户**：把 OpenAI、OpenRouter、DeepSeek 等 Key 统一放进「模型提供方」，按量付费，直连服务商。
- **想把资料变成问答库的人**：用本地知识库管理合同、手册、笔记和文档，回答时附带引用。
- **需要 AI 真动手的人**：用工作模式整理表格、批量处理文件、写点小脚本，或者让它自己决定先搜索、再计算、最后导出。
- **在意隐私或想离线使用的人**：连接 Ollama、LM Studio 本地模型，数据不出本机；聊天记录与 API Key 也只在本地保存。
- **多设备轻度用户**：手机、平板、网页版都能用，通勤路上接着看。

## 三、优点与注意事项

**优点**

1. **开源、许可清晰**：社区版以 GPL-3.0 开源，仓库活跃，12 月内连发 v1.25.0、v1.25.1、v1.25.2 三个版本，87 位贡献者。
2. **一个客户端三种用法**：订阅、自带 API Key、本地模型并存，降低尝试成本，也方便把「日常用订阅、敏感资料用本地」分开。
3. **对话与工作双模式设计完整**：沙箱、三级审批、25 步自动暂停、模式锁定与智能切换，把「让 AI 动电脑」这件事拆解得比较克制。
4. **知识库能力到位**：本地嵌入模型、混合检索、引用定位、多知识库和免重导换嵌入模型，普通用户也能搭起自己的资料库。
5. **平台覆盖全**：Windows、macOS、Linux 桌面端，加上 iOS、Android 和网页版。
6. **本地优先**：对话记录、设置、API Key 存在本地，支持导出 JSON 备份或 Markdown 存档。

**注意事项**

1. **工作模式仅限桌面端**：网页版与移动端只提供普通对话，且工作模式需要支持工具调用的模型。
2. **开源的是社区版**：仓库注明这是 Community Edition，团队会与专业版仓库互相同步代码；Chatbox AI 托管服务是独立收费的商业服务。
3. **免费额度有限**：免费套餐每日 1 万计算点数、5 个图片点数为一次性，领取需在官网登录并验证手机号；付费套餐按月重置、不累积，扩展包有效期 3 个月。
4. **没有自动多设备同步**：官方文档明确当前不支持自动同步，换设备要靠导出 JSON 再导入；卸载应用前要先备份。
5. **「完全访问」审批级别风险高**：会跳过命令和文件修改的确认，也不再有每 25 步暂停，官方建议只在完全信任当前任务时使用；沙箱默认只有 Node.js 与 Bash，不含 Python 科学计算栈。
6. **平台差异**：Windows ARM64 不支持知识库；网页版与移动端的本地文件解析仅限文本格式；远程访问本机 Ollama 或 LM Studio 时不要将端口暴露到公网。

## 四、安装方式

### 1. 桌面端（Windows / macOS / Linux）

在官网下载页 `chatboxai.app/zh/download` 选择对应安装包：

- Windows：Windows 10 及以上，x64 安装包（Setup.exe）。
- macOS：macOS 11 及以上，分 Intel 与 Apple Silicon 两个 DMG。
- Linux：提供 AppImage 与 deb，v1.25.2 的下载列表里同时有 x86_64 与 ARM64 的 deb。

### 2. 移动端与网页版

- iOS：在 App Store 搜索「Chatbox AI」（注意核对图标，避免下载同名应用）。
- Android：官网提供的 APK，或在 Google Play 搜索包名 `xyz.chatboxapp.chatbox`。
- 网页版：`web.chatboxai.app`；中文站入口为 `chatbox.run`。

### 3. 从源码运行

仓库 `package.json` 的 `engines` 要求 Node.js 22.13.x 与 pnpm 10.17 及以上，脚本使用 pnpm 执行：

```bash
git clone https://github.com/chatboxai/chatbox.git
cd chatbox
pnpm install
pnpm dev        # 启动开发模式（实际执行 pnpm start）
pnpm package    # 用 electron-builder 打当前平台的安装包
```

仓库中文 README 里还保留着 `npm install`、`npm run dev` 的旧写法，与当前 `package.json` 的 pnpm 脚本不一致，实际以脚本定义为准。

### 4. 第一次启动

启动后欢迎页会给出两条路：点「我是新手」按引导登录并领取免费套餐，或者点「跳过引导」，进入「设置 → 模型提供方」填入自己的 API Key，或添加 Ollama（`http://localhost:11434`）、LM Studio（`http://localhost:1234/v1`）。桌面端快捷键为 Ctrl+N 新建对话、Ctrl+K 搜索。

官方项目地址：[github.com/chatboxai/chatbox](https://github.com/chatboxai/chatbox)

## 五、综合评价

Chatbox 解决的是「模型太多、入口太散」的问题。它没有去造模型，而是把订阅、BYOK 和本地模型三条路放进同一个客户端，再用「对话模式 / 工作模式」把聊天和干活分开：想轻量问答就用对话模式，需要跑代码、改文件、查知识库时再切到有沙箱、有审批、有步骤时间线的工作模式。这种克制的设计，对普通用户比堆功能更友好。

它的取舍也很清楚：核心开源，但托管服务收费；本地优先，但没有自动多设备同步；工作模式的完整能力只在桌面端，且需要支持工具调用的模型。如果这些边界符合你的使用习惯，Chatbox 是 2026 年底少有的、同时照顾「不想折腾的新手」和「有自己 API Key 的老手」的开源 AI 客户端。

**一句话评价：** 一个 GPL-3.0 开源、几乎每周更新、把订阅、自带 Key 和本地模型三种用法收进同一窗口的 AI 客户端，适合想少装几个 App 又不想被单一模型绑定的人。

---

*资料来源：*

- [Chatbox 官方 GitHub 仓库](https://github.com/chatboxai/chatbox)
- [Chatbox 中文官网](https://chatboxai.app/zh)
- [Chatbox 定价页（中文）](https://chatboxai.app/zh/pricing)
- [Chatbox 工作模式功能介绍](https://chatboxai.app/zh/guide/work-mode/overview)
- [Chatbox 工作模式配置详解](https://chatboxai.app/zh/guide/work-mode/configuration)
- [Chatbox 数据存储与备份说明](https://chatboxai.app/zh/guide/faq/data-storage)
- [Chatbox v1.25.2 发布说明](https://github.com/chatboxai/chatbox/releases/tag/v1.25.2)
- [Chatbox GPL-3.0 许可证](https://github.com/chatboxai/chatbox/blob/main/LICENSE)
