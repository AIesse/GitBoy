---
title: "Luna 同传：开源实时同声传译，边说边出双语字幕和译音"
description: "开源实时同声传译工具 Luna Translator（Luna 同传）：边说边出双语字幕与译音，覆盖会议、对话、快速同传三种模式，支持 Web、iOS、Android、macOS，并提供 Apache-2.0 社区版 Docker 自托管。"
pubDate: 2026-12-28T08:56:31+08:00
tags: [开源软件, 效率工具, 工具]
---

![Luna 同传界面总览：Mac 端“快速同传”与 iPhone 端实时同传，画面下方为可拖动的悬浮字幕条（官方素材）](/GitBoy/images/luna-translator-realtime-interpreting-review/01-hero.jpg)

听一场外语讲座或参加跨国线上会议，最难受的不是听不懂单词，而是节奏跟不上：讲者已经翻到下一页，你还在琢磨上一句；想插话，又怕口音和表达卡壳。请一位同声传译价格不低，市面上不少翻译 App 又只给文字字幕、没有声音。Luna 同传想解决的就是这件事——让声音一边进来，一边把字幕和译文语音送出去。

**Luna Translator（中文名“Luna 同传”）是 VUI Labs 开源的实时语音同声传译工具**。它把麦克风或电脑里正在播放的声音实时转成原文字幕、目标语言译文，并用合成语音把译文念出来；官方客户端覆盖网页、iOS、Android 和 macOS，同时以 Apache-2.0 许可证开放了 Web、移动端客户端与 Go 中继后端的源码，可以用 Docker 自托管。

> 本文依据 Luna Translator 官方 GitHub 仓库（中文 README，docs 下的模型接入、部署与验收文档）、Luna 同传国内官网及 App Store 页面信息整理，数据截至 2026-12-28。本文属于资料型评价，未在本地部署实测；功能、额度与价格以官方发布为准。

## 一、核心功能

### 1. 边说边译：双语字幕与实时译音

Luna 的核心是“语音到语音”的同传：讲话人还在继续说，听众就能看到逐句出现的双语字幕，并听到目标语言的译音，不必等一整句话讲完。官方仓库说明，托管版由自研同传模型输出译文与低延迟语音合成；经说话人授权后可保留原音色，实际可选的音色随版本变化。官方客户端还可以提前设置自定义热词，把会议里的人名、产品名和行业术语指定成固定译法（具体可用范围以支持的版本与模式为准）。

据官方公布的评测口径：RealSI 长语音测试中，中译英平均首次出字 1.54 秒、英译中 2.23 秒（同机环境）；经公开 API 的流式文本 LAAL 为 2.07 秒，XCOMET-XXL×100 为 90.9。这些数字来自官方基准页，属于厂商自评，可以当作延迟与质量的参考量级。

界面层面，官方截图里的 Mac 悬浮字幕条提供“原文 / 译文 / 双语”三档显示切换，会话面板里可以调译音开关、输出设备和字幕字号；社区版 Web 端则支持 0.75x–1.5x 译音倍速。

![iPhone 真机同传演示截帧（左）与 iOS 端双语字幕、译音控制界面（右，官方素材）](/GitBoy/images/luna-translator-realtime-interpreting-review/03-ios-captions.jpg)

### 2. 三种模式：会议、对话、快速同传

官方 App 首页把入口分成三块：会议、对话、快速同传；官方截图里的 Mac 端侧栏还列有“直播字幕”入口。据官网说明，会议模式面向跨国会议，主持人创建会话、确认输入语言，参会者通过邀请加入，各自选择收听语言看字幕、听译音；对话模式面向面对面交流，双方各选一种语言轮流说话，各看各的字幕；快速同传则是一人说、多人听，适合讲座、客户演示和临时交流。

社区版 Web 端提供单人同传与中英双向“对话”两种会话形式，与移动端的模式划分相呼应。

![官方 iOS 与 Android 首页：会议、对话、快速同传三个入口；游客模式每天可用 5 分钟（官方素材）](/GitBoy/images/luna-translator-realtime-interpreting-review/02-home-screens.jpg)

### 3. 分享给听众，会后回听与导出

一场同传讲完，内容不会丢。官网写明，iOS 与 Mac 支持实时分享：同传时生成二维码或链接，听众不用登录就能看实时字幕、听译音；结束后可以回看双语字幕，回听现场保存的原声或译音。

社区版把这条链路做得更细：分享链接可以撤销，历史记录支持关键词搜索和按 input.wav 时间戳跳播，会话可以导出双轨 SRT / WebVTT 字幕；Web 端还提供 OBS 透明字幕源“/overlay”，直播时把字幕叠进画面，不必给 OBS 装插件。

### 4. Mac 电脑声音与悬浮字幕

外语讲座、线上直播或网课，最直接的输入来源其实是电脑自己发出的声音。官网写明 Mac 端支持以电脑声音为输入，把实时字幕悬浮在视频窗口上方，官网还单独放了一个悬浮字幕演示页。

