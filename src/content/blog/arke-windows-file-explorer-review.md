---
title: "Arke 评测：用 Rust 写的开源 Windows 文件管理器，打开大文件夹也不卡"
description: "Arke 是用 Rust 与 GPU 渲染的开源 Windows 文件管理器（AGPL-3.0），主打大文件夹、搜索和批量文件操作不卡界面，带标签页、双栏、空格预览、压缩包当文件夹和文件内容搜索。"
pubDate: 2026-12-23T08:22:05+08:00
tags: [效率工具, 开源软件, 工具]
---

![Arke 文件管理器界面：详细信息视图、右侧预览窗格与右键菜单](/GitBoy/images/arke-windows-file-explorer-review/01-arke-hero.jpg)

每天都要打开的系统文件资源管理器，遇到大目录就转圈：下载文件夹堆到几万个文件，点开要等；复制一批小文件，进度条半天不动；想找一个只记得名字的文件，搜索框转了很久还没有结果；连着的网络共享掉线时，整个窗口跟着卡住。很多人因此去找第三方文件管理器，现在又多了一个新选择。

**Arke 是一款用 Rust 编写、基于 GPUI 界面工具包并采用 GPU 渲染的开源 Windows 文件管理器（AGPL-3.0 许可证），由 Koimsurai 开发，主打开大文件夹、搜索和批量文件操作时界面不卡顿，同时提供标签页、双栏、空格预览、压缩包当文件夹、文件内容搜索等能力。**

> 本文依据 Arke 官方 GitHub 仓库的中文 README、docs/features.md、docs/benchmarks.md、docs/system-changes.md 与 v0.14.2 发布说明（2026-12-23 读取）整理，属于资料型使用评价，未在实机上逐项测试；文中性能数字均为作者公布的测试结果，换机器会有差异。

## 一、核心功能

### 1. 不卡顿：列目录、搜索、复制都放到界面线程之外

Arke 的第一卖点是流畅。README 写明，列目录、排序、缩略图、搜索和文件操作全都不在界面线程上运行，离线的网络共享、十万个文件的文件夹，都不会让滚动、打字或切换标签页停下来。官方演示 GIF 展示的是打开一个十万文件的文件夹，一边列文件一边反向排序、打开搜索，再切到掉线的服务器，窗口始终保持可操作。

作者在 docs/benchmarks.md 里公布了测试条件：同一台电脑（Intel i9-13900、64 GB 内存、三星 990 PRO NVMe、Windows 11 build 26300，装有公司统一管理的实时杀毒软件，会拖慢每个程序），Arke 0.14 与系统文件资源管理器各自默认设置、并排对比、脚本按键计时。README 引用的关键结果：

- 复制 20,011 个文件（154 MB）到另一个文件夹：Arke 22.2 秒，资源管理器 208.1 秒；
- 把同一批文件的文件夹移进回收站：Arke 0.2 秒，资源管理器 22.0 秒；
- 永久删除（Shift+Delete）：Arke 9.1 秒，资源管理器 35.3 秒；
- 从 ZIP 解压 10,019 个文件：Arke 7.7 秒，资源管理器 120.2 秒；
- 在 Windows Search 没有索引的 C 盘位置找一个文件：Arke 3.4 秒，资源管理器 90 秒后仍没有结果；
- 打开一个 100 万文件的文件夹：Arke 2.5 秒、占用 319 MB，资源管理器 5.7 秒；
- 从零为 ReFS 磁盘（130 万个项目）建索引：Arke 10.2 秒，Everything 1.4.1 为 118 秒。

作者也说明，杀毒软件对这组对比影响很大；只装 Microsoft Defender 的家庭电脑上两者都更快、差距更小，并另给了一台 ARM 电脑（NVIDIA N1X、Windows 11 build 28000、仅 Defender）的对照表：复制 20,034 个文件 7.1 秒对 41.6 秒，移入回收站 0.1 秒对 1.5 秒，解压 ZIP 20.8 秒对 27.7 秒。这些是作者单机实测，不是第三方评测，Arke 内置了 `arke --bench index` 可以测自己电脑的索引速度。

### 2. 标签页、双栏、工作区与可自定义的界面

Arke 的骨架仍然是大家熟悉的文件管理器：左侧边栏（主页、收藏、This PC、网络、标签页），顶部路径栏和工具栏，中间文件列表，右侧可开预览窗格。在此之上加了一批现代设计：

![官方截图：同一标签页拆成左右两个窗格，各自显示列表与缩略图](/GitBoy/images/arke-windows-file-explorer-review/02-arke-split-view.jpg)

