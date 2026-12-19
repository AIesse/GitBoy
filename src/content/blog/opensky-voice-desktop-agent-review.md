---
title: "Opensky 评测：用语音或文字指挥电脑点按钮、开应用，免费开源的桌面 AI 助手"
description: "Opensky 是 MIT 开源的桌面 AI 助手，支持 macOS、Windows 与 Linux：说话或打字就能打开应用、点击、输入、滚动，可接 ChatGPT 订阅、自备 API Key 或本机模型离线运行。"
pubDate: 2026-12-19T08:24:43+08:00
tags: [开源软件, 效率工具, 工具]
---

![Opensky 首次设置：夜空背景下的小指令栏，写着「Your computer, by voice」](/GitBoy/images/opensky-voice-desktop-agent-review/01-hero-welcome.jpg)

想开个计算器、翻到网页底部、把当前标签页关掉，手一离开键盘就得去找鼠标；家里长辈对着电脑，更是常常卡在「那个按钮在哪」。这两年 OpenAI 推出的 Skydive 让「跟电脑说话，它自己动手」成了热门方向，但它只面向 macOS 和符合条件的付费订阅用户，屏幕与麦克风内容也要实时交给云端模型。

**Opensky** 是一款免费、开源的 AI 桌面助手（desktop agent），采用 MIT 许可证，支持 macOS、Windows 和 Linux 三个平台。你按下快捷键对它说话或打字，它可以打开应用、点击按钮、滚动页面、在不同窗口输入文字；语音识别默认在电脑本机完成，模型可以选 ChatGPT 订阅、自备 API Key，也可以下载一份 1.9 GB 的本机模型，断网继续用。

> 本文依据 Opensky 官方 GitHub 仓库的 README、ANNOUNCEMENT、ROADMAP、docs/ 目录下的 commands、local、costs、latency、fast-voice、linux、benchmarks 文档、LICENSE 与 Releases（v0.9.2，2026-12-18 发布）以及 GitHub API 元数据（2026-12-19 读取）整理，属于资料型使用评价，未在真机上逐项部署测试；功能、默认值与性能数字以官方文档和发布说明为准。

## 一、核心功能

### 1. 说一句或打一行，内置命令先在本机跑

安装完成后，按 <kbd>Ctrl</kbd>+<kbd>Space</kbd>（Mac 上是 <kbd>⌃</kbd>+<kbd>Space</kbd>），或者在菜单栏、任务栏托盘里选 **Ask Opensky**，小指令栏就会出现，直接说话或打字提交。

一批常用动作被做成了内置本地命令，不调用模型、不需要账号，也不需要 API Key：`open calculator`、`open downloads` 打开应用或常用文件夹；`scroll down`、`scroll up 400` 滚动页面（默认 600，最大 3000），15 秒内接着说 `a little more` 还能继续滚一小段；`next tab`、`switch to tab 3`、`go back`、`zoom in` 控制浏览器；`click`、`double click`、`right click` 配合鼠标位置点击；`bold the selection`、`type Hello`、`press primary+a` 处理文字；`label Look here` 在屏幕上打个临时标记，`screenshot` 把主屏截图放进剪贴板，`record 3` 录制 1–15 秒无声 WebM 视频。

![说完指令后，回答会直接显示在指令栏下方，图中是一个记账问题的简短回复](/GitBoy/images/opensky-voice-desktop-agent-review/06-bar-reply.jpg)

按官方 README 的测例，在 Apple Silicon Mac 上、使用本机 Whisper 与 ChatGPT 订阅连接时，说出「scroll down」到画面出现变化的中位耗时是 266 ms，20 次热启动滚动落在 262–271 ms；`label` 命令 20 次的提交到浮层更新中位 7.7 ms、95 分位 10.1 ms。这些是作者给出的测量环境与数据，实际速度会因硬件、麦克风与显示设备而不同。

### 2. 选一个「大脑」：ChatGPT、本机模型、API Key 或自建服务

设置向导里的「Choose your AI」提供四条路，各有各的适用人群：

