---
title: "Meetily：把会议转写和 AI 纪要留在本机的开源工具"
description: "本地优先的开源 AI 会议纪要工具 Meetily：实时转写、可选本地或云端模型生成摘要，支持 Windows、macOS 与 Linux。功能、场景、优缺点与安装方式评价。"
pubDate: 2026-12-17T09:14:05+08:00
tags: [效率工具, 开源软件, macOS]
---

![Meetily 官方封面：Capture. Transcribe. Summarize. All Locally](/GitBoy/images/meetily-local-ai-meeting-notes-review/01-meetily-cover.jpg)

开会时一边听一边记，容易顾此失彼，散会后还得凭印象补纪要，待办事项到底是谁答应的也说不清；换成现成的 AI 会议纪要服务，又得把整段录音交给别人的服务器，还要在会议里安排一个“会议机器人”账号。对经常开会的普通上班族来说，这两条路都不太顺手：要么累自己，要么把录音交出去。

**Meetily** 是一款本地优先的开源 AI 会议纪要工具。它在自己的电脑上同时抓取麦克风和系统声音，用本机运行的语音识别模型把会议实时转成文字，再调用本地或自选的 AI 模型生成摘要；音频、转录文本和摘要默认都保存在本机，不需要往会议里加机器人，也不依赖某个会议平台。

> 本文依据 Meetily 官方 GitHub 仓库说明、架构文档、隐私政策、v0.5.0 发布说明与官网定价页整理（2026-12-17），属于资料型评价，并未在自己的电脑上逐项实机测试。功能、版本与价格以官方仓库和官网为准。

## 一、核心功能

开始前先看一张整体链路图，下面几节功能都挂在这条链上：

![Meetily 本机处理链路：麦克风与系统音频输入、本机转写、SQLite 存储、本地或云端摘要](/GitBoy/images/meetily-local-ai-meeting-notes-review/07-meetily-pipeline.jpg)

### 1. 双路采集：麦克风与系统声音同时录

Meetily 的音频引擎会把麦克风和系统音频两路一起采集再混音：一路是你说的话，另一路是会议软件里对方的声音，所以线上会议、线下当面聊都能覆盖。官方 README 写明混音带智能压低（ducking）和防削波处理，录音会写入本地文件。架构文档补充了处理顺序：输入以 48 kHz 为目标混音，其中一路直接存成本地录音，另一路交给语音活动检测（VAD）挑出有人说话的片段，降采样到 16 kHz 送进转写引擎。

![Meetily 主界面：会议列表、带时间戳的实时转写与底部录音控制条](/GitBoy/images/meetily-local-ai-meeting-notes-review/02-meetily-home-recording.jpg)

录音和转写在同一块界面里完成：左边是会议列表，中间随说话滚动出现带时间戳的文字，底部是暂停、停止按钮。官方截图的转写界面顶部还有 Copy、Devices、Language 三个按钮，分别对应复制文本、选择音频设备和选择转写语言。

![Meetily 音频设备设置：麦克风与系统音频两路输入，以及系统音频采集后端选择](/GitBoy/images/meetily-local-ai-meeting-notes-review/05-meetily-audio-devices.jpg)

点开设备的设置窗口可以看到，麦克风和系统音频是分开选择的两个输入项；在 macOS 上还能选系统音频的采集后端（ScreenCaptureKit 或 Core Audio）。截图底部的说明写着：后端选择只影响系统音频采集，麦克风始终走默认方式，改动对新开始的录音生效。

### 2. 本地实时转写：Whisper 或 Parakeet

转写完全在本机进行，官方 README 写明使用 Whisper 或 Parakeet 两种模型，不依赖第三方转写服务。硬件加速按平台区分：macOS 安装包默认启用 Metal 与 CoreML；Windows 安装包内置的是 Vulkan 版 Whisper；需要 NVIDIA CUDA 的话要走源码构建并配好 CUDA 工具链。官方文档也给了源码构建时的加速优先级：CUDA、Metal、Vulkan，最后回退到 CPU 的 OpenBLAS。

![Meetily 实时转写界面：顶部 Copy / Devices / Language 按钮与底部暂停、停止控制](/GitBoy/images/meetily-local-ai-meeting-notes-review/03-meetily-transcribing.jpg)

除了现场录音，README 还介绍了仍标为 Beta 的“Import & Enhance”（导入与增强）：可以把已有的音频文件导入生成转录，也可以对录好的会议换一种模型或语言重新转写，全部在本机完成。

### 3. AI 摘要：本地 Ollama 或自选模型

摘要引擎不限定服务商。README 把本地 Ollama 列为推荐方案，同时也支持 Claude、Groq、OpenRouter、OpenAI，以及你自己填写的 OpenAI 兼容端点。官方截图里的摘要区分为 Summary、Key Decisions、Action Items 几个部分，左侧是转录原文，右侧是整理好的纪要。