- **标签页与工作区**：标签页可以固定、命名、存成工作区，放在侧边栏、顶部或标题栏；标签可拖出成独立窗口，文件可以拖到标签上移动或复制到该文件夹。
- **拆分视图**：一个标签页分成两个窗格，共享预览栏，支持同步浏览和文件夹比较（资源管理器里找不回来的「比较」功能）；上方截图展示左列表、右缩略图的并排视图。
- **视图**：详细信息、列表、图标（最大 256 px，可 Ctrl+滚轮缩放）、分栏和照片视图；每个文件夹各自记住视图、排序、分组和列宽。
- **布局编辑器**：在窗口上直接拖动工具栏按钮和侧边栏区块，用不到的可以隐藏，也能一键重置。
- **外观与效率**：浅色、深色、深灰三种主题，可换强调色、背景色调或背景图片；界面缩放 80%–150%；`Ctrl+Shift+P` 打开命令面板，几乎所有操作都能用键盘完成，快捷键可改。

![官方截图：主题与颜色设置，可切换浅色、深色、系统并选择强调色](/GitBoy/images/arke-windows-file-explorer-review/03-arke-themes.jpg)

### 3. 空格快速预览与照片墙

选中文件按空格（Space）呼出 Quick Look：图片（含 SVG）、相机 RAW（CR2、CR3、NEF、ARW、DNG、RAF、ORF、RW2 等，不需要另装 RAW 解码器）、PDF、Word / Excel / PowerPoint、文本与代码（带语法高亮）、Markdown、压缩包和文件夹都能直接看，也能播放视频和音频；再按一次空格或 Esc 关闭。预览里的文本可以选中复制，Ctrl+滚轮能缩放文档和 PDF 页面。

![官方截图：按空格快速预览 Markdown 文件，带勾选清单和表格](/GitBoy/images/arke-windows-file-explorer-review/04-arke-quick-look.jpg)

照片视图（`Ctrl+Shift+9`）把图片按原本长宽比排成紧密的列，不裁切，上方标出月份、滚动条标出年份，适合在大量截图、相机照片里快速翻找。列表视图（`Ctrl+Shift+5`）沿用资源管理器的多列排布。缩略图方面，视频显示一帧、PDF 显示首页、EPUB 显示封面，图标视图里文件夹会显示内部图片。

![官方截图：照片视图按原本的长宽比排列图片，顶部标出月份与年份](/GitBoy/images/arke-windows-file-explorer-review/05-arke-photos.jpg)

### 4. 边打边找的搜索与本地文件名索引

按 `Ctrl+F` 进入搜索框，范围可选当前文件夹、子文件夹或整台电脑，输入时即时过滤，并支持把这些筛选条件直接打进搜索框：

```text
type:image;video        按类型筛选（folder、document、image、audio、video、archive、code、app）
ext:pdf;docx  或  *.png  按扩展名
size:>10mb              按大小（支持区间和 empty / large / huge 等档位）
dm:today  或  dm:7d      按修改日期
content:"due date"       搜索文件内容（含 PDF 与 Office 文档，限当前文件夹及子文件夹）
```

整机搜索依靠 Arke 为本地磁盘维护的文件名索引，搜索期间索引实时跟进文件的新增、删除、重命名和移动；默认会排除 AppData、ProgramData 下的临时文件、缓存与浏览器配置以及 Windows 自带存储（可在设置里逐个加回），网络驱动器自动加入（WebDAV 除外）。如果打开「设置 › 搜索 › 实时更新（后台服务）」，会安装一个小型 Windows 服务读取 NTFS 的更改日志（USN journal），Arke 关闭期间发生的改动在下次启动时也能立刻补上；不装服务时则靠文件夹监视维持索引，关闭期间的改动可能缺失。

### 5. 文件操作、压缩包与网络位置

文件复制、移动走 Windows Shell 引擎并带进度、撤销和重做；本地 SSD 之间的大量小文件会多文件并行复制，网络共享一次四个并请求 SMB 压缩，文本类文件提升明显。删除方面，本地磁盘上的大文件夹可以一步移进回收站（回收站里照常还原），任务队列和每个进行中的任务都能单独暂停，也可以勾选复制后校验或交给 TeraCopy 之类的第三方复制程序（实验性）。还有批量重命名、`Ctrl+Shift+A` 加入暂存架、`Ctrl+Z` 撤销、`Alt+Enter` 打开独立属性窗口（含 SHA-256、占用分析和解锁下载文件）。

