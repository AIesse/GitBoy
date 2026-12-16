---
title: "Locally Uncensored：把聊天、画图、视频和编程代理装进一个本地 AI 工作台"
description: "本地优先的开源 AI 桌面应用 Locally Uncensored：聊天、图片与视频生成、编程代理和 Agent 合一，功能、场景、硬件门槛与安装方式评价。"
pubDate: 2026-12-16T10:29:56+08:00
tags: [开源软件, 效率工具, 自托管]
---

![Locally Uncensored 聊天页：在对话里直接生成图片](/GitBoy/images/locally-uncensored-local-ai-studio-review/01-chat-generate.jpg)

想在电脑上跑本地 AI，通常得先过几道关：Ollama 或 LM Studio 管聊天，ComfyUI 管出图，视频还要另配工作流，写代码再开一个代理工具，每个工具都有自己的模型目录和配置。数据虽然留在了本机，人却被拆在四五个窗口里；对不想碰命令行、也不想学节点图的人来说，门槛往往不在模型本身，而在把这些零件拼起来。

**Locally Uncensored（简称 LU）是一款面向桌面的本地 AI 一体化应用：把聊天、图像与视频生成、编程代理和会调用工具的 Agent 收进同一个窗口，模型在个人电脑上运行，首次启动向导会自动探测已安装的引擎，没有就帮你装一个。** 项目采用 AGPL-3.0 许可，技术栈为 Tauri v2（Rust 后端）+ React 19 + TypeScript，图像和视频通过 ComfyUI 完成；本地模式不需要账号，也不限生成次数。

> 本文依据 Locally Uncensored 官方 GitHub 仓库（README、CHANGELOG、LICENSE、v3.1.8 发布说明）、官网与 LU Labs 定价页整理，核对时间为 2026-12-16，属于资料型使用评价，未在 Windows / Linux 上做逐项实测；功能状态、硬件要求与价格均以官方说明为准。

## 一、核心功能

### 1. Chat：一个窗口里的本地对话

Chat 标签页支持直接对话、展示模型的思考过程，并在提供该选项的模型上调思考强度。上传图片后可让支持视觉输入的本地模型读图；官方说明这类模型会连同需要的图像部件一起下载。聊天可以接入本地索引，对着自己的文档提问；支持语音输入和把回答读出来，跨会话保留记忆，也能切换不同人格（persona）。如果之前一直在用云端聊天，还可以导入 ChatGPT、Claude 或 Gemini 的导出文件，把旧对话一起搬过来；长对话会自动把较早的回合折叠成摘要，避免超出上下文。

模型菜单把社区微调的 “uncensored” 模型和主流模型并列，前者是社区把拒绝回答倾向从权重中移除的 abliterated 版本，项目 FAQ 明确解释它并非提示词越狱。硬件上，官方给出的起点是 8 GB 内存可跑 3B 模型（不依赖显卡），6 GB 显存的显卡可以舒适运行 8B 模型；聊天引擎在 Windows 和 Linux 上提供 Vulkan 版本，支持 NVIDIA、AMD 与 Intel 显卡。

### 2. Create：内置 ComfyUI 的图片与视频工作台

Create 面向出图和视频，不需要自己搭节点图：首次设置时，向导会安装、启动并负责后续的修复与更新 ComfyUI。官方列出的创作通道包括文生图、带蒙版的图生图重绘、去背景、视频生成、图片动画化、延长片段、动作控制、会说话的角色、音乐，以及 Character Studio——用自己显卡训练角色，训练结果直接放进本地 LoRA 文件夹。LoRA 选择器读取本地目录，带堆叠与强度滑条；所有生成结果进入画廊统一查看。其中 Upscale 和 Erase Object 两条通道只在云端提供，本地不跑。

硬件要求比聊天高：官方建议图片生成准备 6 到 8 GB 显存，更大的视频模型需要 12 GB 以上；图片和视频在 NVIDIA 显卡上运行，AMD 方面 Linux 走 ROCm（RX 6800 及更新、RX 7000、RX 9000），Windows 自 3.0.8 起支持 RX 7000 和 RX 9000。需要留意的是，README 里关于 ComfyUI、显存和 LoRA 目录的说明描述的是 Windows 与 Linux；macOS 上的 Create 由应用内置的 Metal 后端直接完成，不经过 ComfyUI。

![Create 画廊：生成结果统一收在右侧](/GitBoy/images/locally-uncensored-local-ai-studio-review/02-create-gallery.jpg)

