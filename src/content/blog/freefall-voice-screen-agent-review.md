---
title: "Freefall：对着 Mac 说句话，让屏幕上的操作自己完成"
description: "开源免费的 macOS 语音加屏幕智能体 Freefall：说一句话让它看屏幕、点按钮、打字，四种模式、模型任选，附功能、场景与安装方式评价。"
pubDate: 2026-12-16T10:26:57+08:00
tags: [开源软件, 效率工具, macOS, 工具]
---

![Freefall：说一句话，屏幕上的光标飞向目标位置并完成点击](/GitBoy/images/freefall-voice-screen-agent-review/01-freefall-hero.jpg)

在通讯录里查一个人、在设置里翻某个开关、按固定顺序点几层菜单——这类操作不难，但每一下都得自己动手。语音助手能听懂话，却只会回答；普通的宏脚本又写死步骤，界面一变就失效。要是能让电脑自己看着屏幕，你说一句它就把该点的点了，很多零碎操作就能省下来。

**Freefall 是一款运行在 macOS 菜单栏里的语音加屏幕 AI 智能体。** 你按住快捷键说一句要做什么，它读取当前屏幕和你的语音，规划出点击、输入、按键的命令并逐行执行；App 默认在后台替你操作、鼠标指针不动，遇到发送、删除、支付、输入密码前先征求确认，按两次 Esc 随时停下。它采用 MIT 许可证开源，可以接入任意模型——从 OpenAI、Anthropic、Gemini、OpenRouter 到跑在自己电脑上的本地模型。

> 本文依据 Freefall 官方 GitHub 仓库 README（2026-12-16 读取）、v0.2.0 发布说明、LICENSE 与 SECURITY.md 整理，属于资料型使用评价，未在实机上逐项测试；具体功能与行为以官方仓库和发布版本为准。

## 一、核心功能

### 1. 按住快捷键说话，屏幕上的操作自动完成

Freefall 的入口常驻菜单栏：默认按住 ⌃Space 就能说话，说完松开即开始工作（使用多个键盘布局的 Mac 默认改为 ⌃⇧Space，因为系统在这个组合上切换输入法）；也可以在弹窗的输入框里直接打字。语音在说话过程中就会被转写，并判断这句请求是否说完，一说完整便立即开工；界面语言可以设置，比如 `--stt-language zh` 或 `es`，模型据此理解你的话，而命令本身保持英文。

屏幕角落有一个小小的「伙伴」图标，用七种状态告诉你它此刻在做什么：待命时跟着光标、聆听时显示随声音起伏的圆环、思考、工作时飞到目标位置、暂停、出错、完成。点开菜单栏弹窗能看到当前任务的每一步和耗时，例如「听到 search for Jev 0.9 秒、点击搜索框 1.1 秒、输入 Jev 0.8 秒、准备按 Search」，旁边有停止按钮。

![Freefall 菜单栏弹窗：语音输入框、模式切换与任务步骤列表](/GitBoy/images/freefall-voice-screen-agent-review/03-freefall-menubar-popover.jpg)

语音回复（Speak replies）默认关闭，回答以屏幕文字呈现；打开后每段回复会由本机语音朗读，不需要密钥和网络。除快捷键外，也可以用命令行使用麦克风、读取 WAV 文件，或直接输入文字指令。

### 2. 四种模式：从「只看不做」到「真的动手」

同一条指令可以按四种不同权限执行，切换只在弹窗里点一下：

- **Dry-run（演练）**：规划出要执行的操作并在屏幕上显示出来，不注入任何输入。
- **Background（后台，App 默认）**：在目标应用内通过辅助功能（Accessibility）按按钮、聚焦输入框、插入文字，鼠标指针全程不动，你可以继续在别的窗口工作。
- **Drive（驾驶）**：像人一样真正使用鼠标和键盘，需要在设置里显式允许；你一碰鼠标或键盘就由你接管，按住的键会被释放。
- **Guide（引导）**：只回答「这个怎么做」，让伙伴飞到对应位置并贴标签、画圈或画箭头，从不点击或输入——此模式下应用会拒绝一切操作命令。

