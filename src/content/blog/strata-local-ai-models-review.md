---
title: "Strata：在自家电脑上跑大模型，聊天、写代码、看图都在本机"
description: "开源本地大模型工具 Strata：桌面应用一键安装，在 Windows、Mac、Linux 上本地聊天、看图和写代码，附硬件门槛、功能、注意事项与安装方式评价。"
pubDate: 2026-12-18T08:22:40+08:00
tags: [开源软件, 效率工具, 工具]
---

![Strata 桌面应用：左侧是对话与任务，右侧是生成结果和实时预览](/GitBoy/images/strata-local-ai-models-review/01-app-chat.jpg)

想在自己的电脑上用大模型，常见的路径无非两种：要么每月订阅云端服务，把对话、文档和图片交给别人的服务器；要么折腾命令行推理工具，自己找模型、配量化、调参数，还没开始用就先被一堆名词劝退。尤其当想跑的是参数量大一些的模型时，显存不够、内存吃紧、加载缓慢，每一步都像在做系统运维。

**Strata** 是一款免费开源的本地大模型运行工具（MIT 许可证）。它用一套推理引擎把显卡、系统内存和 SSD 组织起来分担模型，对外提供三种用法：带图形界面的桌面应用、命令行终端应用，以及兼容 OpenAI 与 Anthropic 接口的本地服务。按官方定位，它要解决的是「在自己的电脑上运行大模型，聊天、写代码、处理图片都在本机」这件事。

> 本文依据 Strata 官方 GitHub 仓库的 README、安装文档、模型文档、安全说明与 v0.2.33 发布说明整理，仓库数据核对时间为 2026-12-18。文中没有进行本地实机跑分，涉及速度与硬件表现的内容均来自官方文档的说明或官方截图，属于资料型使用评价，不代表每台电脑上的实际体验。

## 一、核心功能

### 1. 桌面应用：对话、文件、代码预览放在一个窗口

Strata 的桌面应用把聊天、任务列表、工作区和右侧预览区放在同一个窗口里。官方给出的截图显示，它不只是个对话框：左侧可以新建对话、管理任务和技能，中间是模型的工作过程，右侧能直接预览生成的网页或代码效果，还能把模型改过的 HTML 文件一键打开。

从官方截图可以看到，模型可以在一个任务里运行命令、读取文件、修改多个文件，界面会列出执行步骤与增删行数，也提供子代理（Subagents）和技能（Skills）入口。模型选择、监控和设置都在左侧栏，初次使用只需选模型、选存储目录，等模型下载完就能开始对话。

### 2. 显卡、内存、SSD 一起分担模型

Strata 的核心卖点，是让大模型在消费级电脑上跑起来。按官方《How it works》文档的说明，这类模型由大量「专家」组成，每生成一个词只用其中一小部分：常用的专家常驻显卡显存，全部专家放在系统内存里，另有一张几十 GB 的查找表放在 SSD 上，显卡和 CPU 同时计算各自负责的部分。

官方文档还写到，模型自带一个小的草稿层先猜接下来几个词，再由大模型一次校验，在保持输出一致的前提下把生成速度提升到约 1.6 至 1.8 倍；长文本则按最大 8,192 个词元一块读取。换句话讲，显存不大的电脑并不是不能跑，而是把一部分工作交给内存和处理器，速度会随硬件配置变化。

![Strata 官方示意图：显卡、内存与处理器、SSD 如何分工](/GitBoy/images/strata-local-ai-models-review/03-how-it-works.jpg)

### 3. 多个模型家族可选，按内存和显存档位

官方文档当前列出 Qwen3.8-Flash-Next、Qwen3.6-35B-A3B、Ornith-1.5-35B-A3B、Tencent Hy4-Flash、Inkling-2-Mini 等模型，同一条目下还有不同量化档位与提供方可选。文档给出的内存参考包括：Qwen3.8-Flash-Next 的 ISTA-DASLab 原始档位从 37.6 GB（Q2_0）起跳；Qwen3.6-35B-A3B 约需 32 至 52 GB 内存；Inkling-2-Mini 需要 8 至 24 GB 显存和 16 至 32 GB 内存；Tencent Hy4-Flash 面向 64 至 128 GB 内存或统一内存的设备。

官方推荐的选择顺序是 ISTA-DASLab 优先，其次 Unsloth，再考虑 Gyro 等提供方；Gyro 更省内存但速度更慢。文档还写明各版本支持读图，图片识别在显存小于 24 GB 时由处理器完成，24 GB 及以上则交给显卡。模型文件支持从 Hugging Face 或 ModelScope 获取，下载源可以自动测速选择。

### 4. 终端应用与硬件监控

