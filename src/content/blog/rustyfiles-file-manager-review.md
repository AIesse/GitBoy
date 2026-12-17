---
title: "rustyfiles：用 Rust 重写的开源文件管理器，Win 和 Mac 都能换"
description: "rustyfiles 是用 Rust 从零编写的开源文件管理器（MIT），主打打开十万文件文件夹不卡顿，带标签页、双栏、压缩包当文件夹、空格预览和局域网传文件。"
pubDate: 2026-12-17T09:18:14+08:00
tags: [效率工具, 开源软件, macOS, 工具]
---

![rustyfiles：标榜永不卡顿的 Windows 与 macOS 开源文件管理器](/GitBoy/images/rustyfiles-file-manager-review/01-rustyfiles-banner.jpg)

Windows 资源管理器打开一个文件特别多的文件夹要转圈，复制几千个小文件慢得离谱，搜索一个文件名能等上十秒；Mac 上的 Finder 平时顺手，遇到大目录或想双栏管理时也常让人去找替代品。文件管理器是每天都会打开的程序，卡一次就是实打实的等待，很多人为此换过 Total Commander、Files 或各种付费工具，现在又多了一个开源选项。

**rustyfiles 是一款用 Rust 从零编写的开源文件管理器（MIT 许可证），面向 Windows 11 与 macOS，主打「不卡顿」：用标签页、双栏、压缩包当文件夹、空格预览和自研复制 / 解压引擎，替代系统自带的文件资源管理器与 Finder。**

> 本文依据 rustyfiles 官方 GitHub 仓库 README（2026-12-17 读取）、v1.2.2 与 v1.3.0-beta.2 发布说明、MIT LICENSE 与官网信息整理，属于资料型使用评价，未在实机上逐项测试；性能数字均为作者在单机上公布的测试结果，请以自测为准。

## 一、核心功能

### 1. 不卡顿：打开十万个文件的文件夹约 0.1 秒

README 写明设计目标是把列目录、图标、缩略图、右键菜单、复制等所有磁盘工作放到窗口线程之外。作者公布的测试（Ryzen 7 9800X3D、32 GB、NVMe SSD、Windows 11）里，打开一个 10 万个文件的文件夹，后台运行状态 101 ms，冷启动 237 ms，Windows 文件资源管理器需 1.15 s；复制 10,000 个小文件 1.0 s（资源管理器 17.0 s）；把 20,000 个文件移入回收站 0.02 s（资源管理器引擎 2.3 s）；解压一个含 10,000 个文件的 ZIP 3.2 s（资源管理器 26.2 s）。

![官方速度对比图：rustyfiles 与资源管理器、Arke、Files、Sigma 打开文件夹与文件操作的耗时](/GitBoy/images/rustyfiles-file-manager-review/06-speed-comparison.jpg)

复测入口做进了应用：设置 › Speed test 可在自己电脑上重跑。README 还给出一项持续变化场景的数据——每秒约 1,000 个文件被后台重命名时，界面线程每帧耗时中位数 2.1 ms，列表会跟着更新。

### 2. 标签页、双栏与五种视图

支持可拖出成新窗口的标签页、固定标签、把当前窗口的标签页布局存成命名会话；双栏模式（`Ctrl+Shift+D`）下两栏可直接比较并以颜色标注差异（`Shift+F2`），还有「选中不同项」一键勾选要复制的文件。视图有详细信息、网格、列表、分栏、照片等，可多列排序、分组、预览窗格、颜色标签、Shelf 暂存托盘、网络共享、FTP / SFTP、库与虚拟文件夹。

![深色主题下的网格视图与右侧预览窗格：选中图片即显示分辨率、体积、路径与哈希按钮](/GitBoy/images/rustyfiles-file-manager-review/02-grid-view-preview.jpg)

文件操作有撤销 / 重做（覆盖重命名、复制、移动、删除到回收站、扁平化文件夹），支持批量重命名、按需计算文件夹大小、磁盘占用树图、按内容找重复文件；主界面还带 Git 状态列，设备页面会列出手机等通过 USB 或 Phone Link 连接的内容。

### 3. 压缩包当文件夹用，右键直接转格式

