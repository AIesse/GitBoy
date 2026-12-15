---
title: "PairDrop：不装 App，用浏览器把文件传给旁边的设备"
description: "浏览器里的跨设备文件互传工具 PairDrop：同一网络自动发现、6 位码配对设备、5 位房间码跨网传输，附自托管与安装方式。"
pubDate: 2026-12-15T08:17:14+08:00
tags: [效率工具, 开源软件, 自托管]
---

![PairDrop 手机上发现同一网络中的另一台设备](/GitBoy/images/pairdrop-browser-file-transfer-review/01-pairdrop-local-device.jpg)

手机拍的照片要传到电脑，电脑里的文档要发给手机，这类事几乎每周都会遇到。用聊天软件发，图片容易被压缩；用数据线，先得找线，还要处理系统之间的格式差异；用网盘，要上传再下载，多绕一圈。两台设备明明就摆在同一个桌面上，传个文件却像隔了很远。

**PairDrop 是一款运行在浏览器里的本地文件互传工具。** 它把设备之间的连接交给浏览器的 WebRTC：在电脑或手机上打开 pairdrop.net（或自己搭建的实例），同一局域网里的设备会自动出现在页面上，点一下对方的设备就能发送文件或文字；不在同一网络的设备，可以通过 6 位配对码绑定成长期配对的设备，或者输入 5 位房间码进入同一个临时公共房间。整个过程不用安装客户端，也不用注册账号。

> 本文依据 PairDrop 官方 GitHub 仓库 README、docs 文档（常见问题、使用说明、自托管说明、技术文档）与 Releases 中 v1.11.3 的发布说明整理，属于资料型使用评价，未对每项功能做逐条实机测试；具体功能与行为以官方仓库和文档为准。

## 一、核心功能

### 1. 同网络自动发现：打开网页就能看到对方

PairDrop 的官方定位是“在浏览器里进行本地文件共享”，灵感来自苹果的 AirDrop，本身是另一个开源项目 Snapdrop 的分支。只要设备带有现代浏览器——Windows、macOS、Linux、Android、iOS 都算——访问站点后就会进入同一个简洁的界面：背景是一圈圈同心圆，页面上方显示当前设备被分配的代号（例如截图里的 Emerald Shrew），底部标注“可被发现范围”。

同一局域网内的设备会凭借各自的 IP 自动互相发现，以圆形图标的形式出现在屏幕上，图标下方写着设备代号和型号（截图里的“Sapphire Alligator / Android SM-G973U”）。点一下就能发起文件传送，长按则弹出文字消息窗口。设备代号可以在界面里直接改，家里有好几台设备时，改成“书房电脑”“客厅平板”会更好认。

![PairDrop 传送请求：接收方先看到图片预览，再决定接受或拒绝](/GitBoy/images/pairdrop-browser-file-transfer-review/02-pairdrop-transfer-request.jpg)

### 2. 发送文件与文字：先确认，再传输

PairDrop 在发送端和接收端之间加了一道确认：文件不会静默落到对方设备上。接收方会看到一个“Image Transfer Requested”弹窗，里面写着发送方名字、文件名和大小，图片、音频与视频还能直接预览；点 ACCEPT 才开始传，点 DECLINE 就拒绝。传送过程中设备图标会显示进度，发送完成后自动下载（浏览器允许的情况下）。

多文件可以一次选中发送，接收端会打包成一个 ZIP 下载；整个传输过程有总进度指示。文字消息同样支持，适合把链接、地址或一段短文本从手机丢到电脑上。官方还列出几个顺手的细节：可以先把文件或文字粘贴进来，再选择接收设备；传输期间阻止设备休眠；关闭页面前会提醒；同一个页面可以同时打开多个标签页。

### 3. 配对设备：6 位码把常用设备长期绑定

同一 Wi-Fi 下的自动发现很方便，但离开这个网络就见不到对方了。PairDrop 用“配对设备”解决这个问题：在一台设备上打开“Pair Devices Permanently”，页面会显示一个二维码和一个 6 位数字密钥；在另一台设备上扫码或输入这 6 位数字，两台设备就完成了长期配对，之后即使不在同一个局域网，也能在页面上看到彼此。

配对关系保存在浏览器的 IndexedDB 里，关闭页面再打开依然有效，也可以随时编辑或解除配对。官方的技术文档写明，配对用的是服务器下发的一段长密钥，只有输入正确配对码的一方才能拿到同一组密钥；拥有共同密钥的设备彼此可见，和“处于同一网络即可见”是两套并行的发现方式。

![PairDrop 设备配对界面：扫码或输入 6 位密钥](/GitBoy/images/pairdrop-browser-file-transfer-review/03-pairdrop-pair-devices.jpg)

![PairDrop 桌面端的配对弹窗，同样提供二维码与 6 位数字密钥](/GitBoy/images/pairdrop-browser-file-transfer-review/05-pairdrop-desktop-pairing.jpg)

### 4. 临时公共房间：5 位房间码，用完即散