![官方截图：Arke 自己的右键菜单，含压缩为压缩包、设为背景、加入暂存架等项，Windows 原菜单收在「More options」](/GitBoy/images/arke-windows-file-explorer-review/06-arke-context-menu.jpg)

压缩包可以直接当文件夹打开：zip、7z（含加密包）、tar（.gz / .xz / .bz2 / .zst）和 RAR 都能预览和解压，zip 还能像文件夹一样往里粘贴、拖入、剪切、改名、删除并撤销；RAR 与 xz / bzip2 / zstd 的 tar 依赖 Windows 11 自带的 libarchive。网络位置支持共享文件夹、映射盘、OneDrive 同步状态、USB 连接的手机和相机，以及实验性的 SFTP、WebDAV、FTP；服务器离线时会马上提示并显示上次内容，不会拖住界面。其他程序加到右键菜单的 Shell 扩展在独立进程里读取，某个扩展挂掉不会带崩 Arke。

## 二、适合哪些使用场景？

- **下载、素材、缓存目录动辄几万个文件**：希望点开文件夹不转圈、排序和滚动始终跟手的 Windows 用户。
- **经常批量搬运小文件**：整理照片、备份项目源码、往 U 盘或 NAS 拷数据，复制、移入回收站、解压都要跟等待赛跑。
- **只记得文件名或文件里的某句话**：用整机搜索和 `content:` 内容筛选，比翻资源管理器更快定位。
- **习惯先看再打开**：图片、RAW、PDF、Office、Markdown、代码、压缩包都按空格预览，少开一堆程序。
- **想给资源管理器换一套更顺手的界面**：标签页、双栏、工作区、布局编辑器、主题都能按自己的习惯调。
- **常连接网络共享或手机**：共享离线不卡窗口，USB 手机、相机、OneDrive 文件夹集中列出。
- **在意隐私和可控**：免费、开源、无账号、无广告、无遥测，默认不修改系统，改动项逐条可查、可还原。

## 三、优点与注意事项

**优点**

1. 免费开源，AGPL-3.0 许可证，代码公开；没有付费版，所有功能对所有人开放，也没有遥测和账号。
2. 性能有可核对的口径：docs/benchmarks.md 写明了测试机配置、计时方法、每项测试的限制条件，还单列了只装 Defender 的另一台电脑数据，并开放 `arke --bench index` 让用户自测。
3. 功能密度高：标签页、双栏、工作区、空格预览、照片视图、文件名索引与内容搜索、压缩包即文件夹、批量重命名、暂存架、网络位置和手机浏览都收在同一个窗口里。
4. 对系统克制而透明：docs/system-changes.md 逐条列出安装程序、可选搜索服务、「用 Arke 打开文件夹」会写哪些注册表项和文件、怎么还原；不要求管理员权限也能装给自己，便携副本不注册任何东西。
5. 更新勤快：仓库 2026-11-08 创建，一个多月里发布了 75 个发行版（37 个稳定版、38 个预发布版），截至 2026-12-23 有 24,080 颗星、953 个 fork，最新稳定版 v0.14.2（2026-12-22）。
6. 无障碍做得认真：所有操作都能用键盘完成、快捷键可改，界面通过 Windows UI Automation 暴露给读屏软件；作者说明已用 NVDA 和 UI Automation 工具检查过，但还没有盲人用户长期日常使用的反馈。

**注意事项**

1. 平台要求：Windows 版需要 Windows 10 1809、Windows Server 2019 或更新版本，支持 x64 与 ARM64；Linux 版目前只在 RC 通道提供预览；macOS 版完成了一轮可行性研究，尚无时间表。
2. 没有 Windows 代码签名：首次运行可能出现 SmartScreen 提示；部分杀毒软件会拦截每个新版本，更新被拦截时 Arke 会回退到原版本并提示。官方提供 SHA-256、minisig 签名和 `gh attestation verify` 校验，介意的话可以自行核对或从源码构建。
3. 认准官方渠道：README 写明只在 GitHub Releases、Scoop bucket 和 SourceForge 镜像发布，并点名 `arke-explorer.com` 与 `github.com/arke-file-explorer` 提供的文件带木马（issue #1034）；官方安装包首次启动不会要求管理员权限。
4. 安装包体积：v0.14.2 的 x64 安装版 17.14 MB、便携版 58.54 MB；ARM64 安装版 15.41 MB、便携版 48.87 MB；便携版就是单个 exe，可在设置中一键卸载。
5. 有取舍的功能边界：不替换其他程序的「打开 / 保存」对话框；不原生接管任务栏的文件资源管理器图标（需取消固定资源管理器再固定 Arke）；部分新版 Windows 上 Win+E 需要保持后台运行才能交给 Arke；桌面双击文件夹可能短暂闪一下资源管理器窗口；搜索结果目前只支持详细信息视图。
6. 后台搜索服务需要管理员批准才能安装，读的是 NTFS 更改日志和主文件表，不读文件内容；不想装可以在设置里关掉，代价是关闭期间的改动可能不在索引里。
7. 不支持内嵌插件，外部程序通过集成 API 与它协作；作者说明大约到 1.0 才会开放 Pull Request。
8. AGPL-3.0 只有在分发修改版或通过网络提供修改版服务时才有开源义务，个人和公司内部单纯使用不触发。

