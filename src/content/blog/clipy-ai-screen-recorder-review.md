---
title: "Clipy：开源 AI 录屏工具，录完就有分享链接、文字稿和关键时刻截图"
description: "Clipy 是开源录屏工具：录屏时自动生成免注册观看的分享链接、摘要、逐字稿和关键时刻截图，并把同一份记录写成 AI 代理能读的 AREC 文件；还带剪贴板历史、截图标注和按住说话听写。附功能、场景、价格与安装方式。"
pubDate: 2026-12-24T08:46:52+08:00
tags: [开源软件, 效率工具, 工具, macOS]
---

![Clipy 录屏示意：在结账页上边操作边讲解，左下角是摄像头气泡，橙色箭头标出问题位置](/GitBoy/images/clipy-ai-screen-recorder-review/01-hero.jpg)

远程协作里最常见的场景，是「你把这个情况跟我说一下」。打字要写一长串步骤，截图只能看到静态一帧，录视频最省事，可视频发出去又成了一笔糊涂账：对方要拉到对应时间点才知道你在说什么，想搜某句话搜不到，想交给 AI 代理处理更不可能——它只看到一个视频文件。

**Clipy** 是一款开源的 AI 原生录屏工具。它把「录屏」和「讲清楚」合在一步里：录制时同时拍下屏幕、摄像头和麦克风讲解，记录鼠标点击、高亮和手绘标注，停手之后自动生成一条任何人打开就能看的分享链接，以及带时间戳的标题、摘要、逐字稿、章节和关键时刻截图；同一份录制还会写成一份 `recording.arec` 纯文本文件，Claude Code、Codex、Cursor 这类 AI 代理可以直接读。

> 本文依据 Clipy 官方 GitHub 仓库（README、desktop/README、docs/meetings.md）、官网定价页与文档站（Clipy Local、Quickstart、Installation、AREC 等）以及 Releases 发布说明整理，属于资料型使用评价，未逐项实机测试；功能、价格与系统要求以官方仓库和官网当下页面为准。另需说明：开源的是 Clipy Local 桌面端、命令行工具与插件（Apache-2.0）；提供分享链接、云端 AI 与团队空间的托管版 App 本身并不开源。

## 一、核心功能

### 1. 录屏：标签页、窗口、区域、整屏，按住 Control 就能高亮

Clipy 的录制入口有 Chrome 扩展、Mac / Windows 桌面应用、网页版、iPhone / iPad 和 Android 应用。开始前先选来源——一个标签页、一个窗口、一块区域或整块屏幕；麦克风和摄像头各自开关，摄像头以一个圆形气泡叠在画面角落。桌面应用里按住 Control 可以高亮鼠标位置，按 ⌘⌥D（Windows 为 Ctrl+Alt+D）切换画笔，在画面上直接画箭头、方框和文字，边讲边指；这些标注会随录制一起留在关键时刻的截图里，而不需要后期再补。

桌面应用的录制快捷键全局生效：⌘⌥R 开始或停止、⌘⌥P 暂停、⌘⌥M 静音、⌘⌥C 开关摄像头、⌘⌥D 开关画笔（Windows 把 ⌘⌥ 换成 Ctrl+Alt）；Chrome 扩展里是 ⌥⇧C 开始或停止、⌥⇧P 暂停，按键都能在设置里改。

![边录边画：按住 Control 高亮鼠标，按 ⌘⌥D 调出画笔，在页面上直接画箭头和方框](/GitBoy/images/clipy-ai-screen-recorder-review/04-draw.jpg)

### 2. 分享链接：边录边传，停手时链接已经复制好了

Clipy 是边录边上传的，所以按下停止的那一刻，分享链接已经生成并自动复制到剪贴板，应用里弹出「Copy link / Open」，扩展面板下面也直接提示「Link copied to clipboard」。对方拿到链接，在浏览器里打开就能看，不需要注册账号，这也是它反复强调的一条：观看者永远没有登录门槛。

![Chrome 扩展的录制面板：选好标签页、摄像头和麦克风，停止后分享链接已经复制到剪贴板](/GitBoy/images/clipy-ai-screen-recorder-review/02-share-link.jpg)

一条录制可以设成 Public（有链接就能看）、Restricted（只允许指定的人或域名）或 Private（只有自己），也可以给链接单独加密码和到期时间。分享页本身还带这些东西：

- **评论与表情**：直接标在视频的某个时间点上。
- **观看次数**：每个套餐都能看；Pro 还能看到观看到什么位置停下、哪些登录观众看过。
- **嵌入**：把播放器放进网站、文档或帮助中心。

### 3. 文字稿：标题、摘要、逐字稿、章节、关键时刻和「问视频」