![Freefall 的三种操作模式：Dry-run 只显示计划，Background 指针不动，Drive 使用真实鼠标](/GitBoy/images/freefall-voice-screen-agent-review/04-freefall-modes.jpg)

所有模式共用同一道安全闸门和同一种停止方式：1 秒内连按两次 Esc，一切立刻停止；在 Drive 和 Dry-run 模式下，动一下鼠标或键盘就会中断当前命令。

### 3. 屏幕与语音同时流入，命令行逐条边写边执行

Freefall 的工作流程在官方说明里画得很清楚：屏幕流（ScreenCaptureKit 采集，只发送发生变化的帧，降采样并带时间戳，支持 Retina 和多显示器）与语音一起送进规划模型，规划模型每行输出一条命令——`click`、`type`、`press`、`drag`、`scroll`、`open`、`wait`、`done` 等，每写完一行就立刻通过安全闸门交给执行器，不必等整段计划生成完。

与此同时，一个专门的快速决策模型负责回答「这句话是对我说的吗」「这步完成了吗」「这步有风险吗」「计划是否过时」这类是非题，让规划模型专心规划。决策后端可以用 OpenAI 的 Decisions API、任意提供方的结构化输出、TypeSafe，或跑在本机 vLLM 上的 Nemotron；没有配置密钥时，也会退回本机离线启发式规则。

![Freefall 工作流程图：屏幕流与语音输入，规划模型逐行输出命令，经安全闸门到执行器](/GitBoy/images/freefall-voice-screen-agent-review/02-freefall-how-it-works.jpg)

### 4. 常用口语指令不用等模型，毫秒级执行

对「往下滚一点」「下一个标签页」「放大」「按 command+T」「点击」「输入 hello」「打开 Safari」这类高频操作，Freefall 会先匹配内置的即时命令，跳过模型直接执行，官方说明是大约 1 毫秒完成，不调用模型、不需要密钥，但照样经过同一道安全闸门和当前模式。

它还支持一些顺手的小语句：说「open example.com」会自动补上 `https://` 并用默认浏览器打开；说「open mailto:…」会在默认邮件应用里起草一封邮件（支持主题和正文）；滚动之后 15 秒内说「again」或「a little more」，会重复刚才的滚动或只滚一半。其余没匹配上的请求才交给模型处理。

### 5. 安全闸门与隐私边界：先说清楚，再动手

Freefall 只在「做了就收不回来」的动作前询问：发送消息或邮件、删除、购买支付、输入凭据；其他操作直接执行。设置里的 Safety 页可以调整这些确认项，被判为高风险的步骤还会出现带倒计时的确认条，附「取消」和「立即执行」两个按钮，伙伴图标停在目标按钮旁边等你拍板。

![Freefall 确认条：Press Search 在 30 秒内确认，可取消或立即执行](/GitBoy/images/freefall-voice-screen-agent-review/05-freefall-confirm-pill.jpg)

隐私方面，官方 README 专门列了一节「什么会离开你的电脑」：首次连接前会有一段说明，告诉你屏幕、声音和正在使用的应用的文字会发给所选提供方，确认一次；连接期间菜单栏会显示当前数据去向。开启 Private 模式后，只采集你指定的那个应用的窗口，其余画面涂黑，辅助功能读取也只限该应用；密码框和安全输入框的值在任何模式下都不会被读取或发送。Freefall 不含遥测，计时日志只留在本机的 `runs/` 目录；App 里输入的密钥存在登录钥匙串，只作为环境变量交给本机运行的 brain 进程，不写入文件或日志，报错里回显的密钥也会被抹掉。