社区版 macOS 客户端用 ScreenCaptureKit 直接捕获系统音频，不需要装虚拟声卡，并会自动隔离自身播放的译音，避免把译文又录回去；官方列出的适用对象包括 Zoom、Microsoft Teams、Google Meet、腾讯会议，以及 B 站、YouTube 等直播与网课。

![Mac 端“快速同传”窗口：左侧字幕区，右侧会话面板可切换音源、输出设备、译音开关与字幕字号（官方素材）](/GitBoy/images/luna-translator-realtime-interpreting-review/04-mac-quick-interpret.jpg)

### 5. 多语言、全平台，以及可自托管的社区版

官网写明官方版支持 14 种语言输入、18 种语言输出；而仓库 README 与 docs/providers.md 对 Luna 公共 API 的写法是 14 种输入、19 种输出，两处口径相差一项，接入前建议以对应文档页面为准。

客户端方面，官方版上架中国大陆、中国香港与美区 App Store（iOS 15.1+），提供 macOS 13+ 的 DMG、面向大陆与海外的 Android APK（国际版要求 Android 7.0+）以及网页版。开源的社区版包含 Web 前端、Go 中继后端以及 iOS、macOS、Android 三个原生客户端，四端连接同一个自建工作区。

社区版不自带模型，而是把“用哪家模型”留给你：默认接 Luna 公共 API，也可以填 OpenAI Realtime、Google Gemini Live 或阿里云百炼的密钥。所有模型密钥只保存在 Go 后端，浏览器和手机客户端拿不到。

![社区版 Web 界面的一次模拟会话：页面顶部标注固定示例字幕与提示音，原音频与译文音频可分别回放（官方仓库素材）](/GitBoy/images/luna-translator-realtime-interpreting-review/05-community-web.jpg)

![一次同传的链路与两条使用路线（自绘，据官方 README 与官网整理）](/GitBoy/images/luna-translator-realtime-interpreting-review/06-link-and-routes.jpg)

## 二、适合哪些使用场景？

- **听外语讲座、发布会和网课：** 讲者语速快、没有中文字幕，想边听边看译文跟上节奏，事后还能回听。
- **跨国会议与海外客户演示：** 主持人建一个会议，参会者各选自己的语言看字幕、听译音，没到场的人也能通过链接旁听。
- **出国旅行、面对面问路点餐：** 打开“对话”模式，两个人各选一种语言轮流说。
- **看外语直播、刷外语视频：** Mac 端把电脑声音当作输入，用悬浮字幕盖在画面上。
- **想自己掌控数据与费用：** 用 Docker 把社区版跑在自己的电脑或 NAS 上，接自己的 API Key，历史与会话留在本地。
- **做客服、直播或会议系统的团队：** 可以通过 WebSocket 同传 API 把实时译文与译音接进自己的业务。

如果只是偶尔查个单词、读一篇外文文章，普通翻译软件或浏览器自带翻译就够用，不必专门装一个同传工具。

## 三、优点与注意事项

**优点**

1. 免费开源：应用代码采用 Apache-2.0，社区版四端客户端与 Go 后端都在仓库里；不想折腾的人也能直接用官方 App。
2. 形态完整：双语字幕、译音、会议 / 对话 / 快速同传三种模式、分享与回听，覆盖“听、说、会后复盘”整条链路。
3. 平台覆盖广：网页、iOS、macOS、Android 都有官方版；社区版四端同源，Mac 还能直采系统声音做悬浮字幕。
4. 自托管门槛低：Docker 一条命令拉起，不需要本地 GPU；模型密钥只留在后端，可自由选择 Luna、OpenAI、Gemini 或百炼。
5. 更新快、文档全：仓库 2026-10-28 创建，已有 8,655 星、168 个 fork、42 位贡献者，最近一次提交在 2026-12-27；社区版最新 v0.3.4（2026-12-16），中英双语 README 加模型接入、部署、验收记录、评测框架一应俱全。

**需要留意的使用前提**

1. 需要联网：官网 FAQ 写明，当前实时同传均为纯云端方案，离线端侧方案仍在研发中；社区版也要自备可用的模型 API Key。
2. 开源范围：Apache-2.0 覆盖的是应用代码，仓库不分发模型权重、训练数据与内部推理实现；官方客户端包含闭源商业组件，并非从开源仓库构建，官方托管版与自建工作区的账号、数据各自独立。
3. 免费额度：官方 App 的游客模式每天可用 5 分钟，登录后解锁完整功能；按 VUI Labs 计费页，同传 API 单价目前标注“待定”，当前只能使用注册赠送的 10,000 token 同传专用额度，充值不增加同传额度（语音合成 1 元 / 万计费字符、音色克隆 50 元 / 次等属于其他 API 计费项）。
4. 社区版部署边界：面向单工作区，知道部署密码的人共享历史与额度；默认是模拟模式，只显示固定示例字幕、不识别真实语音；远程访问时浏览器麦克风需要 HTTPS；WAV 输入仅支持无压缩 PCM16、单文件不超过 20 MiB。
5. 验收范围：官方验收记录写明，已跑通合成语音的中英互译、历史分享、容器启动与 CI 回归；真人麦克风长时负载、扬声器回声、Safari / Edge 以及 Windows 实机尚未验收，Windows 的 start.ps1 也未在 Windows 真机执行过。
6. 系统要求与同名项目：iOS 15.1+、macOS 13+、Android 7.0+（国际版）；macOS 安装包约 236 MB。另外社区里有一个同名的日文 Galgame 文本翻译工具 LunaTranslator，官方 README 特别说明两者不是同一项目，找仓库时认准 VUILabsAI/Luna-Translator。

