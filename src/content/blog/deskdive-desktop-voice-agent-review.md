---
title: "DeskDive：对着电脑说句话就能代你操作的开源桌面助手，跨平台、可接任意模型"
description: "DeskDive 是原生 Rust 编写的开源桌面控制工具，支持 Linux、macOS、Windows，可用语音或文字让任意 AI 模型替你观察屏幕、点击输入，并把急停与确认留在本地。"
pubDate: 2026-12-19T08:17:26+08:00
tags: [效率工具, 开源软件, 工具]
---

![DeskDive 悬浮条正在运行：屏幕上是 Excalidraw 画板，顶部状态条显示 Running 与 Stop 按钮](/GitBoy/images/deskdive-desktop-voice-agent-review/01-hero-hud.jpg)

让 AI 替你操作电脑，是这几天科技圈最热的话题之一：OpenAI 在 12 月 14 日（当地时间）发布 Skydive，对着 macOS 版 ChatGPT 桌面应用说句话，它就能实时看着屏幕点击、输入。但这项能力只开给 ChatGPT Pro（欧洲经济区、英国、瑞士以外）和全球的 Business Premium 用户，而且据媒体报道还要与其他 ChatGPT 功能共享用量额度。Windows、Linux 用户，或者想用便宜模型、甚至本地模型在自己机器上跑的人，只能干看着。

**DeskDive** 是 GitHub 上刚出现的开源桌面控制工具，用原生 Rust 写成，走 MIT OR Apache-2.0 双许可。官方把它定位为 OpenAI Skydive 的开源替代（仓库简介、官网标题与宣传图里都这么写）。整个程序是十几 MB 的单文件，不带 Electron 外壳，也不依赖 CUDA；核心能力是把「观察屏幕 → 想下一步 → 点鼠标敲键盘 → 检查结果」做成一条低延迟的本地链路，模型可以是你自己选的任意一家——DeepSeek、Gemini、Qwen、Anthropic、OpenAI 兼容接口，或者本机 Ollama 加 Whisper 的纯离线组合。仓库 12 月 15 日创建，到 12 月 19 日上午核对时已有 3,290 星、364 个 fork、13 位贡献者。

> 本文依据 DeskDive 官方 GitHub 仓库的 README、docs 目录文档、官网中文页、v0.3.0 发布说明与 v0.4.0 合并说明（PR #135）整理，核对日期 2026-12-19；属资料型评价，未在本机安装实测，性能数字均为官方 benchmarks 文档口径。截至核对时，Releases 页的正式版为 v0.1.0–v0.3.0 四个，v0.4.0 的代码已并入 main 并同步到 README 与官网，正式预编译包以 Releases 页当天状态为准。配图取自官方仓库 assets 与官网演示动图。

## 一、核心功能

### 1. 语音或文字说一句，它自己看屏幕动手

DeskDive 最直接的用法是独立运行。`deskdive ui` 会打开终端控制台，第一次启动时走三步向导：选界面语言（按系统语言自动识别六种）、选模型提供商（或跳过）、选执行模式与步速。之后在 `1 Live` 视图里启动常驻服务，就能开一场语音或文字会话。

语音模式接的是实时多模态模型：Gemini 4 Live（`gemini-4-live`）或 Qwen Omni Realtime（`qwen3.8-omni-flash-realtime`），配置里把 `speech` 设为 `passthrough`、`brain` 指向对应提供商，麦克风音频与周期性屏幕画面会直接流给模型。不想开麦可以用 `deskdive run --text-only --prompt "Describe the active window."`，让 `brain` 模型读目标与当前截图、决定下一步，再由本地执行层去点、去敲、去核对。官方演示里，它在 Linux X11 上驱动 Chrome 操作 Excalidraw 画板，顶部的悬浮条会实时显示 Running、Stop 等状态。

### 2. 一条命令，把桌面接入 Claude Code、Codex、Cursor、OpenCode

第二个用法是给编程助手当「眼睛和手」。执行 `deskdive connect claude-code`（也支持 `codex`、`opencode`、`cursor`），它只在自己对应的宿主配置里写入一条 `deskdive mcp` 的 stdio 项，不改动你已有的模型提供商和环境变量；`deskdive disconnect` 可以撤销。之后 Agent 可以通过 MCP 调用六个工具：

- `desktop_observe`：抓一张不含 HUD 的截图，返回显示器和几何信息；
- `desktop_act`：提交一次指针、键盘或等待动作，带 `envelope` 防止坐标过期，危险动作会停在 Confirm；
- `overlay_annotate`：在屏幕上画临时的圆圈、方框、箭头、文字标注，点击可穿透，或者传空列表清除；
- `session_status`、`session_resume`、`session_stop`：查看状态、恢复、立即停止。

