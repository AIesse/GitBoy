---
title: "鸽子下载：四网盘分享链接解析与多连接下载，Windows 和 macOS 都有原生版"
description: "鸽子下载把夸克、UC、阿里云盘、迅雷云盘收进一个桌面窗口，提供链接解析、多连接下载、断点续传与边下边播。Windows 与 macOS 各有对应版本。"
pubDate: 2026-11-30T21:24:03+08:00
tags: [工具, 效率工具, 开源软件]
---

![鸽子下载四网盘下载功能全景](/GitBoy/images/gezi-downloader-windows-macos-review/06-feature-map.jpg)

网盘里的文件想取回本地，往往要先转存、再打开客户端、再等单连接慢慢跑。如果文件分散在夸克、UC、阿里云盘和迅雷云盘，光是登录和切换就够烦。分享链接、批量文件、大文件续传、边下边播这些需求，官方客户端通常各管一段。

**鸽子下载（GeZi）** 把这件事收进一个桌面窗口：粘贴四家网盘的分享链接，解析出文件列表，用多连接下载到本地，中途断了能接着下，下到一半还能播。Windows 版由 huaotem-bot 维护，采用 C# 与 .NET Framework 4.8、WPF 界面；macOS 版由 sumomoshinqi 移植，用 Swift 原生重写界面与下载引擎。两端各有安装包，功能覆盖的是同一套四网盘下载流程。

> 本文依据两个项目的官方 README、Releases 发布说明与仓库源码清单整理，重点做功能分析与亮点介绍，属于资料型评价。文中能力描述来自项目文档，未做实机速度测试。

## 一、核心功能

### 1. 四网盘统一入口：粘链接就能解析

打开软件，把分享链接粘进主界面，程序按域名自动判断属于哪家网盘，带口令的链接也能解析。夸克、UC、阿里云盘、迅雷云盘共用同一套解析入口，不需要为每家准备不同的工具。

账号方面支持保存多个账号并一键切换，档案按网盘隔离。Windows 版内置 OpenSSL 通道完成扫码登录，从 2.4.0 起又加入 WebView2，可在程序内打开网盘官方登录页自动获取 Cookie；macOS 版用 WebKit 的独立数据存储给四家网盘各自隔离会话，支持扫码、内嵌登录与粘贴 Cookie，迅雷还提供短信和账号密码方式。二维码识别也有对应实现：Windows 用 ZXing.Net，macOS 用系统 Vision 与 CoreImage，截图可以直接 `⌘V` 粘贴或拖进窗口。

![macOS 版下载页：分享链接解析与文件多选](/GitBoy/images/gezi-downloader-windows-macos-review/01-macos-download-light.jpg)

### 2. 免转存直链：不占网盘空间

右键文件选择「免转存下载」，夸克与 UC 的文件可以直接拿到直链开始下载，不必先转存到自己的网盘。对空间紧张、又只是临时取文件的场景，这一步省掉了一整个转存流程。直链还能单独导出，Windows 版提供纯直链、curl、aria2c 三种格式，macOS 版扩展到五种，增加了 Motrix GUI 和带文件名的链接。

阿里云盘与迅雷云盘走转存流程，macOS 版会在下载后自动清理临时副本，不需要手动收拾。

### 3. 多连接下载引擎：把带宽用起来

下载引擎的核心思路是「分网盘给连接预算」。README 列出的默认上限是夸克 512、UC 256、阿里云盘 64、迅雷云盘 16，这些数值来自作者对各家服务端拐点的实测。界面上还有标准 / 输出 / 超载三档性能模式，对应 512 / 1024 / 3000 的单文件连接上限，最高可设到 4096，按文件大小自动计算合适的并发。

所有连接写同一个文件，落盘策略按磁盘类型适配：机械盘走大批量写合并，减少磁头来回移动；固态盘用另一套写入方式。限速时会退避等待，空闲后再恢复，不用手动盯着进度条。

