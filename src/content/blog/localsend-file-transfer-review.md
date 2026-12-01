---
title: "传文件别再开会员了：这个开源工具让手机电脑隔空互传，不耗流量"
description: "LocalSend 是一款跨平台开源文件传输工具，不联网、不注册、不上传云端，在同一局域网内直接互传照片、视频和文件。本文整理它的功能、使用场景、安装方式与系统要求。"
pubDate: 2026-12-01T15:40:20+08:00
tags: [开源软件, 工具, 效率工具]
---

![LocalSend 桌面端界面，左侧是设备列表，右侧是待传文件](/GitBoy/images/localsend-file-transfer-review/02-desktop.jpg)

手机里几百张照片想传到电脑，微信传一遍要压缩、还限时；网盘要先上传再下载，免费速度还慢；找数据线更是一场翻箱倒柜。要是对方用着不同系统的设备——你用 iPhone，朋友用 Windows——麻烦又多一层。这类「就在同一个屋子里，却要把文件绕地球一圈」的荒诞事，几乎每个人都遇到过。

**LocalSend** 是一款免费开源的跨平台文件传输应用。它不走云端、不需要互联网、不用注册账号，而是让同一局域网里的设备彼此发现、直接互传。官方把它定位成 AirDrop 的开源替代：照片、视频、文档、文字，点一下对方的设备名就送过去，数据始终留在你的本地网络里。

> 本文依据 LocalSend 官方仓库 README、官方网站与 Releases 发布说明整理，属于资料型评价。文中的版本号、系统要求、端口与命令均摘自官方文档，未在真实设备上逐项实测；具体行为以官方仓库与官网为准。

## 一、核心功能

### 1. 五个平台都能装，互传不分系统

LocalSend 覆盖 Windows、macOS、Linux、Android、iOS，另外还有 Fire OS 的 Amazon 版本。这意味着「iPhone 传给 Windows 笔记本」「安卓手机传给 Mac」这类跨平台组合都能直接用，不需要双方装同一个生态的客户端。

![LocalSend 手机端界面，可选择附近设备并发送文件](/GitBoy/images/localsend-file-transfer-review/01-iphone.jpg)

界面逻辑很简单：一端选好要发的文件，另一端设备就出现在附近设备列表里，点一下设备名开始传输。官方把它描述成「零配置」——装好打开就能用，没有账号，也没有服务器。

### 2. 不联网、不上云，文件只在局域网里跑

LocalSend 用 REST API 通信，所有数据走 HTTPS 加密，TLS 证书在每台设备上即时生成。它不依赖任何外部服务器，也不需要互联网连接。官方明确写了：数据不会离开你的本地网络。

对隐私敏感的场景这点很实在：证件照、合同、客户的原始素材，不用先传到某个第三方服务器上转一圈。传输速度方面，官方说法是「以 WiFi 网络的最大速度传输，没有带宽限制」——两点之间直连，中间少了一道上云下载的往返。

### 3. 什么文件都能发，还能发文字

文件类型没有限制：照片、视频、文档、安装包都行。文字也能直接发送，不必先存成文件。传目录时官方说明会递归收集，并在接收端保留根目录名与嵌套路径；空目录不会被发送，因为 LocalSend 传的是文件条目而不是目录条目。

![LocalSend 接收文件时的进度界面，显示多个文件的实时传输状态](/GitBoy/images/localsend-file-transfer-review/03-hero.jpg)

接收端可以指定保存目录。官方在 README 里给出了默认的下载位置示例，也说明可以在设置里改。多个文件一起发时，界面会显示总进度和每个文件的单独状态。

### 4. 命令行也能发：localsend-cli

除图形界面外，LocalSend 还提供一个叫 `localsend-cli` 的终端客户端，基于 LocalSend Protocol v2。macOS 和 Linux 可以直接用 Homebrew 装：

```bash
brew update
brew install localsend-cli
```

最直接的用法是运行发送命令，然后在弹出的设备列表里交互选择目标：

```bash
localsend-cli send report.pdf
```