录完之后，Clipy 会把这段讲解处理成一份能读的文档，直接放在同一个观看页上：**标题与摘要**用几句话概括你录了什么、想让对方做什么；**逐字稿**每句都带时间戳，点一行就跳到那个时刻；**章节**把录制切成带名字的小节；**关键时刻**则是按点击、高亮、停顿和口头提示挑出来的画面，每个时刻留一张截图。官方定价页写明，AI 摘要、逐字稿和关键时刻属于每个套餐都包含的能力，而不是付费专属。

![观看页：左边是带标注的视频，右边是摘要与逐字稿，右上角可以直接「Copy agent prompt」或复制 .arec 链接](/GitBoy/images/clipy-ai-screen-recorder-review/03-agent-handoff.jpg)

同页还有两个偏日常的检索功能：**Chat with the video** 可以直接对这段录制提问，回答附带引用时间戳；跨录制搜索能在整库文字稿里搜一句话，直接跳到说这句话的那一刻。知识库还支持导入 YouTube、Loom 链接和本地视频，导入后同样可搜。

### 4. 给 AI 代理的版本：recording.arec

同一次录制还会生成一份 AREC（Agent Recording）文件：在公开分享链接后面加上 `.arec`，拿到的就是一份 Markdown 纯文本，按小节列出摘要、意图、请求、关键时刻（含时间、说明和截图地址）以及带时间戳的逐字稿。AREC 是开放格式，规范在 arecformat.org，当前版本 1.4，以 CC0 发布，配套校验器为 MIT 许可，任何工具都能写、任何能读文件的代理都能读。

接入方式也分几档，按自己用哪个代理选就行：

- **Claude Code**：把仓库当插件市场，`/plugin marketplace add clipy-recorder/clipy` 后 `/plugin install watch@clipy`，随后就能 `/watch` 一个 YouTube 链接、Loom 链接、X 帖子或本地视频文件；装 `clipy-record` 插件后，输入框上方会多出一个「Record with Clipy」按钮。
- **Codex、Cursor 等**：`npx @clipy/cli@latest setup codex`（或 `cursor`）安装技能和 MCP 服务器，任何能读文件的代理也可以直接读那份 `recording.arec`。
- **本地模式**：`clipy record --local` 在本机完成录制和转写，只输出文件夹里的 AREC，不经过任何账号。

![一次录屏产出三样东西：分享链接、可读的文字稿，以及 AI 代理能读的 recording.arec](/GitBoy/images/clipy-ai-screen-recorder-review/07-flow.jpg)

### 5. 顺手放进去的日常小工具：剪贴板历史、截图标注、按住说话

除了录屏，桌面应用里还有几件每天都会碰到的小工具，而且大多是免费用：

- **剪贴板历史**：Mac 上按 ⇧⌘V、Windows 上按 Ctrl+Shift+V，弹出你复制过的东西，文本和图片都在，图片带网格预览和预览窗格；最多保留 10,000 条、90 天，常用片段可以收藏置顶，选中就直接粘贴到当前应用。历史只存在本机、不上传，密码管理器标记为隐藏的条目会被跳过，选择器本身也不会出现在录屏画面里。
- **截图与 18 工具标注编辑器**：⌘⇧2（Windows 为 Alt+Shift+2）直接框选截图，在编辑器里用画笔、箭头、方框、模糊、裁剪等工具标注，然后复制、下载或生成一条分享链接。
- **按住说话（Dictate / Show）**：Mac 上按住 Fn（Windows 为右 Ctrl）说话、松开，文字直接打在光标处，转写在本机完成；按住 Option（Windows 为右 Shift）是 Show，边说边录屏，松开后粘贴出来的是你的话加上一份 AREC 文件路径。连按两次可以免按住，单次最长 10 分钟（结束前 30 秒提示），按 Esc 丢弃。
- **会议纪要**：Clipy Local 支持把一次通话录成会议记录——不派机器人进会议，而是像普通录屏一样录下系统声音；录完后它写出谁说了什么，再用你选的模型生成简短摘要、决定了什么、接下来谁做什么。转写和区分说话人在本机完成，摘要用你自己的模型（本机 Ollama / LM Studio，或自己的 Key）。

![截图标注编辑器：画笔、箭头、方框、模糊、裁剪，标完可以复制、下载或生成链接](/GitBoy/images/clipy-ai-screen-recorder-review/05-screenshot-markup.jpg)

## 二、适合哪些使用场景？

