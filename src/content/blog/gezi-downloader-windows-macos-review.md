---
title: "鸽子下载：Windows 原版与 macOS 移植版，一套四网盘下载逻辑的两种实现"
description: "鸽子下载 Windows 原版基于 WPF，macOS 版是社区用 Swift 原生重写的移植。两个项目功能范围一致，实现与成熟度差别很大。"
pubDate: 2026-11-30T21:08:01+08:00
tags: [工具, 效率工具, 开源软件]
---

![鸽子下载 Windows 原版与 macOS 移植版对照](/GitBoy/images/gezi-downloader-windows-macos-review/06-architecture-comparison.jpg)

夸克、UC、阿里云盘、迅雷云盘的分享链接，下载时经常要面对同一组问题：先转存到自己网盘再取回、单连接速度被限、下到一半直链失效、进度断了只能重来。桌面端工具想解决这些，得同时处理登录、解析、调度、落盘和续传，工作量不小，跨平台尤其麻烦。

**鸽子下载（GeZi）** 的 Windows 原版由 huaotem-bot 维护，用 C# 与 WPF 写成，面向 Windows 10 1903+ / 11 x64；另有 sumomoshinqi 维护的 **macOS 移植版**，以 Swift 原生重写界面与下载引擎，2026-11-30 才发布第一个版本。两者功能边界基本重合——四网盘分享链接解析、多连接并发、断点续传、边下边播——但代码完全独立，维护者也不是同一个人。把它们当成「同一个软件的 Windows 版和 Mac 版」来理解功能可以，当成同一个官方产品就错了。

> 本文依据两个项目的官方 README、Releases 发布说明与仓库源码清单（Package.swift）整理，属于资料型评价，未实际下载运行验证速度与稳定性。macOS 版目前只有 2 次提交、1 个星标和 1 个版本，文中所有 macOS 能力均为其 README 与发布说明的自述，不是第三方实测结论。

## 一、核心功能

### 1. 四网盘解析与登录：两端共同的功能边界

两个版本的 README 给出同一张网盘支持表：夸克、UC、阿里云盘、迅雷云盘都能解析分享链接并下载；「免转存」只有夸克和 UC 支持，阿里云盘与迅雷云盘需要转存。主界面粘贴链接后按域名自动判断网盘，带口令的链接也能解析。

登录方式各有侧重。Windows 版内置 OpenSSL 通道做扫码登录，同时保存多个账号并按网盘隔离；从 2.4.0 起引入 WebView2，在程序内打开网盘官方登录页自动取 Cookie，用于 UC、阿里、迅雷——README 写明扫码接口不可用的只能走这条路。macOS 版则用 WebKit 的 `WKWebsiteDataStore(forIdentifier:)` 给四家网盘各自隔离会话，支持扫码、粘贴 Cookie、内嵌登录；迅雷还多了短信与账号密码方式。二维码识别在 Windows 上靠 ZXing.Net，在 macOS 上换成了系统 Vision 与 CoreImage，支持 `⌘V` 粘贴截图或直接拖入图片。

![macOS 版下载页：夸克分享链接解析与文件多选](/GitBoy/images/gezi-downloader-windows-macos-review/01-macos-download-light.jpg)

### 2. Windows 原版：并发预算、共写落盘与尾部修复

Windows 版的下载引擎按「每网盘独立连接预算」设计：README 给出的默认上限是夸克 512、UC 256、阿里云盘 64、迅雷云盘 16，并注明这些数值来自作者实测的服务端拐点。另有标准 / 输出 / 超载三档，对应单文件 512 / 1024 / 3000 连接上限，最高可设 4096。所有连接写同一个文件，按磁盘类型适配：机械盘走大批量写合并以减少磁头移动，固态盘用另一套策略。

断点续传覆盖暂停、软件重启与直链失效三种中断；限速时自动退避，空闲后恢复；取消任务会立即删除本地残留，想保留进度要用暂停。v2.4.4 发布说明里最值得注意的是一个具体故障的修复：大文件卡在 99% 不结束。作者把它拆成三层原因——连接提前 EOF 被误判为读完、半截分片没有回到队列、两个尾部限速机制互相打架——分别改成按可重试中断处理、分片回队、关闭冲突机制。这类说明比「性能优化」四个字有用，能看出维护者确实在追问题根因。

### 3. macOS 移植版：不用跨平台框架，全换成系统 API

macOS 版没有套 WPF 兼容层，也没有用 Electron。它的 `Package.swift` 里所有 target 依赖只剩内部模块，没有外部包；网络、界面、扫码、加密分别用 Network.framework、SwiftUI 与 AppKit、Vision、CryptoKit 和 Keychain。