## 四、安装方式

### 官方版：下载即用

普通用户不需要碰命令行。官网按地区提供入口：中国大陆访问 simultrans.lunalabs.cn，海外访问 simultrans.vuilabs.ai；iOS 在 App Store 搜索“Luna同传”，Android 从官网下载 APK，Mac 下载 DMG，或者直接用网页版（网页版使用前需登录）。首次打开处于游客模式，每天 5 分钟，登录后解锁完整功能。

### Docker 自托管社区版

需要先装好 Docker Engine / Docker Desktop 与 Compose，然后：

```bash
git clone https://github.com/VUILabsAI/Luna-Translator.git
cd Luna-Translator
cp .env.example .env
# 默认 DEMO_MODE=true 为模拟模式；接入真实模型时改为 DEMO_MODE=false 并填入 LUNA_API_KEY 等
docker compose -f compose.yaml -f compose.images.yaml up -d
```

`compose.images.yaml` 会直接拉取 GHCR 上的多架构镜像（linux/amd64、linux/arm64），需要 Docker Compose 2.24 或更新版本；也可以本地构建启动：

```bash
sh ./start.sh        # macOS / Linux
./start.ps1          # Windows PowerShell
```

启动后打开 http://localhost:8088，用自动生成的工作区密码登录（可用 `docker compose exec backend cat /data/admin-password` 查看）。默认模拟模式只显示固定示例字幕和提示音，不会识别真实语音；把 `.env` 里的 `DEMO_MODE` 改为 `false` 并填入 `LUNA_API_KEY`（或 `OPENAI_API_KEY`、`GEMINI_API_KEY`）后重新运行启动命令，才会走真实模型。远程访问需放在反向代理后并配 HTTPS，因为浏览器麦克风只在安全上下文可用。

### 本地源码开发

需要 Node.js 22.12+ 与 Go 1.26.11+：

```bash
npm ci
DATA_DIR="$PWD/data" DEMO_MODE=true go -C backend run .
# 另一个终端：
npm run dev --workspace web
```

前端打开 http://localhost:5173，首次生成的工作区密码在 data/admin-password。

### 直接调用同传 API（开发者）

如果要把同传嵌进自己的应用，官方提供 WebSocket 同传 API 与 Go 快速开始示例（examples/quickstart）：中国大陆开发者的文档和密钥申请入口在 simultrans.lunalabs.cn/api，海外在 doc.vuilabs.ai，请求通过 X-API-Key 鉴权。

## 五、综合评价

Luna 同传把“实时同传”做成了一个普通人够得着的产品：手机装个 App 或者打开网页，选好语言按一下开始，就能边听边看双语字幕、听译音；会议、对话、快速同传三种模式对应了会议、当面交流、单向听讲三种最常见的场景，会后还能回听和分享给没到场的同事。对想再往前一步的人，它又用 Apache-2.0 把四端客户端和 Go 中继后端全部开放，Docker 一条命令起自托管，密钥只在后端、模型可以换，不需要本地显卡。

它的边界也很清楚：官方版开箱即用，但游客每天只有 5 分钟、当前是纯云端方案；社区版需要自备 API Key，部分真机场景尚未验收。把它当作“听得懂、跟得上”的实时同传助手是合适的；如果要替代正式会议的同传服务，最好先拿自己的一段会议录音试一次效果。

**一句话评价：Luna 同传是一个把双语字幕、译文语音、四端客户端和可自托管后端放在同一条链路上的开源同传工具，官方版拿来就用，社区版留足了自部署和换模型的空间。**

---

*资料来源：*

- [项目官方 GitHub 仓库](https://github.com/VUILabsAI/Luna-Translator)
- [中文 README（功能、模型接入与安装说明）](https://github.com/VUILabsAI/Luna-Translator/blob/main/README.zh-CN.md)
- [Luna 同传国内官网](https://simultrans.lunalabs.cn/welcome/?lang=zh-CN)
- [官方部署、备份与排障指南](https://github.com/VUILabsAI/Luna-Translator/blob/main/docs/deployment.md)
- [官方 Releases（社区版 v0.3.4）](https://github.com/VUILabsAI/Luna-Translator/releases)