- **远程协作讲不清**：与其打三百字描述一个界面问题，不如录三十秒说一遍，对方点开链接就懂，还能直接跳到关键画面。
- **反馈问题、复现 Bug**：一边复现一边说「我期望这样，实际是这样」，逐字稿、点击和关键时刻截图会一起留下来，不用再手写复现步骤。
- **教程与产品演示**：录好的链接不用登录就能看，适合发给客户或写进帮助文档，也能用嵌入代码放进网页。
- **团队内部的异步沟通**：晨会同步、新人上手、设计走查这类「说一遍比写清楚快」的内容，录完就有一条带章节和摘要的链接。
- **客服与售后**：把问题现象录下来发给技术支持，比来回截图表单高效。
- **你在用 AI 代理干活**：给 Claude Code、Codex、Cursor 丢一条 Clipy 链接或一份 `.arec`，它能读到你说了什么、点了哪里、当时画面长什么样。
- **不想把屏幕内容传到云端**：Clipy Local 和命令行 `--local` 模式可以把视频、文字稿和截图都留在自己的电脑上，配合本机转写模型时不需要账号，也不必配置任何 Key。

如果只是偶尔录一段发进聊天窗口、不需要别人回看，系统自带录屏就够用；Clipy 解决的是「讲解需要被回看、被搜索、被交给 AI 处理」的那类需求。

## 三、优点与注意事项

**优点**

- **一次录制，三种产出**：同一条链接既是给人看的视频页，也是带摘要、逐字稿、章节和关键时刻的文档，还附一份给 AI 代理的 `.arec`。
- **开源版和托管版说同一种格式**：Clipy Local、命令行和托管版写出的都是 AREC，今天用本地版、明天换托管版，代理读法不变。
- **有彻底的本地路线**：Clipy Local 与 `--local` 不需要账号；官方文档写明，不配置模型、用本机转写时，录制内容不会离开电脑。
- **覆盖设备多**：Mac、Windows、Linux（桌面端 X11 与命令行）、Chrome 扩展、网页、iPhone / iPad、Android 都有入口，手机和电脑录出来的东西进同一个库。
- **免费就能试完整流程**：7 天试用不用绑卡，期内就有 AI 摘要、逐字稿、关键时刻、代理上下文和分享链接；试用结束后已录内容仍能播放、分享和下载。
- **更新很勤**：仓库 2026-11-22 创建，到 12 月下旬已有 1,000 多次提交、200 多位贡献者，最新版本 1.1.103 于 2026-12-10 发布。

**注意事项**

- **开源范围要分清**：Apache-2.0 覆盖仓库里的 Clipy Local 桌面端、各功能包、命令行与插件；带分享链接、云端 AI、团队空间的托管版应用本身不开源。文中提到的价格与在线功能都指托管版。
- **账号前提**：托管版录制需要用 Google 账号一键登录（只看链接的人不需要）；不想注册账号，可以直接用开源的 Clipy Local 或命令行 `--local`。
- **各端系统要求**：Mac 应用需 macOS 12.3 及以上（录系统声音需 macOS 13 及以上），Apple Silicon 与 Intel 都有安装包，签名并公证；Windows 应用需 Windows 10 build 1903 及以上或 Windows 11（x64）；Chrome 扩展需 Chrome 116 及以上；手机端需 iOS / iPadOS 16 及以上、Android 8.0 及以上；网页版推荐在电脑上用 Chrome、Edge 或 Brave。
- **本地版需要动手**：Clipy Local 没有现成安装包，要从源码构建，需要 Rust 1.88 及以上、Node.js 20.19 及以上和 pnpm，首次构建占数 GB 磁盘；Linux 在 X11 会话下可用，Wayland 支持仍在进行中。命令行 `--local` 需要 Node.js 18.17 及以上和 ffmpeg。
- **本地转写要下载模型**：离线转写需要一次性下载语音模型（`english-fast` 约 104 MB，`multilingual` 约 161 MB）和约 35 MB 的语音引擎，也可以改用自己 Key 的转录服务。
- **试用与付费规则**：7 天试用是一次性额度、不是每月重置，删掉旧录制不会返还额度；试用结束或额度用完后继续录制需要 Pro，月付 9 美元、年付 72 美元（官网目前有首年 49 美元的促销，部分地区年付另有折扣）。4K 录制、Loom 整库迁移、观看分析、视频合并等下载类工具属 Pro。
- **同名产品区分**：这里的 Clipy 是 clipy.online 的录屏工具；另有一个早期 Mac 剪贴板工具也叫 Clipy（clipy-app.com），两者不是同一个产品，下载时认准官网域名。

![Clipy 官网定价页的四档方案：免费试用、Pro、Teams 与 Enterprise（截图时间 2026-12-24）](/GitBoy/images/clipy-ai-screen-recorder-review/06-pricing.jpg)

## 四、安装方式

Clipy 有两条安装路线：直接用官方托管版，或自己构建开源版 Clipy Local。区别集中在账号、产出物落点和费用上。

![同一套 AREC 文件格式，托管版与开源版 Clipy Local 的分工对比](/GitBoy/images/clipy-ai-screen-recorder-review/08-two-routes.jpg)

### 托管版：网页、扩展和桌面应用