ZIP、7z、RAR、tar 系列和 ISO 可以直接像文件夹一样打开浏览，加密压缩包也一样；ZIP、7z、tar 内部支持新增、删除、重命名，也能新建 ZIP、7z、tar.zst。RAR 由同一作者自研的纯 Rust 引擎 rarchive 解码：README 给出的 1.3 GB、32 MB 字典、195 个文件的 RAR，UnRAR 用 2.79 s，rarchive 用 0.28 s。

![浅色主题的详细信息视图：标签页、固定文件夹、按需显示的文件夹大小列](/GitBoy/images/rustyfiles-file-manager-review/03-light-details-view.jpg)

右键 › Convert 还能就地转换：图片（JPEG、PNG、WebP、AVIF、GIF、ICO、JPEG XL、SVG 与相机 RAW 作输入）、音频（MP3、AAC、FLAC、WAV、AIFF、OGG、Opus 作输入）、视频（转 MP4、仅取声音、动图 GIF、取单帧图片）、文档（Markdown、HTML、纯文本转 PDF / DOCX，多图合成一个 PDF，PDF 页转图片）、表格（CSV、TSV、XLSX、ODS、JSON、HTML、Markdown 互转）以及压缩包（转 ZIP、7z、tar.zst）。终端里也可执行 `rustyfiles convert <文件> --to <格式>`，中键点文件会弹出一圈可转换格式。

### 4. 空格预览 DirectLook 与即时搜索

选中文件按空格（`Space`）呼出 DirectLook：视频、音频用独立播放器播放，图片、文本与代码、压缩包内容都能直接看，其余文件显示详情卡；方向键可在预览打开时继续切文件，选两个文件按空格还能并排比较。它作为独立程序运行，可在设置里让它同时作用于资源管理器和桌面。

搜索方面，rustyfiles 为本机分区维护文件名索引，搜索在六个后台优先级线程上运行。README 公布在含 360 万文件与文件夹的目录中搜「rapor」用时 0.38 s（文件资源管理器 1.8 s），搜 `*.dll` 7.8 s（`dir /s /b` 53 s、PowerShell 递归 105 s）。另有 `Alt+Space` 快速搜索，可同时找应用、文件、文件夹、浏览器书签与 Windows 设置页。

### 5. 附加件：Ferry 局域网传文件、HyperDownload 与 HyperTask

Ferry 走端到端的 QUIC + TLS 1.3 加密传输，不经过服务器也不需要账号。两台设备显示同一个六位数字码完成配对，可见范围可选「仅已配对设备」或「所有人 10 分钟」等；断点续传，接收文件先校验再落名，标记为下载文件以便 SmartScreen 在运行前提醒。它默认关闭，需在设置 › Ferry 打开，首次使用 Windows 防火墙可能询问，放行专用网络即可；macOS 版说同一套协议。

![Ferry 设置示意图：显示附近设备、实测与预估速度、接收确认通知（官方示意图，设备名为虚构）](/GitBoy/images/rustyfiles-file-manager-review/04-ferry-nearby-transfer.jpg)

设置 › Add-ons 里还有可单独安装的官方附加件：HyperDownload 下载管理器（多连接、暂停续传、种子与磁链、下载中的视频可在 DirectLook 提前播放）、HyperTask 任务管理器、inalterm GPU 终端，所有附加件均为 MIT 开源、校验 SHA-256 后下载、可随时移除。实验性功能还有 HyperGlass 玻璃背景、Dock 加桌面（见下图）以及不启动资源管理器的 shell 模式，这些默认关闭，可随时切回。

![实验性功能示意：rustyfiles 的 Dock、开始面板、HyperSearch 与通知中心（由三张桌面截图拼成）](/GitBoy/images/rustyfiles-file-manager-review/05-dock-desktop-shell.jpg)

## 二、适合哪些使用场景？

