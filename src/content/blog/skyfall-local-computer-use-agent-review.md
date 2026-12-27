---
title: "Skyfall：在 macOS 菜单栏里用本机 AI 读屏、语音下指令的电脑助手"
description: "Skyfall 是 MIT 开源的 macOS 本机电脑操作助手：常驻菜单栏，用 Gemma 4 在 Apple 芯片上读屏并规划下一步，支持本机语音指令，默认预览、动作前先确认。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2026-12-27T08:16:29+08:00
tags: [开源软件, 效率工具, macOS, 工具]
---

![Skyfall 官方社交封面：菜单栏助手与动作确认卡片](/GitBoy/images/skyfall-local-computer-use-agent-review/01-hero.jpg)

在 Mac 上，总有一些事不值得亲手做：把桌面上的文件按日期归进文件夹、在设置里翻三级菜单改一个开关、把眼前这页上的信息读出来抄进备忘录。这些操作不复杂，却要一步步点。让电脑“听懂一句话就动手”的 AI 助手这两年不少，但多数要么把屏幕和操作上传到云端，要么只停留在演示视频里。

**Skyfall** 是一款把这件事做进 macOS 菜单栏的开源电脑操作助手（computer-use agent），由 Kamil Pyć（GitHub：PycKamil）用 Swift 编写，MIT 许可证。它常驻菜单栏，用户选定窗口后说一句或打一句需求，它先读取屏幕上的控件与文字，在本机用调优过的 Gemma 4 E2B 模型判断该点哪里、打什么字，再把“下一步动作”显示出来；默认停在预览，只有用户打开实时模式并逐 App 授权后才会真的点击和输入。

> 本文依据 Skyfall 官方 GitHub 仓库（README、CHANGELOG、LICENSE）、官网 skyfallmac.github.io、Releases 与 Homebrew Cask 元数据整理，数据核对日期为 2026-12-27。项目处于 alpha 阶段，迭代很快，功能与界面以官方仓库为准。本文属资料型评价，未在本地安装运行。

## 一、核心功能

### 1. 菜单栏里的“读屏—规划—下一步”

Skyfall 的主体是一个没有 Dock 图标的菜单栏应用：屏幕下方一条状态栏，输入需求后上方弹出动作卡片。卡片会写明它听懂了什么、准备执行哪一步、进度到哪，以及当前用的是本机模型（卡片右下角的“Local model”）。

![Skyfall 动作确认卡片：准备新建文件夹前先请求确认](/GitBoy/images/skyfall-local-computer-use-agent-review/02-ui-confirm.jpg)

以官方演示为例：用户输入“Put the Q3 receipts in a folder named Finance”，Skyfall 会把任务拆成 Understand、Find files、Create folder 等阶段；在点“New Folder”前，卡片弹出“Confirm click on New Folder?”，要用户点 Confirm 才继续。整个过程中用户随时可以按 Stop，最后一步可撤销时卡片会给出 Undo。

官方文档把这条链路画成了一张完整流程图：

![Skyfall 单次请求的完整处理流程（官方图）](/GitBoy/images/skyfall-local-computer-use-agent-review/03-how-it-works.jpg)

按 README 说明，Skyfall 一次只做一步：读取当前窗口、给出一个建议动作、执行后重新读屏、再规划下一步，直到任务完成、需要用户确认、下一步会重复或达到 20 个动作的上限。每次请求最终只有四种结局：完成（Done）、只展示（Shown）、回答或提问（Replied）、被停止（Stopped）。

### 2. 先规则后模型：能直接做的，不等 AI

Skyfall 最值得说的一点，是它并不把所有请求都丢给大模型。README 把查找控件的路径分成了四层：

![Skyfall 如何找到要点的控件：规则、模型、屏幕文字与截图定位（官方图）](/GitBoy/images/skyfall-local-computer-use-agent-review/04-click-cascade.jpg)

