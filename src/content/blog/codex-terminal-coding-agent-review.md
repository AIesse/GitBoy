---
title: "Codex CLI：在终端里直接读代码、改代码、跑命令的开源编程 agent"
description: "Codex CLI 是 OpenAI 开源的终端编程 agent，可在本地仓库检查文件、编辑代码、运行命令，并支持 /review 审查、codex exec 自动化、MCP 与云端任务。本文依据官方文档与发布说明整理功能、场景与安装方式。"
pubDate: 2026-12-04T11:03:35+08:00
tags: [开源软件, 工具, 效率工具]
---

![Codex CLI 界面：修改代码、运行测试，并排展示基准结果](/GitBoy/images/codex-terminal-coding-agent-review/01-codex-cli-splash.jpg)

写代码的时候，真正耗掉注意力的往往不是"怎么实现"，而是在几个窗口之间来回搬东西：终端里跑一下测试，切到编辑器改两行，回到终端看报错，再去浏览器查一下文档，最后还得自己核对这次到底改了哪些文件。任务越碎，切换越频繁，思路被打断得越厉害。如果有一个助手能直接待在终端里，看懂当前仓库、动手改文件、顺手把命令跑完，再把改动摊开给你看，这条来回折腾的链路就能短很多。

**Codex CLI** 就是这样一个在终端里运行的轻量级编程 agent。它由 OpenAI 开源，仓库描述写得很直白："Lightweight coding agent that runs in your terminal"；README 也说它是"a coding agent from OpenAI that runs locally on your computer"。它的工作方式不是另起一个聊天窗口给你讲思路，而是进入你的项目目录，检查文件、编辑代码、调用机器上已经装好的工具，把结果留在同一个终端会话里。

> 本文依据 openai/codex 官方 GitHub 仓库的 README、docs/install.md、官方 Codex CLI 文档页，以及 2026-12-04 发布的最新稳定版发布说明整理，属于资料型使用评价，并未对每一项功能做实机测试。文中功能状态、安装命令与系统要求均以官方仓库和官方文档为准；界面截图来自仓库 README，另两张示意图依据官方文档内容绘制。

## 一、核心功能

### 1. 在终端里完成"读—改—跑"的完整闭环

官方 CLI 文档把 Codex CLI 的定位概括为一句话：Inspect, edit, and run code from your terminal。也就是说，检查代码、做出修改、运行命令这三件事被收在同一个循环里。文档写明，可以在仓库里启动 Codex，让它探索不熟悉的代码、规划修改、编辑文件，并运行本地开发工具；过程中可以查看它执行的命令和产生的 diff，后续追问留在同一个会话里继续。

仓库 README 里的示例图把这条链路展示得很具体：用户给出任务"Speed up prefix search and benchmark it."，Codex 修改了 `index.py` 并直接展示行内 diff，接着运行 `python3 index.py`，报告 15 项检查通过，写出 `bench.md`，右侧同时并排展示基准结果表格、改动摘要和每次查询的成本分析。据 v0.174.0 发布说明，这正是新版 CLI README 所展示的"代码改动 + 行内 diff + 基准结果并排预览"的示例。对使用者来说，这意味着不必先把代码复制出去问、再自己粘贴回来改——改动和验证都发生在当前项目目录里。

![Codex CLI 启动界面与常用斜杠命令（界面示意）](/GitBoy/images/codex-terminal-coding-agent-review/02-codex-cli-commands.jpg)

### 2. 用斜杠命令掌控会话：初始化、模型、权限、状态

文档列出的启动界面会显示当前模型与 reasoning effort、工作目录，并提示可直接描述任务或使用斜杠命令。其中 `/init` 会创建一份 `AGENTS.md` 文件，用来写下希望 Codex 遵循的项目说明；`/model` 用来选择模型与推理强度；`/permissions` 决定 Codex 在什么情况下可以不经询问就编辑文件或运行命令，并可查看当前 sandbox 与可写目录；`/status` 查看当前会话配置；`/review` 则用于检查改动。

据 v0.174.0 发布说明，`/status` 在新版中是一个带标签页的报告，包含实时用量、速率限制和当前会话已确认的权限，单个字段或整份报告都能复制。同一版本里，新会话的推理摘要可以在 `/config` 的 Sessions 中选择 Auto、Concise、Detailed 或 None，OpenAI 模型在终端里默认 Auto。这些设置让"让 agent 干活"和"由人决定边界"可以同时成立：自动化程度可调，权限范围可查。

### 3. 改动审查：先看结论，再决定要不要提交

官方 CLI 文档把审查单独列为一节：可以对未提交的改动、某个 commit 或一个基线分支运行 review，也可以用自定义审查指令。审查会输出按优先级排列的发现，并且明确不修改工作区——目的是让你在提交或开 pull request 之前先处理风险，而不是让 agent 一边审一边又动文件。启动界面提供的 `/review` 命令正是这个能力的入口。

