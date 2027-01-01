---
title: "QuickLook：给 Windows 装上「空格预览」，图片、视频、PDF 和文档不打开就能看"
description: "QuickLook 是免费开源的 Windows 文件快速预览工具，选中文件按空格即可查看图片、视频、音频、PDF、文档、压缩包、代码和 3D 模型，支持插件扩展。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2027-01-01T08:21:11+08:00
tags: [开源软件, 效率工具, 工具]
---

![QuickLook 的预览窗口：文件夹、文档、压缩包、图片与 3D 模型都能直接按空格查看](/GitBoy/images/quicklook-windows-space-preview-review/01-hero.jpg)

在 Windows 里想看一个文件是什么内容，通常要先双击它，等对应软件启动、加载完，看一眼再关掉。为了确认下载目录里的压缩包装了什么、一张图片是不是要找的那张、一个 PDF 里写了什么，常常要反复打开和关闭好几个程序。macOS 用户熟悉的做法是选中文件按一下空格直接预览，而 Windows 一直没有系统自带的同类功能。

**QuickLook** 是一款免费开源的 Windows 文件快速预览工具，要做的就是补上这个缺口：在资源管理器里选中文件按一下空格，就会弹出预览窗口直接显示内容；再按一下空格或 Esc 即可关闭，不用启动对应的阅读或编辑软件。

> 本文依据 QuickLook 官方 GitHub 仓库、Wiki、CHANGELOG、OPTIONS.md、隐私政策与官网公开资料整理，属于资料型评价，并未在本地逐项实测。功能、版本与系统要求以官方仓库和文档为准。

## 一、核心功能

### 1. 按一下空格，选中什么预览什么

安装后 QuickLook 常驻系统托盘。在资源管理器或桌面选中文件按空格（Space），预览窗口就会弹出并按内容自动适配大小；再按空格或 Esc 关闭，按 Enter 用默认程序打开文件。上下左右方向键可以在当前文件夹里切换文件，README 特别提示：即使预览窗口没有焦点，方向键依然可用。

预览窗口顶部有一排工具按钮，可以置顶窗口、用默认程序打开、进入全屏与关闭；README 还提到，可以直接从预览窗口把文件拖到其他程序里。OPTIONS.md 说明了一个很顺手的设计：按住空格超过约 750 毫秒再松开，预览窗口会自动关闭，短按则保持打开（对应配置项 AutoCloseHolding，默认开启）。4.6.0 起还加入了 F5 重新加载。

![QuickLook 预览一张 6720×4480 的大图：窗口顶部显示分辨率与文件名，滚轮可缩放](/GitBoy/images/quicklook-windows-space-preview-review/02-image-preview.jpg)

### 2. 内置格式：图片、影音、PDF、压缩包、代码与 3D 模型

官方 README 的口径是「100+ 格式」，官网首页写的是「300+ 格式」。仓库的 QuickLook.Plugin 目录下内置了 26 个插件，覆盖面大致如下：

- **图片与设计稿：** 图片查看器支持 JPEG、PNG、GIF、WebP 等常见格式与动图；4.6.0 加入了无扩展名图片的魔数识别，并新增 Excalidraw、draw.io、Graphviz、PlantUML、Clip Studio Paint 等文件的支持。
- **音频与视频：** 内置的 VideoViewer 通过 MediaInfo 判断文件是否含有音频或视频流，常见视频和音频都能在预览窗口里直接播放，4.6.0 增加了硬件解码与软件解码的切换开关。
- **PDF：** 内置 PDF 查看器基于 PDFium 渲染，带目录侧栏与密码输入框，支持 Ctrl+滚轮缩放文本。
- **Office 文档：** 内置 OfficeViewer 调用系统已注册的预览处理器（通常随 Microsoft Office 安装）；电脑没装 Office 的场景，需要另装社区版 OfficeViewer 插件。
- **文本与代码：** TextViewer 带语法高亮、行号与自动换行；MarkdownViewer 支持目录与 frontmatter，4.6.0 新增 Mermaid 面板，并扩展到 AsciiDoc、Jupyter Notebook（.ipynb）、reStructuredText；CSV 查看器在 4.6.0 加入搜索面板与彩虹高亮。
- **压缩包与其他归档：** ArchiveViewer 可预览 ZIP、RAR、7Z、TAR 等压缩包的内容列表与体积信息，另有 TorrentViewer 读取 .torrent 文件。
- **安装包与可执行文件：** AppViewer 能显示 APK、EXE、MSI、NuGet 包的基本信息；另有 PEViewer、ELFViewer、CertViewer、BinaryViewer（十六进制）以及 4.6.0 新增的 DbViewer（SQLite、LiteDB 数据库）。
- **其他：** 字体（TTF、OTF、WOFF，4.6.0 加入 WOFF2 图标字体与图标字体预览模式）、3D 模型（OBJ、STL、FBX 等，由 HelixViewer 渲染）、CHM 帮助文件（4.6.0 起内置）、Outlook MSG 邮件与 HTML 文件。