习惯键盘操作的用户可以用终端应用。安装后运行 `strata launch`，按引导选择模型、上下文长度、存储目录和访问方式；`strata launch --status` 查看运行状态，`strata connect` 查看怎么把本地模型接到别的工具，`strata update --check` 检查引擎更新。

终端自带一个监控面板。官方截图显示，面板会实时列出生成速度、显卡占用、显存用量、GPU 温度、功耗、PCIe 速率、CPU、磁盘读取、上下文填充比例和系统内存，还会记录最近请求的耗时与吞吐。对想弄清楚「模型到底吃了我多少显存、为什么突然变慢」的人来说，这些信息比盲猜直观得多。

![Strata 终端监控面板：速度、显存、温度、内存与最近请求](/GitBoy/images/strata-local-ai-models-review/02-terminal-monitor.jpg)

### 5. 兼容已有工具，不必换工作流

除了自带界面，Strata 还提供 OpenAI 与 Anthropic 兼容接口，官方列出可以接入 Claude Code、Codex CLI、OpenCode、oh-my-pi、pi.dev、Hermes Agent、OpenClaw 等工具，也支持 MCP 远程工具服务。终端里可以用 `--no-tui` 让服务在后台常驻，默认本地地址为 `http://127.0.0.1:8080`。

这意味着已经习惯某个编辑器或编程助手的用户，不必放弃原有界面，只要把请求地址指向本机的 Strata 就能用本地模型。需要共享给手机或另一台电脑时，官方说明必须设置 API 密钥，云端隧道同样默认带密钥。

## 二、适合哪些使用场景？

- **在意隐私、不想上传文件：** 对话、提示词、附件和图片都在本机处理；官方安全文档说明桌面端不需要账号、没有遥测，服务默认只监听 `127.0.0.1`。
- **手里有独立显卡或 Apple Silicon Mac：** 想体验本地大模型，但不想自己编译推理引擎、查量化参数，希望装好就能用。
- **偶尔没网也要用：** 官方说明模型下载完成后，启动、加载和对话都可以离线进行，只有主动使用网页搜索、外部模型或检查更新时才联网。
- **写代码的人想把本地模型接进现有工具：** 通过兼容接口接入 Claude Code、Codex CLI 等，不改日常工作流。
- **想观察模型与硬件状态：** 终端监控面板把速度、显存、温度、内存集中显示，方便判断硬件瓶颈。

如果只是偶尔问几个简单问题，云端聊天应用仍然更省事；如果电脑只有 16 GB 内存、没有独立显卡，或者用的是 Intel 芯片的 Mac，官方硬件列表并不覆盖这类设备，勉强安装也难以跑起主推模型。

## 三、优点与注意事项

**优点**

1. 免费开源，采用 MIT 许可证；截至 2026-12-18 仓库有 65,405 星、7,245 个 fork，最新版本 v0.2.33 于 2026-12-16 发布，更新活跃。
2. 一套引擎同时提供桌面应用、终端应用和兼容接口，三种用法共享同一份模型文件，不用为不同前端重复部署。
3. 官方文档写得细：安装、各显卡平台、模型内存估算、隐私边界和下载校验都有独立页面，甚至连 macOS 15 与 macOS 26 的差异都写明。
4. 隐私边界清晰：无账号、无遥测，服务默认仅本机可访问，下载走签名更新源并校验 SHA-256。
5. 硬件覆盖广：支持 NVIDIA RTX 20 至 50 系列、AMD RX 6000/7000/9000 与 Ryzen AI Max、Intel Arc（Linux）、Apple Silicon，并提供中文 README。

**需要注意的前提**

1. 硬件门槛实打实：主推的 Qwen3.8-Flash-Next 需要约 37.6 GB 以上内存与显存合计，较小的 Qwen3.6-35B-A3B 也要 32 GB 内存起步；Inkling-2-Mini 的入门档位为 8 GB 显存加 16 GB 内存。轻薄本和核显机器不适合作为主力。
2. 磁盘占用不小：官方文档写明 Qwen3.8-Flash-Next 三个较小档位的下载量为 66 至 76 GB，首次启动还会下载约 6 GB 的草稿层，建议预留充足 SSD 空间。
3. 系统限制要提前确认：Mac 仅支持 Apple Silicon 的 M1 及更新芯片，系统要求 macOS 15 及以上，Intel Mac 不支持；macOS 15 上 Qwen 引擎读取提示词比 macOS 26 慢约 10 倍（官方测量，因 macOS 26 的一项特性不可用）。
4. Windows 和 Linux 的安装包本身不含引擎，首次启动要联网下载对应显卡的引擎；首次加载大模型需要检查和准备文件，耗时因机器而异。
5. 并非所有功能都离线，网页搜索、外部模型和更新需要联网；保存的外部服务 API 密钥放在仅当前用户可读的本地文件里，但并未加密。
6. 项目仍处于 0.2.x 阶段，12 月中旬连续发布多个版本，界面和参数可能继续调整；模型权重与第三方组件各有自己的许可，不等同于 MIT。
7. 部分平台仍标注限制：Intel Arc 仅支持 Linux，Windows 版打包但未测试；AMD RX 6800/6900 为实验性支持。