### 3. Code：先给 diff 再动手的编程代理

Code 标签页是一个编程代理：它先为仓库建立地图，只修改你指定范围内的代码行，并在真正应用前把 diff 展示出来；改动后可以运行测试并读取失败信息。它带有类型化的 git 工具，支持用 `.lurules` 文件写项目级规则，每个对话有 Ask、Plan、Bypass 三种模式，侧边栏提供文件浏览器与预览，并为每个项目保留独立工作区。

设置里的 Local API 还能把本机模型统一暴露成一个 OpenAI 兼容地址：官方说明端口为 8129，需要 token，并可选择对局域网可达，方便其他编程工具复用同一台机器上的模型。

![Code 标签页：先展示补丁，确认后再应用](/GitBoy/images/locally-uncensored-local-ai-studio-review/03-coding-review.jpg)

### 4. Agent、电脑控制与语音

Agent 模式在聊天的基础上加入工具：网页搜索与抓取、读写文件、执行 shell 命令与代码、截图、生成图片和视频，以及接入你自己的 MCP 服务器。耗时任务可以交给后台代理继续跑，面板会显示正在运行的内容。每一次工具调用都会经过权限门，只读运行会保持只读。3.1.0 起还加入了 Watchers，可按计划定时执行任务并在完成后通知。

电脑控制（Computer Control）仍是 Beta，默认关闭：模型会看屏幕并操作你批准的应用程序，开启后每个新对话开始前先询问一次，除非把会话设为自主模式，否则每个动作都要确认；官方明确写明它不会碰终端、密码管理器和密码输入框，发送消息、购买、删除这类操作必须由你点击，自主会话中移动鼠标可暂停、快捷键可随时停止。语音对话（Voice）同样标注 Beta，仅本地模式可用且目前为英文，提供 15 个声线，支持说话打断；模型能否调用 Agent 工具、工具能触达工作区还是整台电脑，由你决定，开启云开关时语音会被隐藏。

Windows 在 3.1.8 中新增了 Agent 沙箱（Beta，默认关闭）：开启后代理命令在低完整性权限下运行，只能写入当前对话文件夹与沙箱临时目录；官方也如实列出限制——Windows 的浏览器配置文件和凭据管理器密码仍可读取，U 盘与网络驱动器不受保护，也无法阻断联网。此外，3.1.8 还补上了聊天里的 HEIC 照片支持、`Cmd+,` / `Ctrl+,` 打开设置、Linux 无托盘环境下正常启动，以及思考块折叠时显示最后几行。

![Agent 模式：调用工具完成建站任务](/GitBoy/images/locally-uncensored-local-ai-studio-review/04-agent-mode.jpg)

### 5. 引擎探测、远程访问与对比测试

LU 会探测电脑上已有的本地引擎，目前可识别 12 种：Ollama、LM Studio、Jan、GPT4All、KoboldCpp、llama.cpp、vLLM、LocalAI、text-generation-webui、TabbyAPI、Aphrodite 和 SGLang；一个都没有时，可以安装它自带的 LU Engine。也可以填入自己的 API Key 使用 OpenAI、Anthropic、OpenRouter、Groq、Together、DeepSeek、Mistral 或任意 OpenAI 兼容地址。

同一套应用还提供几个附属功能：手机与电脑之间可以通过局域网或 Cloudflare 隧道远程访问，用二维码加六位口令配对，默认关闭；内置并排对比与基准测试，可以在自己的硬件上比较两个模型的速度、成本与正确率；更新走签名通道。官方还说明，同一账号也适用于浏览器端的 lu-labs.ai，而桌面端本地模式始终免费。

## 二、适合哪些使用场景？

- **不想碰命令行和 Docker：** 想在电脑上装一个应用就用上本地聊天与出图，安装向导负责探测引擎和安装 ComfyUI。
- **在意数据不出本机：** 本地模式下聊天、Agent、图片和视频都在自己电脑上跑，模型下载完成后可断网使用；官方 FAQ 写明应用没有统计组件，也不上报崩溃数据。
- **电脑配置中等：** 8 GB 内存可以先跑聊天与小模型，有 6 到 8 GB 显存的独显再尝试出图。
- **想把云端聊天迁到本地：** 支持导入 ChatGPT、Claude、Gemini 的导出记录，减少重新开局的成本。
- **已经在用 Ollama / LM Studio：** LU 能直接识别并复用已有引擎与模型，不必重复下载。
- **想在手机上看电脑里的模型：** Android 7.0+ 的 APK 既能在本机离线跑小模型，也能连回家里的电脑；iPhone 版目前在 App Store 审核中。
- **需要偶尔借用云 GPU：** 遇到本机跑不动的大模型或视频模型时，可以在同一应用里切换到 LU Cloud。

