---
title: "Concat：免费开源的剪辑软件，字幕、配音和抠像都在自己电脑上算"
description: "Concat 是一款本地运行的免费开源剪辑软件，自动字幕、语音合成与音色克隆、人像抠像全部在本机完成，本文整理它的功能、场景、优缺点与安装方式。"
pubDate: 2026-12-08T09:24:37+08:00
tags: [影音, 效率工具, 开源软件]
---

![Concat 编辑器主界面：左侧素材库，中间预览，右侧文字检查器，下方是多轨时间线](/GitBoy/images/concat-local-video-editor-review/01-editor.jpg)

剪一条短视频，卡住人的往往不是创意，而是工具。免费软件导出带水印，去水印要订阅；自动字幕得先把素材传到云端排队；配音要么自己录，要么再买一份 TTS 会员。如果画面里有客户、有同事、有内部系统录屏，上传之前还得多想一步：这些文件会落到谁的服务器上。

**Concat 是一款免费、开源的本地视频剪辑软件**，用 Rust 写成，界面基于 Slint，编解码交给 FFmpeg。它把剪辑、自动字幕、语音合成与音色克隆、人像抠像、特效与关键帧塞进同一个桌面应用，AI 部分全部在本机推理：模型从设置里下载一次，之后断网也能用，素材不出硬盘。官方给它的定位很直白——macOS、Windows、Linux、Android 四个平台，没有水印、不用账号、不上传。

> 本文依据 Concat 官方 GitHub 仓库、官网指南（concatapp.com/guides）和 GitHub Releases 发布说明整理，属于资料型评价。我未在四个平台上把完整项目跑一遍，界面截图取自官方仓库与官方指南，功能与版本一律以官方仓库为准。

## 一、核心功能

### 1. 自动字幕：本机转写，结果就是可编辑的标题

时间线托盘上的 `T` 按钮打开 Captions 面板，选中带声音的片段，选模型、选字幕位置（Bottom / Centre / Top）、选字号（Small / Medium / Large），点 Generate captions 就开始转写。进度条会依次走过「Reading the clip's sound」「Loading the model」「Transcribing」，官方指南给的参考是 15 秒素材在 Base 模型上几秒钟完成，转写期间还留两个线程给播放。

模型有三档，每档都分纯英文版和自动识别语言的多语版：Tiny 78 MB、Base 148 MB、Small 488 MB。官方把 Base 称作「甜点档」，Small 更准但慢几倍，官方指南还提示大模型想要 16 GB 内存。

![Captions 面板：选模型、字幕位置和字号，右侧是片段的音频检查器](/GitBoy/images/concat-local-video-editor-review/02-captions-panel.jpg)

转完之后，每一句口播会变成一条标题，按词的时间轴切开，落在第一条有空位的轨道上。字幕本质上就是普通标题，点开就能改错字；面板里也有 Import SRT 和 Export SRT，可以把外部字幕文件按原时间铺进时间线（整个导入算一步撤销），或把整条字幕轨导出成 `.srt`。0.2.13 起字幕独占一条字幕轨，改一条样式整条轨跟着变，也算一次撤销。

桌面端的 Captions 是一张浮在窗口上的卡片，不是会冻结界面的模态框：转写跑着的时候，时间线、播放头和选区都还能动，卡片可以拖着换位置，关掉它转写也不会停。手机上它才退化成底部弹出的面板。

![转写完成后，每句话变成一条字幕落在时间线上](/GitBoy/images/concat-local-video-editor-review/03-captions-timeline.jpg)

### 2. 配音与音色：本地 TTS，也能拿几秒录音克隆

Text to speech 面板的用法和写字一样：Script 里输入文本，需要笑声、叹气就在句子中写 `[laugh]`、`[chuckle]`、`[sigh]`，模型选 Chatterbox Turbo (studio)，朗读人选 Bria 之类，点 Generate speech 生成。打开 Use sample voice，素材箱里任意一段音频都能当音色样本，这是官方描述里的「克隆」入口。

![Text to speech 面板：脚本、表情标记、模型与朗读人选择](/GitBoy/images/concat-local-video-editor-review/04-tts-panel.jpg)

Studio voice 模型约 1.1 GB，分九个文件，桌面版自带四个朗读人；Android 端直接用手机自带语音，不需要下载。官方 README 写的是「几秒钟录音就能得到任意音色」，实际效果取决于样本：安静环境、单人、无背景音乐的十几秒素材，比带混响的现场录音靠谱得多。

不需要模型的那部分也顺手：音频检查器里有三个开关，Normalize loudness 把片段拉到广播响度，Reduce noise 去掉房间底噪，Enhance voice 提一点人声存在感，三个全开就是官方说的「一键清理」。想要效果还可以挂音频效果链，官方指南列的分类是 Voice（Chipmunk、Deep、Robot、Telephone、Megaphone、Whisper、Sweet、Radio、Lo-fi、Vinyl、Underwater、Pitch）和 Space（Room、Hall、Plate、Cathedral、Stadium、Echo）。

### 3. 抠像与遮罩：人像、物体、手涂三套模型