不想交互，就指定设备的别名或 IP 地址。别名要能唯一识别一台已发现的设备；IP 地址则会在 LocalSend 默认端口 `53317` 上直接探测：

```bash
localsend-cli send --to "Cute Tomato" report.pdf
localsend-cli send --to 192.168.27.26 report.pdf
```

发文字用 `--text`，把 `-` 传给它可以从标准输入读取。超过 64 KB 的文本会自动存成 `.txt` 发送，标准输入要求 UTF-8、最大 16 MB：

```bash
localsend-cli send --to "Cute Tomato" --text "https://localsend.org"
echo "Hello" | localsend-cli send --to "Cute Tomato" --text -
```

跑 `localsend-cli --help` 能看到全部选项和快捷键。想把它接进脚本或自动化流程，这条路径比点鼠标合适。

### 5. 收藏设备与手动发送

有时候设备列表就是刷不出来——路由器设置了隔离、系统防火墙拦了广播，或者对方设备临时休眠。LocalSend 给了两条兜底路：一是手动发送，直接填接收方的 IP 地址；二是把常用的设备加进收藏，之后应用会直接对这些设备做探测，不依赖广播发现。

官方在故障排查里把这条写得很实用：先试手动发送，填 IP 能通，就把这台设备加进收藏，下次省事。同一节还提到，速度不理想时可以切到 5GHz 频段，或在两端关闭加密试试（Android 端另有已知的传输速度问题，官方在 README 里链了对应的 issue）。

### 6. 便携模式与后台启动

从 v1.13.0 起，LocalSend 支持便携模式：在可执行文件同目录放一个名为 `settings.json` 的文件（可以是空文件），应用就会用它保存设置，而不是写到系统默认位置。放在 U 盘里带着走、或者在不能写用户目录的机器上用，很方便。

从 v1.15.0 起，加 `--hidden` 参数启动可以让应用只待在系统托盘里，不弹主窗口：

```bash
localsend_app.exe --hidden
```

v1.14.0 及更早版本的行为不同：只要开了自启动并且启用了隐藏设置，应用就会以隐藏方式启动。界面语言方面，翻译通过 Weblate 平台社区维护，中文界面已经比较完整。

## 二、适合哪些使用场景？

- **手机照片传电脑：** 原图直接送过去，不用微信压缩，也不用先上传网盘。
- **不同系统之间互传：** 家里同时有 Windows、Mac、安卓和 iPhone 时，一套工具覆盖全部组合。
- **没网或网络很差的场合：** 出差酒店、线下活动、野外，只要有 WiFi 局域网就能传。
- **给朋友传大文件：** 同一个咖啡馆、会议室里，扫一眼附近设备点一下就发。
- **隐私文件传输：** 身份证、合同、未发布的素材，不经过第三方服务器。
- **脚本化批量发送：** 用 `localsend-cli` 把报表、日志自动投到指定设备。
- **临时用一下不想装：** 便携模式把应用放 U 盘，设置也跟着走。
- **只想发一段文字或链接：** 不必存文件，用文字发送功能直接把内容丢给对方设备。
- **公司内网限制严格的机器：** 放行一个 `53317` 端口即可，不需要为传文件额外开通用例外的云盘白名单。

## 三、优点与注意事项

**优点**

1. 免费开源，Apache-2.0 许可，源码和客户端都在仓库里。
2. 跨平台覆盖完整：Windows、macOS、Linux、Android、iOS 都有客户端，还额外支持 Fire OS。
3. 不联网、不注册、不依赖服务器，数据走 HTTPS 且证书每台设备即时生成。
4. 上手门槛低，官方主打「零配置」，选设备点发送即可。
5. 提供命令行客户端，图形界面和脚本两条路都通。
6. 有中文界面，翻译通过 Weblate 社区维护。
7. 维护活跃：仓库约 10.2 万星，最新 v1.19.0 发布于 2026-11-24。

**需要留意的使用前提**

