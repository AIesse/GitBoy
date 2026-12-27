---
title: "OpenMAIC：清华团队开源的 AI 互动课堂，输入一个主题生成一整套会讲会画会出题的课"
description: "OpenMAIC 是清华 THU-MAIC 开源的 AI 互动课堂平台：输入主题或上传资料，生成带 AI 老师、AI 同学、语音讲解、白板、测验与模拟实验的完整课堂，可导出 PPTX 和离线 HTML，MIT 协议。"
pubDate: 2026-12-27T08:30:40+08:00
tags: [开源软件, 效率工具, 工具]
---

![OpenMAIC 课堂界面：AI 老师用语音和激光笔讲解幻灯片，底部是实时字幕，右侧是笔记与对话面板](/GitBoy/images/openmaic-ai-classroom-review/01-classroom-slides.jpg)

想自学一门新东西，多数人的实际体验是这样的：收藏了一堆文章和视频，打开后不知道该从哪看起，看完也说不清自己到底学会了没有。给孩子讲一道物理题，讲了十分钟还是绕不明白；老师临时要开一门新课、备一节公开课，找素材、做课件、出练习题又是好几个晚上。直接去问 AI「30 分钟学会 Python」，得到的往往是一大段文字，没有节奏、没有演示、没有题，更谈不上互动。

**OpenMAIC（Open Multi-Agent Interactive Classroom）** 是 GitHub 组织 THU-MAIC 开源的一个 AI 互动课堂平台：输入一个主题或上传一份资料，它会自动生成大纲和一系列课堂场景——幻灯片、测验、交互式模拟实验、项目制学习活动，再由会说话、会在白板上画图、会主动发起讨论的 AI 老师和 AI 同学陪你把这堂课上完。项目以 MIT 协议开源，支持在线体验，也可以部署到自己的电脑或服务器上。

> 本文依据 OpenMAIC 官方 GitHub 仓库的中英文 README、Releases 发布说明、LICENSE 与官方在线体验入口 open.maic.chat 整理，配图取自仓库 `assets` 目录里的官方演示动画截帧，属于资料型评价，未在本机部署实测。功能、版本号与运行要求均引用官方文档口径，以官方仓库为准（核对时间：2026-12-27）。

## 一、核心功能

### 1. 一个主题变一堂课：大纲加场景的两阶段生成

用法很直接：在输入框里描述想学什么，或者附上参考材料，OpenMAIC 的流水线先让 AI 分析输入、生成一份结构化的课堂大纲，再把每个大纲条目展开成具体场景——可以是幻灯片、测验、交互模块或 PBL 活动。官方说明里，PDF、Word、PowerPoint、表格、纯文本、图片、音频、视频都可以进入材料处理流水线，由配置好的抽取器转成可用的内容；需要时效信息时，智能体还能调用联网搜索（支持 Kimi、DeepSeek、Firecrawl）和网页读取。

![仓库演示：以 Python 入门为主题的生成课程，左侧是整门课的目录，中间是讲解画面，底部是 AI 老师字幕](/GitBoy/images/openmaic-ai-classroom-review/02-python-lesson.jpg)

官方列出的使用示例包括「零基础文科生，30 分钟学会 Python」「如何上手阿瓦隆桌游」「分析智谱和 MiniMax 的股价」「DeepSeek 最新论文解析」，基本上覆盖了从零起步、兴趣入门到研读材料的几种学习需求。

### 2. AI 老师加 AI 同学：会讲、会聊、会画白板

和普通「AI 生成一份 PPT 再看」最大的区别，是 OpenMAIC 的课堂是有角色的。README 写明，AI 老师会配合语音旁白、聚光灯和激光笔动作讲解幻灯片；多个智能体各有不同人设，可以主动发起话题、展开圆桌辩论，你可以随时插话，也可能被点名互动；自由问答环节里，AI 老师会用幻灯片、图表或白板来回答你的问题。白板是共享的，智能体在上面实时绘图——逐步推导方程、画流程图，把抽象概念画出来。