去背景有三条路：人像抠像（15 MB）、物体抠像（179 MB）、手涂笔刷（40 MB），绿幕可以直接用色度键。每个片段还能叠多个遮罩，各自独立选择模式并打关键帧，做局部调色、局部模糊这类效果时不用导出再回导。

这里有个平台限制要记清：Intel Mac 上，抠像、笔刷、Enhance 和 Studio voice 都要求 macOS 13.4 以上；macOS 12 能装能开，但这四项会提示系统版本不够。

### 4. 时间线：关键帧、速度曲线、代理都齐

多轨、多时间线，split / trim / ripple / merge、冻结帧、倒放、分离音频这些基础操作都有，磁吸时间线可以随时开关。关键帧覆盖位置、缩放、尺寸、旋转、不透明度、音量和效果参数，自带曲线编辑器；速度可以是固定值，也可以手绘曲线做速度坡道。

4K 素材靠内置代理（proxies）保证拖动不卡。0.2.12 还加了节拍检测：打开 Audio 里的 Beats，它在本机听一遍配乐，把每一拍和小节标在片段上，可以一键 Cut on beats，把整段按拍子切开再一步撤销。官方给的速度参考是 Apple M5 上三分钟的歌约 1.5 秒。

### 5. 导出与效果库：三种编码，最高 4K 60

导出面板给 H.264（「哪都能播」）、HEVC（「体积减半」）、AV1（「最小」）三个编码，最高 4K 60、10-bit；优先调用显卡编码器，显卡不行就回落到 CPU，导出中途掉显卡也能接着跑。码率默认值按 YouTube 的上传建议来：720p 5 Mbps、1080p 8、1440p 16、4K 40，30 fps 以上再加一半，HEVC 和 AV1 更低一些，10-bit 高四分之一。输出固定 `.mp4`，也固定 limited range，没有 CBR、没有画质档位这类开关。

声音可以单独拿走：右键片段选 Save Audio As…，直接导出这段的 WAV。0.2.13 起，中断的导出会从断点续，而不是从第一帧重来。

效果库官方写的是 100+ 效果、滤镜与转场，25 个音效；0.2.13 一次加了 22 个，包括 Flash 系列闪光、6 个转场（Flash、Luma Wipe、Doors、Blinds、Mosaic、Ripple）和 11 个效果（Glitch、VHS Tracking、Old Film、Lens Flare、Split Screen、Mirror、Kaleidoscope、Blur Frame、Light Leak、Zoom Pulse、Duotone）。这些数字来自官方 README 和发布说明，我没有逐个点数。

## 二、适合哪些使用场景？

- **做口播、短视频、Reels 和 Shorts：** 素材不想上传，字幕又要得急，本机转写加可编辑字幕能省掉一轮返工。
- **需要旁白但不想买 TTS 会员：** 写完稿直接生成，或用自己几秒钟的录音当音色样本。
- **画面涉及客户、同事、内部系统：** 素材含人脸、聊天记录、后台界面，要求文件不出本机。
- **绿幕、抠像合成：** 人像和物体两套抠像模型加手涂笔刷，够做常见的口播背景替换。
- **教程、录屏剪辑：** 多轨叠字幕、放大局部、画圈标注都能在一条时间线上完成。
- **临时在手机上剪一条：** Android 版是独立的手机布局，不是把桌面界面缩小。

反过来说，如果你的流程依赖多人协作、云端审片、素材共享，或者要做专业调色、多机位长片，这套工具现阶段不合适——官方自己写明它还在 beta，能用，但还有棱角，仓库里挂着的 open issue 也有三百多个。

## 三、优点与注意事项

**优点**

1. 免费开源，AGPL-3.0-or-later；不想遵守 AGPL 的闭源商用可以单独谈商业许可，条款写在仓库的 LICENSING.md 里。
2. 真正本地：字幕、语音、抠像、增强都在本机跑，模型下载一次后离线可用，不需要账号，也没有水印和导出时长限制。
3. 平台覆盖在开源剪辑里算全：Windows x64、macOS（Apple Silicon 与 Intel）、Linux（x86_64 与 ARM64，AppImage / deb / rpm / Arch 包，另有社区 Flatpak 源）、Android 8.0 以上的 arm64 手机。
4. 门槛不高：官方最低要求只是 64 位处理器、4 GB 内存、500 MB 空间，没有可用显卡也能靠 CPU 画界面和监视器，只是慢。
5. 更新极勤：2026-08-25 建仓，到 v0.2.13（2026-11-27）已经发了 13 个版本，2.5 万星、3 千多 fork；0.2.13 的 Windows 安装包发布十一天下载约 7 万次，说明确实有人在用。
6. 面向自动化的接口是现成的：内置 MCP 服务器（`concat --mcp`），另有 JSON-RPC API，源码构建还带命令行工具。
7. 界面有 27 种语言，中文是其中一套；官方文档站也按「安装 / 剪辑 / 字幕 / 导出」分好了页面，第一次用不至于全靠猜。

**需要留意**