![Choose your AI 设置页：Use ChatGPT、Keep it on this Mac、Use an API key、Connect your own server 四个选项](/GitBoy/images/opensky-voice-desktop-agent-review/02-choose-ai.jpg)

- **Use ChatGPT：** 用已有的 ChatGPT 账号登录，如果本机已经用 Codex 登录过会直接沿用，请求计入你的套餐额度；配合本机语音转文字时，内置导航指令留在电脑上跑，复杂请求才把文字和一张截图发给模型。
- **Keep it on this Mac / this PC：** 下载一次 1.9 GB 的 Qwen3-VL 2B 视觉模型，和系统自带的语音识别一起在本机运行，之后没有账号、没有 API Key、没有调用费用，断网也能让它滚动、找按钮、解释屏幕内容。官方注明目前仅支持 Mac 与 Windows。
- **Use an API key：** 粘贴 OpenAI、Google、OpenRouter、Vercel AI Gateway、DeepSeek 或 TrustedRouter 的 Key，Opensky 会自动识别归属并按各家接口计费；默认模型分别为 `gpt-6.1-terra`、`gemini-4-live`（关闭 Live conversation 后为 `gemini-4-neon`）、`openai/gpt-6.1-terra`、`openai/gpt-6.1-terra`、`deepseek-flash`、`anthropic/claude-haiku-5.5`。
- **Connect your own server：** 填入任何兼容 OpenAI API 的地址，官方文档以 Ollama、MonstarX Studio、Rapid-MLX 为例，LM Studio、vLLM、Azure OpenAI 同样可用；Ollama 默认端口 11434，MonstarX Studio 默认 8080。

官方在仓库里放了一份本地视觉模型测试：让模型在 7 张截图上指出控件位置，Qwen3-VL 2B（Ollama）中位 1.14 秒、7/7 命中；Qwen4 35B-A3B（MonstarX Studio）1.77 秒、7/7；Qwen3-VL 8B 4.94 秒、7/7；Gemma 3 4B 只命中 1/7。Live conversation 方面，作者测得 Gemini 4 Live（Google AI Studio）连接 0.83 秒、说完到首个动作请求中位 1.31 秒，Gemini 3.8 Live（OpenRouter）连接 3.47 秒、请求中位 1.16 秒。样本只有数张截图和数次调用，用来横向判断量级可以，不能代表你自己的桌面环境。

### 3. 看得见屏幕：截图定位、编号选按钮、回放工作流

超出内置命令范围的请求，Opensky 会先截取当前窗口的画面，和你的文字一起发给你选的模型；模型返回动作步骤后，它在本机执行，再截一张新图复查结果，没有点到位就继续问模型。下面这张自绘示意图把这套「本地优先」的路径梳理了一遍：

![Opensky 指令处理流程示意（自绘）：先匹配内置指令，没命中再发文字与截图给所选模型，执行后截图复查](/GitBoy/images/opensky-voice-desktop-agent-review/07-flow.jpg)

针对「指着某个按钮」这类需求，它还做了一层本地校验：在 Mac 上用系统辅助功能数据、Windows 上用 PowerShell 与 UI Automation、Linux X11 上用 AT-SPI，先在当前窗口里查找名称匹配的控件；找到唯一且位置可验证的目标时，直接在本地打标记，不必再向模型发截图，支持的按钮甚至可以不移动鼠标直接触发。

如果你更习惯报数字，输入 `show numbers` 会给当前窗口里最多 48 个有名称的控件标上编号，有效期 20 秒；接着输入 `click 2` 或说「click number two」，确认弹窗里核对编号、名称和预览图后再说 **Allow**。中文界面下对应 `显示编号`、`点击编号 2`、`隐藏编号`，支持 1–48 的阿拉伯数字或中文数字；官方说明 Linux 上该功能仅支持 X11 与常规显示缩放，GNOME Wayland 与 Hyprland 暂不支持。