语音识别也可以留在本机：官方列出四种可下载的本地语音模型——`parakeet:v3`（670 MB，25 种欧洲语言）、`canary:180m-flash`（580 MB，英、法、德、西）、`whisper:small`（250 MB，99 种语言）和 `whisper:turbo`（1.1 GB，99 种语言，在 Intel Mac 上较慢）。这些模型从 Hugging Face 指定版本下载并做 SHA-256 校验，装好后转写离线进行；此外 `--stt whisper-local` 还能把语音发给你自己在 `127.0.0.1` 上启动的 Whisper 服务器。

Live 模式（预览）更进一步：保持一个实时多模态模型在线，持续听你说话、看屏幕变化（说话时约每秒一帧），在对话中用工具执行操作，并提供 Private 模式只采集单个应用。此外，`freefall mcp` 可以把同一套能力以 MCP 服务开放给 Claude Code、Codex、Cursor 等智能体工具，HTTP 方式只绑定 `127.0.0.1` 并要求令牌。

## 二、适合哪些使用场景？

- **重复、步骤固定的电脑操作：** 在通讯录里查人、在设置里翻开关、按固定顺序点几层菜单，说一句让它跑完。
- **双手不方便放在键鼠上：** 接着电话、开会或手里拿着东西时，按住快捷键说一句就能完成操作。
- **想先看再动手：** 用 Dry-run 预演一遍步骤，确认没问题再切到 Background 或 Drive。
- **教别人用电脑或演示操作：** Guide 模式只讲解、画圈指路，不会误点。
- **想自己指定模型：** 用 OpenRouter、OpenAI、Anthropic、Gemini 的密钥，或用 Ollama、LM Studio、vLLM 让数据不出本机；也可以用已登录的 ChatGPT 套餐，经 Codex CLI 调用而无需 API 密钥。
- **已经在用 AI 编程工具的人：** 通过 `freefall mcp` 让这些工具也能「看屏幕、点鼠标」。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可证；仓库 2026-12-15 创建，截至 2026-12-16 已有 7,605 颗星，最新版本 v0.2.0 于 2026-12-15 发布。
2. 模型不绑定：规划模型、决策模型、语音识别都可以换成云端或本地实现，也可以直接用 ChatGPT 套餐。
3. 安全设计写进了默认值：App 默认在后台工作、鼠标不动，命令行默认只演练，只在发送、删除、支付和凭据前确认，Esc 两次随时停止，密码框不读不传。
4. 面向普通用户：macOS 安装包里包含 App 和运行所需的全部组件，不需要 Python 或命令行工具；引导过程有 6 步，可以先选免密钥的 Demo 模型离线体验。
5. 体验细节到位：即时命令约 1 毫秒响应，命令逐行流式执行，伙伴图标实时显示状态，任务步骤和耗时在弹窗里一目了然。

![Freefall 引导第 4 步：选择模型提供方，密钥保存到登录钥匙串](/GitBoy/images/freefall-voice-screen-agent-review/06-freefall-onboarding-model.jpg)

**需要留意**

1. 系统要求为 macOS 14 或更高，Releases 提供的 DMG 面向 Apple silicon。
2. 安装包目前尚未使用 Apple Developer ID 签名，首次打开会被 macOS 拦截，需要到「系统设置 > 隐私与安全性」点「仍要打开」；官方路线图已把签名与公证列为待办。
3. Windows（MSI）和 Linux（AppImage，支持 X11 与 Wayland）目前是预览版，官方说明仍需更多真机测试。
4. 使用云端模型需要自备各家 API 密钥（或使用已登录的 ChatGPT 套餐）；若希望数据完全不离开本机，需要自行部署本地模型。
5. 需要授予屏幕录制、辅助功能、麦克风权限，必要时还要输入监控；官方说明在授权后需退出并重新打开 App 才会生效。
6. Live 模式是预览功能，官方说明真实模型上的结果仍在测量中，OpenAI Realtime 后端尚未对真实 API 运行过。
7. 项目发布仅一天，官方在 FAQ 中写明 Windows 与 Linux 支持「仍有粗糙之处」，功能与文档以仓库最新版本为准。