## 四、安装方式

三种入口的关系可以先看一张图：

![Strata 三种使用入口示意：桌面应用、终端应用、接入已有工具](/GitBoy/images/strata-local-ai-models-review/04-three-entries.jpg)

### 桌面应用（Windows / Linux / macOS）

1. 打开 [Strata 官方 Releases 页面](https://github.com/Niko1221/Strata/releases/latest)，下载对应系统的安装包。v0.2.33 提供 `Strata-0.2.33-windows-x64-setup.exe`（约 99.8 MB）、`Strata-0.2.33-linux-x86_64.AppImage`（约 280.9 MB）和 `Strata-0.2.33-macos-arm64.dmg`（约 147.3 MB）。
2. Windows 直接运行安装程序，按用户安装，不需要管理员权限；Linux 给 AppImage 加执行权限后打开，缺少 FUSE 时用 `--appimage-extract-and-run`；macOS 打开 DMG 后把 Strata 拖进「应用程序」。
3. Windows 和 Linux 首次启动会提示下载对应显卡的引擎并显示体积，支持断点续传；macOS 安装包已内置 Metal 引擎。
4. 选择模型和存储目录，等待下载完成即可对话。默认模型库位置为 `Documents/Strata/Models`，聊天与设置保存在 `~/.strata`。

### 终端应用

Linux 或 Mac：

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Windows PowerShell：

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

安装完成后新开一个终端，运行：

```sh
strata launch
```

先用 `--plan` 只查看下载与配置计划、不实际下载：

```sh
strata launch --family qwen --model q2_0 --plan
```

后台常驻与停止：

```sh
strata launch --yes --no-tui
strata launch --status
strata launch --stop
```

检查并安装更新：

```sh
strata update --check
strata update
```

### 安装前的硬件确认

- **Windows / Linux：** 需要 Windows 10/11 或 Linux x86-64，搭配受支持的 NVIDIA RTX、AMD Radeon 或 Linux 下的 Intel Arc 显卡；CUDA 13 包需要 NVIDIA 驱动 580 或更新版本。
- **macOS：** 需要 Apple Silicon（M1 及以上）和 macOS 15 或更新系统。
- **内存与存储：** 按所选模型档位预留内存与 SSD 空间，文档建议使用 SSD；拿不准时先运行 `strata launch --plan`，它会打印缺少的组件和预计占用。
- **显卡驱动：** 先装好显卡驱动，打包的运行时不能替代硬件驱动。

## 五、综合评价

Strata 切中的是一个正在变大的需求：大模型很好用，但并不是所有人都愿意把资料长期放在云端，也不是所有人都有服务器。它把「本地跑大模型」拆成三个层次——桌面应用负责好用，终端应用负责可控，兼容接口负责接入现有工具——再用一套能调动显卡、内存和 SSD 的引擎托底，普通用户不必理解量化与推理框架，也能在支持的电脑上把模型跑起来。

它最值得肯定的地方，是工程和文档的完整度。硬件支持表、模型内存估算、隐私说明、下载校验、安装与更新步骤都写在仓库里，且明确区分「已支持」「未测试」「实验性」，这在同类项目里并不多见。桌面端把对话、文件修改和结果预览放在一个窗口，也让本地模型看起来更接近一个能干活的助手，而不是命令行里的玩具。

当然，本地大模型的门槛不会因为一个好用的壳就消失：内存、显存、SSD 空间和显卡型号都是硬条件。先对照官方硬件表与模型内存表确认自己的电脑能跑哪一档，再决定是否下载动辄几十 GB 的模型文件，是更稳妥的顺序。

**一句话评价：** Strata 是一款把本地大模型做成桌面应用的开源工具，界面、终端和兼容接口三路齐备，文档透明，适合有独立显卡或 Apple Silicon Mac、又想把数据留在本机的人。

---

*资料来源：*

- [Strata 官方 GitHub 仓库](https://github.com/Niko1221/Strata)
- [Strata 官方安装文档](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
- [Strata 模型、档位与内存需求文档](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
- [Strata 安全与隐私说明](https://github.com/Niko1221/Strata/blob/main/docs/SAFETY.md)
- [Strata v0.2.33 发布说明](https://github.com/Niko1221/Strata/releases/tag/v0.2.33)