重复动作可以存成工作流：`save workflow find-text ["find on page","type {{query}}"]` 保存一组最多 8 条本地命令，`run workflow find-text with ferry tickets` 回放，`list workflows`、`delete workflow find-text` 管理。步骤里可以用 `wait` 停顿 400 ms、`wait for` 等待一个唯一命名的控件约 4 秒、`expect` 单次检查；定义保存在应用数据目录的 `workflows.json`，不包含运行时的输入值、音频与截图。

### 4. 控制权留在你手里：先问再做、随时喊停

这是 Opensky 在文档里着墨最多的部分。**Settings → Ask before** 有三档：**Only when it matters**（默认，涉及付款、发送、分享、删除、移动、录像或它无法判断时先问）、**Every click and keystroke**（几乎每一步都确认）、**Never**（不询问）。确认按钮可以点击、按键或语音说 **Allow**，但付款、删除、执行命令和点击它读不懂的控件必须用鼠标点击或按键确认；24 秒没有回应会自动取消。

![Ask before 设置页：Only when it matters、Every click and keystroke、Never 三档](/GitBoy/images/opensky-voice-desktop-agent-review/03-ask-before.jpg)

在 Mac 和 Windows 上，Opensky 有自己的蓝色指针，操作时你可以继续用鼠标，移动鼠标不会打断它，只有开始打字或按下 **Stop** 才会暂停或结束；`Esc` 可以中断任务，一秒内再按一次收起指令栏。Linux 上它驱动的是真实指针，所以提供了「你动鼠标就暂停」的阈值设置。官方还提醒：开启 **Live conversation**（Gemini Live 或 OpenAI Realtime）时，麦克风与主屏幕会持续发给对应服务商，即使你没在说话；**Settings → Voice** 会明确显示当前是谁在听你说话。

官方首页放了一段用语音网购的演示：在 Linux 上用 ChatGPT 的 GPT-6.3 Astra Fast 模式，从打开 Chrome、找粉色 Instax Mini 13 商品页、翻评论到加入购物车，在结账前由作者叫停。原始运行 73 秒，视频剪掉了停顿并加入合成旁白与配乐，演示归演示，真实效果仍需自己试。

![语音购物演示截图：Chrome 打开相机商品页，顶部悬浮的指令栏显示正在聆听](/GitBoy/images/opensky-voice-desktop-agent-review/04-demo-shopping.jpg)

### 5. 设置、更新与中文界面

点开指令栏的设置入口，一页就能看到当前使用的 AI、语音去向、询问档位、权限状态、快捷键、在菜单栏或 Dock 的显示方式、是否开机启动，以及版本号。快捷键如果和系统或其他应用冲突，可以在 **Settings → Shortcut** 里换一个。

![Opensky 设置主面板：Your AI、Voice、Ask before、Access、Shortcut 等入口与版本号](/GitBoy/images/opensky-voice-desktop-agent-review/05-settings-panel.jpg)

更新采用后台自动下载：每天从 GitHub 检查一次新版本（每个约 130–190 MB），退出时自动安装，不会自己重启；可在 **Settings → More → Updates** 关闭或手动检查更新。官方说明 AppImage 放在可写目录里可以自更新，Windows ZIP、Linux tar.gz 这类解压运行的方式无法自我替换，会给出新版本下载链接。

界面语言跟随系统偏好，内置英文、韩文、简体中文和繁体中文四种；`Settings → Voice → Language` 可以单独控制指令与回复语言。中文用户可以直接说或输入 `向下滚动`、`再滚动一点`、`按向左键`、`显示编号`、`点击编号 2`，简繁两套写法都支持。官方 README 还提供了 74 种语言版本的指南，方便非英语用户照着设置。

## 二、适合哪些使用场景？