## 四、安装方式

### 下载 macOS 安装包

在 Releases 页面下载 `Freefall-macOS.dmg`（约 144 MB，内含 App 与运行组件，要求 macOS 14 及以上、Apple silicon）。把 Freefall 拖进「应用程序」后打开一次，按提示到「系统设置 > 隐私与安全性」点「仍要打开」，之后即可正常启动。

### 一行命令安装

```bash
curl -fsSL https://freefall.run/install.sh | sh
```

按发布说明，这条命令会先比对发布包的 SHA-256，再执行安装，不需要 sudo，并跳过首次打开的手动放行步骤。

### 使用 Homebrew

```bash
brew install --cask walidboulanouar/freefall/freefall
```

### 从源码构建

需要安装 Command Line Tools（`xcode-select --install`）和 Python 3.11 或更高版本（或 uv），不需要完整 Xcode：

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

### 首次配置

引导共 6 步：逐项授予屏幕录制、辅助功能、麦克风权限（必要时还有输入监控），选择模型提供方并粘贴密钥（存入登录钥匙串），或选择 Demo 脚本模型先免密钥体验，最后做一次 Dry-run 演练——它会在你的真实屏幕上规划步骤并显示落点，但不会点击任何东西。

### 命令行与自检

安装后可以用 `freefall doctor` 检查权限、配置和模型是否可用；也可以脱离 App 在终端里运行：

```bash
freefall run --dry-run --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

确认演练结果无误后，把 `--dry-run` 换成 `--live` 并再次确认即可开始实际操作；`--voice` 使用麦克风，`--voice-file` 读取 WAV 文件，`freefall replay runs/` 查看上次运行各阶段耗时。

官方项目地址：[github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)

## 五、综合评价

Freefall 做的事说起来很简单：看着你的屏幕，听懂你说的话，然后替你把点击、输入、按键完成。但它把「语音理解、屏幕观察、动作执行」这三件事串成了一个常驻菜单栏的小工具，而且默认权限收得很紧——App 默认在后台工作、不动你的鼠标，命令行默认只演练，发送、删除、支付前先问一句，Esc 两次随时停下。对没有程序背景的普通用户来说，这套默认值比多出十个功能更重要，因为它让人敢把第一次尝试交给它。

它对「选择权」的处理也值得肯定：规划、决策、语音识别每一环都可以换成不同的模型，云端的大模型、自己的 API 密钥、本机跑的 Ollama 或 Whisper 都行，甚至连语音回复都能在本机离线合成。数据去了哪里、频率如何，README 里有一节写得清清楚楚；想彻底不出本机，就换本地模型或开启 Private 模式。

项目 2026-12-15 才创建，第二天就积累了七千多颗星和上千次 fork，社区反馈与迭代速度很快，v0.2.0 也已经把 Windows 和 Linux 预览版放进了发布页。如果你用 Mac，又想切实体验一下「对电脑说句话，它自己操作」是什么感觉，Freefall 是当前门槛最低的一批选择之一。

**一句话评价：** Freefall 把「你说话、它点击」做成一个装在菜单栏里的开源 Mac 小工具，模型任选、默认保守、上手简单，是普通人尝鲜电脑智能体最直接的一扇门。

---

*资料来源：*

- [Freefall 官方 GitHub 仓库](https://github.com/walidboulanouar/freefall)
- [Freefall 官方网站](https://freefall.run)
- [Freefall Releases 与 v0.2.0 发布说明](https://github.com/walidboulanouar/freefall/releases)
- [Freefall 许可证（MIT）](https://github.com/walidboulanouar/freefall/blob/main/LICENSE)
- [Freefall 安全说明 SECURITY.md](https://github.com/walidboulanouar/freefall/blob/main/SECURITY.md)
