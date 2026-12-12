---
title: "Handy：按住一个键说话，文字直接落进输入框"
description: "免费的本地语音输入工具 Handy：按快捷键说话，文字直接打进任意输入框，离线运行、不上传云端，支持 Windows、macOS、Linux，可换模型、也可接本地大模型做后处理。功能、场景、安装与注意事项。"
pubDate: 2026-12-12T08:27:17+08:00
tags: [效率工具, 开源软件, 工具]
---

![Handy 的模型选择界面：本地已装模型、英文与中文分级、体积与语言支持](/GitBoy/images/handy-offline-dictation-review/01-model-picker.jpg)

写日报、回客户消息、整理会议纪要，卡住的常常不是想法，而是手。想到一句话要说三十秒，打出来要三分钟，中间还要改错字。语音输入本来能解决这件事，但选择很别扭：系统自带的听写时好时坏，第三方输入法要么收费、要么把录音传到云端，还有些只在自家 App 里能用，切到微信、钉钉、浏览器就失效。

**Handy 是一款免费开源的桌面语音输入工具。** 它的用法只有一步：按下快捷键说话，松开之后，识别出的文字直接粘贴到你当前光标所在的位置——不管这个位置是 Word、飞书、微信输入框，还是终端。语音识别在本地完成，音频不上传；模型可换，从 31MB 的小模型到 1.8GB 的大模型都能选；界面提供包括简体中文、繁体中文在内的近 30 种语言。

![说一句话到文字落进输入框：Handy 的本地处理链路](/GitBoy/images/handy-offline-dictation-review/02-local-pipeline.jpg)

> 本文依据 Handy 官方 GitHub 仓库、handy.computer 官方文档（对应 v0.10.3）与发布说明整理，属于资料型使用评价：功能描述取自官方文档与截图，安装包体、平台限制、模型清单均按官方口径记录，未在作者机器上完成一次完整的真实录音转写实测。功能与数值请以官方仓库和文档为准。

## 一、核心功能

### 1. 一个快捷键，把话直接打进光标处

Handy 不做输入法，也不做聊天窗口。它只做一件事：监听一个全局快捷键，录一段音，把识别结果当作文本"打"进你正在用的程序。

快捷键默认是 macOS 的 `Option + Space`、Windows 与 Linux 的 `Ctrl + Space`，可以在设置里改成任意组合。录音行为有三种：设置里的 Auto 会按你按键的时长自动判断，按住就是"按下说话、松手结束"，短按就切成"按一下开始、再按一下结束"；也可以固定成 Hold 或 Toggle。据 0.9.7 版本发布说明的截图，这三档就是 Shortcut Behavior 下拉里的三行。

![设置里的 Shortcut Behavior：Auto 会按住录音、短按切换，也可固定成 Hold 或 Toggle](/GitBoy/images/handy-offline-dictation-review/05-shortcut-behavior.jpg)

录音时有两条通道反馈状态：屏幕上的悬浮窗，以及可以开启的提示音。悬浮窗会显示"Recording"和"Processing…"两种状态；如果发现按错了，按 `Escape` 或者点悬浮窗上的 (x) 会直接丢弃这段录音，不产生任何文字——注意 (x) 是取消，不是停止转写。设置里还有"录音时静音系统声音"，避免你在听音乐时被录进去。

![录音悬浮窗：流式显示正在说的话，左下角计时，右侧 (x) 是取消](/GitBoy/images/handy-offline-dictation-review/04-recording-overlay.jpg)

### 2. 模型自己挑：从 31MB 到 1.8GB

这是 Handy 和其他语音输入最大的不同：识别引擎不是写死的，而是一个可切换的模型清单。官方文档列出的分为几类，体积与语言范围差异很大。

NVIDIA 的 **Parakeet V3** 约 478MB，25 种欧洲语言，官方定位是"大多数用户推荐"，速度快、准确率高；它会把数字写成英文单词（"one hundred twenty three"），而且语言自动检测、不能手动指定。**Whisper** 有 Small（约 487MB）、Medium（约 492MB）、Large（约 1.1GB）、Turbo（约 1.6GB）四档，支持 99 种以上语言，含简体与繁体中文，可以指定语言或自动识别，数字输出为阿拉伯数字，外语还能翻译成英文。**Cohere Transcribe** 约 1.8GB，14 种语言含中文，官方标为英文准确率最高，但不会自动识别语言，得手动选。**SenseVoice** 只有约 160MB，支持中文、粤语、英文、日文、韩文，官方标为最快一档。**Breeze ASR** 约 1.1GB，是面向台湾华语的 Whisper 变体，支持中英夹杂。此外还有英文专用的 Moonshine（最小 31MB）、俄语专用的 GigaAM v3（约 225MB）、NVIDIA Canary（180M Flash 约 146MB / 1B v2 约 692MB，可做欧洲语言翻译）。