`deskdive mcp --print-config` 会打印标准的 `mcpServers` 配置片段，手动贴进 Claude Code 的 `.mcp.json`、Cursor 的 `.cursor/mcp.json` 或 Codex 的 `~/.codex/config.toml` 也可以；`--headless` 能在不显示悬浮条的情况下保留全部桌面工具。官方还提供了 `skills/deskdive/SKILL.md`，把一段安装指令贴给 Agent 就能自动装好并注册，或者用 `npx skills add lymvista/DeskDive` 直接装技能。

### 3. 安全闸门：实体键鼠接管、急停与本地确认

让 AI 碰鼠标键盘，最怕它乱点。DeskDive 把安全机制放在模型之外、本地进程之内，官方文档写明了四条：

- **物理接管**：鼠标移动超过死区或按下任意键，自动化立即暂停并释放按住的键鼠状态；官方在 Apple M4 上实测五类场景的让权延迟为 5.57–10.63 ms p50；
- **急停**：双击 `Escape` 或点击悬浮条 `Stop` 立刻结束会话，X11 实测 Stop 响应 10.74 ms、Cancel 响应 15.89 ms（1440×900、284 帧）；
- **本地确认**：涉及删除、发送等高风险动作会停在 `Reviewing` 状态，等人亲手点击本地的 `Confirm` 按钮，MCP 调用与合成输入无法代点或绕过；在无法验证物理输入来源的原生 Wayland 合成器上，确认卡直接返回 `Unavailable`；
- **抓帧排除**：截图时排除自家的悬浮窗，视觉模型不会在画面里看到 HUD 本身。

![官方演示动图截帧：准备点击 Excalidraw 的「Reset the canvas」时，悬浮条弹出 Confirm action? 卡片，提供 Confirm、Cancel、Stop 三个按钮](/GitBoy/images/deskdive-desktop-voice-agent-review/02-confirm-gate.jpg)

控制粒度上，`execution_mode` 有 `standard`（常规动作直接执行、高风险暂停）、`confirm_all`（每一步都要确认）、`dry_run`（只规划不操作）三档；`pacing` 的 `calm` 模式在点击前加 300 ms 守卫，指针漂移超过阈值（2x macOS M4 上实测 3 px）就取消这次点击。数据边界也写得很清楚：`doctor`、`self-check`、`bench` 只做本机检查（`doctor` 仅对已配置的模型端点做连通探测）；本地 Ollama 加 Whisper 组合不上传任何画面与音频；回合制 API 只发送不含 HUD 的截图与文本指令；实时语音模式才会持续上传麦克风音频与周期性画面。

### 4. 五个模型角色：只配一个也能跑，也能全本地离线

DeskDive 把模型拆成五个可独立替换的角色，写在 `~/.config/deskdive/deskdive.toml`（`version = 1`）里：`speech` 负责语音转写或实时转发，默认 `disabled`；`brain` 读目标和截图、规划下一步，是独立运行时唯一必填的角色；`decide` 做快速风险与可达性判断，默认走内置的本地规则；`motor` 把目标变成指针坐标，默认 `direct` 直接坐标；`verify` 校验动作后屏幕是否变化，默认 `os` 用系统谓词即时判断。默认的 `direct` 与 `os` 不需要 CUDA，CPU、Apple Silicon、AMD、Intel 核显都能跑。

同一个提供商可以给多个角色复用，并按角色覆盖模型，例如官方示例里 `brain` 用 `deepseek-chat`、`verify` 用 `deepseek-reasoner`。此外还支持 Anthropic、Gemini HTTP、OpenAI 兼容接口、Ollama 本地模型、本地或局域网 Whisper（`openai-transcribe`，兼容 whisper.cpp、faster-whisper、LocalAI，回环地址默认免密钥）。想压榨延迟可以挂可选的本地 GPU Worker：官方基准里 `Dexter-1-0.8B` 在 RTX 4090 上配对缓存后单步指针耗时 24.83 ms（冷启动 40.97 ms，显存约 3,082 MiB），`VLX-Decide-1.0-2B` 在 46 例决策集上答对 38/46，另一组 12 项判定检查耗时 403.71 ms p50、显存约 5,700 MiB。

![官方终端控制台 Models 视图截图：左侧列出提供商与五个角色，右侧显示接入点、模型与密钥状态，图中为尚未填写 API Key 时的界面](/GitBoy/images/deskdive-desktop-voice-agent-review/03-tui-models.jpg)