![Meetily 摘要界面：左侧转录文本，右侧为生成的摘要与行动项](/GitBoy/images/meetily-local-ai-meeting-notes-review/04-meetily-summary.jpg)

这里有一条清晰的隐私边界：官方说明写明，只有在你选择云端 AI 服务商生成摘要时，才会把转录文本发过去，音频始终留在本机。换句话说，如果配好 Ollama 用本地模型，整条链路可以完全离线。

### 4. 数据留在本机：SQLite、录音目录与默认关闭的分析

据架构文档，会议元数据、转录文本和摘要都存在本机一个 SQLite 数据库里；录音单独存在本地目录，设置页的“数据存储位置”里可以看到路径并一键打开所在目录，页面底部还注明数据库和模型一起存放在应用数据目录里统一管理。Linux 安装脚本也印证了这一点：录音默认落在 `Documents/meetily-recordings`。

![Meetily 设置页：会议录音的存放位置与打开目录按钮](/GitBoy/images/meetily-local-ai-meeting-notes-review/06-meetily-settings.jpg)

隐私政策里有两处值得普通用户知道：用量分析是可选项，默认关闭，需要用户自己在设置里开启，开启后也只上报功能使用与性能类数据，不包含会议内容、录音或转录；另外，官方构建会从 meetily.ai 拉取季节性素材。官方仓库 README 还特别提醒，官方安装包只发布在 meetily.ai 和 GitHub Releases 两处。

### 5. 社区版与 Pro：哪些功能不在开源版里

Meetily 分社区版（Community）和 Pro 两部分。开源社区版采用 MIT 许可证，免费，包含完整的本地转写引擎、AI 摘要、音频导入与重新转写（Beta）等核心能力。Pro 是商业版本，官网定价页写明为每人每月 10 美元、按年计费（120 美元/人/年），提供 14 天免费试用且不需要信用卡。

Pro 多出来的功能包括：说话人识别（Speaker diarization，在本机运行，边录边标出“谁说了什么”，导入或重新转写时也能用）、自定义摘要模板（内置 7 个，适合站会、复盘、客户通话等）、PDF / DOCX / Markdown 高级导出、自动检测会议，以及 MCP、CLI、webhook 等脚本集成。官网对照表里，“与会议对话”和“日历集成”两项无论哪个版本都标着 Coming Soon，还没上线，不算现有功能。

## 二、适合哪些使用场景？

- **经常开线上会、会后要写纪要：** 麦克风加系统音频两路一起录，会后直接看摘要和行动项，不用凭记忆补。
- **在意录音隐私：** 不想把会议录音交给第三方云服务，希望转写和存储都留在自己电脑上。
- **不想往会议里拉机器人：** 不依赖会议平台，不用把“会议助手”拉进会议室，线下当面聊也能录。
- **需要离线或内网环境使用：** 配本地 Ollama 生成摘要后，整条链路可以不出网。
- **已有录音想补转写：** 通过导入功能把以前录下的音频转成文字，或换模型重转一遍。
- **Windows / macOS / Linux 混用的小团队：** 三个平台都有对应安装方式，团队里个人按各自平台装即可。

如果一个月只开一两次会，或者公司已经统一采购了合规的会议纪要服务，这个工具未必是刚需，用系统自带录音加手工整理也能应付。

## 三、优点与注意事项

**优点**

1. 本地优先定位清晰：转写引擎、录音、转录和摘要都在本机，摘要还能完全交给本地 Ollama，录音不出电脑。
2. 采集方式省事：同时抓麦克风和系统声音，不依赖会议平台，不用往会议里加机器人。
3. 摘要模型可换：本地 Ollama、Claude、Groq、OpenRouter、OpenAI 和任意 OpenAI 兼容端点都行，按隐私或效果自己权衡。
4. 免费开源、社区活跃：采用 MIT 许可证，仓库约 33,500 星、3,700 多 fork，最新社区版 v0.5.0 发布于 2026-11-14，几天前仍有提交。
5. Pro 边界说得清楚：官网对照表逐项列明社区版与 Pro 的功能差异，定价页直接标出 10 美元/人/月与 14 天试用。

**注意事项**