![macOS 版任务页：分片任务、进度与脱敏日志](/GitBoy/images/gezi-downloader-windows-macos-review/02-macos-tasks-dark.jpg)

### 4. 断点续传与校验：中断之后不用重来

暂停、软件重启、直链失效，都是下载过程中常见的事。鸽子下载的续传覆盖这三种情况：进度保留在本地，直链过期时自动刷新后继续下载。取消任务会立刻清理本地残留，想保留进度用暂停即可。

macOS 版的续传进度写入 `.geziresume` 文件，通过 `fsync` 加 `rename` 保证原子写入；校验分快速与严格两档，快速模式做结构与长度校验，严格模式支持 SHA-256、SHA-1、MD5 流式校验与 4 段随机 Range 抽样。调度侧还带分片动态窃取和慢连接看门狗，把拖尾的分片重新分配，减少最后几个分片慢慢磨的情况。

### 5. 桌面体验：边下边播、常驻窗口与系统适配

边下边播是两端都有的能力：文件没下完，也能用播放器打开已下载的部分。Windows 版配 VLC；macOS 版会解析 MP4 尾部的 `moov` 原子优先预取，自动检测 IINA 或 VLC，也允许指定自己的播放器。

两端还提供深色模式、托盘或菜单栏常驻、置顶悬浮小窗，关掉主窗口后下载继续跑。macOS 版把网速显示放进菜单栏，用 `IOKit` 电源断言防止休眠打断任务；账号凭证放在 Keychain 里用 AES-256-GCM 加密，导出的诊断报告会自动隐藏 Cookie 与 Token。侧边栏的「风控参谋」按 30 天衰减样本给出各网盘的建议并发区间，调参时有现成参考。

![macOS 版账号中心：四网盘登录方式与协议状态](/GitBoy/images/gezi-downloader-windows-macos-review/03-macos-accounts-dark.jpg)

## 二、适合哪些使用场景？

- **多网盘混用：** 夸克、UC、阿里、迅雷的文件都要取回本地，希望一个窗口处理完。
- **大文件下载：** 需要多连接跑满带宽，又希望按磁盘类型用合适的落盘策略。
- **网络不稳定或直链会过期：** 需要暂停、重启、链接失效后都能续传，不必从头再来。
- **网盘空间有限：** 夸克与 UC 的文件走免转存直链，不占用网盘配额。
- **想边下边看：** 视频下到一半就能用 VLC 或 IINA 播放。
- **希望凭证留在本机：** 多账号按网盘隔离保存，macOS 版使用 Keychain 加密。
- **喜欢折腾参数：** 三档性能模式、分网盘连接预算、严格校验和直链导出都留了调整空间。

![macOS 版设置页：三档并发、磁盘识别与播放器选项](/GitBoy/images/gezi-downloader-windows-macos-review/04-macos-settings-light.jpg)

## 三、优点与使用前提

**功能亮点**

1. 四网盘统一入口：链接解析、账号管理、下载、续传、播放串成一条完整流程，上手只需要粘链接。
2. 免转存直链覆盖夸克与 UC，省掉转存步骤；直链可导出给 curl、aria2c 或 Motrix 继续使用。
3. 分网盘连接预算加三档性能模式，把「并发多少」这件事做成可选项，而不是固定值。
4. 断点续传覆盖多种中断场景，取消任务会清理残留，严格校验还带随机 Range 抽样。
5. Windows 版配有自测宿主、CI 门禁、发布打包脚本、校验和与 SBOM；v2.4.4 针对「检查更新不弹窗」和「进度卡在 99%」做了细致修复。
6. macOS 版用系统框架实现网络、扫码与加密，`Package.swift` 中无外部包依赖，预编译包体积不到 2 MB，发布资产附带 SHA256SUMS 与 SBOM。
7. 两端文档齐全：README 覆盖系统要求、安装、构建与目录结构，macOS 版另有一份中文使用手册。

**使用前确认**

