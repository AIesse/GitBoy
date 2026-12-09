---
title: "Flectar Mail：用 Rust 重写的邮箱客户端，空闲只占 20MB 内存"
description: "轻量原生邮件客户端 Flectar Mail：邮件、日历、联系人三合一，跨 Windows/macOS/Linux/手机，功能、场景与安装方式评价。"
pubDate: 2026-12-09T09:31:45+08:00
tags: [开源软件, 效率工具, 工具]
---

![Flectar Mail 主界面：侧栏账户、邮件列表与阅读视图](/GitBoy/images/flectar-mail-native-email-client-review/01-inbox.jpg)

邮箱这件事实在没什么新鲜感，但很多人每天都在为它付代价：网页版要一直开着一个标签页，系统通知和浏览器混在一起；装个桌面客户端，内存又被吃掉两三百兆，笔记本风扇一响就知道它在后台同步。想把邮件、日历、联系人和待办放在一个窗口里看，往往还得再开两三个网页。

**Flectar Mail** 是一款用 Rust 从零写起的原生邮件客户端，把邮件、日历和联系人放在同一个窗口里，界面用 Slint，邮件 HTML 用 Rust 渲染器 Blitz 绘制，官方给出的定位是「打开即用、空闲时约 20 MB 私有内存」。它采用 AGPL-3.0 许可证，支持 Windows、macOS、Linux、Android 和 iOS 五个平台，主流的邮件、日历协议都能接。

> 本文依据 Flectar Mail 官方 GitHub 仓库（README、`docs/features.md`、`docs/install.md`、`docs/performance.md`）与 GitHub Releases 的发布信息整理，未在本机实际安装运行客户端。因此文中不含实机性能测试与界面操作体验，功能描述均以官方文档为准；实验性部分会明确标注，方便你自行核对。

## 一、核心功能

### 1. 原生渲染：不套浏览器的邮件客户端