交互方式也做了配套：语音合成支持多种服务商和自定义音色，语音识别允许你直接用麦克风和 AI 老师对话。左侧课程目录、底部实时字幕、右侧笔记与对话面板，构成了一个完整的上课界面。

![白板与讨论环节：AI 老师在共享白板上画出函数与切线，右侧多个 AI 同学围绕切线斜率展开讨论](/GitBoy/images/openmaic-ai-classroom-review/06-whiteboard-discussion.jpg)

### 3. 深度交互模式：动手实验、3D、小游戏、思维导图、在线编程

标准模式侧重快速生成课堂内容；深度交互模式则把「被动听讲」换成「动手探索」。官方给出了五种交互界面：3D 可视化、模拟实验、知识小游戏、思维导图、浏览器内在线编程。AI 教师还能主动操作这些界面来引导学生——高亮关键区域、设置条件、给出提示，在合适的时机把注意力引到该看的地方。官方称生成出来的交互界面做了响应式适配，桌面、平板和手机都能用。

![交互式组件示例：调节大模型上下文栈里的消息，直观看到 token 消耗与注意力机制](/GitBoy/images/openmaic-ai-classroom-review/04-interactive-widget.jpg)

![模拟实验示例：桌布抽拉实验，拖动滑块调整速度、质量与摩擦系数后点击运行](/GitBoy/images/openmaic-ai-classroom-review/07-simulation-lab.jpg)

### 4. 测验与项目制学习：学没学会有反馈

课堂上不只有讲解。测验场景支持单选、多选和简答，官方说明是实时 AI 判分并给出反馈，截图里可以看到每道题的对错标记和逐项解析。项目制学习（PBL）则让你先选择一个角色，再和 AI 智能体协作推进带里程碑和交付物的项目；据 v1.7.0 发布说明，PBL 课堂改为「讨论与决策、审阅计划、编写并测试代码、复盘与测验」四个环节，由导师、规划师、程序员三位 AI 伙伴分工陪学，工作台里 agent 还能生成可运行的编程项目，在离线沙箱中验证通过后发布。

![测验场景：提交答案后即时判分，并给出每个选项的解析](/GitBoy/images/openmaic-ai-classroom-review/03-quiz-feedback.jpg)

![项目制学习：选择角色后，在 Issue Board 里与 AI 同伴围绕减碳方案展开讨论](/GitBoy/images/openmaic-ai-classroom-review/05-pbl-project.jpg)

### 5. 课程不止留在网页里：导出、知识库与工作台

生成的课堂可以带走。官方支持四种导出：可编辑的 PowerPoint（图片、图表、LaTeX 公式都在；互动、测验和 PBL 场景以占位页保留，带「在线打开」按钮和二维码）、教学资源包（PPTX 加每个互动场景的独立网页）、单个离线 HTML（含字幕的旁白、聚光灯与激光笔、幻灯片视频、测验和互动场景，可选带或不带旁白，断网也能整堂播放），以及课堂 ZIP（课堂结构加媒体，用于备份、分享或在部署之间迁移）。命令行 `openmaic export <课程 id>` 也能导出同样的文件，加 `--format` 可选其他格式。

v1.0.0 起加入的 Agent 工作台把「对话式建课」放到了首页：在对话里让 agent 规划多课时的课程、增删和重排页面、改旁白、导入 PPTX、上传资料、生成配图和旁白音频。v1.3.0 加入知识库，上传的资料会长期保存、可以建文件夹，还能在对话中用 `@` 引用。此外，仓库内置的 `skills/openmaic/` 技能包采用标准 SKILL.md 格式，可被 OpenClaw、Codex、DeepSeek、WorkBuddy 等 Agent 工作台加载——配合 OpenClaw 时，可以直接在飞书、Slack、Telegram 等 20 多个聊天应用里生成和查看课堂。界面支持 11 种语言、12 个区域设置（含简体中文）以及暗色模式。

## 二、适合哪些使用场景？