- **经常面对大文件夹：** 下载目录、缓存目录、素材库动辄几万个文件，希望点开不等、搜索秒出。
- **习惯用 Win+E：** 把默认文件管理器换成 rustyfiles 后，文件夹、`Win+E`、此电脑、回收站都由它接管，还能选是否接管其他应用的打开 / 保存对话框。
- **硬盘总是满：** 用磁盘占用树图找大文件、按内容找重复文件，一键移入回收站。
- **每天收压缩包又不想解压：** 压缩包当文件夹看，改完再存回去，加密包也支持。
- **偶尔要转换格式：** 图片、音频、文档、表格就地转换，不必再开别的软件。
- **多台电脑之间搬文件：** Ferry 在局域网里像 AirDrop 一样点对点直传，不经过云端。
- **Mac 用户想找更快的 Finder 替代：** macOS 版已进入 beta，用 AppKit 与 Liquid Glass 原生绘制。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可证，代码全部公开可查；无账号、无广告，README 写明不向任何地方发送数据。
2. 性能是核心卖点：官方给出可复现的基准（应用内自带 Speed test），打开文件夹、复制、回收站、RAR 解码、搜索、预览都有具体数字。
3. 功能密度高：标签页、双栏、压缩包浏览编辑、格式转换、空格预览、磁盘分析、重复文件、批量重命名、FTP / SFTP 都收在同一个界面里。
4. 平台覆盖在扩展：Windows 11 x64 / ARM64 已正式支持，macOS 26 版（Apple silicon 与 Intel）随 v1.2.2 提供 DMG 并已签名公证，Linux 版本正在 main 分支推进。
5. 开发活跃：仓库 2026-11-07 创建，40 天内迭代到 v1.2.2 稳定版与 v1.3.0-beta.2（2026-12-16）；截至 2026-12-17 有 13,271 颗星，作者称每次变更前会跑超过 4,000 项自动化测试。
6. 界面语言跟随系统，共 49 种，可覆盖中文使用者的日常阅读。

**需要留意**

1. 版本状态：v1.3.0-beta.2 是预发布版（少部分新文本尚未翻译），默认通道是 v1.2.2；Windows 版要求 Windows 11（Windows 10 未测试）。
2. 安装包尚未代码签名：首次运行可能出现「Windows 已保护你的电脑」，需要「更多信息 → 仍要运行」；README 提到 Microsoft Defender 等可能把安装器的启动程序误报为木马（跟踪 issue #1200），官方正在等待 SignPath Foundation 的签名证书。
3. 认准官方渠道：README 明确只从 GitHub Releases、rustyfiles.com、winget、Scoop、Homebrew 或 SourceForge 下载，并说明仿冒站 rustyfiles.org 分发过带隐藏加密货币挖矿程序的拷贝（#1204）。GitHub Releases 页面标注每个文件的 SHA-256，发布说明末尾附 VirusTotal 扫描报告。
4. macOS 版目前是 beta：Dock、桌面、DirectLook、HyperSearch 等功能仍只在 Windows 提供，macOS 需要 26（Tahoe）及以上。
5. 界面语言除土耳其语与英语外，其余从 Files 社区用词起步、之后为机器翻译，中文措辞可能带机翻痕迹；可在 `crates/rf-app/locales/` 提交修正。
6. 实验性功能（HyperGlass 背景、Dock / 桌面 / shell 模式、HyperMouse 等）默认关闭、按早期版本提供；启用 shell 模式前先了解其保护机制，关闭或卸载后会还原资源管理器。
7. 性能数字来自作者在单台机器上的测量，换机器会有差异，官方建议用内置 Speed test 复测。
8. 主要开发者为一人，README 坦承相当部分代码由 AI 编程工具编写、由人做取舍与实测；介意的人可以先看仓库公开的 4,000 多项测试与 issue 记录。

## 四、安装方式

### Windows