引擎侧的核心选择是强制 HTTP/1.1：README 写明用 `NWConnection` 做 ALPN 协商，绕开 URLSession 的 HTTP/2 多路复用导致单 TCP 被 CDN 限速。落盘用 POSIX `pwrite` 共写，通过 IOKit 识别 SSD / HDD，配 256 MB / 512 MB 有界合并写缓冲。调度上有分片动态二分窃取、慢连接中位数看门狗和 Early EOF 严格重试；直链 403 时自动刷新续链，续传进度写入 `.geziresume`，用 `fsync` 加 `rename` 保证原子性。校验分快速与严格两档，严格模式支持 SHA-256 / SHA-1 / MD5 流式校验和 4 段随机 Range 抽样。

![macOS 版任务页：分片进度、状态与脱敏运行日志](/GitBoy/images/gezi-downloader-windows-macos-review/02-macos-tasks-dark.jpg)

要强调一句：这些都是 macOS 版 README 和发布说明里的设计描述。仓库建立于 2026-11-30，目前只有两个提交，尚未看到独立验证，「设计如此」不等于「在每种网络环境下都成立」。

### 4. 桌面体验：共通的功能，不同的系统手势

两端都提供边下边播：Windows 靠 VLC 播放已下载部分；macOS 版会解析 MP4 尾部 `moov` 原子优先预取，自动检测 IINA 或 VLC，也允许指定播放器。两端都有深色模式、常驻托盘或菜单栏、悬浮小窗，以及直链导出——Windows 版支持纯直链 / curl / aria2c 三种格式，macOS 版扩展到五种，多了 Motrix GUI 和带文件名两种。

macOS 版另加了几个系统相关能力：凭证存在 Keychain 并用 AES-256-GCM 加密，无 Keychain 环境降级为 `0600` 权限文件；`IOKit` 电源断言防止休眠打断下载；诊断报告导出前自动隐藏 Cookie、Token 和 JWT。侧边栏的「风控参谋」按 30 天衰减样本给出各网盘建议并发和红线，这个功能是 macOS 版独有，Windows 版 README 里没有对应描述。

![macOS 版账号中心：四网盘登录方式与协议状态](/GitBoy/images/gezi-downloader-windows-macos-review/03-macos-accounts-dark.jpg)

### 5. 版本号同为 v2.4.4，含义不同

两边最新发布都叫 v2.4.4，但不是同一件事。Windows 的 v2.4.4 发布于 2026-11-15，是成熟版本的一次迭代，修了「检查更新点了不弹窗」和卡 99% 两个问题，仓库已有约 2,909 星、370 个 fork。macOS 的 v2.4.4 发布于 2026-11-30，发布说明写明这是基于 Windows 版 commit `b6ff5f3` 的**首个 macOS 原生完整移植版本**，仓库 1 星、2 次提交，预编译资产只有一个 arm64 的 dmg / zip，各约 1.4–1.9 MB，附 SHA256SUMS 与 SBOM。

![macOS 版设置页：三档并发、磁盘识别与播放器选项](/GitBoy/images/gezi-downloader-windows-macos-review/04-macos-settings-light.jpg)

## 二、适合哪些使用场景？

- **Windows 主力机、需要多网盘批量取文件：** 原版迭代时间更长，分享链接解析、免转存、多账号与并发预算都已成型。
- **Mac 用户、能接受早期版本：** 想在原生 Swift 界面里跑四网盘下载，且机器是 Apple Silicon，有现成预编译包可用。
- **在意凭证存放：** macOS 版把账号凭证放进 Keychain 并加密，会话按网盘隔离，不污染 Safari。
- **需要导直链给别的下载器：** 两端都能导出 aria2c / curl 命令，macOS 版还多了 Motrix 与带文件名的格式。
- **想看协议与调度实现：** 两个仓库都把 Provider、下载引擎、界面分开，适合读代码；Windows 版另有 `docs/MULTI-PAN.md` 记录协议细节。

不适合的情况也很明确：只用一家网盘且官方客户端够快；Intel Mac 想直接下现成包（目前只有 arm64）；把这类工具当成稳定生产工具——两个 README 都写了「仅供学习与技术研究」。

## 三、优点与注意事项

**优点**

1. 两端都免费开源：Windows 版 AGPL-3.0，macOS 版自称 AGPL-3.0-or-later 并保留了原作者版权声明。
2. 功能边界对齐：四网盘、分享链接解析、多连接、断点续传、边下边播、深色模式、直链导出，换系统不用重新学概念。
3. Windows 版的工程化做得细：自测宿主、CI 门禁、发布打包脚本、校验和与 SBOM 都在仓库里，v2.4.4 的故障分析写到根因层。
4. macOS 版用系统框架替代第三方库，`Package.swift` 确认零外部依赖，预编译包体积不到 2 MB。
5. 文档密度高：两端 README 覆盖系统要求、安装、构建、目录结构，macOS 版另有一份中文使用手册。