![QuickLook 的 PDF 预览：左侧显示目录缩略图，顶部有页码、缩放与搜索等工具](/GitBoy/images/quicklook-windows-space-preview-review/03-pdf-preview.jpg)

![音频文件也能在预览窗口里直接播放](/GitBoy/images/quicklook-windows-space-preview-review/04-audio-preview.jpg)

![压缩包预览：直接列出压缩包内的文件夹与文件，底部显示压缩前后的大小](/GitBoy/images/quicklook-windows-space-preview-review/05-archive-preview.jpg)

![3D 模型预览：OBJ 等模型可以旋转、平移查看](/GitBoy/images/quicklook-windows-space-preview-review/06-model-3d.jpg)

### 3. 插件生态：Wiki 收录 63 个插件，按需补齐格式

README 提到 60+ 社区插件，Wiki 的插件列表目前列出 63 个（2027-01-01 查看），方向包括 Office、PDF、CAD、电子书、地图轨迹、EXIF、音频波形等：

- **OfficeViewer**（社区仓库 QL-Win/QuickLook.Plugin.OfficeViewer，MIT，最新第 6 版发布于 2025-12-17）：不装 Microsoft Office 也能预览 Word、Excel、PowerPoint。
- **PdfViewer-Native**（基于 WebView2 的 PDF 预览，最新第 3 版发布于 2026-12-29）。
- **PDLViewer**（AI、PS、EPS、XPS 等）与 **CADImport**（dwg、dxf、plt、cgm）补上设计和工程文件。
- **SumatraPDFReader** 支持 EPUB、MOBI、CBZ、CBR、FB2、CHM、XPS、DjVu 等电子书与漫画格式。
- **ThreeDViewer**（glb、gltf、fbx、obj、stl、ply 等）、**BlenderViewer**（.blend）、**StepViewer**（STEP、IGES）扩展 3D 格式。
- **GpxViewer / TrailViewer**（GPX、KML 轨迹地图）、**PhotoExifPreview**（EXIF 与直方图）、**QuickEdit**（在预览里直接改 Markdown 并保存）、**SrtViewer**（字幕）、**AudioViewer**（音频波形）。
- **PluginManager**（2026-11-30）：在界面里管理已安装插件，可按插件目录批量安装、更新并按需重启，还能查看插件配置。

插件以 `.qlplugin` 文件分发，安装只要四步：从插件仓库的 Releases 下载文件；保持 QuickLook 正在运行，选中该文件按空格；在预览窗口点击 Install；重启 QuickLook 生效。卸载时先退出 QuickLook，再到数据目录删除对应插件文件夹。

![给 QuickLook 加插件：下载 .qlplugin → 空格预览 → 点 Install → 重启](/GitBoy/images/quicklook-windows-space-preview-review/07-plugin-flow.jpg)

### 4. 快捷键、设置与文件管理器集成

常用快捷键：

- 空格：打开或关闭预览；Esc：关闭；Enter：用默认程序打开文件
- ↑ / ↓、← / →：在当前文件夹切换文件（预览窗口未聚焦时也能用）
- 滚轮：缩放图片；Ctrl + 滚轮：缩放 PDF 与纯文本；Ctrl + 0：重置文本缩放
- Page Up / Page Down：滚动内容；Home / End：跳到开头或结尾
- 3D 模型：左键拖动旋转，中键拖动平移
- 4.6.0 新增：F5 重新加载，Alt+L 切换行号，Alt+Z 切换自动换行，目录快捷键可自定义（默认 Ctrl+Shift+L）

