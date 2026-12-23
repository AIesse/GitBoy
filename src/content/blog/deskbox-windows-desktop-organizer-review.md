---
title: "DeskBox：用文件格子整理 Windows 桌面的开源工具，待办、搜索和小组件也在桌面"
description: "DeskBox 是免费开源的 Windows 桌面整理工具：真实文件夹格子、已有目录映射、一键整理桌面，外加待办、随记、剪贴板和全局搜索等小组件，附安装方式与注意事项。"
pubDate: 2026-12-23T08:16:42+08:00
tags: [开源软件, 效率工具, 工具]
---

![DeskBox 桌面实景：右侧是文件格子、待办、随记、天气与音乐小组件，中间是全局搜索弹窗](/GitBoy/images/deskbox-windows-desktop-organizer-review/01-desktop-mica.jpg)

电脑刚买来的时候桌面很干净。用上几天，浏览器下载、微信附件、截图、导出文件和临时文档就会一点点堆在桌面上；每个图标当时都有理由留着，过一周再看，已经变成一块不敢碰的地方。想把文件发出去，还得先回桌面，再打开资源管理器，一层层找目录。

**DeskBox** 是一款免费开源、本地优先的 Windows 10/11 桌面整理工具。它在系统桌面之上加了一层文件格子和常驻小组件：格子背后就是普通的 Windows 文件夹，不替换资源管理器，也不把文件塞进私有数据库；待办、随记、剪贴板、全局搜索、天气、音乐和时光按需开启，胶囊模式和全局快捷键负责随时收起、随时唤起。官方把它定位为 Stardock Fences 这类桌面整理工具的现代开源替代。

> 本文依据 DeskBox 官方 GitHub 仓库（README、docs 下的使用文档与发布说明、LICENSING.md）、官网 deskbox.fun、微软商店页面与 winget 清单整理，信息截至 2026-12-23，属于资料型使用评价，未在 Windows 实机上逐项测试；功能与版本状态以官方仓库为准。

## 一、核心功能

### 1. 文件格子：收纳新文件，或映射已有文件夹

DeskBox 的文件格子分两种。**收纳格子**用来接住新来的文件：把桌面截图、下载、微信附件拖进格子，文件会进入格子对应的收纳文件夹（默认拖入行为是移动，可以在设置里改成复制）。**文件夹映射**则把已经在用的项目目录直接摆到桌面上，文件留在原处，路径不变；在格子里打开、重命名、删除或移动，资源管理器里的真实目录同步变化。

格子支持图标和列表等 8 种视图（1.6.3 起）、筛选与自定义标签，也支持从资源管理器、微信和浏览器拖入拖出、手动排序、子文件夹折叠弹窗，以及把任意类型的格子合并成带标签页的格子组。自动叠放会把同一格子里的图片、压缩包等按规则收成一叠，只改变展示方式，不创建真实子文件夹，也不移动文件。右键菜单沿用 Windows 11 样式，带「打开方式」和原生 ZIP 压缩/解压；装了第三方 QuickLook 并保持运行时，选中文件按空格即可预览。

![DeskBox 的两种文件格子：收纳格子默认移动文件，映射文件夹原地不动](/GitBoy/images/deskbox-windows-desktop-organizer-review/07-two-file-widgets.jpg)

### 2. 整理桌面：先看移动计划，再动真实文件

一键整理桌面不是点一下就把桌面清空。DeskBox 会先扫描当前桌面，生成一份可检查的移动计划：哪些文件准备处理、归到哪个分类、进入哪个格子或文件夹、最终真实路径是什么，都摆在确认之前；某一类不想动可以跳过或换目标，确认之后才执行真实移动，完成后可以从结果页或通知撤销最近一次整理。

官方文档写明，文件夹、隐藏或系统项目、公共桌面项目、下载中或仍在写入的文件、云盘占位文件、权限不足的项目会被谨慎保留；一次快速整理最多处理 200 个文件、累计 100 MB，超过限制或单个较大的慢速文件留在桌面。**自动整理**默认关闭，开启时先把当前桌面记为基线、旧文件不追溯，之后才出现且命中规则、状态稳定的新文件才会被收进目标格子。

![DeskBox 设置里的「文件与整理」：整理桌面、自动整理新文件、默认收纳路径和文件拖放行为](/GitBoy/images/deskbox-windows-desktop-organizer-review/06-settings-files.jpg)