- **学生和自学者：** 对某个主题完全没有头绪时，先让 OpenMAIC 生成一整套带目录、讲解、测验和互动演示的课，按顺序学一遍，比在资料堆里自己拼路线省力。
- **家长辅导与老师备课：** 把课本上一章的内容或一份 PDF 变成有语音讲解、有练习题、有模拟实验的课堂；需要发给学生时导出 PPTX 或离线 HTML。
- **职场人入门新领域：** 把一份 PDF、Word 或 PPT 资料交给它，让 AI 生成带测验和项目练习的课程，比单纯让聊天机器人总结更容易记住。
- **企业内部培训与科普内容：** 用工作台批量规划课程、修改页面和旁白，导出的课堂 ZIP 可以迁移到另一套部署上复用。
- **想先看看效果的人：** 官方在线体验入口 open.maic.chat 可以直接打开；README 还提到，清华大学刘知远教授的《迈向通用的人工智能》12 节免费公开课于 12 月 1 日至 31 日在 OpenMAIC 互动课堂上线。

## 三、优点与注意事项

**优点**

1. 开源协议宽松：根目录为 MIT 协议，截至 2026-12-27 仓库有 49,325 星、7,539 个 fork，2026 年 3 月 11 日创建，最近一次提交在 2026-12-26，最新版本 v1.7.1 发布于 2026-12-22，迭代节奏稳定。
2. 课堂形态完整：从大纲、幻灯片、语音旁白、白板到测验、模拟实验和项目制学习都在一个产品里，不是只把文字排成页面。
3. 有学习闭环：学完能测，测完有反馈；课程能导出为 PPTX、离线 HTML 或 ZIP，不锁在平台里。
4. 模型选择中立：官方列出 OpenAI、Azure OpenAI、Anthropic、Amazon Bedrock、Google Gemini、DeepSeek、通义千问 Qwen、Kimi、MiniMax、Grok、OpenRouter、豆包、腾讯混元、小米 MiMo、智谱 GLM、Ollama 以及任何兼容 OpenAI API 的服务，还有本地 AI 服务商 Lemonade。
5. 部署方式灵活：在线体验、本地 `pnpm dev`（自带数据库）、Docker Compose（应用加 PostgreSQL）三种路径，个人和小团队都能落地。

**注意事项**

1. 自部署的前提是 Node.js 24 及以上、pnpm 10 及以上（Alpine Linux 和 ARM 版 Windows 需要自备数据库或改用 Docker），并自行准备模型 API Key；生成效果和花费取决于所配模型以及打开了哪些槽位（图像、语音、视频、联网搜索等）。
2. 在线体验入口 open.maic.chat 可以直接访问，README 的托管模式说明是在该站获取访问码后即可直接生成课堂；具体额度与开放情况以站点实际提示为准。
3. 部分能力依赖可选组件：MP4 导出需要单独的渲染服务，高级文档解析可用 MinerU 或 MiniCPM-OCR，本地语音识别可用 FunASR，本地 TTS 可用 VoxCPM2，本地模型可用 Lemonade；未配置时相应能力不可用。
4. 导出为 PPTX 时，互动、测验和 PBL 场景是带「在线打开」按钮和二维码的占位页，要保留完整交互体验需使用离线 HTML 或教学资源包。
5. 根目录是 MIT，但仓库内置子包 `packages/mathml2omml` 保留 LGPL-3.0-or-later 协议，整体再分发时需留意。
6. Docker Compose 默认是单用户个人安装，只监听 `127.0.0.1:3000`；要开放给局域网内其他设备访问，官方要求先设置足够长的随机 `ACCESS_CODE`，并在首次启动前设好数据库密码。

## 四、安装方式

### 1. 先在线体验

