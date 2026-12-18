---
title: "Mister Download Manager：免费开源的跨平台下载器，接管浏览器下载、视频与磁力链接"
description: "免费开源的下载管理器 Mister Download Manager（MDM）：多线程加速、断点续传、浏览器接管、视频与磁力下载，覆盖 Windows、macOS、Linux 和 Android，附功能评价与安装方式。"
pubDate: 2026-12-18T08:16:21+08:00
tags: [开源软件, 效率工具, 工具]
---

![Mister Download Manager 在 macOS 上的主窗口：分类栏、工具栏和下载列表](/GitBoy/images/mister-download-manager-review/01-main-window-macos.jpg)

用浏览器下载一个大文件，最怕三件事：速度上不去、网络一抖就从头再来、下载完还找不到文件存哪了。想下网页里的视频、整套图库或者磁力链接，浏览器自带下载器又完全办不到。IDM（Internet Download Manager）这类工具能解决这些问题，但它是付费软件，界面多年未变，Linux 用户更是用不上。

**Mister Download Manager（简称 MDM）** 是一款用 Rust 编写的跨平台下载管理器，定位是 IDM 的免费开源替代：同样以分类栏、工具栏、下载列表和浏览器扩展为核心，支持多线程加速、断点续传、网页视频、图库与 BitTorrent 下载，覆盖 Windows、macOS、Linux 与 Android。项目在 GitHub 上已有 25,396 星、2,104 个 fork，采用 GPL-3.0 许可证，最新版本为 v0.6.0（2026-12-14 发布）。

> 本文依据 Mister Download Manager 官方 GitHub 仓库的 README、docs 目录文档与 v0.6.0 发布说明整理（核对日期 2026-12-18），属资料型评价，未在本机逐项实测。配图均取自官方仓库 docs/images，部分截图界面版本为 0.5.x 与 0.6.0-pre.1，具体界面与功能以当前发布版为准。

## 一、核心功能

### 1. 多线程加速、断点续传与镜像地址

MDM 的下载引擎把文件分段并行下载，直到最后一个字节；崩溃、重启或断线后可以继续。链接过期时，**Refresh download address** 会从浏览器或剪贴板重新取得新地址，并核对是同一个文件再接着下。网络或服务器繁忙导致的失败会自动重试，也可以给同一个文件填写多个镜像地址，让不同部分从多个地址同时获取，每一份都校验是否为同一文件。

针对难对付的站点，MDM 提供**站点规则**：按域名（如 `*.example.com`）单独设置 User-Agent、请求头、连接数、代理，以及“像浏览器那样连接”；还能限制单个任务或全局速度、诊断连不上的原因是杀毒软件、防火墙、代理、DNS 还是 VPN。

README 公布的官方对比显示，MDM 在本机回环测试中 1 GB 文件用时 1 秒、IDM 为 5.5 秒，小文件几乎即时、IDM 为 3.1 秒；七组场景各跑七次，MDM 全部先完成。注意这是同一台电脑上的测试服务器对比，衡量的是程序本身，并非公网环境实测。

![MDM 的下载列表：左侧按文件类型分类，右侧显示来源、大小、剩余时间与传输速率](/GitBoy/images/mister-download-manager-review/02-download-list.jpg)

### 2. 浏览器接管与视频下载

安装 MDM 时会注册浏览器与程序之间的通信组件，再配合扩展接管浏览器下载。扩展支持 Chrome、Edge 109 及以上，Brave、Opera、Vivaldi，Firefox 115 及以上，以及 macOS 上 Safari 17 及以上。点击下载链接时，MDM 会收到地址、来源页面、站点 Cookie 和浏览器的 User-Agent，因此需要登录的下载也能继续；遇到站点拒绝程序连接时，还可以改用浏览器的连接方式重试。想临时交还给浏览器，按住 Alt 点击链接即可。