1. 系统版本有下限：Android 7.0、iOS 13、macOS 11 Big Sur、Windows 10；更老的系统要用旧版（Android 5/6 与 iOS 12 最后支持到 v1.17.0，Windows 7 最后支持到 v1.15.4）。
2. 从其他 App 分享文件到 LocalSend 需要 iOS 14 或以上。
3.  Linux 端依赖桌面门户：GNOME 需要 `xdg-desktop-portal` 和 `xdg-desktop-portal-gtk`，KDE 需要对应的 `xdg-desktop-portal-kde`。
4. 数据走本地网络，需放行入站 TCP/UDP `53317` 端口；例如 `ufw` 下执行 `sudo ufw allow 53317`。
5. 路由器若开了 AP 隔离（访客网络常见），设备之间会互相看不见，需要在路由器里关掉。
6. Windows 上要把当前网络设为「专用」；macOS/iOS 若找不到设备，可检查系统设置里的「本地网络」权限；开着 VPN 时也可能挡住局域网连接。
7. 应用本身没有自动更新，官方建议从应用商店或包管理器安装，便于后续升级。

## 四、安装方式

### Windows

推荐用包管理器，装好后升级方便：

```powershell
winget install LocalSend
scoop install localsend
choco install localsend
```

也可以从 [Releases](https://github.com/localsend/localsend/releases/latest) 下载 `EXE` 安装包或便携 `ZIP`。官方说明 Windows 二进制文件经过签名。另外还有一个非官方的 MSIX 预览版从第三方站点分发，官方明确标注稳定性不保证，只适合想尝鲜最新提交的人。

### macOS

直接从 App Store 搜索 LocalSend，或用 Homebrew：

```bash
brew install --cask localsend
```

也可以下载 DMG，拖进「应用程序」即可。系统要求 macOS 11 Big Sur 及以上。

### Linux

主流发行版的软件源基本都收了，按自己桌面环境选：

```bash
flatpak install flathub org.localsend.LocalSend    # Flathub
sudo snap install localsend                        # Snap
yay -S localsend-bin                               # Arch / AUR
```

另外还有 Nixpkgs、TAR、DEB、AppImage 等格式。GNOME 与 KDE 环境记得装好对应的 `xdg-desktop-portal` 组件。

### Android 与 iOS

Android 从 Play 商店、F-Droid 下载，或直接装 Releases 里的 APK。iOS 从 App Store 搜索 LocalSend 安装。两侧都不需要注册账号。

## 五、综合评价

LocalSend 解决的不是什么复杂技术问题，而是一个被长期将就的痛点：文件明明就在隔壁设备，却非要绕一圈云端。它的做法很直接——把 AirDrop 那种「附近设备点一下就发」的体验，用开源的方式铺到五个主流平台上，而且加上了「不联网也要能用」这一条。

对普通用户来说，最值得称道的不是加密协议，而是它真的省事：没有账号、没有会员、没有限速提示，装好打开就在同一个 WiFi 里找到彼此。想更进一步，`localsend-cli` 又把同样的能力开放给脚本，图形界面和自动化都能覆盖。

使用上的前提也很清楚：它依赖局域网，所以设备要能互相看见；系统版本和桌面门户组件有硬性要求；路由器开了 AP 隔离、Windows 网络设为公用、VPN 拦截局域网，都可能让设备列表空空如也——这些都是官方在故障排查里逐条列出的，照着检查基本能解决。真遇到发现不了设备的情况，还有手动填 IP 和收藏设备两条兜底路，不至于完全卡死。传输慢的时候切 5GHz、关掉加密，也是官方给出的直接建议。

**一句话评价：** 免费开源、不联网不注册、五平台通吃的局域网传文件工具，把「隔空互传」这件小事做得足够简单，值得装在每一台设备上备用。

---

*资料来源：*

- [LocalSend 官方 GitHub 仓库](https://github.com/localsend/localsend)
- [LocalSend 官方网站](https://localsend.org)
- [官方中文 README](https://github.com/localsend/localsend/blob/main/support/readme/README_ZH.md)
- [LocalSend Releases 发布页](https://github.com/localsend/localsend/releases)
- [LocalSend 通信协议仓库](https://github.com/localsend/protocol)