如果只是追求最强推理能力，本地 8B 到 14B 模型仍与云端旗舰有差距（官方 FAQ 也这么承认），没有大显存显卡也不打算用云，那么这套工具的价值会小不少；Intel Mac 以及没有图形界面的 Linux 服务器同样不在支持范围内。

## 三、优点与注意事项

**优点**

1. **免费开源，许可清楚：** 代码采用 AGPL-3.0-only 许可，本地模式无需账号、不限用量。
2. **一体化程度高：** 聊天、图片、视频、编程代理和 Agent 共享同一批模型与同一个窗口，省去了在多个工具间反复切换和重复配置模型的麻烦。
3. **上手门槛低：** 自动探测 12 种本地引擎并安装缺失引擎、自动管理 ComfyUI、模型管理器按硬件标注可运行性并支持一键下载。
4. **平台覆盖广、迭代快：** Windows 10/11、Linux（AppImage / deb / rpm）、macOS 14+ Apple Silicon（Beta）以及 Android 7.0+（arm64）均有安装包；项目 2026-03-25 发布 v1.0.0，到 2026-12-15 的 v3.1.8 已累计 80 个发行版，GitHub 上 9,391 星、1,204 个 fork（2026-12-16 数据），仅 v3.1.8 的 Windows 安装包在发布次日已有 7,673 次下载。
5. **权限与隐私说明写得细：** 电脑控制默认关闭且操作逐次确认，Agent 提供只读模式和 Windows 沙箱，README 也如实写明 Cloudflare 中继并非端到端加密、Windows 沙箱无法阻断联网。
6. **可扩展：** 支持自带 API Key、MCP 服务器和 OpenAI 兼容的 Local API，折腾空间足够。

**需要注意**

1. **许可义务：** AGPL-3.0-only 属于强 Copyleft 许可，二次分发或对外提供网络服务前需要确认合规要求。
2. **Windows 安装包暂未签名：** 首次运行会出现 SmartScreen 的「Windows 已保护你的电脑」提示，需要点「更多信息」再「仍要运行」；项目说明已获 SignPath Foundation 接受，证书到位后提示会消失，并称部分杀毒软件对未签名的 NSIS 安装器存在误报。自动更新通道使用 minisign 公钥签名，可自行校验。
3. **macOS 版仍是 Beta：** 仅支持 macOS 14 或更新系统的 Apple Silicon，Intel Mac 不支持；README 直说目前只在一台 Mac 上运行过，语音经人工试用可用，电脑控制尚未完全测试，远程访问与自动更新在 macOS 上未确认。
4. **硬件与模型体积门槛：** 聊天 8 GB 内存起步，出图建议 6 到 8 GB 显存，较大的视频模型需要 12 GB 以上；模型体积也不小，例如 Qwen 3.8 27B 的普通构建为 18 GB（IQ2_M 约 11 GB）。
5. **部分能力依赖云端或仍处测试：** Upscale 与 Erase Object 仅云端提供；语音只有英文且仅限本地模式；电脑控制与 Windows 沙箱均为 Beta；程序是带窗口的桌面应用，需要图形会话，没有 `--host` 参数，不适合无桌面的 Linux 服务器。
6. **手机端需侧载：** Android 版以 APK 形式发布，未上架 Google Play，安装时需允许浏览器或文件管理器安装应用；iPhone 版还在审核中。
7. **模型许可各自独立：** 项目本身是 AGPL-3.0，但下载的模型有各自许可，例如 Qwen-Image 2.1 标注研究/非商用许可，商用前要逐个核对；「uncensored」模型的输出不经过内容过滤，使用边界由使用者自己把握。
8. **云端价格：** 本地模式免费；可选 LU Cloud 的额度包 15 欧元起（一次性购买 450,000 credits，不过期、无需订阅），Hosted 计划 19 欧元/月起（每月 900,000 credits），另有 49 欧元/月的 Pro 与 99 欧元/月的 Max，年付标称送两个月，可随时取消。

## 四、安装方式

### Windows 10 / 11