大部分现代邮件客户端是把网页包进一个窗口：Electron 用 Chromium，Tauri / Wails 用系统 WebView，Outlook for Windows 用 Edge WebView2。Flectar Mail 走的是另一条路——界面用 [Slint](https://slint.dev/) 原生绘制，邮件正文则交给 [Blitz](https://github.com/DioxusLabs/blitz)（Dioxus 团队做的 Rust HTML/CSS 渲染器），全程没有 WebView。

这么做换来的是内存和启动速度。官方在 Linux 上用一个 IMAP 账号（860 封邮件）、收件箱打开、展示一封 HTML 新闻邮件、启动 60 秒后测量：Flectar Mail 的私有内存是 19.6–19.8 MiB，同一份测量里 Geary 46 是 126.1–126.2 MiB，Thunderbird 159 是 244.1–248.1 MiB。官方同时给出了更完整的一个数字：把代码和共享库计入 PSS，总计约 101.6–101.8 MiB，所以「20 MB」指的是任务管理器里那一栏私有内存，不是全部占用。

在 Windows 上官方还补了一组更贴近真实使用的数据：7 个账户、约 69,000 封未读邮件，窗口打开时任务管理器显示 37.8 MiB，收起到托盘后是 4.2 MiB。这些数字都是官方自测，测量方法和复现脚本写在 `docs/performance.md` 里，可以自己跑一遍。

![Flectar Mail 的浏览器式标签页：多封邮件、日历、联系人、文件同屏](/GitBoy/images/flectar-mail-native-email-client-review/02-tabs.jpg)

### 2. 邮件、日历、联系人在一个窗口

左侧竖排四个入口：邮件、日历、联系人、文件。邮件区支持会话线（把回复按时间顺序串起来，可以关掉）、浏览器式标签页（桌面有快捷键，手机有标签切换器）、账户分组（把工作、个人账户分成不同档案并给每封邮件上色）。

日历走 CalDAV，联系人是 CardDAV，文件支持 JMAP 和 WebDAV，附件可以搜索、离线保存和预览。右侧阅读区还有缩放、打印、查看源码这些按钮，`Cmd+U`（Windows 是 `Ctrl+U`）能调出整封邮件的原始头部，方便排查投递问题。

![Flectar Mail 日历视图：周视图、多日历配色与全天事件](/GitBoy/images/flectar-mail-native-email-client-review/04-calendar.jpg)

### 3. 搜索：Gmail 那套操作符基本都能用

搜索框搜的是本机已下载的邮件，支持加引号的短语，多个词要求全部命中，某个词没命中时会退回「任一命中」。操作符沿用了 Gmail 的习惯：

- `from:`、`to:`、`subject:`、`body:` 限定字段；
- `is:unread`、`is:starred`、`has:attachment`、`filename:pdf` 按状态和附件筛选；
- `in:inbox`、`in:sent`、`in:drafts`、`in:archive`、`in:spam`、`in:trash` 限定文件夹，默认不搜垃圾箱和回收站；
- `after:2026/01/31`、`before:2026/02/28`、`newer_than:7d`、`older_than:1y` 按时间；
- `larger:5M`、`smaller:100K` 按体积；
- 大写 `OR`、括号分组、词前加减号排除。

搜不到时，结果列表末尾会出现「Search on server」，向账号服务器补搜本机没下载的部分——比本机保留范围更早的邮件，或者没同步的文件夹，每个账户一次最多取 25 封。

### 4. 发信与收信的日常功能

这些是每天都会碰到的细节，官方文档里都写了具体行为：

**撤销发送**默认为 10 秒，可设 5、10、20、30 秒或直接关掉，延迟期间点「Undo」或按 `Ctrl+Z` / `Cmd+Z` 可以把邮件收回草稿，附件也在。**贪睡**把会话从收件箱挪走，按「今天晚些」「明天」「下周」「这周末」或自定时间放回收件箱顶部。**稍后发送**支持明天上午、明天下午、周一上午或自定时间，计划中的邮件列在侧栏「Scheduled」里，可以立刻发出、改时间或取消。

**退订**做得比较讲究：来自邮件列表的信会在正文上方提示，点退订时优先走 RFC 8058 的一键退订（需要服务器报出覆盖该请求的合法 DKIM 签名），其次发一封退订邮件，最后才打开列表网页。**屏蔽发件人**会把该地址的邮件在所有账户里移到垃圾箱，名单存在客户端本地，由同步服务在各设备间保持一致。

**规则**在设置里配置，匹配发件人、收件人、主题、邮件列表、大小、任意头部、正文和附件，支持正则，动作为移动、打标签、标星、归档、删除、标为已读或归到「重要 / 其他」分类；可以对收件箱里已有的邮件跑一遍。如果服务器支持 Sieve（不少 IMAP 服务器和 Stalwart、Cyrus 这类 JMAP 服务器都支持），规则还会下推到服务器执行，关掉客户端也在生效。

![Flectar Mail 会话视图：同一主题的多封往来按时间串联](/GitBoy/images/flectar-mail-native-email-client-review/03-thread.jpg)

### 5. 翻译与 AI：自己接服务，默认不发送

翻译可以接 DeepL（自己的 API key）、LibreTranslate（自建服务器或 libretranslate.com），或者你在设置里配好的 AI 服务器。遇到看不懂的语言时正文上方会出现翻译条，翻译结果在本机保留 15 天，搜索不会搜到译文。写邮件时也能选中一段或整封翻译，一步撤销。

AI 功能同样不带任何预设：任何兼容 OpenAI chat API 的服务都能填，比如本机的 Ollama、LM Studio，或者带 key 的云端服务。能做的事包括总结会话（附下一步建议和一份草稿回复）、推荐几条短回复、选中文字后解释或跑自己的提示词、写邮件时校对和改写。官方对边界的说明比较具体：只把你要处理的那段内容发出去，邮件里的隐藏文字不会发，回复以纯文本返回，且标注为 AI 生成；总结里如果发现邮件试图给 AI 下指令，会单独提示。

另外还有一个 **AI agents** 开关：打开后本机的 AI 应用可以通过 MCP（`flectar-mail mcp`）读取邮件、搜索、读联系人、列日历事件，写草稿、改标签、移动邮件都要单独授权，且永远不能彻底删除。默认关闭。

## 二、适合哪些使用场景？

- **每天要处理几十上百封邮件：** 需要一个常驻、启动快、不吃内存的客户端，而不是一直挂着一个网页标签。
- **同时管工作和私人邮箱：** 用账户档案和颜色把两类邮件分开，收件箱仍然只有一个。
- **邮件和日程在同一处：** 看到会议邀请直接在旁边的日历里确认，不用切应用。
- **想把邮件搬到新客户端：** 支持从 Thunderbird、K-9 Mail、Apple Mail、mbox、`.eml`、maildir 和 ZIP 归档导入。
- **在意隐私与本地数据：** 邮件、日历、联系人都存在本机；远程图片默认拦截，跟踪像素没法回报「你什么时候读了信」。
- **用自建邮箱或企业邮箱：** IMAP、POP3、SMTP、JMAP 都能接，不依赖某家云服务的授权流程。
- **想用本机模型处理邮件：** 翻译和摘要可以指向 Ollama 这类本地服务，内容不出本机。

如果你只是偶尔收发几封信、习惯在手机系统邮件里处理，或者公司强制使用某一套协作套件，那额外装一个客户端意义不大，可以先跳过。

## 三、优点与注意事项

**优点**

1. 内存和启动表现是它最硬的差异点：原生 Slint + Rust 渲染，不依赖 WebView，官方自测空闲私有内存约 20 MB，并公开了测量方法和对照组。
2. 协议覆盖完整：Gmail、Outlook / Microsoft 365，以及 IMAP、POP3、SMTP、JMAP、CalDAV、CardDAV、WebDAV，自建邮箱也能接。
3. 邮件之外把日历、联系人、文件放进同一个窗口，标签页和账户配色让多账户使用不至于混乱。
4. 日常细节到位：撤销发送、贪睡、稍后发送、回复提醒、退订、屏蔽发件人、规则（可下推 Sieve）、Gmail 风格搜索操作符。
5. 翻译与 AI 不绑定供应商，DeepL、LibreTranslate、OpenAI 兼容接口（含 Ollama / LM Studio）都能填，不用就不发数据。
6. 跨平台五端：Windows、macOS、Linux、Android、iOS，手机端是同一套界面的紧凑布局。
7. AGPL-3.0 单一开源版本，没有「社区版 / 商业版」之分；翻译通过 Weblate 协作，不需要会写代码。

**需要留意**

1. 目前仍是开发阶段：最新发布是 `v0.1.0-beta.1`（2026-12-03），官方明确写着「in development and not yet stable」，界面和功能还会变。
2. Gmail 与 Outlook 的内置登录受授权流程限制：Google OAuth 需要每年做一次 CASA 安全评估，社区项目要靠赞助推进，所以不带 OAuth 密钥的构建里这两家登录默认关闭。替代路径是自己在 Google Cloud / Azure 注册应用填进去，或者直接用 IMAP。
3. 邮件 HTML 渲染是最实验性的部分：用 Blitz 而不是浏览器内核，遇到复杂或写法奇怪的邮件可能渲染不正确，官方在 README 和文档里都单独用警告块说明了这一点。
4. 安装包签名情况：Windows 预览版未签名，macOS 是 ad-hoc 签名、未公证，首次打开会出现系统安全提示，更新需要手动装。
5. macOS 的 PDF 预览跑在沙箱里，读不到系统已安装字体，未内嵌字体的 PDF 里中日韩文字不会显示（官方 `docs/install.md` 原话）。
6. 各平台的前置条件：Linux 需要 Secret Service 钥匙环，Debian 12+ / Ubuntu 22.04+；Flatpak 是旁加载预览、尚未上 Flathub、没有托盘图标；iOS 是未签名 `.ipa`，要用 AltStore / SideStore / Sideloadly 侧载（iOS 17+）；OpenPGP 签名与加密在桌面端通过 GnuPG 实现。
7. 许可为 AGPL-3.0：如果你修改后对外提供服务，需要按该许可证公开源码。

## 四、安装方式

### Windows 与 macOS

1. 打开 [官方 Releases 页面](https://github.com/flectar/mail/releases)，下载最新预览版。
2. Windows 有 x64 和 arm64 的 `.exe` 安装包或 ZIP，未签名；Windows on Arm 机器可以跑 x64 版本（走模拟），arm64 版本是原生。
3. macOS 14+ 分 Apple Silicon 与 Intel，提供 DMG 或应用 ZIP；装完把 Flectar Mail 拖进「应用程序」文件夹再从那里打开，放在临时目录里可能收不到通知。

### Linux

各发行版都有 x64 与 arm64 两套包，先用 `uname -m` 看是 `x86_64` 还是 `aarch64`：

```bash
sudo apt install ./flectar-mail-<version>-linux-x64.deb
sudo dnf install ./flectar-mail-<version>-linux-x64.rpm
sudo zypper install ./flectar-mail-<version>-linux-x64.rpm
flatpak install --user ./flectar-mail-<version>-linux-x64.flatpak
flatpak run com.flectar.mail
```

想跟着系统一起更新，官方还提供 RPM 仓库（Fedora 43/44、openSUSE Tumbleweed 与 Leap 16.0、RHEL 10 及其重建版）：

```bash
sudo curl -fsSLo /etc/yum.repos.d/flectar-mail.repo https://flectar.github.io/mail/rpm/flectar-mail.repo
sudo dnf install flectar-mail
```

首次安装会要求信任仓库签名密钥「Flectar Mail packages」，官方给出的指纹是 `01E9 ED3D E7C7 D405 C1A6  D0F0 A977 04A7 D78B 33EF`，装之前对一下。

### Android 与 iOS

Android 8.0+（arm64）直接装签名的 APK。iOS 17+ 是未签名的 `.ipa`，需要用 AltStore、SideStore 或 Sideloadly 配合自己的 Apple ID 侧载。鸿蒙 / OpenHarmony 有社区移植版，需要自己从源码编译。

### 从源码运行

需要 Rust 1.95+，在仓库根目录执行：

```bash
cargo run --bin flectar-mail
```

官方项目地址：[github.com/flectar/mail](https://github.com/flectar/mail)

![Flectar Mail 手机端：紧凑列表、底部四个入口与悬浮写信按钮](/GitBoy/images/flectar-mail-native-email-client-review/05-mobile.jpg)

## 五、综合评价

Flectar Mail 挑的是一个很少有人愿意重做的题目：邮件客户端看起来已经饱和，但真正「点开就到收件箱」的原生客户端并不多，大多数方案要么背着浏览器内核，要么把邮件交给网页。

它的技术路线很清楚——Slint 做界面、Blitz 渲染邮件、数据本地优先，代价是把「邮件 HTML 兼容性」这件极其琐碎的事扛在自己身上。官方没有回避这一点，README 里直接写渲染是最实验性的部分，复杂邮件可能出错，欢迎报 issue；性能对比也附上了完整的测量方法。对一个还在 0.1.0-beta 阶段的项目来说，这种把边界写清楚的态度，比功能列表更能说明它值得一试。

现阶段它更适合这类人：日常邮件量大、希望客户端常驻后台、手上有多个邮箱、还愿意接受 beta 版本偶发问题。Gmail 用户如果不想折腾 OAuth 注册，可以先用 IMAP 加应用专用密码接入；对渲染兼容性要求很高的场景，建议再留一个成熟客户端做备份。等它走到稳定版、内置登录打通之后，这会是桌面邮件客户端里一个很实际的选项。

**一句话评价：** 一款用 Rust 原生重写、把邮件日历联系人合到一个窗口、空闲只占约 20 MB 内存的开源邮件客户端，功能已经相当完整，但目前仍是 beta，适合愿意尝鲜的日常重度用户。

---

*资料来源：*

- [Flectar Mail 官方 GitHub 仓库](https://github.com/flectar/mail)
- [Flectar Mail 官网](https://flectar.com/mail/)
- [官方功能文档 docs/features.md](https://github.com/flectar/mail/blob/main/docs/features.md)
- [官方安装文档 docs/install.md](https://github.com/flectar/mail/blob/main/docs/install.md)
- [官方 Releases 页面](https://github.com/flectar/mail/releases)