如果只是临时和远处的朋友或同事传一次文件，不想留下长期配对关系，可以用“Temporary Public Room”。创建房间的一端会得到一个 5 位字母房间码（截图里的 PDICS）和二维码，另一台设备输入房间码或扫码加入后，房间内的所有设备就能互相看见、互相发送文件。

公共房间是临时的：所有加入同一房间的设备都能看到彼此，关闭 PairDrop 页面就会退出所有房间。官方 README 把这条路径和配对设备一起归为“互联网传输”能力，用来覆盖公共 Wi-Fi、公司网络、VPN、手机热点这类不在同一局域网、或者处在复杂 NAT 后面的场景。

![PairDrop 临时公共房间界面：5 位房间码与二维码](/GitBoy/images/pairdrop-browser-file-transfer-review/04-pairdrop-public-room.jpg)

### 5. 从系统菜单直接发送：右键、分享与命令行

PairDrop 还提供了一组“不必先打开网页”的入口。官方使用说明列出的方式包括：在 iOS 上用快捷指令把图片、文件、文件夹、网址或文本从系统分享菜单直接交给 PairDrop；在 Android 上安装为 PWA 后，通过 Web Share Target API 自动注册进系统分享菜单；在 Windows 上把文件放进“发送到”菜单，右键即可调用 pairdrop-cli 发送；在 Ubuntu 的 Nautilus 文件管理器里把脚本放进右键菜单；以及在 Linux / macOS / Windows 上直接使用命令行工具 pairdrop-cli，例如 `pairdrop 文件1 目录1` 或 `pairdrop -t "一段文字"`。

界面层面还有一些轻量但实用的设置：深浅色主题跟随系统切换、多语言界面（翻译在 Weblate 上由社区维护，v1.11.3 新增了阿塞拜疆语、孟加拉语、希腊语、芬兰语、葡萄牙语、瑞典语、越南语等十余种语言，并修正了中文变体的语言按钮标题）、快捷键（回车接受传送请求、Esc 拒绝或关闭弹窗、`Ctrl/⌘ + C` 复制收到的消息、`Ctrl + Enter` 发送消息）。官方列出的技术栈里还包含 heic2any，用于处理 HEIC/HEIF 图片格式。

## 二、适合哪些使用场景？

- **手机照片传到电脑：** 在同一个 Wi-Fi 下打开网页，点一下电脑图标就能把原图发过去，不用先上传到网盘再下载。
- **两台电脑互传大文件：** 同一局域网内的设备直接建立点对点连接，官方 FAQ 写明这种同网络传输不会把文件发往任何服务器。
- **给不在身边的家人朋友传文件：** 发一个 5 位房间码或二维码过去，对方打开浏览器输入即可，不用装任何东西。
- **把自己的几台设备长期连起来：** 手机、家里电脑、公司电脑用 6 位码两两配对，之后无论在哪套网络下都能在列表里看到对方。
- **临时借用一台不方便装软件的电脑：** 无论是公司电脑还是朋友的机器，只要有浏览器就能用，用完关掉页面即可。
- **有 NAS、软路由或小主机：** 可以用 Docker 或 Node.js 在自己家里跑一份实例，数据路径与信令服务都掌握在自己手里。
- **只想快速把一段文字或链接送到另一台设备：** 长按设备图标打开消息框，或者用命令行 `pairdrop -t` 发送。

## 三、优点与注意事项

**优点**

1. 免费开源，采用 GPL-3.0 许可证；截至 2026-12-15 仓库有 12,034 颗星，最新版本 v1.11.3 发布于 2026-11-26，项目仍在持续更新。
2. 零安装、零注册、跨平台：所有带现代浏览器的设备都能用，电脑端和手机端界面一致；也可以安装为 PWA，获得独立窗口和桌面图标。
3. 传输路径直接：同一网络内通过 WebRTC 点对点传送，文件不经过服务器，传输内容由浏览器加密；官方 FAQ 明确写明 PairDrop 不使用数据库。
4. 连接方式覆盖全：同网络自动发现、配对设备、临时公共房间三种方式，分别对应“在身边”“常用设备”“临时远程”三种需求。
5. 日常细节做得细：接收前确认、图片与音视频预览、多文件打包 ZIP、进度条、防休眠、关闭提醒、显示名称可改、多语言界面。
6. 可以完全自托管：官方提供 Docker 镜像（linuxserver 与 ghcr.io 两个来源）、Docker Compose 和 Node.js 三种部署方式，并支持自定义 STUN/TURN 服务器。

**需要留意**

1. 跨网络传输时，配对设备与公共房间都要经过服务器中转：同一网络的直连不经过服务器；如果两台配对设备分别位于不同 NAT 后面，内容会通过 PairDrop 的 TURN 服务器转发（内容仍由接收方解密）。官方 FAQ 也写明，安全模型下仍需信任信令服务器，零信任改造还在计划中（issue #180）。
2. 自己搭建实例时，跨网络传输需要准备自己的 TURN 服务器，官方文档给出了 coturn 的 Docker Compose 示例，也提到可以使用预配置的公共 TURN 服务。
3. 自建实例建议启用 HTTPS：官方文档列出若干在部分浏览器上需要 HTTPS 才能正常工作的功能，包括安装为 PWA、持久配对、修改显示名称、通知、复制收到的消息等。
4. PWA 安装方式因平台而异：桌面 Chromium 浏览器可在页面右上角点击安装；Firefox 需要借助扩展；Android 使用 Chrome 或三星浏览器“添加到主屏幕”；iOS 使用 Safari 的分享菜单“添加到主屏幕”。
5. 命令行工具 pairdrop-cli 的安装包在 Releases 中提供；在 Windows 上运行需要先安装 Git Bash，按官方使用说明配置“发送到”菜单或命令行路径。
6. 官方在线版 pairdrop.net 由项目作者个人维护，域名与服务器费用来自捐赠；官方 GitHub 仓库是获取安装包与文档的唯一可靠来源。