视频方面，MDM 在网页上显示 **Download video** 按钮，可在下载前选择分辨率、编码、帧率、HDR、音轨语言与字幕，也能只下载视频的某一段，输出 MP4 或 MKV，播放列表可按模板命名。需要登录的视频会使用浏览器 Cookie 或 `cookies.txt`，文件不离开本机；图库站点的批量图片交给 gallery-dl 处理。Windows 安装包与压缩包自带对应处理器的 ffmpeg，首次下载视频不必另外安装。直播流可以边录边停，视频或歌曲在下载过程中还能右键 **Preview** 边下边播。

![浏览器页面上的 Download video 按钮：点击即可把当前视频交给 MDM 下载](/GitBoy/images/mister-download-manager-review/03-download-video-button.jpg)

### 3. 种子与磁力链接

BitTorrent 部分基于 librqbit 实现，支持磁力链接与 `.torrent` 文件。添加种子时可以预览文件列表，按名称、`*.srt` 或正则表达式筛选要下载的文件，还能设置文件优先级、修改种子内文件名。连接支持协议加密、web seeds、自定义 tracker、RSS 与监听文件夹；做种有单任务分享率限制，达到设定值后自动停止。首次使用会通过 Windows 防火墙询问是否允许其他节点连入，只有用户同意后才会分享数据。

README 还列出 Real-Debrid、AllDebrid、Premiumize、TorBox、Mega-Debrid 等网盘加速账号支持，但官方文档将这部分标为实验性功能。

### 4. 队列、定时、远程控制与服务端

MDM 默认带两个队列：主下载队列与同步队列，也可以自建队列。队列按列表顺序逐个启动，默认同时进行四个任务，失败的下载排到队尾并在 30 秒后重试。**Scheduler** 可以按时钟自动启动或停止队列，甚至唤醒电脑，队列完成后自动关机或退出 MDM。

远程控制默认关闭，开启后也只监听局域网，不暴露到公网。配对时电脑显示二维码和 8 位一次性代码（10 分钟内有效、最多允许输错 5 次），手机扫码即可打开 MDM 自带的 HTTPS 页面，添加链接、磁力或 `.torrent`，查看进度并暂停、继续、删除任务。还有 **Send to**，可以把下载发给同一网络里的另一台 MDM 或手机。

0.6.0 新增了无窗口的**服务端模式**：通过 Docker 在 NAS 或 Linux 主机上运行同一套下载引擎、队列和定时器，用手机浏览器、浏览器扩展或命令行远程操作。此外还提供 IDM 风格的命令行参数、独立的命令行程序、本地 API、兼容 aria2 RPC 的接口，以及给 AI 助手使用的 MCP 服务。

![MDM 安卓端功能拼图：下载列表、视频质量选择、种子文件筛选、队列定时与浏览器找视频](/GitBoy/images/mister-download-manager-review/04-android-app.jpg)

### 5. 跨平台、语言与界面

MDM 提供 87 种界面语言，阿拉伯语、希伯来语、波斯语、乌尔都语与维吾尔语使用从右到左的镜像布局；内置 Classic、Native、High contrast、Metro、Adwaita、Breeze、Luna、Aero、Aqua、Emerald 等多套主题，跟随系统深浅色，也可用文本文件自定义主题。

平台覆盖 Windows 10/11（x64、ARM64、32 位）、Windows 7 SP1（0.6.0 起单独构建）、macOS 11 及以上（Apple Silicon 与 Intel）、64 位 Linux（x86-64 与 ARM64，提供 deb、rpm、AppImage、tar.gz）、Android 8.0 及以上。此外还有迷你模式、预览窗格、下载统计、整份列表备份、把未完成下载打包成 `.mdmpart` 搬到另一台电脑、设置导入导出等细节功能。

## 二、适合哪些使用场景？