### 3. 桌面小组件：待办、随记、剪贴板、全局搜索、天气与音乐

内置功能格子可以在设置里逐个开关，官方截图里列出的是随记、待办、音乐、天气、时光和剪贴板。待办支持日期、提醒、重复、颜色与附件，可以用自然语言输入时间，逾期可一键顺延，也能和随记互相转换；随记用来接住临时文字、链接和图片，可独立置顶成小窗。

剪贴板格子自动记录文本、富文本、图片、文件和色值，通过 `Alt+V` 全局快捷粘贴，带本机离线图片 OCR 检索，敏感内容用 Windows DPAPI 本机加密；全局搜索弹窗（`Alt+D`）把已安装应用、桌面格子内容、待办、随记、设置项和即时计算器收进同一个入口。文件搜索走本机 IPC 直连单独安装的 Everything，DeskBox 自己不维护重复索引。天气提供 MSN 天气与 Open-Meteo 回退；音乐格子读取 Windows 系统媒体会话，显示封面、切歌，并从 LRCLIB 或本地 `.lrc` 匹配滚动歌词；时光格子显示日期、农历与节气。

![DeskBox 的「功能格子」设置：随记、待办、音乐、天气、时光、剪贴板可逐个开启](/GitBoy/images/deskbox-windows-desktop-organizer-review/05-settings-feature-widgets.jpg)

### 4. 胶囊模式、全局唤起与多屏记忆

桌面一直摊开又会挤，DeskBox 允许任意格子收起成胶囊，或组合成可拖拽的胶囊栏：悬停或点击再展开，收起时仍保留名称、数量或关键摘要；待办和随记还能在收起状态隐藏具体内容，方便共享屏幕或录屏时使用。默认全局快捷键 `F7` 显示或隐藏全部格子，托盘、双击 `Ctrl`、`Alt+Space` 等方式也可以唤起，快捷键可改。

多屏方面，DeskBox 按显示器硬件身份保存每套显示器组合的布局：拔掉外接屏时格子自动收起或迁移，接回后逐格归位；旋转屏幕、切换 DPI 缩放、睡眠唤醒和全屏游戏切分辨率后也会恢复排版。外观提供云母（Mica）和亚克力（Acrylic）材质、单格子自定义图标与背景图，以及按桌面前后位置取景的全景背景。

![DeskBox 亚克力材质下的同一套桌面：弹窗与小组件透出桌面壁纸](/GitBoy/images/deskbox-windows-desktop-organizer-review/02-desktop-acrylic.jpg)

### 5. 自定义格子工坊与本地优先的数据

进阶一点的需求可以交给「格子工坊」：用一句自然语言描述想要的组件，AI 生成可交互的桌面格子，再在预览里点选微调。官方实现走的是声明式原生渲染（`manifest.json`）而不是 WebView，交互脚本跑在 QuickJS 沙箱里，受步数、耗时与内存上限约束，并按组件单独授权公网、本机、剪贴板、文件读写或命令执行；外部写入前还有暂存预览确认。工坊支持自有 API 直连、外部编程智能体通过 `--mcp` 桥接接入，以及零配置网页 AI 协同，内置 14 款模板、14 种界面语言和 `.dbxwidget` 导入导出。

数据完全保存在本机：直装版在 `%LocalAppData%\DeskBox\data`，微软商店版在 `%UserProfile%\DeskBox\.appdata`。设置与布局使用可恢复事务快照，支持本地定时快照和 ZIP 备份导出，另有按数据域开关的 WebDAV 云备份；只有使用天气、检查更新、拉取组件目录、调用自定义组件的网络源、导入链接或主动配置 AI/WebDAV 时才会联网。

![DeskBox 格子工坊：示例描述、模板画廊与 AI 生成入口](/GitBoy/images/deskbox-windows-desktop-organizer-review/03-widget-studio-gallery.jpg)

![DeskBox 格子工坊的预览与 AI 微调界面：左侧实时组件预览，右侧描述修改细节](/GitBoy/images/deskbox-windows-desktop-organizer-review/04-widget-studio-stage.jpg)

## 二、适合哪些使用场景？