1. Windows 版面向 Windows 10 1903+ / 11 x64，运行时为 .NET Framework 4.8；macOS 版要求 macOS 14.0+。
2. macOS 版预编译包面向 Apple Silicon；Intel 机器可按 README 用 SwiftPM 自行构建。
3. 两个版本都采用 AGPL 系列许可证，修改后对外提供服务时需按许可证要求公开源码。
4. 项目通过网盘接口实现功能，接口会随服务端调整，保持更新能获得更好的兼容性。
5. 两端 README 均写明仅供学习与技术研究，下载内容的版权归原权利人所有。

![macOS 版关于页：版本、许可与系统信息](/GitBoy/images/gezi-downloader-windows-macos-review/05-macos-about-light.jpg)

## 四、安装方式

### Windows

从项目 Releases 下载 `GeZi-v2.4.4-win-x64.zip`，解压后双击 `GeZi-download.exe`。Windows 10 1903 起系统已带 .NET Framework 4.8；扫码登录所需的 OpenSSL 放在 `lib/OpenSSL/`，不需要额外安装。要使用边下边播时，另装 VLC 即可。

从源码构建：

```
dotnet build GeZi.slnx -c Release
```

构建时只有 Microsoft.Web.WebView2 需要从 NuGet 还原一次，其余 DLL 随仓库分发。

### macOS

下载 `GeZi-v2.4.4-macos-arm64.dmg` 或同名 `.zip`，可用 `SHA256SUMS.txt` 校验，然后把 `GeZi.app` 拖进「应用程序」。README 写明应用为自签名、未购买 Apple 公证证书，首次打开若提示「未验证的开发者」，可按提示在「系统设置 → 隐私与安全性」中放行，或用 README 给出的命令：

```
xattr -dr com.apple.quarantine /Applications/GeZi.app
```

### 从源码构建

macOS 版使用 SwiftPM，README 给出的流程是：

```
swift build -c release
swift test
.build/release/gezi-probe selfcheck
```

`gezi-probe` 是内置的命令行自检与连通性探测工具，构建完成后可以先跑一遍确认环境正常。

## 五、综合评价

鸽子下载的思路很清楚：把网盘取文件这件事拆成解析、登录、调度、落盘、续传和播放几个环节，然后在桌面端一次做完。四网盘统一入口省掉了工具切换，免转存直链省掉了转存步骤，多连接与三档性能模式把速度调节做成可见的选项，断点续传和边下边播则照顾了长任务的实际情况。

两端的实现各有自己的技术路线，但落到使用上是同一套流程：粘链接、选文件、开始下载。对希望把多个网盘的文件集中取回本地的人来说，这套流程完整且容易上手。任务面板把分片进度、速度与运行日志放在同一屏，排查时不用翻日志文件；一键导出的诊断报告已做脱敏处理，分享出去不必手动遮盖凭证。文档也把构建、校验、配置和播放器搭配写得很细，愿意深入调参数的人能找到足够的信息。

如果你经常在夸克、UC、阿里云盘或迅雷云盘之间取文件，又希望下载过程可控、进度可续、视频可提前播放，鸽子下载值得试一次。先按自己系统的要求装好，跑一遍自检，再从标准性能模式开始用。

**一句话评价：** 一个把四家网盘的解析、下载、续传和播放串成完整流程的开源桌面工具，功能覆盖全面，参数留得够细，多网盘用户很容易上手。

---

*资料来源：*

- [GeZi-downloader Windows 原版仓库](https://github.com/huaotem-bot/GeZi-downloader)
- [Windows 版 Releases（v2.4.4）](https://github.com/huaotem-bot/GeZi-downloader/releases)
- [GeZi-downloader-macOS 移植版仓库](https://github.com/sumomoshinqi/GeZi-downloader-macOS)
- [macOS 版 Releases（v2.4.4）](https://github.com/sumomoshinqi/GeZi-downloader-macOS/releases)
- [macOS 版中文使用手册](https://github.com/sumomoshinqi/GeZi-downloader-macOS/blob/main/%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)