直接打开官方在线入口 [open.maic.chat](https://open.maic.chat/)，也可以从 README 里的 TAGI 公开课页面进入现成的互动课堂。

### 2. 本地运行（pnpm）

需要 Node.js >= 24 和 pnpm >= 10。macOS、Linux（glibc）和 Windows x64 在安装依赖时会自动装好数据库，不用另外安装。

```bash
git clone https://github.com/THU-MAIC/OpenMAIC.git
cd OpenMAIC
pnpm install
cp .env.example .env.local            # API Key 与服务端选项
cp openmaic.example.yml openmaic.yml  # 服务端使用哪些模型
pnpm dev
```

在 `.env.local` 里填入 `OPENAI_API_KEY`（或把 `openmaic.yml` 里的服务商换成你有 Key 的那一家），启动后打开 <http://127.0.0.1:3000>。每次启动会打印本地数据库的位置，通常在 `~/.openmaic/local/<id>/instance`；备份时先停止服务，再把该目录和项目的 `data` 目录一起复制走即可。想用自己的 PostgreSQL 16，在 `.env.local` 里设置 `DATABASE_URL`。

### 3. Docker Compose 部署

```bash
cp .env.example .env.local
# 编辑 .env.local 填入你的 API Key，然后：
docker compose up --build
```

打开 <http://localhost:3000>。整套服务是两个容器（应用和 PostgreSQL），课程、生成的媒体和运行时会话保存在命名卷 `openmaic-postgres` 与 `openmaic-data` 中，`docker compose down` 或重新构建后依然保留，`docker compose down -v` 才会删除。国内网络构建慢可以指定镜像源：

```bash
DEBIAN_MIRROR=mirrors.tuna.tsinghua.edu.cn \
NPM_REGISTRY=https://registry.npmmirror.com \
docker compose up --build
```

需要让其他机器访问时，先在 `.env.local` 设置 `ACCESS_CODE`，并设置 `PERSISTENCE_POSTGRES_PASSWORD`，再以 `OPENMAIC_PUBLISH_ADDRESS=0.0.0.0 docker compose up -d --build` 发布。

### 4. 可选增强与 Agent 集成

想完全本地化，可以在 `openmaic.yml` 里接入 Ollama 或 Lemonade，再按需开启 FunASR 本地语音识别、VoxCPM2 自托管语音合成、MinerU / MiniCPM-OCR 文档解析和独立的 MP4 导出渲染服务。已在使用 OpenClaw、Codex、DeepSeek 或 WorkBuddy 等 Agent 工作台的话，可以直接加载仓库里的 `skills/openmaic/` 技能包，在聊天窗口里让它按步骤完成在线生成或本地部署。

官方项目地址：[github.com/THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)

## 五、综合评价

OpenMAIC 做的事情，是把「让 AI 讲一课」从一个回答变成了一间教室：大纲、幻灯片、语音旁白、会画白板的老师、会提问和接话的同学、有即时反馈的测验、能动手拖滑块的模拟实验，还有以里程碑推进的项目制学习。它没有停在演示视频里——从 2026 年 3 月创建到 12 月下旬，项目从 v0.1 迭代到 v1.7.1，陆续补上了知识库、Agent 工作台、四环节 PBL 和 PPTX 本地抽取，更新日志几乎每周都有实质内容。

对普通用户来说，最省事的是在线入口，打开就能生成课堂；对在意数据和长期使用的人，本地一条 `pnpm dev` 或 `docker compose up --build` 就能把整套系统跑在自己机器上，模型和 Key 都握在手里。导出 PPTX、离线 HTML 和课堂 ZIP，也让生成的课程不至于困在浏览器里。

需要心里有数的是：自部署要准备 API Key，生成质量与费用跟所配模型直接相关；MP4 导出、OCR、本地语音这些能力属于可选组件，不配置就没有。把它当作一个认真做学习体验的开源项目来用，它给出的东西已经超出「AI 生成 PPT」一个身位。

**一句话评价：** 清华 THU-MAIC 开源的 MIT 协议 AI 互动课堂，一个主题就能生成会讲、会画、会出题、能动手实验的整堂课，还能导出 PPTX 和离线 HTML。

---

*资料来源：*

- [OpenMAIC 官方 GitHub 仓库](https://github.com/THU-MAIC/OpenMAIC)
- [OpenMAIC 中文 README](https://github.com/THU-MAIC/OpenMAIC/blob/main/README-zh.md)
- [OpenMAIC 在线体验入口](https://open.maic.chat/)
- [OpenMAIC Releases 发布说明](https://github.com/THU-MAIC/OpenMAIC/releases)
- [OpenMAIC 许可证（MIT）](https://github.com/THU-MAIC/OpenMAIC/blob/main/LICENSE)