## 四、安装方式

### 安装版与便携版（Windows）

1. 打开 [Releases](https://github.com/Koimsurai/Arke/releases)，多数电脑选 x64：安装版 `arke-setup.exe`、便携版 `arke.exe`；ARM 设备选 ARM64 对应的 `arke-arm64-setup.exe` 或 `arke-arm64.exe`（v0.14.2 资产里同时带有版本号前缀的同名文件）。安装版会加入开始菜单和「设置 › 应用」，装给自己的账户不需要管理员批准，也可以选装给所有用户。
2. 双击运行。若出现 SmartScreen 提示，点「更多信息 → 仍要运行」；不想装就直接用便携版，放在任意文件夹即可，要移除时到 设置 › 关于与更新 › 从这台电脑卸载 Arke。
3. 想核对文件可执行：

```powershell
# 确认 exe 由该仓库的发布流程构建
gh attestation verify arke-0.14.2.exe -R Koimsurai/Arke
```

### 用 Scoop 安装（自动更新）

```powershell
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Arke 大约每小时向 GitHub 检查一次新版本，只安装用自己密钥签名的更新，可在设置里关闭。

### Linux 预览版

Linux 版随 RC 通道发布，支持 X11 和 Wayland、x86_64 和 ARM64，安装到主目录、不需要 root：

```bash
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

Linux 上升级后若「设置 › 关于」仍显示旧版本，运行 `arke --quit` 再重新打开即可（Arke 关闭窗口后默认留在后台运行）。命令行还支持 `arke --bench index` 测索引速度、`arke --restore-explorer` 还原文件夹关联、`arke.exe pack.zip` 直接进入压缩包。

## 五、综合评价

文件管理器是那种平时不觉得、卡一次就想换的软件。Arke 的思路很直接：把列目录、缩略图、搜索、复制这些磁盘工作全部搬出界面线程，用 Rust 加 GPU 渲染重写一遍，让十万个文件的文件夹、掉线的网络共享、一批两万个小文件的复制删除都不再让人干等；同时把标签页、双栏、工作区、空格预览、照片墙、内容搜索、压缩包即文件夹这些现代文件管理器该有的能力补齐，还把系统改动、性能测试方法和数据来源都摊开写在仓库文档里。

它的边界同样清楚：只面向 Windows（Linux 是预览、macOS 还没时间表），exe 没有代码签名、需要用户自己核对校验值，个别系统级接管（Win+E、任务栏图标、打开 / 保存对话框）有明确的限制和替代做法。把它当作日常主力文件管理器使用一周，不满意随时在设置里关掉相关接管或卸载还原，试错成本很低。

**一句话评价：** Arke 是一款把速度、功能和透明度同时做扎实的开源 Windows 文件管理器，很适合想给系统资源管理器换一套更快、更顺手界面的人。

---

*资料来源：*

- [Arke 官方 GitHub 仓库](https://github.com/Koimsurai/Arke)
- [Arke 中文 README（功能、下载与常见问题）](https://github.com/Koimsurai/Arke/blob/main/README.zh-CN.md)
- [Arke 功能说明 docs/features.md](https://github.com/Koimsurai/Arke/blob/main/docs/features.md)
- [Arke 性能测试方法 docs/benchmarks.md](https://github.com/Koimsurai/Arke/blob/main/docs/benchmarks.md)
- [Arke 对系统的更改说明 docs/system-changes.md](https://github.com/Koimsurai/Arke/blob/main/docs/system-changes.md)
- [Arke Releases 与发布说明](https://github.com/Koimsurai/Arke/releases)
- [Arke 许可证（AGPL-3.0）](https://github.com/Koimsurai/Arke/blob/main/LICENSE)