对中文用户，官方给的说法是：非英语场景用 Whisper、SenseVoice 或 GigaAM，不要指望 Parakeet——它本质是英语模型，遇到中文可能输出英文或乱码（这条写在官方 FAQ 里，属于要提前知道的坑）。

![中文听写可选的四个模型：体积与语言范围对照](/GitBoy/images/handy-offline-dictation-review/06-chinese-model-choices.jpg)

模型细节还能再调。设置里有中文输出字形选项，可以把识别结果统一转成简体、台湾正体或香港繁体（源码里的四个值是"照模型输出 / 简体 / 台湾正体 / 香港繁体"），不用换模型；支持加载社区 Whisper GGML 格式模型（实验性），放进 `models` 目录重启就能被识别；还能设模型卸载超时，从"立即"到"一小时"或"从不"，把显存还给别的程序，也可以右键托盘图标手动卸载。官方文档写明 Whisper 与 Cohere Transcribe 会自动用 GPU 加速（macOS 走 Metal，Windows 与 Linux 走 Vulkan），其余模型目前只用 CPU。

### 3. 悬浮窗、长音频转写与历史记录

除了实时听写，Handy 还有一条"事后转写"的路。0.10.0 版本发布说明里提到这次更新加入了音频文件转写、所有模型的自动语言检测、新的首次启动引导，界面也开始重做；历史记录页顶部的 **Transcribe File** 按钮就是入口，选一个音频文件交给它处理。发布说明的截图里写得很直接：长音频会被切块，这样既能提升长音频的转写表现，也能避免部分模型在长音频上崩溃。

历史记录本身也是一个可用的功能：每条记录带时间戳、识别文本和一个播放器，可以把原录音听回去；支持复制、收藏（收藏的记录不会被自动清理）、删除。清理策略有两层：历史条数上限（设成 0 就是完全不留历史），以及录音文件的自动删除（保留最近 N 条、或按 3 天 / 2 周 / 3 个月过期）。

![历史记录页：顶部是 Transcribe File 与录音目录入口，每条记录可复制、收藏、重播、删除](/GitBoy/images/handy-offline-dictation-review/03-history-transcribe-file.jpg)

悬浮窗在 0.9.0 版本开始支持流式显示，官方发布说明的配图原话是"新的流式悬浮窗，让你在说话时就能看到正在写入或转写的文字"。请注意这取决于所选模型是否支持流式，不是所有模型都能边录边出字。

### 4. 词典纠错与 AI 后处理

语音识别的老问题是专有名词：人名、产品名、缩写，模型十次有两次听错。Handy 给了一个"自定义词汇"列表，把常被听错的词和正确写法成对填进去，它会自动把发音相近的结果纠正过来。官方文档自己也说这招"非常不完美"，并且给了个更彻底的办法——后处理。

后处理是把转写结果再过一遍大模型，可以改标点、转成要点、做翻译，或者按你写的提示词做任意变形。这条功能藏在"实验性功能"开关后面，打开后侧边栏会多出 Post-Processing 一栏。支持的提供方包括 OpenAI（文档推荐 GPT-4o-mini）、Anthropic（推荐 Claude Haiku）、OpenRouter、Groq、Cerebras、Z.AI（推荐 GLM-4.5-Air）、Apple Intelligence（要求 Apple Silicon 且 macOS 26 及以上），以及任何 OpenAI 兼容的自定义端点——也就是说可以指向本机的 LM Studio（`http://localhost:1234/v1`），全程不出网。提示词里用 `${output}` 占位符代表原始转写文本。后处理有自己独立的快捷键，不按它就走纯转写，默认 macOS 是 `Option + Shift + Space`。

代价也写得很清楚：多一次推理就多一段等待；用云端提供方时断网就会失败（不过纯转写仍然可用）；本地模型方面，作者的经验是 8B 以上（如 Qwen3 8B）才比较靠谱。

### 5. 怎么把文字送进各种程序