v0.4.0 有两个口径变化要留意：通用类型（`openai-compat`、`anthropic`、`ollama` 等）必须显式写 `model`，不再带入旧默认模型 ID，漏写会直接返回配置错误；从 v0.3 升级的 `[profiles.*]` 配置仍能自动加载，也可以先用 `deskdive config migrate` 预览差异、再用 `deskdive config migrate --apply` 备份后迁移。密钥建议用 `printf '%s\n' "$DEEPSEEK_API_KEY" | deskdive credential set work` 从标准输入写入 `~/.config/deskdive/env`（权限 0600），不出现在命令行参数里。

### 5. 四套桌面后端、终端控制台和 18 个命令行

v0.4.0 把代码分成清晰四层：入口（终端控制台、CLI、MCP、本地 ACP、原生 HUD 与托盘）、单写常驻服务与本地安全闸门、五角色推理路由、四套统一的桌面后端。四套后端分别是 Linux X11（MIT-SHM 抓屏、XTest 输入、XI2）、Linux Wayland（KDE 的 ScreenShot2、Sway 的 grim、GNOME 的 xdg-desktop-portal ScreenCast，以及 wlr-layer-shell 悬浮层）、macOS（macOS 14 及以上用 ScreenCaptureKit，更老版本回退 Quartz，配合 CGEvent 与 AppKit、NSStatusBar 菜单栏图标）和 Windows（Win32、支持 100% 与 150% DPI 的分层 HUD、任务栏重启后的托盘恢复）。

![官方 v0.4 架构图：入口层、单写常驻服务与安全闸门、五角色推理路由、四套桌面后端](/GitBoy/images/deskdive-desktop-voice-agent-review/04-four-layers.jpg)

v0.4.0 起 Linux 的两个发行包（x86_64 与 aarch64）已经内置 `--features wayland`，构建基线为 GLIBC 2.39（Ubuntu 24.04）；KDE Plasma 用户先跑一次 `deskdive register` 给 ScreenShot2 授权。终端控制台 `deskdive ui` 有四个视图：`Live`（服务状态与最近一次运行）、`Models`（提供商与五角色管理、测试连通性）、`Activity`（最近 7 天记录与用量费用估算）、`System`（语言、HUD 风格与位置、执行模式、记忆浏览器、诊断）。它支持 6 种界面语言（en、zh-cn、ja、ko、es、pt-br），首次向导会自动识别系统语言和本机已装的 ACP 命令行工具（`codex-acp`、`claude-agent-acp`、`qwen`、`gemini`、`qodercli`），选一个就能通过 `deskdive uplink` 派发任务，权限请求会回到原生桌面确认卡片。

命令行一共 18 个子命令，全部支持 `--json`，覆盖 `ui`、`run`、`daemon`、`session`、`config`、`provider`、`credential`、`connect`、`disconnect`、`mcp`、`uplink`、`memory`、`self-check`、`doctor`、`usage`、`history`、`bench`、`register`。官方 benchmarks 文档记录的 v0.4.0 二进制体积是：Linux x86_64 18.1 MiB、macOS Apple Silicon 13.4 MiB、Windows x64 14.8 MiB。

## 二、适合哪些使用场景？

- **想在 Windows 或 Linux 上用「语音操控电脑」：** 这条能力目前只在 macOS 版 ChatGPT 桌面端提供，DeskDive 把三套桌面系统都补上了，还带 X11 与 Wayland。
- **不想再付一份订阅、或想换便宜模型：** 程序本身免费，推理成本只取决于你选的模型：DeepSeek、Qwen、Gemini 按量计费，本地 Ollama 零费用。
- **屏幕内容敏感、要求离线：** 本地 Ollama 加本地 Whisper 组合下，画面与音频都不出本机，适合处理财务、病历、内部文档等窗口。
- **让编程 Agent 操作真实桌面：** 通过 `deskdive connect` 把桌面交给 Claude Code、Codex、OpenCode 或 Cursor，做界面复现、跨软件填表、点按钮验证。
- **想给自己留一道保险：** 需要 AI 帮你批量点东西，又不想它在你没注意时乱点乱删，可以靠物理接管、本地 Confirm 和 `confirm_all`、`dry_run` 控制。
- **做自动化脚本：** 想从命令行或脚本里截屏、点击、标注，18 个带 `--json` 的子命令可以直接用。

如果你平时只是把 AI 当问答工具，不需要它替你操作屏幕，普通对话应用就够了，不必多装一个桌面控制程序。另外项目还在 0.x 阶段，期待开箱即用、不愿折腾配置的人不妨等版本稳定后再上手。