据 v0.174.0 发布说明，新版还可以在对话旁边查看 `/diff`，打开引用文件时会高亮完整的引用行范围；支持的终端还能在回复里直接预览本地 Markdown 图片。README 示例图右侧那份并排的基准文档，就是这种"改动与结果一起看"的呈现方式。对日常开发来说，这种把 diff 和结论摆在眼前的做法，比事后翻 git 记录更容易发现顺手改坏的地方。

### 4. 图片、搜索与子代理：给任务补上上下文

代码任务经常需要"图"和"外部信息"。官方文档写明，`codex --image` 可以在第一条提示里传入错误截图、架构图或设计参考，也可以在交互式输入区直接粘贴图片；`codex --search` 可以把某次运行切换到实时网页搜索，适用于任务依赖最新发布、文档或外部行为的场景，搜索活动会保留在记录中。

对于一次拆不开的大排查，文档提到可以调用 subagents：把聚焦的子任务交给专门的 agent 去做，再把发现带回主终端会话。文档还建议用 `codex resume` 回到当前仓库最近的会话，或在本地会话里搜索更早的工作；需要长提示时，可用 `codex completion` 生成 shell 补全、选择语法主题，并通过 `VISUAL` 或 `EDITOR` 指定的编辑器打开长文本。这些能力补的是同一件事：让终端里的上下文足够完整，少一点"你先看看这个文件再告诉我"的来回。

![Codex CLI 能力版图：本地仓库、编辑运行、审查、自动化与云端（依据官方文档绘制）](/GitBoy/images/codex-terminal-coding-agent-review/03-codex-cli-workflow.jpg)

### 5. 脚本、插件、MCP 与云端：把终端 workflow 接出去

官方文档把"用脚本和 CI 组合"列为三大卖点之一：既可以交互式使用，也可以从可重复的工作流和管道里调用 `codex exec`。据 v0.174.0 发布说明，`codex exec` 在新会话中会遵循已配置的审批策略，恢复或分叉会话时也会继承保存的策略与审阅者；需要人工审阅时会给出提示，需要交互式批准的请求则会被拒绝。这让"本地跑一遍"和"流水线里无人值守跑一遍"有了同一套规则。

扩展方面，文档写明可以把可重复的操作打包成 skills，再用 plugins 把团队的工具和数据接进 CLI；`codex mcp` 可以添加本地或远程 MCP 服务、按需认证，并在 Codex 使用之前查看当前会话可用的工具。云端方面，`codex --cloud` 可以发起云端会话，`codex resume --cloud` 可以重新打开；`--env <ENV_ID>` 用于为新会话选择环境，终端会记住每个项目选定的环境。文档还提到 `codex cloud` 可以浏览进行中和已完成的会话、提交任务到已配置的环境，并把结果应用回本地仓库。据同一发布说明，v0.174.0 还引入了 Agent Command Center，可在宽终端里把任务列表停靠在对话旁边并调整大小。

## 二、适合哪些使用场景？

- **已经在终端里完成主要开发工作：** 希望探索陌生代码、规划修改、编辑文件、跑本地工具都在一个窗口里完成。
- **想在提交前做一次独立审查：** 对未提交改动、某个 commit 或基线分支跑 review，拿到按优先级排序的发现，且不改动工作区。
- **需要把重复任务交给脚本或 CI：** 用 `codex exec` 在可重复流程里调用，并沿用已配置的审批策略。
- **习惯用截图和图表沟通：** 把报错截图、架构图或设计参考直接带进提示，减少文字描述成本。
- **想让 agent 连上团队工具：** 通过 skills、plugins 和 MCP 把文档、代码托管、日历等外部工具接进 CLI。
- **本地任务想随时转到云端继续：** 用 `codex cloud` 提交到配置好的环境，再把结果应用回本地仓库。

如果只是偶尔查一小段代码、没有持续修改和验证的需求，编辑器自带的搜索和终端里的常规命令可能已经够用，未必需要常驻一个编程 agent。

## 三、优点与注意事项

**优点**

1. 开源且采用 Apache-2.0 许可证；仓库截至 2026-12-04 有约 13.7 万星，最近提交与最新版本发布都在同一天，维护节奏密集。
2. 定位克制，围绕终端里的"读—改—跑"闭环展开，官方界面直接给出 `/init`、`/model`、`/permissions`、`/review` 等命令，上手路径清楚。
3. 审查能力独立于工作区：官方文档明确 review 只输出发现、不修改文件，适合在提交或开 PR 前使用。
4. 自动化链路完整：`codex exec` 可进入脚本与 CI，审批策略可继承；skills、plugins 与 MCP 提供了扩展入口。
5. 安装方式多样：独立安装脚本、npm、Homebrew、GitHub Releases 二进制和源码构建都有官方文档说明，Windows 侧也给出了 PowerShell 安装方式。