**需要留意**

1. **关系要说清楚：** 上游 Windows README 明确写「本软件仅支持 Windows，不支持 Linux / macOS」。macOS 版由另一个账号移植，README 和发布说明引用了上游 commit 与版权，但未见原作者公开背书。
2. macOS 版极新：2026-11-30 建仓、2 次提交、1 星、首个版本，稳定性只能靠时间和更多用户验证。
3. Intel Mac 的落差：README 写源码支持 x86_64，但 v2.4.4 的 Release 资产只有 arm64 的 dmg / zip，Intel 用户要自己编译。
4. 两端都调用网盘的非公开接口，README 直接写明「可能随服务端变更而失效」；这类工具需要跟进维护。
5. 免责声明明确禁止商业用途和侵犯版权的内容下载，使用者自行承担后果。AGPL 的传染性也要留意：修改后对外提供服务需公开源码。
6. 「实测拐点」「HTTP/1.1 破限速」等说法出自项目 README，本文未做独立速度验证。

![macOS 版关于页：版本、许可与系统信息](/GitBoy/images/gezi-downloader-windows-macos-review/05-macos-about-light.jpg)

## 四、安装方式

### Windows

从官方 Releases 下载 `GeZi-v2.4.4-win-x64.zip`，解压后双击 `GeZi-download.exe`。系统要求 Windows 10 1903+ 或 Windows 11，x64，运行时是 .NET Framework 4.8（Win10 1903 起内置）。SDK 不需要装；扫码登录用的 OpenSSL 已放在 `lib/OpenSSL/`。若要用边下边播，另装 VLC。

从源码构建用 `git clone` 后执行：

```
dotnet build GeZi.slnx -c Release
```

只有 Microsoft.Web.WebView2 需要从 NuGet 还原一次，其余 DLL 随仓库分发。

### macOS

v2.4.4 的预编译包是 arm64 的 `GeZi-v2.4.4-macos-arm64.dmg` 或同名 `.zip`，可用 `SHA256SUMS.txt` 校验。把 `GeZi.app` 拖进「应用程序」即可。README 写明这是自签名、未购买 Apple 公证证书的应用，首次打开可能提示「未验证的开发者」，给出的放行命令是：

```
xattr -dr com.apple.quarantine /Applications/GeZi.app
```

这条命令会移除隔离属性，只在确认文件来源可信后执行。系统要求 macOS 14.0+，播放器推荐 IINA 或 VLC。Intel Mac 没有现成包，只能走源码构建。

### 从源码构建

Windows 见仓库 README 的构建小节；macOS 用 SwiftPM：

```
swift build -c release
swift test
.build/release/gezi-probe selfcheck
```

`gezi-probe` 是 macOS 版自带的命令行自检与连通性探测工具。

## 五、综合评价

把两个仓库放在一起看，最有意思的不是功能清单，而是它们对同一个问题的两种回答。Windows 版走的是成熟桌面应用的路线：.NET Framework、WPF、固化 DLL、自测与 CI，发布说明专门讲一个进度卡死的 bug 是怎么修的。macOS 版走的是原生重写路线：不用兼容层、不用第三方包，网络、扫码、加密全部换成 Apple 系统框架，连下载引擎都按 macOS 的网络栈重新设计。

这种差异决定了现在该怎么选。Windows 用户可以把它当成一个已经跑了一段时间的工具，按 README 的并发预算去调；Mac 用户面对的是首个版本，功能看着齐全，但唯一能下载的预编译包只覆盖 Apple Silicon，稳定性也没有足够样本支撑。别因为版本号同为 v2.4.4 就以为两端等价。

还有一层不该略过：这类下载器依赖网盘非公开接口，两个仓库都把「仅供学习与技术研究」「勿用于商业或侵权」写在显眼位置。评估它的时候，除了看技术设计，也要看你能不能接受这种依赖和免责边界。

**一句话评价：** 功能范围对齐、实现路径完全不同的两个开源下载器——Windows 原版更成熟，macOS 原生移植很激进但仍是首个版本，按系统分别评估，别混为一谈。

---

*资料来源：*

- [GeZi-downloader Windows 原版仓库](https://github.com/huaotem-bot/GeZi-downloader)
- [Windows 版 Releases（v2.4.4）](https://github.com/huaotem-bot/GeZi-downloader/releases)
- [GeZi-downloader-macOS 移植版仓库](https://github.com/sumomoshinqi/GeZi-downloader-macOS)
- [macOS 版 Releases（v2.4.4）](https://github.com/sumomoshinqi/GeZi-downloader-macOS/releases)
- [macOS 版中文使用手册](https://github.com/sumomoshinqi/GeZi-downloader-macOS/blob/main/%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)