"识别对了但贴不进去"是这类工具最常见的翻车点，Handy 在这块给了六种粘贴方式：标准剪贴板粘贴（macOS 与 Windows 默认，模拟 Cmd/Ctrl+V）、`Ctrl+Shift+V`、`Shift+Insert`、逐字符直接输入（Direct Input）、只写剪贴板不模拟按键、以及 Linux 专用的外部脚本。

每种都有明确适用对象：终端类程序（Windows Terminal、CMD、PowerShell）推荐 `Shift+Insert`，因为它们对 Ctrl+V 的处理和普通窗口不同；拦截了 Ctrl+V 的程序改用 `Ctrl+Shift+V`；完全不支持粘贴的程序只能用 Direct Input。Direct Input 有一个前提条件——它不认非美式键盘布局，AZERTY、QWERTZ 这些布局下会输出乱码，官方建议改用剪贴板方式。

配套还有几个细节：粘贴后剪贴板怎么处理（默认还原你原来的剪贴板内容，也可以选择把转写结果留在剪贴板里）；自动回车（可选 Enter、Cmd+Enter、Ctrl+Enter、Super+Enter，适合在聊天窗口里说完直接发出去）；以及实验性的 Reliable Paste，用剪贴板读取通知来判断何时还原，专门治"贴出来的是上一次复制的内容"这个老毛病。

## 二、适合哪些使用场景？

- **每天要写大量文字的人：** 日报、周报、邮件、文档初稿，说一遍比敲一遍快，错字交给模型和后处理。
- **回复消息多、又不想被输入法绑定：** 微信、飞书、Slack、客服后台，只要光标能落在输入框里，Handy 就能把文字送进去。
- **在意录音去哪了的人：** 语音识别在本地完成，官方 FAQ 明确写"唯一的网络请求是下载模型和检查更新"，不开云端后处理就不会有音频离开电脑。
- **Mac 与 Windows 混用、或者用 Linux 的人：** 三个平台都有安装包，快捷键、模型、历史记录的行为一致。
- **需要中英夹杂、或者要繁体输出的人：** Whisper 与 Breeze ASR 覆盖这类场景，字形还能统一转成简体、台湾正体或香港繁体。
- **手里已经有录音文件的人：** 用 Transcribe File 把会议录音、采访音频转成文字，不必实时守着说。

反过来，有两种情况它帮不上：想转写系统声音（视频会议、网页视频）不行，它只采麦克风；想给视频、会议做系统级实时字幕也不行，它的设计是说完一段再出文字，悬浮窗的流式预览只覆盖正在说的这一段。

## 三、优点与注意事项

**优点**

1. 免费、开源，MIT 许可，代码与发布都在 GitHub 上；作者把"无障碍工具不该被收费墙挡住"写成了项目定位。
2. 定位极窄但做透了：不抢输入法、不做聊天窗口，只负责"把说的话变成光标处的文字"，因此几乎能在任何程序里用。
3. 模型可选是这个项目最实用的设计：机器弱就挑 31MB～160MB 的小模型，追求准确率就上 Whisper Large 或 Cohere，中文、粤语、台湾华语、俄语、欧洲语言各有对应模型。
4. 隐私默认是收紧的：本地转写、云端后处理要自己手动开启，历史记录与录音文件都有自动清理开关。
5. 更新频繁、社区活跃：截至 2026-12-12，仓库 42,227 星、4,014 次 fork、约 986 次提交、贡献者 197 人（含匿名），累计 70 个版本；全部版本的安装包累计下载约 197 万次。
6. 工程细节想得多：剪贴板还原、老剪贴板内容误贴的修复方案、长音频切块、模型空闲卸载、Linux 下按合成器选输入工具，这些都是真用过才会补的东西。

**需要留意的使用前提**

1. 首次运行要给权限：macOS 需要麦克风与辅助功能（Accessibility）两项授权，缺后者就无法往别的程序里输入文字。
2. 模型要下载，最小 31MB、最大 1.8GB；官方提供手动下载地址，适合网络受限或走代理的环境，但需要自己把文件放进 `models` 目录并保证文件名不改。
3. 长录音有边界：官方 FAQ 建议单段控制在 3～5 分钟以内，更长请走 Transcribe File 的切块路径。
4. 平台差异要说清：macOS 10.15 起（取自仓库 `tauri.conf.json` 的最低系统版本）；macOS 上用蓝牙耳机麦克风录音时，系统会切到双向音频，可能暂时影响播放音质；`fn`/ Globe 键只能作为 Apple 键盘上的快捷键；Windows 无法往以管理员身份运行的程序里粘贴，需要 Handy 也以管理员身份运行；Linux 需要 `xdotool`（X11）、`wtype` 或 `dotool`（Wayland）这类工具，RPM 包要先导入发布密钥，AppImage 要求 GLIBC 2.38 以上。
5. 开源范围只覆盖代码：MIT 许可针对源码，Handy 的名称、Logo、图标等品牌资源不随代码开放，二次分发要换自己的品牌。
6. 后处理属于 Alpha 阶段的实验性功能，提供方、模型、提示词都可能变；用云端提供方意味着转写文本会发给对方。