**需要留意的使用前提**

1. 官方文档列出的系统要求是 macOS 12+、Ubuntu 20.04+ 或 Debian 10+，Windows 11 需通过 WSL2；内存最低 4 GB，建议 8 GB。
2. 首次运行需要选择登录方式：README 建议使用 ChatGPT 账号登录（Plus、Pro、Business、Edu 或 Enterprise 计划），也可以通过 API key，但后者需要额外设置。
3. Git 是可选但推荐的依赖，2.23+ 才能使用内置的 PR 辅助功能；官方建议在任务前后建立 Git checkpoint，方便回退改动。
4. 从源码构建需要 Rust 工具链，以及 just、dotslash、cargo-nextest 等辅助工具，步骤见官方安装文档。
5. README 区分了 Codex CLI、编辑器扩展、桌面应用与 Codex Web 等不同形态；本文只讨论在终端里运行的 CLI。

## 四、安装方式

### macOS / Linux：独立安装脚本

官方 README 与 CLI 文档给出的安装命令一致：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

更新时使用同一条命令。安装脚本默认从 `https://releases.openai.com/codex` 下载，元数据或文件不可用时回退到 GitHub Releases；如需强制使用 GitHub Releases，可设置环境变量：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

安装后进入项目目录运行 `codex`，首次启动按提示选择登录方式。

### Windows：PowerShell

官方 README 给出 Windows 安装命令：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

若要强制走 GitHub Releases，可先设置环境变量再执行；README 给出了对应的 PowerShell 写法。系统要求部分写明 Windows 11 需通过 WSL2 使用。

### npm 与 Homebrew

README 同时列出两种包管理器安装方式：

```sh
npm install -g @openai/codex
```

```sh
brew install --cask codex
```

三者安装的是同一个 CLI，按自己已有的工具链选择即可。

### GitHub Releases 与从源码构建

README 说明可以从最新 GitHub Release 下载对应平台的二进制：macOS Apple Silicon 用 `codex-aarch64-apple-darwin.tar.gz`，Intel Mac 用 `codex-x86_64-apple-darwin.tar.gz`，Linux x86_64 用 `codex-x86_64-unknown-linux-musl.tar.gz`，arm64 用 `codex-aarch64-unknown-linux-musl.tar.gz`；解压后通常把文件名改成 `codex`。Release 里还提供 DotSlash 文件，便于团队在版本控制中固定同一个可执行文件版本。

需要自己构建时，先克隆仓库并进入 `codex-rs` 目录，安装 Rust 工具链与 `just`、`dotslash`、`cargo-nextest`，再执行 `cargo build`；官方安装文档还给出了 `cargo run --bin codex -- "explain this codebase to me"` 这样的启动示例。

## 五、综合评价

Codex CLI 解决的不是"让 AI 帮你写代码"这么宽泛的问题，而是把编程 agent 放回开发者原本就在的地方——终端。它的功能设计围绕一条很朴素的链路展开：看懂当前仓库，动手改，调用本地工具验证，把 diff 和结论摆出来，然后接着处理下一轮。README 里那个"优化前缀搜索并做基准"的示例，恰好说明了这条链路完整时是什么样子：不是一段建议，而是一次改动、一轮测试和一份可核对的结果。

值得肯定的还有它对边界的处理方式。模型、推理强度、权限、可写目录、审批策略分别有对应的命令与配置项；审查明确不修改工作区；`codex exec` 在无人值守场景下会沿用已保存的策略。对这类会动你代码的工具来说，"能控制到什么程度"往往比"能做多少事"更影响实际使用感受。再加上 skills、plugins、MCP 和云端环境这些扩展入口，它既可以作为一个人手边的终端助手，也能接进团队已有的工作流。

综合来看，如果你每天已经在终端里完成大部分开发动作，又希望把查代码、改文件、跑验证、看 diff 这些步骤收拢到同一处，Codex CLI 是一条值得关注的工具链。上手前先按官方文档确认系统要求和登录方式，并在项目里准备好 Git checkpoint；安装方式足够多，选一种自己顺手的即可。需要编辑器、桌面应用或网页端形态时，官方也分别提供了对应入口，与这里的 CLI 并不冲突。

**一句话评价：** 一款把检查、编辑、运行与审查收进终端的开源编程 agent，适合希望在熟悉的工作环境里完成完整开发闭环的人。

---

*资料来源：*

- [Codex 官方 GitHub 仓库](https://github.com/openai/codex)
- [Codex CLI 官方文档](https://developers.openai.com/codex/cli)
- [Codex CLI 官方 Releases](https://github.com/openai/codex/releases)
- [官方安装与构建文档](https://github.com/openai/codex/blob/main/docs/install.md)
- [Apache-2.0 许可证](https://github.com/openai/codex/blob/main/LICENSE)