- **即时规则层（不调用模型）**：对请求做归一化后，匹配短语语法（close tab、new tab、reload、go back、scroll down、type "…" 等）、每个前台 App 的快捷键映射，以及“open …”对应的应用索引。像“Click Archive”这样和控件标签完全一致的请求，官方给出的耗时是 1 ms 以内。
- **路由层（一次短模型调用）**：模型在 click、press、type、scroll、open、answer、decline、ask 八条路线里打分，最高分达到 0.8 才走该路线，否则直接询问用户而不是猜。
- **执行层**：点击路线会在辅助功能（Accessibility）树里给候选控件打分，默认置信阈值 0.9，并做“打乱列表复评”与目标校验；控件不在树里时，才看截图做视觉定位。
- **兜底**：官方说明里明确写着“不确定就不点”——模型给出的把握不够，Skyfall 会反问“你指的是哪个”，而不是赌一个。

规则层负责快，模型层负责判断，边界很清楚。官方在 Apple M4 Pro 上以预览模式、30 次运行测得的中位耗时：搜索、滚动、查找栏命中都在 1 ms 以内，需要模型看截图的点击约 1,154 ms，需要生成文字回答约 2.0 秒；11 条日常请求里 10 条的第一步动作正确（另 1 条在预览模式下无法度量）。这组数字来自官方 bench 目录，口径是“请求解析完成到给出首个动作”，不是端到端完成时间。

### 3. 语音输入：在本机转写，边听边读屏

语音是 Skyfall 的另一条主要入口。它默认用 Parakeet TDT 0.6B v3（int8）加 Silero VAD 在本机转写，约 500 MB；也可以在设置里改用苹果自带的 SpeechAnalyzer，或用 0.4.0 新增的可选引擎 Qwen3-ASR（约 880 MB，支持普通话、英文和中英混说）。

![Skyfall 语音链路：从麦克风、语音检测到转写与规划（官方图）](/GitBoy/images/skyfall-local-computer-use-agent-review/05-voice-pipeline.jpg)

官方公布的语音设计有几个细节：检测到停顿约 300 ms 就断句；用户一开口就开始读屏、提前准备提示词，停顿那一刻就用当前文本开始规划，等最终文本一致再显示结果；音频不上传。官网给出的口径是“说完到给出建议动作”的中位耗时 336 ms（Apple M4 Pro）。触发方式支持一直监听、说“Hey Skyfall”后监听，或按住 ⌥Space 说话；任何 App 里都可以按 ⌃Space 打开输入框改用打字。

### 4. 默认“先给我看”：权限、确认和停止键

Skyfall 对“AI 替你操作电脑”这件事的默认态度相当保守，这也是它和不少演示型 Agent 最大的区别：

- **预览是默认模式。** README 写明：在用户自己打开实时模式之前，Skyfall 不会点击或输入任何东西；即使打开，第一次在某个 App 里动手也会询问 Allow Once、Always Allow 或 Just Show Me。
- **不可逆动作永远先问。** 请求或控件里出现 delete、submit、empty trash 这类词时，无论模型多有把握都会要求确认；确认必须来自物理鼠标点击或口头“yes”，程序发起的点击不算。
- **碰到系统弹窗就停手。** macOS 弹出密码或权限提示时，Skyfall 不会执行任何一步；目标控件被其他窗口挡住时也拒绝点击。
- **随时能喊停。** 按 Esc、卡片上的 Stop 或 ⇧⌘Esc 都能中止；用户中途动了鼠标键盘，流程会暂停，再按 Resume 接着做，用户自己完成的步骤不会重复。
- **留痕与隐私。** 每个执行过的动作都记录在本机（`~/Library/Application Support/Skyfall`）；设置里的 Privacy 可以关掉历史、限定保留时长或一键清空。

### 5. 可选进阶：把“手”借给 Claude Code 等编程助手

对已经在用 AI 编程工具的人，Skyfall 还提供了一个 MCP 扩展（默认关闭）。在 Settings › Agents 里点一下 Connect，就能把 Skyfall 接进 Claude Code、Codex 或 Cursor，让这些助手通过 look、click、type、scroll、press、drag、open、screenshot、stop 等工具读取窗口并在 App 里操作。

![编码助手通过 Skyfall 操作 macOS 应用的流程与约束（官方图）](/GitBoy/images/skyfall-local-computer-use-agent-review/06-agents.jpg)

官方对这条通道限制得很细：每个 App 首次操作要用户点 Allow，发送、删除、购买等风险步骤每次都等用户确认，系统设置、终端和密码类 App 一律禁止，Xcode、VS Code 等代码编辑器里的每一次点击和输入也都要确认。普通用户不需要管这部分；如果你的工作流里有会写代码的 Agent，它相当于在“只读屏幕”之外，给 Agent 配了一双受用户监督的手。