1. 打开官方 Releases 页面，在最新版本 v3.1.8 下下载 `Locally.Uncensored_3.1.8_x64-setup.exe`（约 29.6 MB，推荐）或 `.msi` 安装包（约 44.7 MB）。
2. 运行安装程序；出现 SmartScreen 蓝框时按上文说明放行，安装不需要管理员权限。
3. 首次启动按向导选择或安装推理引擎，再到模型管理器里挑选适合本机显存的模型即可。
4. 想核对文件完整性，可同时下载 `SHA256SUMS.txt`，用 PowerShell 比对：

```
Get-FileHash .\Locally.Uncensored_3.1.8_x64-setup.exe -Algorithm SHA256
```

### Linux

1. 在 Releases 页面按发行版选择 `AppImage`（约 134.3 MB）、`.deb` 或 `.rpm`（各约 62.6 MB）。
2. AppImage 需要先赋执行权限：

```
chmod +x Locally.Uncensored_3.1.8_amd64.AppImage
./Locally.Uncensored_3.1.8_amd64.AppImage
```

3. 官方说明缺少 Vulkan 驱动时 LU Engine 会用处理器运行，AMD 显卡可先安装 `mesa-vulkan-drivers`（Debian / Ubuntu / Fedora）或 `vulkan-radeon`（Arch）。

### macOS（Beta，仅 Apple Silicon）

1. 只有 macOS 14 或更新系统、Apple Silicon 机型可安装，Intel Mac 不在支持下。
2. 下载 `LU_3.1.8_aarch64.dmg`（约 35.3 MB），打开后把 LU 拖进「应用程序」；官方说明该包已用 Apple Developer ID 签名并通过公证。

### Android（可选）

1. 下载 `LU-3.1.8-Android.apk`（约 35.7 MB），要求 Android 7.0 或更新、64 位 arm64 设备。
2. 按系统提示允许安装来自浏览器或文件管理器的应用；官方给出了校验值，可在手机上核对：

```
shasum -a 256 LU-3.1.8-Android.apk
# 应为 e2f4995c9ee55cceb84979e08f68637143cd0d76080711a74b4c5674422b7907
```

![官方入门指南中的首次选模型界面：按显存标注并区分 Uncensored 与 Mainstream 分组（截图来自较早版本）](/GitBoy/images/locally-uncensored-local-ai-studio-review/05-model-picker.jpg)

### 从源码运行或参与开发

需要 Node.js 与 Git，官方 README 给出的开发命令如下：

```
git clone https://github.com/PurpleDoubleD/locally-uncensored.git
cd locally-uncensored
npm install
npm run dev          # 浏览器开发模式
npm run tauri build  # 构建桌面程序
```

Windows 下可用 `setup.bat`、Linux 与 macOS 可用 `setup.sh` 自动准备 Node、Git 与 Ollama 等开发依赖。

## 五、综合评价

Locally Uncensored 想解决的是一个很实际的问题：本地 AI 的能力并不缺，缺的是把聊天、画图、视频和编程代理收进一个窗口、让普通人不用读一堆部署文档就能跑起来的入口。它用安装向导探测并接管本地引擎，用内置的 ComfyUI 管住出图与视频，再把 Agent、权限门和远程访问叠上去，同时把「哪些必须联网、哪些只在云端、哪些还是 Beta」写在明面上。

它的短板同样清楚：Windows 安装包没有签名证书，macOS 版才刚起步，重活仍然依赖独显和云端额度，语音只支持英文。但作为免费开源的本地 AI 桌面工作台，平台覆盖、迭代节奏和安全边界说明都做得比多数同类项目扎实。如果你本来就想要一套装在个人电脑上的 AI 工作台，不想为每个功能分别装一个工具，它值得列进尝试清单；先确认自己的内存、显存和系统是否符合上面列出的门槛，再决定从本地模式起步，还是直接体验云端。

**一句话评价：** 一个把聊天、出图、视频与编程代理塞进同一窗口、把本地 AI 从「拼工具」变成「装一个应用」的开源桌面工作台。

---

*资料来源：*

- [Locally Uncensored 官方 GitHub 仓库](https://github.com/PurpleDoubleD/locally-uncensored)
- [Locally Uncensored 官网](https://locallyuncensored.com)
- [LU Labs 定价页](https://lu-labs.ai/pricing)
- [官方 Releases 页面](https://github.com/PurpleDoubleD/locally-uncensored/releases)
- [项目许可证文件（AGPL-3.0）](https://github.com/PurpleDoubleD/locally-uncensored/blob/master/LICENSE)