- **经常下载大文件：** 系统镜像、数据集、安装包动辄几个 GB，需要多线程加速、断点续传和失败自动重试。
- **浏览器下载总被中断：** 网络不稳定、链接过期或站点只允许浏览器访问，希望下载交给独立程序管理。
- **想保存网页视频或图库：** 课程、公开演讲、播放列表、图片站，想按分辨率、音轨、字幕挑着下。
- **有磁力链接和种子需求：** 需要一个自带种子功能、能做种和限速的桌面客户端，不想再装第二个工具。
- **晚上挂机下载：** 用队列和定时器安排时段，下完自动关机。
- **用手机或 NAS 管理下载：** 在局域网里用手机添加任务，或把 Docker 容器跑在 NAS 上，让服务器替你下载。

如果只是偶尔下载几 MB 的小文件，浏览器自带下载器已经够用，不必为此多装一个程序。

## 三、优点与注意事项

**优点**

1. 免费且开源，采用 GPL-3.0 许可证（README 注明可按 GPLv3 或更高版本使用）；无广告、无试用期、无账号，赞助完全自愿，没有付费版。
2. 功能覆盖完整：多线程、续传、镜像、站点规则、浏览器接管、视频与图库、BitTorrent、队列定时、远程控制都集中在一个程序里。
3. 跨平台范围大：Windows、macOS、Linux 三大桌面系统，加 Android 与 Docker 服务端；87 种语言。
4. 更新节奏快：仓库 2026-10-29 创建，两个月内发布 9 个版本，最新 v0.6.0 距上一版约五周，带来近千项改动；9 个发行版的资产累计下载约 149 万次。
5. 文档细：从首次下载、浏览器接管、断点续传到种子安全、排错都有独立页面，且提供 WinGet 安装。

**需要留意**

1. 版本仍是 0.x 早期阶段，v0.6.0 一次引入 Android、Windows 7、ARM 构建、服务端模式等大量新内容，功能与界面可能继续调整。
2. README 说明当前 Windows 安装包尚未代码签名，首次运行可能触发 SmartScreen 提示，需要核对官方提供的 SHA-256 校验值；macOS 应用尚未通过 Apple 公证，首次打开需右键选择“打开”，README 也坦言作者尚未在真机 Mac 上亲自试过。
3. Windows 7 SP1 构建目前只在虚拟机中测试过，未在真实 Windows 7 电脑上验证；Linux 上 Flatpak 封装的浏览器无法直连 MDM，Snap 版 Firefox 需要额外放行。
4. 服务端 Docker 镜像目前只提供 x86-64；Android 版仍以 APK 形式放在 Releases 页面，Google Play 尚未上架；Linux 下 Orca 屏幕阅读器暂不支持。
5. 视频下载依赖 yt-dlp、gallery-dl 与站点规则，遇到登录限制、人机验证或加密保护仍可能失败；Debrid 网盘账号功能被官方标为实验性。
6. 官方的速度对比是本地回环环境结果，实际速度取决于宽带、站点限速与网络状况，不能直接等同于公网表现。

## 四、安装方式

### Windows