## 二、适合哪些使用场景？

- **每天重复的界面小操作：** 比如把下载目录里的发票文件归进指定文件夹、按名字打开某个设置页并改动一个开关、把当前页面上的待办或提醒念出来。
- **不想记快捷键或菜单路径：** 知道“要做什么”但不知道在哪个菜单，用一句话或一句话的语音让 Skyfall 找控件。
- **在意隐私：** 屏幕画面、提示词、语音转写和操作日志都留在这台 Mac 上，官方明确不调用托管模型 API、不接受非回环推理地址。
- **想先看清楚再决定：** 默认预览 + Just Show Me，适合把邮件、文档、购物这类“点错代价高”的 App 先交给它指路。
- **面向会用 AI 编程工具的人：** 想让 Claude Code、Codex、Cursor 在受控范围内操作本机 App，可用 MCP 扩展。

如果你用的不是 Apple 芯片 Mac，或者还停留在 macOS 26 及更早版本，目前装不上；如果你指望的是“一句话全自动跑完几十步、中途不打扰”，Skyfall 的确认机制反而会让你觉得慢。

## 三、优点与注意事项

**优点**

1. 本地优先做得彻底：Gemma 4 E2B 调优版在 Apple Neural Engine 上本地推理，官方设计目标直接写明“拒绝托管推理”；只有下载模型和检查更新需要联网。
2. 速度有层次：能靠规则解决的指令不经过模型；官方在 M4 Pro 上测得的搜索、滚动、查找栏命中都在 1 ms 内，视觉定位点击约 1.15 秒，并公开了测试方法与结果。
3. 安全意识强：默认预览、逐 App 授权、不可逆动作强制确认、物理点击校验、系统密码弹窗时停手、20 步上限、可撤销。
4. 安装门槛低：Homebrew Cask 一条命令完成；设置里提供简体中文界面；语音模型可跳过；也支持从源码构建。
5. 项目更新非常勤：仓库 2026-12-19 创建，截至 12-27 已有 3,077 星、231 fork；v0.1.0 到 v0.4.0 共 15 个版本集中在 12-21 至 12-25 发布。

**需要留意**

1. **系统要求很新：** 官方要求 Apple 芯片 Mac + macOS 27 或更高版本，Homebrew Cask 同样标注 arm64 与 macOS ≥ 27；README 说明它构建在 nightly 版 LiteRT-LM 及 Apple Core AI 支持上，自身也标明是 alpha 软件，提醒“可能有 bug、错误动作和破坏性变更”。
2. **首次准备不轻：** 设置向导要下载约 3.2 GB 的 Gemma 4 E2B 模型，语音模型推荐再下约 500 MB（Qwen3-ASR 约 880 MB）；首次运行有约 25 秒的设备编译；需要授予辅助功能、屏幕录制权限，语音还需要麦克风。README 还注明 macOS 27.3 起辅助功能涉及“System & App Protection Override”。
3. **中文指令还是短板：** 0.3.1 起界面支持简体中文，删除、发送等风险按钮的中文词和“停止”指令已覆盖；但 0.4.0 发布说明直言普通话语音请求目前执行得很少（连“打开 Safari”都还不行），可选的 Qwen3-ASR 解决的是“听得懂普通话/英文混说”，不等于中文请求能执行；窗口管理、部分即时命令也注明仅支持英文或其他特定语言。
4. **许可标注口径不一：** README 徽章写的是 MIT / Apache-2.0，但仓库 LICENSE 文件只有 MIT（Copyright (c) 2026 Kamil Pyć），GitHub 接口也标为 MIT，实际以 MIT 为准。
5. **能力有边界：** 依赖 App 向 macOS 暴露辅助功能信息，读不到时才看截图；Electron 与 Chromium 页面按需开启辅助功能后，README 自己说明在 Chrome 里可能让窗口管理动效不那么顺滑；单次请求最多 20 个动作，超出或遇到不确定情况会停下询问。
6. **开启 Agent 前要想清楚：** 打开 Agents 后，Agent 能读取除密码类以外的任何 App，读到的内容会发给该 Agent 自己的模型（可能是云端）；官方承认“二次意见”模型在 40 个自造步骤上对 20 个高风险步骤问了 17 个、对 20 个无害步骤误问了 2 个，并称这道护栏是防误操作，不是沙箱。
7. **项目很年轻：** 仓库创建仅 8 天，主力提交集中在一名作者；版本几乎每天更新，功能位置和模型文件都可能变动，重要操作请先在预览模式和 Just Show Me 下熟悉。