## 四、安装方式

### macOS

从官网或 Releases 下载对应芯片的 DMG（Apple Silicon 14.7MB、Intel 14.9MB），拖进"应用程序"即可。也可以用 Homebrew 的社区维护 cask：

```bash
brew install --cask handy
```

首次启动会连要两个权限：麦克风、辅助功能。macOS 的"登录项"里显示的可能是开发者姓名"Christopher Pais"，官方 FAQ 说明这是个人开发者签名导致的显示差异，不是装错了。

### Windows

下载 `Handy_0.10.3_x64-setup.exe`（16.4MB）或 MSI 安装包；ARM 设备用 arm64 版本。也可以用 winget：

```powershell
winget install cjpais.Handy
```

官方提醒 Homebrew cask 与 winget 包都由社区维护，不由开发者维护。Windows 更新包由开发者的公司实体"YNYNG LLC"签名，这在官方 FAQ 里有说明。

### Linux

AppImage（x64 约 108MB）、deb（约 33MB）、rpm（约 88MB）三种都有。Debian / Ubuntu 建议用 APT 安装，让依赖自动补齐：

```bash
sudo apt install ./Handy_0.10.3_amd64.deb
```

Fedora / openSUSE 的 RPM 需要先导入发布密钥，否则新版 RPM 会拒绝安装未验签的包：

```bash
sudo rpm --import https://raw.githubusercontent.com/cjpais/Handy/main/handy-rpm.asc
sudo rpm -i Handy-0.10.3-1.x86_64.rpm
```

Wayland 下如果全局快捷键不生效，除了在桌面环境里自己绑 `handy --toggle-transcription`，也可以直接发信号：`pkill -USR2 -x handy`。注意 Linux 上不要再发 `SIGUSR1`，WebKitGTK 内部也用它，会导致录音幽灵触发甚至崩溃。

### 从源码构建

项目是 Tauri 2 + React + TypeScript，构建步骤与各平台依赖写在仓库的 [BUILD.md](https://github.com/cjpais/Handy/blob/main/BUILD.md) 里。官方项目地址：[github.com/cjpais/Handy](https://github.com/cjpais/Handy)。

## 五、综合评价

Handy 值得写，不是因为它功能多，而是因为它把一件小事做到底：让"说话"成为一种真正可用的输入方式。它不去抢输入法的位置，不要求你换 App，只在你按下快捷键的那几秒里接管麦克风，然后把文字放进光标。这样一个窄到不能再窄的定位，配上十几款可选模型、六种粘贴策略、剪贴板还原、长音频切块这些细节，才让它从"能演示"变成"能天天用"。

它的取舍也很清楚：一切默认本地，云端后处理必须自己手动打开；模型体积与准确率自己权衡，31MB 的小模型能跑在旧机器上，1.8GB 的大模型留给有独显的人；跨平台，但每个平台的限制都老实写在文档里，比如蓝牙麦克风、fn 键、管理员窗口、Linux 输入工具。这种"把边界讲明白"的文档风格，比任何宣传语都更让人放心。

如果你每天要打好几千字，或者手边正好有一堆录音要转成文字，它值得装上试一周——成本几乎为零，最大的一笔开销是下一次下载模型的那几百兆流量。

**一句话评价：** 一款定位极窄、默认本地、模型可换的开源语音输入工具，让"按住说话、松手出字"在 Windows、macOS、Linux 上真正变成日常操作。

---

*资料来源：*

- [Handy 官方 GitHub 仓库](https://github.com/cjpais/Handy)
- [Handy 官网](https://handy.computer)
- [Handy 官方文档](https://handy.computer/docs)
- [官方模型说明（体积、语言、加速方式）](https://handy.computer/docs/models)
- [官方 Releases 与 0.10.3 安装包](https://github.com/cjpais/Handy/releases)
- [MIT 许可原文](https://github.com/cjpais/Handy/blob/main/LICENSE)