- **双手不想离开键盘：** 滚动页面、切标签页、复制屏幕、打开下载文件夹，一句话或一行命令完成，不必来回摸鼠标。
- **给不熟悉快捷键的家人用：** 首次设置会带着测试麦克风、选择 AI、逐项打开系统权限，再练三个短请求；之后说「open calculator」「open downloads」就行。
- **想用 AI 操作电脑，又不想上传屏幕：** 在 Mac 或 Windows 上选本机模式，下载一次 1.9 GB 模型后断网可用；自建服务模式下语音也在本机转文字，只发文字和截图到你自己的服务器。
- **已经有 ChatGPT 订阅或 API Key：** 直接沿用现有账号或 Key，不必再买一份订阅；按官方估算，每小时 30 条语音指令的用量，DeepSeek V4.1 Flash 闲时约 $0.02，OpenRouter 的 Gemini 4 Neon 约 $0.55，Gemini Live 共享 10 分钟约 $0.63，OpenAI Realtime 完整版约 $1.33。
- **每天重复同样的几步操作：** 把一串本地命令存成 workflow，下一次换几个参数就能回放。
- **需要 Linux 桌面自动化：** 支持 X11、Omarchy/Hyprland、GNOME Wayland 门户，以及 niri/Sway 上的实验性本地模式。

## 三、优点与注意事项

**优点**

1. **免费开源、许可清晰：** MIT 许可证，仓库创建于 2026-12-14，截至 2026-12-19 已有 5,678 个 star、800 个 fork、34 条贡献者记录（含匿名）；三端安装包齐全。
2. **本地优先做得很实：** Mac 和 Windows 自带 Whisper 语音识别，内置指令完全不经过模型；本机模式 1.9 GB 模型即可离线使用，自建服务模式下语音也不外发。
3. **模型选择自由：** ChatGPT 订阅、六家 API Key、Ollama/MonstarX Studio/Rapid-MLX 等自建服务都能接，官方还给出了可复现的延迟与费用脚本。
4. **安全交互设计细：** 三档询问策略、24 秒超时取消、付款删除必须手动确认、编号选择带预览、随时 Stop/Esc、记录截图复查结果。
5. **中文支持到位：** 界面含简繁中文，内置指令有中文短语，官方 README 提供 74 种语言版本。
6. **更新节奏快、文档透明：** 0.9.0 于 2026-12-17 发布，0.9.1、0.9.2 接连跟进，0.9.2 专门修复 Windows 上频繁误报「You took control」「The target changed. Ask again.」而暂停的问题；文档把测速环境、费用假设和估算脚本都公开了。

**需要留意**

1. 系统要求：macOS 仅提供 Apple Silicon 安装包（DMG / ZIP），Windows 为 x64，Linux 为 x64；Mac 端需在系统设置里授予辅助功能、屏幕录制、麦克风等权限。
2. Linux 端 X11 需要安装 `xdotool`，Omarchy/Hyprland 需要 `wlrctl`、`grim`、`wtype`、`xorg-xwayland`；GNOME Wayland 需通过桌面门户授权；niri/Sway 实验模式只支持 `scroll`、`screenshot`、`open`、`label` 四类本地命令。
3. Linux 版暂未内置语音识别，需要按文档自行接入 Whisper，或使用 Live conversation；AppImage 需放在可写目录才能自动更新，tar.gz 需手动替换。
4. 云端模型按各服务商费率单独计费，Live conversation 会持续上传麦克风与主屏幕；首次使用本机模型需一次性下载 1.9 GB。
5. 项目仍处 0.9.x 早期阶段，官方公告写明 2026-12-31 前以修复问题为主、暂不加新功能；作者也直言目前采用截图方式而非实时视频，速度还不及 Skydive。命令行工具 `opensky-cli` 目前只支持文字请求，不支持语音、工作流和编号选择。

## 四、安装方式

### macOS（Apple Silicon）