## 四、安装方式

### 方式一：Homebrew（推荐）

```sh
brew install --cask skyfall
```

Homebrew Cask 当前收录版本为 0.4.0，元数据要求 arm64、macOS 27 及以上，并启用了自动更新检查。

### 方式二：从官方 Releases 下载

打开 [Skyfall Releases](https://github.com/PycKamil/skyfall/releases)，最新版 v0.4.0（alpha，2026-12-25）提供 Skyfall-0.4.0.dmg，33.7 MB。下载后拖入 Applications 即可。

### 首次启动：模型与权限

1. **Welcome**：了解 Skyfall 是什么，以及哪些数据留在本机。
2. **Download**：下载约 3.2 GB 的 Gemma 4 E2B Core AI 模型；语音模型 Parakeet（约 500 MB）可选，跳过不影响文字输入。模型可在设置 › Models 里暂停、续传或删除。
3. **Prepare**：首次在本机编译模型（约 25 秒，之后有缓存）。
4. **Permissions**：授予辅助功能（读取界面树）、屏幕录制（截图时用），需要语音再给麦克风。屏幕录制权限只对新进程生效，授权后按提示重启一次。
5. **Try it**：对着真实屏幕试一条请求；预览模式不会真的点击。
6. **Start**：菜单栏助手开始工作。之后在任意 App 里按 ⌃Space 打字下指令，或按设置里的方式用语音。

### 方式三：从源码构建

需要 Apple 芯片 Mac、macOS 27+、Swift 6.4+（Xcode 27+），并给终端授予辅助功能和屏幕录制权限：

```sh
cd swift
swift build -c release
swift test
../scripts/build_app.sh --release
open build/Skyfall.app
```

更多构建、签名和发布流程见仓库 `docs/RELEASING.md`。

## 五、综合评价

Skyfall 抓住的是一个很实在的痛点：Mac 上大量操作不值得我们亲手去点，但又不敢把它们完全交给云端 AI。它的回答是三步：读屏走辅助功能树而不是只会看截图；能靠规则解决的绝不调用模型；每一步都先给用户看，让用户来按下确认。

这让它在体验上有取舍。速度确实快——规则命中的指令 1 毫秒内给出动作，需要模型时大多在 1 秒出头；但前提是用户接受它的“多问一句”。对愿意留在预览模式、先看它指路的人来说，这份保守是优点；对想彻底解放双手的人来说，它更像一个“手把手带路”的助手，而不是全自动流水线。

更现实的限制来自系统门槛。它要求 Apple 芯片和 macOS 27，还依赖 nightly 版推理运行时，这意味着不少人现在还没法在主力机上用；中文用户也要有心理准备——界面已经汉化，风险操作也有中文保护，但用普通话下指令目前基本走不通。MIT 开源、菜单栏原生应用、Homebrew 一条命令可装、5 天 15 个版本的迭代速度，说明它是个值得放进观察清单的早期项目。如果你正好符合系统要求，不妨先用 Homebrew 装上，在“Just Show Me”模式下试几条日常请求，再决定要不要打开实时模式。

**一句话评价：** Skyfall 把“本机读屏 + 语音下指令 + 每步先确认”做进了 macOS 菜单栏，方向清晰、边界诚实；前提是你有 Apple 芯片和 macOS 27，并愿意接受 alpha 阶段的毛刺与偏弱的中文指令。

---

*资料来源：*

- [Skyfall 官方 GitHub 仓库](https://github.com/PycKamil/skyfall)
- [Skyfall 官网](https://skyfallmac.github.io/)
- [Skyfall 官方 CHANGELOG](https://github.com/PycKamil/skyfall/blob/main/CHANGELOG.md)
- [Skyfall Releases](https://github.com/PycKamil/skyfall/releases)
- [Skyfall 使用的 MIT License](https://github.com/PycKamil/skyfall/blob/main/LICENSE)