- **桌面图标越积越多：** 下载、截图、微信附件随手放在桌面，想用文件格子按用途收一收。
- **已有项目目录，只想更快打开：** 用文件夹映射把正在做的项目摆上桌面，不搬动原目录。
- **想让桌面整理可检查、可撤销：** 先看移动计划和最终路径，再决定动不动、动哪些。
- **常要看待办、剪贴板和天气：** 不想专门开一个窗口，希望这些信息就贴在桌面边缘。
- **多显示器、经常插拔：** 需要按显示器组合记住每块屏上的布局。
- **喜欢自己折腾小组件：** 可以用 AI 或 MCP 生成并管理自己的桌面组件。
- **在意数据在不在自己电脑上：** 不想注册账号，也不想把桌面文件交给云服务。

如果只是偶尔用电脑、桌面本来就没什么文件，或者主要用 macOS / Linux，那 Windows 自带的桌面和开始菜单已经够用，不必专门装一个整理工具。

## 三、优点与注意事项

**优点**

1. **免费开源、本地优先：** 无需注册账号，数据保存在本机；从 1.6.0 起采用 GPL-3.0-only 与商业授权双轨，个人和公司内部日常使用官方直装版不需要按席位付费。
2. **不绑架文件：** 格子背后都是普通文件夹，卸载或退出后文件仍可直接用资源管理器打开，不替换系统桌面。
3. **整理流程透明：** 先预览清单和目标路径、再移动真实文件，保留失败原因和撤销入口，自动整理默认关闭。
4. **功能密度高：** 文件格子之外，待办、随记、剪贴板、全局搜索、天气、音乐、时光都在同一个应用里，还能用 AI 生成自定义组件。
5. **安装渠道齐全且持续更新：** GitHub Releases、官网、winget 和微软商店均有分发；截至 2026-12-23 已发布 62 个版本，最新 v1.6.4 于 2026-12-21 发布，直装安装包累计下载约 69.9 万次，仓库有 11,762 星。
6. **细节考虑周到：** 中文自然语言日期、本机剪贴板加密、离线安装包内置运行时、x64 与 ARM64 双架构、14 种界面语言。

**需要留意**

1. **默认拖入收纳格子会移动文件：** 拖进去后原位置不再保留，可在设置里改成复制；官方入门指南明确提醒，软件安装目录、程序文件、代码仓库或被其他软件按路径引用的工程素材不要直接拖进收纳格子，已有文件夹应改用「文件夹映射」，只想放快捷方式可按住 `Alt` 拖入。
2. **仅支持 Windows：** 要求 Windows 10 2004（Build 19041）及以上，推荐 Windows 11 22H2+；不提供 macOS 或 Linux 版本。
3. **建议以普通权限运行：** 官方不建议勾选「以管理员身份运行」，否则可能与资源管理器之间无法拖放文件，右键菜单里的文件入口也会被隐藏。
4. **部分能力依赖外部软件或网络：** 全盘文件搜索需要另行安装并运行 Everything，空格预览需要 QuickLook；音乐格子依赖播放器支持 Windows 系统媒体会话，天气需要联网。
5. **签名从 1.6.3 开始：** 直装安装包自 1.6.3 起带 Certum 商业 Authenticode 签名（签名者 `CN=Tianyu Zhu`）和同名 `.sha256` 文件；1.6.2 及更早版本未签名，Windows 11 智能应用控制可能拦截，官方建议换用新版而不是关闭该功能。
6. **商店版是付费渠道：** 微软商店版本由微软托管签名和更新，截至 2026-12-23 商店页面结构化数据标价为 28 元人民币，实际价格随地区和促销变化；商店版数据目录也与直装版不同。
7. **许可与项目状态：** 1.6.0 起为 GPL-3.0-only 加商业双授权，更早的版本沿用各自原发布的 MIT 或 GPL-3.0-only 协议；独立 `.dbxwidget` 组件豁免 GPL 传染，但品牌名称、Logo、官网端点以及官方模板目录和提示词属官方保留资产。项目处于高频迭代期，暂不接受外部 PR 合并；本地保存不等同于加密，重要文件仍应保留独立备份。

## 四、安装方式

### 官网直装版（GitHub Releases）