## 三、优点与注意事项

**优点**

1. 开源免费：MIT OR Apache-2.0 双许可，没有账号、订阅与用量额度，本地模型下使用成本为零。
2. 原生小体积：Rust 单文件约 14–18 MB，不带 Electron 外壳，不依赖 CUDA，默认配置在纯 CPU 和 Apple Silicon 上都能跑。
3. 模型自由：五角色可独立替换，支持 DeepSeek、Gemini 4 Live、Qwen Omni Realtime、Anthropic、OpenAI 兼容接口、Ollama 与本地 Whisper，还留了本地 GPU Worker 的扩展位。
4. 安全机制做得实：实体键鼠接管、双击 Esc 或 Stop 急停、本地 Confirm 不可被 MCP 绕过、HUD 不入帧、三档执行模式与 300 ms 守卫，都写入文档并附有量化数据。
5. 接入方式多：独立语音或文字会话、MCP 给编程助手、18 个 `--json` 命令行、本地 ACP 四条路都通。
6. 起步快、文档全：建仓四天拿到 3,290 星，四个发行版的应用包累计下载 20,943 次（其中 v0.3.0 占 13,229 次，GitHub 统计）；README 提供中英日韩西葡六语，docs 里逐项列了平台边界、测试用例与尚未覆盖的环境。

**注意事项**

1. 项目非常新：12 月 15 日建仓，四天内从 v0.1.0 一路迭代到 v0.4.0（Releases 页已发布四个版本，v0.4.0 刚并入 main），接口与配置格式仍在快速调整（v0.4.0 把配置升到 `version = 1`，提供 `deskdive config migrate` 迁移命令）。
2. 版本以 Releases 页为准：截至 2026-12-19 上午核对，Releases 页正式版只到 v0.3.0（12 月 17 日），v0.4.0 的代码刚并入 main；文中描述的终端控制台、`deskdive connect`、内置 Wayland 的发行包等属于 v0.4.0 口径，实际能装到哪一版请看当天的 Releases。
3. 首次运行要过系统权限：macOS 要授予「录屏」和「辅助功能」，下载的二进制尚未公证，需要按文档执行 `xattr -d com.apple.quarantine` 或在隐私与安全性里放行；Windows 二进制未做 Authenticode 签名，可能触发 SmartScreen，官方建议先核对 `SHA256SUMS`；Linux x86_64 构建基线是 GLIBC 2.39（Ubuntu 24.04），老发行版需要 Rust 1.89+ 源码编译。
4. 平台边界官方文档写得很直白：原生 Wayland 无法验证物理输入来源时，确认卡返回 `Unavailable`，要完整体验本地确认可加 `--session x11` 走 XWayland；GNOME 不支持 wlr-layer-shell，悬浮层不可用；Hyprland 尚未在真实 GPU 上验证；Windows 同时多屏混合 DPI 计划在 v0.4.x；物理 USB HID 延迟未在 macOS 与 Windows 实测。
5. 通用模型提供商（`openai-compat`、`anthropic`、`ollama` 等）在 v0.4.0 起必须显式填写 `model`，否则报配置错误；从 v0.3 升级需要跑一次迁移并补齐字段。
6. 性能数字来自官方 benchmarks 文档：多数是特定机器（i9-14900KF 加 RTX 4090 的 Ubuntu Kylin、Apple M4 的 macOS 27.3、虚拟 KWin 等）的 p50 值，实际延迟还取决于网络、模型与机器配置。
7. 实时语音模式（Gemini 4 Live、Qwen Omni Realtime）会在会话期间持续上传麦克风音频与周期性画面；介意的话用本地 Ollama 加 Whisper 组合。

## 四、安装方式

官方给了三条路径：一键脚本、源码编译，或者让编程助手代装。安装脚本默认拉取最新正式版，可用 `DESKDIVE_VERSION` 指定版本，装到 `~/.local/bin`（可用 `DESKDIVE_INSTALL_DIR` 修改），下载后先核对 `SHA256SUMS` 再安装。

### Linux 与 macOS（一键脚本）

```sh
curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh
```

脚本按 `uname` 识别 Linux x86_64/aarch64 与 macOS Intel/Apple Silicon，下载对应的 `tar.gz`，校验 SHA-256 后解出单个可执行文件；只有该平台没有发行资产且本机装了 Cargo 时才回退源码编译。

### Windows（PowerShell）

```powershell
irm https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1 | iex
```