## 四、安装方式

### 直接使用官方在线版

打开 [pairdrop.net](https://pairdrop.net)，无需注册和安装。让需要互传的设备连上同一个 Wi-Fi，分别打开页面，即可在屏幕上看到对方并开始传送。

### 安装为应用（PWA）

![在 Edge 浏览器中把 PairDrop 安装为桌面应用](/GitBoy/images/pairdrop-browser-file-transfer-review/06-pairdrop-pwa-install.jpg)

Chromium 内核的桌面浏览器（Chrome、Edge 等）会在地址栏或页面右上角提供安装按钮，点击后 PairDrop 会以独立窗口运行并出现在开始菜单或程序坞里。Android 在 Chrome 或三星浏览器里通过菜单“添加到主屏幕”；iOS 在 Safari 中点击分享按钮，选择“添加到主屏幕”。自建实例要先配好 HTTPS 才能安装 PWA。

### 使用 Docker 自托管

官方自托管文档给出的两条命令，分别对应 linuxserver.io 镜像与 ghcr.io 镜像：

```bash
docker run -d --restart=unless-stopped --name=pairdrop -p 127.0.0.1:3000:3000 lscr.io/linuxserver/pairdrop
```

```bash
docker run -d --restart=unless-stopped --name=pairdrop -p 127.0.0.1:3000:3000 ghcr.io/schlagmichdoch/pairdrop
```

容器内监听 3000 端口；文档建议把端口绑定在 `127.0.0.1`，再通过反向代理对外提供访问，并让代理设置 `X-Forwarded-For` 头，否则所有客户端会被识别为同一个来源而互相全部可见。

### 使用 Node.js 运行

需要 Node.js 15 或更高版本（仓库 `package.json` 的 `engines` 字段要求 `>=15`）：

```bash
git clone https://github.com/schlagmichdoch/PairDrop.git && cd PairDrop
npm install
npm start
```

默认同样监听 3000 端口。生产环境可使用 `npm run start:prod -- --localhost-only`，文档说明这是开启限流、出错自动重启并只监听本机的组合；端口、TURN 配置等可通过环境变量调整，完整列表见官方自托管文档。

### 命令行工具（可选）

在 Releases 页面下载 `pairdrop-cli.zip`，按官方使用说明解压并配置路径后即可使用：

```bash
pairdrop 文件1 目录1
pairdrop -t "要发送的文字"
```

Windows 下执行脚本需要 Git Bash，配置完成后也可以把 pairdrop-cli 加进右键“发送到”菜单。

官方项目地址：[github.com/schlagmichdoch/PairDrop](https://github.com/schlagmichdoch/PairDrop)

## 五、综合评价

PairDrop 抓住了一个非常具体的场景：两台设备就在旁边，只差把文件从这一台挪到那一台。它没有要求用户先注册账号、安装客户端、配置同步目录，而是把入口压缩成“打开一个网页”，剩下的交给浏览器已有的 WebRTC 能力。对普通人来说，这种“不解释原理、打开就能用”的体验，比多出十个功能更有价值。

它的功能层次也很清楚：同一网络下的自动发现解决绝大多数日常需求；6 位配对码把常用设备变成固定联系人，解决跨网络的问题；5 位房间码则照顾到临时远程传输。三种方式共用同一个界面，不需要切换工具。再配合 PWA 安装、系统分享菜单与命令行入口，用法可以按自己的习惯逐步加深。

如果你经常要在手机、电脑之间倒腾照片和文档，又不想依赖聊天软件或网盘中转，PairDrop 值得先收藏起来；家里有 NAS 或小主机的话，用 Docker 跑一份自建实例也很省事，官方文档从部署、HTTPS、TURN 到反向代理都写得比较完整。

**一句话评价：** 一款打开浏览器就能用的跨设备互传工具，免费开源、路径直接，把“把文件传到旁边那台设备”这件事做到了足够简单。

---

*资料来源：*

- [PairDrop 官方 GitHub 仓库](https://github.com/schlagmichdoch/PairDrop)
- [PairDrop 官方在线版](https://pairdrop.net)
- [PairDrop 官方 FAQ](https://github.com/schlagmichdoch/PairDrop/blob/master/docs/faq.md)
- [PairDrop 官方自托管文档](https://github.com/schlagmichdoch/PairDrop/blob/master/docs/host-your-own.md)
- [PairDrop 官方 Releases](https://github.com/schlagmichdoch/PairDrop/releases)