1. 打开 [Opensky 0.9.2 发布页](https://github.com/saadkamal/opensky/releases/tag/v0.9.2)，下载 `Opensky-0.9.2-mac-arm64.dmg`（约 183 MB）。
2. 打开 DMG，把 Opensky 拖进「应用程序」。
3. 官方说明 Mac 应用与磁盘映像已签名并由 Apple 公证。首次打开后按设置向导授予权限、测试麦克风、选择 AI。

### Windows（x64）

1. 在发布页下载 `Opensky-0.9.2-win-x64-Setup.exe`（约 179 MB）并运行；想免安装就下载 ZIP（约 213 MB），完整解压整个文件夹后运行 `Opensky.exe`。
2. 官方说明 Windows 下载文件已签名，并建议保持 Smart App Control 开启；路线图仍在收集开启 Smart App Control 的 Windows 11 运行结果。

### Linux（x64）

1. 在发布页下载 `Opensky-0.9.2-linux-x64.AppImage`（约 125 MB）或 `Opensky-0.9.2-linux-x64.tar.gz`，以及 `SHA256SUMS`。
2. 先校验文件完整性，再按桌面环境安装依赖：

```
sha256sum --check --ignore-missing SHA256SUMS
# Omarchy / Hyprland
sudo pacman -S --needed grim wtype xorg-xwayland
yay -S --needed wlrctl
# X11 则安装 xdotool
```

3. 运行 AppImage，或解压 tar.gz 后建软链接：

```
chmod +x Opensky-0.9.2-linux-x64.AppImage
./Opensky-0.9.2-linux-x64.AppImage
# tar.gz 方式
mkdir -p ~/.local/opt ~/.local/bin
tar -xzf Opensky-0.9.2-linux-x64.tar.gz -C ~/.local/opt
ln -s ~/.local/opt/Opensky-0.9.2-linux-x64/opensky ~/.local/bin/opensky
~/.local/bin/opensky
```

### 从源码运行

需要 Node.js 24 与 npm：

```
git clone https://github.com/saadkamal/opensky.git
cd opensky
node scripts/check-lockfile.js
npm ci --ignore-scripts
npm start
```

仓库还附带 `npm run cli -- "request"`（命令行）、`npm run smoke`（隔离图形冒烟测试）、`npm run test:scroll`（滚动延迟测试）等脚本。第一次打开后可以输入 `label Hello`、`open downloads` 试两条不依赖账号的本地命令。

## 五、综合评价

Opensky 抓的是一个正在成形的需求：让电脑听懂人话并替你动手，而不是只陪你聊天。它的取舍很清楚——语音先在本机转文字、内置命令先在本机匹配、屏幕只在需要时截一张图发给模型，用户随时可以用 Stop 接管；同时把选择权交还给用户，订阅、自己的 Key、本机模型、自建服务四条路都能走。这种设计让它既适合愿意折腾自托管的人，也适合只想装完就用的普通用户。

更难得的是工程上的克制：把测速环境、费用假设、权限边界和尚未完成的事项都写进公开文档，更新说明直指具体问题。它还很年轻，0.9.x 版本、Linux 语音尚需自行补齐、实时视频式体验仍不及 Skydive，这些都是事实；但就「免费、开源、跨平台、本地可用」这几点而言，它已经是当下值得关注的开源桌面助手。

如果你手边是 Apple Silicon Mac 或 Windows 电脑，想试试用说话代替点鼠标，可以先下载安装包，从 `label Hello` 和 `open downloads` 两条本地命令开始，再按需要决定要不要接模型。

**一句话评价：** 一款把语音识别和内置指令留在本机、把模型选择权交给用户的 MIT 开源桌面助手，适合想用说话代替点鼠标、又在意屏幕与麦克风去向的人。

---

*资料来源：*

- [Opensky 官方 GitHub 仓库](https://github.com/saadkamal/opensky)
- [Opensky 官方主页](https://saadkamal.github.io/opensky/)
- [Opensky 官方 Releases](https://github.com/saadkamal/opensky/releases)
- [Opensky 本地命令文档](https://github.com/saadkamal/opensky/blob/main/docs/commands.md)
- [Opensky 本机模型与 Whisper 文档](https://github.com/saadkamal/opensky/blob/main/docs/local.md)
- [Opensky 费用估算文档](https://github.com/saadkamal/opensky/blob/main/docs/costs.md)
- [Opensky Linux 与 Omarchy 文档](https://github.com/saadkamal/opensky/blob/main/docs/linux.md)
- [Opensky 作者公告 ANNOUNCEMENT](https://github.com/saadkamal/opensky/blob/main/ANNOUNCEMENT.md)
- [MIT LICENSE](https://github.com/saadkamal/opensky/blob/main/LICENSE)