脚本会下载 `deskdive-x86_64-pc-windows-msvc.zip`，核对 SHA-256 后把 `deskdive.exe` 装到 `%LOCALAPPDATA%\DeskDive\bin`，并在该目录不在 PATH 里时给出提示命令。也可以到 [Releases 页面](https://github.com/lymvista/DeskDive/releases) 手动下载同一个压缩包（v0.3.0 约 5.5 MB），与 `SHA256SUMS` 核对后解压即用。

### 从源码编译（Rust 1.89+）

```sh
cargo install --locked --git https://github.com/lymvista/DeskDive

# Linux 需要 Wayland 支持时显式开启特性
cargo install --locked --features wayland --git https://github.com/lymvista/DeskDive
```

### 让编程助手代装

把下面这段话贴给 Claude Code、Codex、OpenCode 或 Cursor，也可以先 `npx skills add lymvista/DeskDive` 安装技能：

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive doctor --json`, and register it with `deskdive connect <claude-code|codex|opencode|cursor>` without changing existing providers or environment variables.
```

### 首次运行与自检

不配置任何 API Key 也能先检查本机环境、打印 MCP 配置和跑本地抓屏基准：

```sh
deskdive doctor --json
deskdive mcp --print-config
deskdive bench --output runs/local --json
```

macOS 需先清除隔离属性并授予「录屏」与「辅助功能」权限，改完权限后重启终端或宿主程序；KDE Plasma 先执行一次 `deskdive register`。配置模型时可把密钥经标准输入写入本地凭据库，再打开终端控制台：

```sh
printf '%s\n' "$DEEPSEEK_API_KEY" | deskdive credential set work
deskdive ui
```

配置文件位于 `~/.config/deskdive/deskdive.toml`，完整示例见仓库里的 `deskdive.example.toml`。

官方项目地址：[github.com/lymvista/DeskDive](https://github.com/lymvista/DeskDive)，中文官网：[lymvista.github.io/DeskDive/zh](https://lymvista.github.io/DeskDive/zh/)。

## 五、综合评价

12 月的桌面操作层很热闹：OpenAI 用 Skydive 展示了大模型实时看屏幕、听语音、动鼠标能做到什么程度，但入口是闭源的 macOS ChatGPT 客户端，门槛是 Pro 或 Business Premium 订阅。DeskDive 给出的是一条开源替代路线——把桌面抓帧、键鼠执行和安全闸门留在本地原生 Rust 进程里，模型只负责「看和想」，平台也从 macOS 扩展到 Linux 与 Windows。

![官方汇总图：DeskDive 与 OpenAI Skydive 的定位差异及实测数字，对比信息截至 2026 年 12 月（官方口径）](/GitBoy/images/deskdive-desktop-voice-agent-review/05-compared-benchmarks.jpg)

它的说服力主要来自三点。一是定位清楚：十几 MB 的单文件、默认零 CUDA、纯本地或自带 Key，对没有订阅、用 Windows 或 Linux、或者想接国产与本地模型的人，这是目前少有的现成选择。二是安全设计没有敷衍：物理接管、急停、本地确认、HUD 不入帧、三档执行模式与 300 ms 守卫，每一条都能在文档里找到对应的实现说明和测量数据。三是接入面铺得开：TUI、18 个 `--json` 命令行、MCP、本地 ACP，既能自己语音操控，也能给现有编程 Agent 当桌面手脚。

也要客观：它才四天大，0.x 版本迭代极快，Releases 页与 main 分支之间存在短暂的版本差，配置格式在 v0.4.0 刚做过一次升级；不少平台边界（原生 Wayland 的确认卡、GNOME 悬浮层、Hyprland、Windows 混合 DPI 多屏）官方还标着未完成或未验证。把它当成一个方向很正、工程质量超出「四天新项目」预期的早期工具，先按文档在非关键任务上试用，是更稳妥的用法。

**一句话评价：** 一款定位精准、安全边界清晰的开源桌面控制工具，让任何模型在 Linux、macOS、Windows 上替你「看屏动手」，适合想尝鲜语音操控桌面又不想被订阅和平台绑住的人。

---

*资料来源：*

- [DeskDive 官方 GitHub 仓库](https://github.com/lymvista/DeskDive)
- [DeskDive 官网中文页](https://lymvista.github.io/DeskDive/zh/)
- [官方基准与平台边界文档 docs/benchmarks.md](https://github.com/lymvista/DeskDive/blob/main/docs/benchmarks.md)
- [DeskDive Releases 版本列表](https://github.com/lymvista/DeskDive/releases)
- [OpenAI 官方发布说明：Meet Skydive](https://openai.com/index/meet-skydive/)