在 [Releases 页面](https://github.com/anefzaoui/misterdownloadmanager/releases/latest) 选择文件：一般用户下载 `...-setup.exe`（v0.6.0 约 32 MB），安装时勾选浏览器集成；也可选免安装的 `...-portable.zip`（约 39 MB，数据保存在程序旁的 `data` 目录）。0.6.0 还提供 ARM64、32 位与 Windows 7 SP1 版本。使用 WinGet 更简单：

```powershell
winget install AhmedNefzaoui.MisterDownloadManager
winget upgrade AhmedNefzaoui.MisterDownloadManager
```

### macOS

下载 `...-macos-arm64.dmg` 或 `...-macos-x86_64.dmg`（v0.6.0 分别约 25 MB 与 27 MB），支持 macOS 11 及以上。打开后将 MDM 拖入“应用程序”，首次运行右键选择“打开”。

### Linux

Ubuntu、Debian、Mint、Pop!_OS 使用 deb 包，Fedora、openSUSE、RHEL 使用 rpm 包；通用场景可用 AppImage 或 tar.gz。0.6.0 起提供 x86-64 与 ARM64 两种架构。

```sh
sudo apt install ./MisterDownloadManager-0.6.0-linux-x86_64.deb
# 或
sudo dnf install ./MisterDownloadManager-0.6.0-linux-x86_64.rpm
# AppImage
chmod +x MisterDownloadManager-0.6.0-linux-x86_64.AppImage
./MisterDownloadManager-0.6.0-linux-x86_64.AppImage
```

### Docker / NAS 服务端

0.6.0 起可拉取官方镜像，以无窗口模式运行，通过局域网页面远程控制：

```sh
docker pull ghcr.io/anefzaoui/misterdownloadmanager:0.6.0
mkdir -p /srv/mdm-config /srv/downloads
docker run -d --name mdm --restart unless-stopped \
  -p 8463:8463 \
  -v /srv/mdm-config:/config \
  -v /srv/downloads:/downloads \
  --user "$(id -u):$(id -g)" \
  ghcr.io/anefzaoui/misterdownloadmanager:0.6.0
```

镜像约 175 MB，只支持 x86-64；首次使用前建议先读官方服务器文档，把 `/downloads` 换成实际下载目录。

### Android

从 Releases 页面下载 APK，支持 Android 8.0 及以上：通用包 `...-android-universal.apk` 约 135 MB，也有按处理器拆分的较小版本（约 43–48 MB）。Android 客户端自带浏览器与广告、追踪器拦截，浏览器里发现的视频和下载会直接交给 MDM。

![MDM 在 Ubuntu GNOME 桌面上的主窗口](/GitBoy/images/mister-download-manager-review/05-linux-window.jpg)

官方项目地址：[github.com/anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager)

## 五、综合评价

Mister Download Manager 瞄准的是一个存在多年、却长期被商业软件占据的需求：浏览器下载不够用，想要一个界面熟悉、能多线程、能接管浏览器、还能顺手下载视频和种子的桌面工具。它的做法是把这些常用能力做成一个免费开源的跨平台程序，并且把 Windows、macOS、Linux、Android 与 NAS 服务端都铺到。

它最值得关注的两点是功能密度和更新速度：浏览器扩展、站点规则、视频质量选择、队列定时、局域网远程控制、Docker 服务端在两个月内陆续落地，87 种语言和主题也说明了作者对细节的投入。同时也要清醒地看到，它仍处在 0.x 早期阶段，Windows 未签名、macOS 未公证、部分平台只做过有限验证，这些都属于使用前需要知道的客观前提。

综合来看，如果你受够了浏览器下载的速度和断线重来，又不想为下载器付费，Mister Download Manager 值得装一个试试；先看官方 Releases 的校验值与文档，再决定把它当作日常主力，还是作为备用下载工具。

**一句话评价：** 功能全面、更新迅猛的免费开源下载管理器，适合想用 IDM 式体验又不想付费、还希望跨 Windows、macOS、Linux 与 Android 使用的人。

---

*资料来源：*

- [Mister Download Manager 官方 GitHub 仓库](https://github.com/anefzaoui/misterdownloadmanager)
- [Mister Download Manager 官网](https://misterdownloadmanager.com)
- [官方 Releases 与 v0.6.0 发布说明](https://github.com/anefzaoui/misterdownloadmanager/releases/tag/v0.6.0)
- [官方安装与入门文档](https://github.com/anefzaoui/misterdownloadmanager/blob/main/docs/getting-started.md)
- [官方远程控制文档](https://github.com/anefzaoui/misterdownloadmanager/blob/main/docs/remote-control.md)
- [官方服务器 / Docker 运行文档](https://github.com/anefzaoui/misterdownloadmanager/blob/main/docs/server.md)