1. 说话人识别（谁说了什么）只在 Pro 提供，社区版没有；这一点 GitHub 仓库简介与 README、定价页口径不一致，按 README 和定价页对照表为准。
2. 社区版没有 PDF / DOCX / Markdown 高级导出和自定义摘要模板，常规用法是复制文本或用默认模板，需要这些功能得考虑 Pro。
3. macOS 安装包只提供 Apple Silicon（aarch64）的 DMG，Intel 芯片的 Mac 需要走源码构建。
4. Windows 安装包要求支持 AVX2 的 x64 处理器，内置的是 Vulkan 版 Whisper；想用 NVIDIA CUDA 加速需要自己配置工具链重新编译。
5. 社区版版本号仍是 0.x，README 徽章标着“Pre-Release”，界面和功能可能继续调整；官网 Pro 页面显示的版本号是 1.11.2，与仓库社区版编号体系不同，查更新时别对错。
6. 官方 README 没有逐语言说明 Whisper / Parakeet 各自支持哪些语言，界面截图也是英文；主要处理中文会议的话，建议装好后先拿一段真实录音试转写，再决定是否长期依赖。

## 四、安装方式

### Windows

官方 Releases 页面提供 v0.5.0 的 `.exe` 安装包和 `.msi`：下载 [meetily_0.5.0_x64-setup.exe](https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_x64-setup.exe) 运行即可。前文提到，需要支持 AVX2 的 x64 处理器；需要 CUDA 加速则参考官方的 GPU 加速文档从源码构建。

### macOS

官方提供 Apple Silicon 的 DMG：[meetily_0.5.0_aarch64.dmg](https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_aarch64.dmg)。打开安装包，把 Meetily 拖进“应用程序”再启动。安装包默认启用 Metal 和 CoreML 加速，不需要额外配置。

### Linux

v0.5.0 起官方提供一键安装脚本，要求 x86_64 且 glibc 2.35 或更高：

```bash
curl -fsSL https://raw.githubusercontent.com/Zackriya-Solutions/meetily/main/scripts/install-linux.sh | sh
```

也可以用 `sh -s -- --appimage` 改装 AppImage，或手动安装 `.deb`、`.AppImage`：

```bash
chmod +x meetily_0.5.0_amd64.AppImage
./meetily_0.5.0_amd64.AppImage
```

### 从源码构建

需要 Rust 与 Node.js，步骤见官方的 [构建文档](https://github.com/Zackriya-Solutions/meetily/blob/main/docs/BUILDING.md)（Linux 另有 [building_in_linux.md](https://github.com/Zackriya-Solutions/meetily/blob/main/docs/building_in_linux.md)）。架构文档特别说明，仓库 `backend/` 下的 Python/FastAPI、Docker 与独立 whisper-server 代码是已不维护的旧版归档，现在运行的是 Tauri 外壳里的 Rust 后端加 Next.js 前端，改代码前先看 `frontend/src-tauri`。开启 GPU 加速的构建命令为 `pnpm tauri:build`。

官方项目地址：[github.com/Zackriya-Solutions/meetily](https://github.com/Zackriya-Solutions/meetily)

## 五、综合评价

Meetily 抓住的是会议纪要里最现实的一对矛盾：既不想边听边记，又不想把录音交给陌生人。它的做法不复杂，但很完整——两路音频同时采集，本机模型实时转写，摘要可以全交给本地 Ollama，数据落到本机 SQLite 和本地录音目录里；哪一步愿意用云端，用户自己决定，而且只发转录文本，不发音频。

这种“本地优先”不是口号，在架构文档、隐私政策和设置页里都能对上：VAD 怎么切语音段、模型在哪个平台用哪种加速、分析上报默认关闭，这些都写得具体。开源社区版 MIT 免费，Pro 的额外能力（说话人识别、模板、高级导出）明码标价，谁适合用哪个版本，对照官网那张对照表就能做判断。

需要注意的是它还处在 0.x 阶段，README 自己标着预发布，社区版与 Pro 的功能边界也要提前看清楚。如果你经常开会、要整理纪要，又对录音隐私有要求，Meetily 值得装上试一次；装好后先用一段真实会议录一次转写和摘要，确认中文识别效果和本机性能能接受，再决定是否把它变成固定工具。

**一句话评价：** 一款把采集、转写、摘要和存储全放在本机完成的 MIT 开源会议纪要工具，隐私边界清楚、平台覆盖齐全，适合在意录音归属又不想手写纪要的上班族。

---

*资料来源：*

- [Meetily 官方 GitHub 仓库](https://github.com/Zackriya-Solutions/meetily)
- [Meetily 官网](https://meetily.ai)
- [Meetily Pro 功能介绍](https://meetily.ai/pro/)
- [Meetily 定价与版本对照](https://meetily.ai/pricing)
- [Meetily v0.5.0 发布页](https://github.com/Zackriya-Solutions/meetily/releases/tag/v0.5.0)
- [Meetily 系统架构文档](https://github.com/Zackriya-Solutions/meetily/blob/main/docs/architecture.md)
- [Meetily 隐私政策](https://github.com/Zackriya-Solutions/meetily/blob/main/PRIVACY_POLICY.md)