这些行为大多可以在 XML 配置文件里调整：安装版位于 `%APPDATA%\pooi.moe\QuickLook\`，便携版在程序目录的 `UserData\` 下。OPTIONS.md 列出的常用项有：

- `Topmost`（置顶）、`CloseOnLostFocus`（失去焦点即关闭，默认关，4.6.0 标注为实验性）、`ShowReload`（显示重载按钮）、`AutoReload`（文件变化时自动刷新）
- `WindowBackdrop`（可选 Auto、None、Mica、Acrylic、Acrylic10、Acrylic11、Tabbed，官方推荐 Acrylic10）与 `UseTransparency`
- `ContextMenu`：默认 False，设为 True 后会在 Windows 11 资源管理器注册 QuickLook 右键命令（仅桌面安装版；Microsoft Store 版在 AppxManifest 里自行声明，不受此开关控制；便携版跳过）
- `ExtensionAllowlist` / `ExtensionBlocklist`：按扩展名限制可预览的文件，默认阻止 `.insv`
- `DisableAutoUpdateCheck`：关闭启动时的更新检查

文件管理器方面，Wiki 的 Supported-Apps 页面列出：资源管理器与桌面开箱即用；Everything（需以服务方式安装且不以管理员身份运行）、Directory Opus、Q-Dir、Files、RX Explorer、Arke、DeskBox（4.6.0 起）、Mister Download Manager、IDM 等可以直接配合；Total Commander、XYplorer、Double Commander、yazi、fman 等需要按对应说明配置路径或安装插件。

### 5. 版本节奏与近期更新

当前最新稳定版是 **4.6.0**（2026-11-30）。往前数，稳定版依次是 4.5.0（2026-04-14）、4.4.0（2026-01-08）、4.3.0（2025-12-10）、4.0.0（2025-04-16），4.x 以来大体保持一年三到四个稳定版的节奏。

4.6.0 的更新日志共有 114 条改动：除了前面提到的 Mermaid 面板、Excalidraw、draw.io、Graphviz、PlantUML、数据库查看器、CSV 搜索、WOFF2 图标字体、F5、Alt+L、Alt+Z 之外，还包括 Per-Monitor V2 高 DPI 适配、视频硬解开关、内置 CHM 支持、新的二进制查看器等。

仓库提交仍然活跃，最近一次提交在 2026-12-31。CHANGELOG 顶部已经写好 4.6.1 的 6 条改动（修复 GIF 预览占用文件、APNG 丢帧、Markdown 的 UTF-8 乱码、CSV 只能复制单个单元格等），并写明将移除 x86（32 位）支持、只保留 64 位 Windows；截至 2027-01-01，Releases 尚未发布 4.6.1。

Releases 页面里还有两类测试构建：tag 为 `latest` 的 Nightly 包，以及面向视频色彩测试的 `issue-2121-preview.*` 预览包（2026-12-22）。README 提醒 Nightly 可能不稳定，普通用户直接选 4.6.0 正式版即可。

## 二、适合哪些使用场景？

- **办公族的文件夹整理：** 一堆 PDF、Excel、PPT 和图片混在一起，只想确认「这份是不是那份」，按空格过一遍比逐个双击快得多。
- **下载目录清理：** 压缩包、安装包（APK、EXE）、图片和视频按空格逐个看，配合方向键连续浏览，看完再决定留不留。
- **学生与资料收集：** PDF、EPUB 电子书、Markdown 笔记、课程视频按空格先看内容，再决定用哪个软件认真读。
- **设计师与开发者：** PSD、AI、SVG、CAD 图纸、JSON 与代码、字体文件、3D 模型，不打开大型软件也能快速确认内容。
- **从 Mac 转到 Windows 的人：** 把「选中按空格」这个肌肉记忆带过来，几乎不用改习惯。

## 三、优点与注意事项

**优点**

1. 免费开源：GPL-3.0 许可证，README 写明没有广告、没有跟踪、没有付费档位；隐私政策说明桌面端不收集个人信息，只通过 GitHub Releases API 与 github.com 通信。
2. 操作成本几乎为零：空格一个键完成预览，方向键切换、Enter 打开，装完就会用。
3. 格式覆盖极广：官网称 300+ 格式，图片、音视频、PDF、压缩包、代码、字体、3D 模型、安装包信息都有内置插件支持。
4. 扩展能力强：Wiki 插件列表收录 63 个插件，Office、CAD、电子书、地图轨迹等格式按需补齐，PluginManager 还能批量安装与更新。
5. 维护活跃：26,598 star、1,423 fork、约 100 位贡献者，4.6.0 一次带来 114 条改动，2026-12-31 仍有提交。
6. 细节考虑周到：可配置的毛玻璃背景与透明度、长按空格松开关闭、打开与保存对话框也能预览（安装版）。

**使用前需了解的前提**

1. 仅支持 Windows 桌面系统；4.6.0 的安装包仍为 x86（winget 清单标注 Architecture 为 x86），CHANGELOG 中尚未发布的 4.6.1 写明将移除 32 位支持、只保留 64 位 Windows。
2. 不同分发版本能力不同：Microsoft Store 与 APPX 版不支持在打开、保存文件对话框里预览；需要完整功能请选 MSI 安装包或 ZIP 版。便携 ZIP、7Z 包解压前需先手动解除锁定，否则 QuickLook 可能崩溃（官方 Wiki 说明）。
3. Office 文档预览分两条路：内置 OfficeViewer 依赖系统已注册的预览处理器（通常随 Microsoft Office 安装）；没装 Office 的电脑需另装社区 OfficeViewer 插件。
4. 插件由社区维护，作者、许可证与更新节奏各不相同，安装前以各插件仓库的发布说明为准；安装 .qlplugin 时需保持 QuickLook 正在运行。
5. 许可证为 GPL-3.0；README 说明如需商业授权可联系作者洽谈 sublicensing。
6. 更新检查默认开启（启动时访问 GitHub Releases API），可在 QuickLook.config 中把 DisableAutoUpdateCheck 设为 True 关闭。

## 四、安装方式

### Microsoft Store

README 把 Microsoft Store 列为推荐给大多数用户的方式：一键安装、自动更新、沙盒运行。商店地址是 [Microsoft Store 上的 QuickLook](https://www.microsoft.com/store/apps/9nv4bs3l1h4s)。限制是这一版本不支持在打开、保存文件对话框里预览（Store 包的右键命令由 AppxManifest 自行声明，不能用配置开关切换）。

### 安装包（MSI / EXE / 便携版）

到 Releases 页面下载 4.6.0（2026-11-30）的官方资产：

- `QuickLook-4.6.0.msi`（约 100 MB）：官方 Wiki 最推荐，包含完整功能与打开、保存对话框预览
- `QuickLook-4.6.0.exe`（约 68 MB）：可以自选安装目录，需要管理员权限
- `QuickLook-4.6.0.zip`（约 128 MB）、`QuickLook-4.6.0.7z`（约 66 MB）：便携版，解压前先解除锁定
- `QuickLook-4.6.0.appx`（约 142 MB）：与 Store 版对应的安装包

![四种获取方式对比：Store、MSI、便携版与 Nightly，差别在更新方式与对话框预览](/GitBoy/images/quicklook-windows-space-preview-review/08-distributions.jpg)

### 命令行安装

winget（清单已收录 4.6.0）：

```
winget install QL-Win.QuickLook
```

Scoop（README 给出的写法）：

```
scoop bucket add extras
scoop install quicklook
```

官方 Wiki 还提到，MSI 版本也可以通过 Chocolatey 获取。

### 预览构建

Releases 页里的 Nightly（tag `latest`）与 `issue-2121-preview.*` 属于测试包，可能不稳定，适合尝鲜；日常使用选 4.6.0 正式版。

官方项目地址：[github.com/QL-Win/QuickLook](https://github.com/QL-Win/QuickLook)

## 五、综合评价

QuickLook 解决的问题很朴素：在 Windows 上想看一眼文件内容，不该以启动一个完整软件为代价。它把「选中、按空格、看完、关掉」压缩成几个按键，再通过 26 个内置插件和 63 个社区插件，把能预览的格式铺到图片、音视频、PDF、压缩包、代码、字体、3D 模型和安装包信息。

更难得的是运营状态：GPL-3.0 开源、没有广告和内购、隐私政策写明不收集个人信息，同时 4.6.0 一次带来 114 条改动，仓库到 2026 年底仍在持续提交。对于一个 2017 年就创建的老项目，这样的更新密度说明它并没有停在「能用」的水平上。

如果你每天都要在文件夹里翻 PDF、图片、压缩包和各种文档，QuickLook 属于装完就回不去的那类小工具：不占桌面、不抢快捷键，只在你按下空格的那一刻出现。

**一句话评价：** 一个把「按空格看文件」做到位的 Windows 免费开源工具，格式够全、插件够多、更新够勤，装上之后很快会变成肌肉记忆。

---

*资料来源：*

- [QuickLook 官方 GitHub 仓库](https://github.com/QL-Win/QuickLook)
- [QuickLook 官网](https://quicklook.fluenteam.app/)
- [QuickLook 4.6.0 发布页](https://github.com/QL-Win/QuickLook/releases/tag/4.6.0)
- [QuickLook Wiki：插件列表](https://github.com/QL-Win/QuickLook/wiki/Available-Plugins)
- [QuickLook Wiki：不同发行版的区别](https://github.com/QL-Win/QuickLook/wiki/Differences-Between-Distributions)
- [QuickLook Wiki：可配合的软件（Supported-Apps）](https://github.com/QL-Win/QuickLook/wiki/Supported-Apps)
- [QuickLook OPTIONS.md 配置说明](https://github.com/QL-Win/QuickLook/blob/master/OPTIONS.md)
- [QuickLook CHANGELOG](https://github.com/QL-Win/QuickLook/blob/master/CHANGELOG.md)
- [QuickLook 隐私政策](https://github.com/QL-Win/QuickLook/blob/master/PRIVACY.md)