1. 打开 [DeskBox 官方 Releases](https://github.com/Tianyu199509/DeskBox/releases/latest) 或官网 [deskbox.fun](https://deskbox.fun)。
2. 按处理器选择 `DeskBox_Setup_1.6.4_x64.exe`（约 41.6 MB）或 `DeskBox_Setup_1.6.4_arm64.exe`（约 40.2 MB）。
3. 运行安装包，可选择安装到 `Program Files\DeskBox` 或免提权的当前用户目录；安装包内置 Windows App Runtime 2.7，可完全离线安装。
4. 覆盖升级会自动沿用原有安装范围，保留格子配置、待办、随记和文件；卸载时可选择是否清除应用数据，收纳文件夹里的真实文件不会被删除。

安装前可以先用 PowerShell 核对签名和校验值：

```powershell
Get-AuthenticodeSignature .\DeskBox_Setup_1.6.4_x64.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
Get-FileHash .\DeskBox_Setup_1.6.4_x64.exe -Algorithm SHA256
```

### winget 命令行安装

winget 社区仓库已收录 `Tianyu199509.DeskBox` 的 1.6.4 清单（安装器类型 inno，默认当前用户安装）：

```powershell
winget install --id Tianyu199509.DeskBox -e
```

升级时执行 `winget upgrade --id Tianyu199509.DeskBox`。

### 微软商店

在微软商店搜索 DeskBox，或打开 README 给出的商店页面（产品 ID `9PBZSNB4D69H`）安装。商店渠道由商店负责安装与更新，核心功能与直装版一致；该渠道为付费版，购买前可先在商店页确认当前价格。

### 从源码构建

需要 Windows 11、.NET SDK 10.0.404（或 `global.json` 锁定的 10.0.4xx 后续补丁版本），推荐安装带 Windows App SDK 工作负载的 Visual Studio：

```powershell
dotnet restore .\DeskBox.sln -p:Platform=x64
dotnet test .\tests\DeskBox.Tests\DeskBox.Tests.csproj --configuration Debug --no-restore -p:Platform=x64 -v:minimal
dotnet build .\src\DeskBox\DeskBox.csproj --configuration Debug --no-restore -p:Platform=x64 -v:minimal
```

如果要自己打包零售版 Native AOT 安装包，还需要 `rust-toolchain.toml` 锁定的 Rust 工具链和 Visual Studio C++ 构建工具，具体脚本见仓库 README 与 `scripts/` 目录。

官方项目地址：[github.com/Tianyu199509/DeskBox](https://github.com/Tianyu199509/DeskBox)

## 五、综合评价

DeskBox 抓住的是 Windows 上一个老问题：桌面天然适合接住临时文件，却没有给这些文件安排后续动作。它的答案不是再做一个启动器或替换 Explorer，而是在原有桌面和文件夹之上加一层入口——文件格子按用途收纳，映射文件夹让已有目录原地显示，桌面整理先给清单再动文件，小组件把待办、剪贴板、搜索和天气留在视线边缘。

比较难得的是它对「文件去哪了」这件事讲得很清楚：格子背后是真实文件夹，整理有预览、有撤销，自动整理默认关闭，卸载后文件照常打开。需要权衡的地方也很明确——默认拖入是移动而不是复制，仅支持 Windows，搜索和预览分别依赖 Everything 与 QuickLook，商店版需要付费。这些都属于使用前就该知道的前提，而不是隐藏的坑。

**一句话评价：** 一款把文件格子、桌面整理和常驻小组件放进同一个免费开源应用的 Windows 效率工具，适合桌面长期堆满文件、又希望文件始终留在普通文件夹里的人。

---

*资料来源：*

- [DeskBox 官方 GitHub 仓库](https://github.com/Tianyu199509/DeskBox)
- [DeskBox 官网](https://deskbox.fun)
- [DeskBox Releases（v1.6.4）](https://github.com/Tianyu199509/DeskBox/releases/tag/v1.6.4)
- [DeskBox 1.6.4 发布说明](https://github.com/Tianyu199509/DeskBox/blob/main/docs/releases/v1.6.4.md)
- [DeskBox 安装与首次配置指南](https://github.com/Tianyu199509/DeskBox/blob/main/docs/articles/15-getting-started.md)
- [DeskBox 授权说明 LICENSING.md](https://github.com/Tianyu199509/DeskBox/blob/main/LICENSING.md)