1. 打开 [Releases](https://github.com/gelenmedya/rustyfiles/releases)，下载 `rustyfiles-win-Setup.exe`（v1.2.2 约 63 MB；ARM64 选 `rustyfiles-win-arm64-Setup.exe`，约 59 MB）；也有便携版 `rustyfiles-win-Portable.zip`（约 54 MB）。
2. 双击安装。若出现 SmartScreen 提示，点「更多信息 → 仍要运行」；不需要管理员密码，装完自动打开，之后在后台静默更新。
3. 想让它接管资源管理器：设置 › Advanced › Set as default file manager（可随时关闭）。配置存放在 `%APPDATA%\rustyfiles\settings.toml`。

```powershell
# Scoop 安装
scoop bucket add rustyfiles https://github.com/gelenmedya/scoop-rustyfiles
scoop install rustyfiles/rustyfiles
```

### macOS（beta，需 macOS 26 Tahoe）

1. 从 Releases 下载 `rustyfiles-mac.dmg`（v1.2.2 约 19.6 MB；Apple 芯片选 `rustyfiles-mac-arm64.dmg`），打开后把 rustyfiles 拖进「应用程序」。README 写明 macOS 版已由 Apple 签名并公证。
2. 或者用 Homebrew：

```bash
brew install --cask gelenmedya/rustyfiles/rustyfiles
```

### 从源码编译（Windows）

需要 Rust 1.95 以上，以及 Visual Studio Build Tools 的「使用 C++ 的桌面开发」工作负载：

```powershell
git clone https://github.com/gelenmedya/rustyfiles
cd rustyfiles
.\scripts\install.ps1            # 编译并安装到当前用户
.\scripts\install.ps1 -Default   # 同时设为默认文件管理器
```

### 常用快捷键

```text
Ctrl+T / Ctrl+W / Ctrl+Shift+T   新建标签 / 关闭标签 / 重开已关标签
Ctrl+L 或 Alt+D                   地址栏
Ctrl+F                            搜索（回车再搜子目录）
Ctrl+Shift+P 或 F1                命令面板
Ctrl+Shift+D，F6                  双栏，切换左右栏
Shift+F5 / Shift+F6               复制 / 移动到另一栏
Shift+F2                          比较两栏文件夹
Space                             DirectLook 预览
F2                                重命名（多选则批量重命名）
Ctrl+Z / Ctrl+Y                   撤销 / 重做
Ctrl+H                            显示隐藏项目
```

地址栏也能像资源管理器那样输入 `cmd`、`powershell`、`wt`、`code .` 回车运行，所有快捷键都能在设置 › Actions 里改。

官方项目地址：[github.com/gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)

## 五、综合评价

文件管理器是那种用起来没感觉、卡一次就想换的软件。rustyfiles 的选择是把力气花在最容易被看见的地方：把磁盘操作全部移出界面线程，十万文件的文件夹也能约 0.1 秒打开；自研复制引擎和 rarchive 解压引擎，复制小文件、删文件、读 RAR 的速度都在官方图里摆出了倍数；标签页、双栏、压缩包当文件夹、空格预览、就地转换、局域网 Ferry 传文件一应俱全，界面支持 49 种语言。

它的边界也很清楚：Windows 安装包还没签名，可能触发杀毒软件误报，官方目前靠 VirusTotal 报告和文件 SHA-256 让读者自行核验；macOS 版是 beta，Dock、桌面、shell 模式和附加件还挂着实验标签。对在意开源、免账号、免费的人来说，这些都能自己验证，也能等。

综合来看，值得先把它装进电脑用一周：Windows 用户可以直接替换日常打开文件夹的入口，Mac 用户可以用 beta 版做对照，不必急着卸载系统自带程序；用不惯再关掉默认设定即可，卸载会把改过的设置还原。

**一句话评价：** rustyfiles 是一款扎实又野心不小的开源文件管理器——用 Rust 重写了资源管理器最常被吐槽的慢，还顺手把压缩、转换、预览和局域网传输收进同一个窗口。

---

*资料来源：*

- [rustyfiles 官方 GitHub 仓库](https://github.com/gelenmedya/rustyfiles)
- [rustyfiles README（完整功能与性能测试方法）](https://github.com/gelenmedya/rustyfiles/blob/main/README.md)
- [rustyfiles Releases 与版本发布说明](https://github.com/gelenmedya/rustyfiles/releases)
- [rustyfiles 许可证（MIT）](https://github.com/gelenmedya/rustyfiles/blob/main/LICENSE)
- [rustyfiles 官网](https://rustyfiles.com)
- [Defender 误报问题跟踪（issue #1200）](https://github.com/gelenmedya/rustyfiles/issues/1200)