1. 仍是 beta，界面和功能会变；不要把路线图上的项目当成已经可用的功能。
2. 安装包没有代码签名：Windows 首次运行会被 SmartScreen 拦下，需要点「更多信息 → 仍要运行」，开了 Smart App Control 的机器会直接拒绝；macOS 可能提示「已损坏」，官方给的办法是执行 `xattr -dr com.apple.quarantine /Applications/Concat.app`。
3. AI 功能要单独下模型，全部装齐是 3 GB 量级（官方指南一处写约 2.8 GB、另一处写约 3.4 GB，口径不一致），只有 500 MB 空间时只能跑最基础的字幕。
4. 平台有缺口：Windows ARM64 从 0.2.7 起暂停；从 0.2.13 起不再提供 iPhone / iPad 安装包，0.2.12 是最后一个；Android 只出 arm64 的 APK，官方说明这批安装包没有经过自动化启动检查。
5. AGPL 只覆盖代码，编解码专利不在授权范围内；第三方组件各按自己的许可走，其中 Slint 走 GPL-3.0 选项、抠像用的 RVM 权重是 GPL-3.0 且按需下载，闭源分发需要先看 THIRD_PARTY_NOTICES.md。
6. README 里「Voice isolation（把人声从音乐或噪声里分离出来）」这句，在官方指南里对应的只有 Normalize loudness、Reduce noise、Enhance voice 三个开关，没找到独立的分轨分离说明；按文档理解，不要指望它能像专业工具那样拆出干净的人声和伴奏。

## 四、安装方式

官方给两条路：官网的下载选择器会识别系统和处理器，直接给对应的包；也可以去 GitHub Releases 自己挑，每个包旁边都有 SHA256SUMS 可以核对。

### Windows

下载 `Concat-0.2.13-windows-x86_64-setup.exe` 或 `.msi`，双击安装。没有签名，首次运行按上面说的放行。MSI 装的下次可以用新 MSI 覆盖升级，setup 版在应用内更新。

### macOS

下载 `Concat-0.2.13-macos-arm64.dmg`（Apple Silicon）或 `Concat-0.2.13-macos-x86_64.dmg`（Intel），拖进「应用程序」。要求 macOS 12 以上，Intel 机器上抠像、Enhance、Studio voice 需要 13.4。第一次打开如果被拦：

```bash
xattr -dr com.apple.quarantine /Applications/Concat.app
```

### Linux

```bash
chmod +x Concat-*.AppImage && ./Concat-*.AppImage
sudo apt install ./Concat-*.deb
sudo dnf install ./Concat-*.rpm
sudo pacman -U Concat-*.pkg.tar.zst
```

Debian / Ubuntu 用第一条里的 deb，Fedora / openSUSE 用 rpm，Arch 用 pkg.tar.zst。社区 Flatpak 源叫 Flatpark，包的是每个版本的 x86_64 deb。

### Android

下载 `Concat-0.2.13-android-arm64.apk`，Android 8.0 以上，首次安装需要允许「安装未知来源应用」。

### 从源码构建

需要 Rust 1.93 以上、FFmpeg 7+ 开发库、cmake 和一个 C++ 编译器：

```bash
cd src
cargo run -p concat
```

macOS 上先 `brew install ffmpeg`；Windows 和 Linux 一般要指向 BtbN 的 shared 构建，用 `FFMPEG_DIR` 指定路径。

官方项目地址：[github.com/jub0t/Concat](https://github.com/jub0t/Concat)

## 五、综合评价

Concat 抓住的是一批很具体的用户：要剪短视频，又不愿意把素材交给云端的人。它没有去追专业剪辑软件的功能深度，而是把「自动字幕、配音、抠像」这三件最常被 SaaS 收费的事，做成本机可离线运行的功能，再配一条够用的多轨时间线和 4K 60 导出。对日常做口播、教程、产品短片的普通用户来说，这套组合已经能覆盖八成工作量。

它的短板也很清楚：beta 阶段、安装包没签名、平台有缺口、模型要单独下几个 GB。这些都不是致命问题，但第一次装的时候需要一点耐心，尤其是 Windows 的 SmartScreen 和 macOS 的隔离属性提示。

如果你现在的做法是「免费软件加水印，或者订阅一个云端剪辑」，Concat 值得装一次试试：先从官网下载对应平台的包，装上之后在设置里下 Base 英文或多语字幕模型，拿一段自己拍的素材跑一遍转写和导出，看看速度能不能接受，再决定要不要把工作流搬过来。

**一句话评价：** 一款把字幕、配音、抠像全部放在本机跑的免费开源剪辑软件，适合素材不愿上传、又需要快速出片的日常剪辑，但要接受它还在 beta、安装包未签名这些前提。

---

*资料来源：*

- [Concat 官方 GitHub 仓库](https://github.com/jub0t/Concat)
- [Concat 官网](https://concatapp.com/)
- [Concat 官方 Releases](https://github.com/jub0t/Concat/releases)
- [Concat 官方系统要求指南](https://concatapp.com/guides/system-requirements)
- [Concat 许可说明（LICENSING.md）](https://github.com/jub0t/Concat/blob/main/LICENSING.md)