1. 打开 [clipy.online](https://clipy.online)，用 Google 账号一键登录。
2. 选一个顺手的入口：
   - **网页版**：在电脑上打开 clipy.online，点 Start recording，浏览器会询问共享哪个标签页、窗口或屏幕，无需安装。
   - **Chrome 扩展**：从 Chrome 应用商店安装「Clipy Screen Recorder」，固定到工具栏后登录即可录标签页、窗口或整屏。
   - **桌面应用**：从官网下载页获取 Mac 或 Windows 安装包；Mac 也可以用 Homebrew 安装：

```bash
brew install --cask clipy-recorder/tap/clipy-recorder
```

Windows 安装包提供安装版 `.exe`、可静默部署的 MSI 和免安装的 `.zip` 便携版；手机端在 App Store 和 Google Play 搜 Clipy 即可。

### 开源版 Clipy Local：从源码构建

需要 Rust 1.88 及以上、Node.js 20.19 及以上、pnpm。Windows 还需要 Visual Studio Build Tools（含「使用 C++ 的桌面开发」工作负载）和 LLVM 18.1.8；Linux 需要先装好 WebKitGTK、PipeWire、X11 与 FFmpeg 开发包，具体包名见仓库 `desktop/README.md`。

```bash
git clone https://github.com/clipy-recorder/clipy.git
cd clipy/desktop
pnpm install --frozen-lockfile
pnpm setup:native-deps   # 一次性下载或链接 FFmpeg
pnpm tauri:dev           # 直接运行
pnpm tauri:build         # 生成 .app / .dmg、NSIS 安装包，或 Linux 的 deb、AppImage、rpm
```

macOS 上构建出的 `Clipy Local.app` 为 ad hoc 签名，每次重新构建后可能需要在「系统设置 - 隐私与安全性」里把屏幕录制、辅助功能开关重新切一次；Windows 上自建的安装包未签名，SmartScreen 会给出提示。

### 命令行与本地模式

准备 Node.js 18.17 及以上和 ffmpeg 之后：

```bash
npm i -g @clipy/cli
clipy models download english-fast   # 本机语音模型，约 104 MB
clipy speech install                 # 语音引擎，约 35 MB
clipy doctor --local                 # 检查 ffmpeg、语音引擎和屏幕捕获
clipy record --local --mic --max 120 # 回车或 Ctrl-C 结束
```

最后一行会打印 `recording.arec` 的路径，默认每次录制单独一个文件夹，放在 `~/clipy/recordings/` 下。想给 AI 代理装上「看视频」的能力，可以在 Claude Code 里执行：

```
/plugin marketplace add clipy-recorder/clipy
/plugin install watch@clipy
```

或者为已登录的托管账号一键配置：

```bash
npx @clipy/cli@latest setup claude
```

官方仓库地址：[github.com/clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

## 五、综合评价

Clipy 抓住的是一个很具体的断裂：录屏谁都会，录完之后讲解往往就散掉了——人要看只能拉进度条，想搜一句话搜不到，想让 AI 代理帮忙也拿不出它能读的东西。它的做法是把一次录屏同时做成三份产物：一条免登录观看的分享链接、一份带摘要与逐字稿的文字记录，以及一份格式公开的 `recording.arec`；前两者给人，后者给代理，而且开源版和托管版写的是同一种格式。

另一处用心在「本地」这条线上：Clipy Local 桌面端、命令行 `--local`、本机转写模型、可选的本地模型做关键时刻判断和会议纪要，让不想把屏幕内容传到云端的人也能跑通全流程；托管版则把分享链接、团队空间、Loom 迁移、权限和观看分析补齐。剪贴板历史、截图标注、按住说话这几件顺手装进来的小工具，也让它从「一个录屏软件」变成会长期挂在后台的常驻工具。

综合来看，经常要向别人演示、反馈屏幕内容，或正在用 AI 代理协作的人，值得试用一次：用 Chrome 扩展录 30 秒讲解，看看生成的链接、文字稿和 `.arec` 合不合习惯，再决定用托管版还是把 Clipy Local 装在自己电脑上。

**一句话评价：** 一款把「录屏」做成「可回看、可搜索、可交给 AI」的开源工具，开源本地版和托管版两条路线都能走通，是今年最值得放进工具箱的录屏新面孔之一。

---

*资料来源：*

- [Clipy 官方 GitHub 仓库](https://github.com/clipy-recorder/clipy)
- [Clipy 官网](https://clipy.online/)
- [Clipy 定价页](https://clipy.online/pricing)
- [Clipy Local 文档（开源版）](https://clipy.online/docs/clipy-local)
- [AREC 开放格式规范](https://arecformat.org/spec)
- [Clipy Releases 发布记录](https://github.com/clipy-recorder/clipy/releases)
