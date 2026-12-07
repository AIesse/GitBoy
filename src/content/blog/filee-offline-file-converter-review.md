---
title: "Filee：按住 Ctrl 拖一下文件，255 种格式在本地转完"
description: "Filee 是 MIT 许可的开源文件转换器，用拖放到格式圆环完成转换，不上传、不装 Office，覆盖图片、文档、音视频与压缩包等 18 大类格式。"
pubDate: 2026-12-07T09:42:43+08:00
tags: [开源软件, 效率工具, 工具]
---

![Filee：按住 Ctrl 拖动文件，光标处弹出格式圆环](/GitBoy/images/filee-offline-file-converter-review/01-filee-donut.jpg)

iPhone 拍的照片到了 Windows 上是一堆 HEIC，双击打不开；同事发来的 Word 只想转成 PDF，却要先买一套 Office；会议录屏要压成 GIF 发群里，又得满网络找在线转换站，上传进度条走到一半还得担心文件被别人存走。这些事单件都不难，难的是天天都有，而且每遇到一次就要重新找一次工具。

**Filee** 是一款免费开源的文件格式转换器，走的是「手势优先」的路子：在文件管理器里选中文件，按住 Ctrl（macOS 上是 Option）拖动，光标处会弹出一个格式圆环，把文件扔到想要的格式上，转换就在本机完成，结果落在原文件旁边。官方给出的口径是 18 大类共 255 种格式，其中 147 种装好即用，剩下的靠按需下载的可选引擎；全程不上传、不注册、不联网也能用。

> 本文依据 Filee 官方 GitHub 仓库（README 中英版本、docs/ENGINES.md、docs/ARCHITECTURE.md）、官网 filee.sh 中文页与 Releases 信息整理，属于资料型使用评价，并未在 Windows、Linux、macOS 三种系统上逐项实机跑完全部转换组合。功能数量、引擎清单与安装要求以官方仓库和官网为准；文中标出的口径差异也一并保留。

## 一、核心功能

### 1. 光标旁的格式圆环：一个手势替代「打开软件→选文件→选格式」

Filee 没有把「打开程序窗口」当作主路径。选中文件后按住 Ctrl 拖动，圆环就在指针位置展开，中间显示「1 个 JPG / Esc 关闭」，外圈只列对当前文件有意义的格式——拖一张 JPG 进去，你看到的是 PNG、WEBP、AVIF、PDF、ICO 这类目标，而不是几百个用不上的选项。

圆环还有背面。按 Tab 或滚动鼠标滚轮可以翻过去，那一面放的是工具而不是格式：裁剪、旋转、翻转、灰度、去除背景、多张图合并成一个 PDF、多个文件打包成一个 ZIP。把照片放到「裁剪」上，会逐张打开取景框，在图片上按 A 还能调出比例转盘（1:1、4:3、3:2、16:9 或原始比例），点「裁剪并保存」才算落盘。

![Filee 主页：拖放区与最近的转换记录](/GitBoy/images/filee-offline-file-converter-review/02-home.jpg)

一个容易被低估的细节是：可以直接从浏览器里把图片或文件链接拖出来。Filee 会替你下载、在圆环上显示速度和进度，然后把原图和转换后的文件一起放进「下载」文件夹。按官方说明，链接下载不会带上浏览器的登录状态，这一点对需要区分「我登录着」和「工具替我抓」的场景很实用。

![官方演示帧：把「旅行.jpg」拖到圆环的 PNG 上，松手即开始转换](/GitBoy/images/filee-offline-file-converter-review/05-drag-demo.jpg)

### 2. 引擎分层：147 种格式开箱即用，其余按需下载

Filee 的做法不是把所有转换器一股脑塞进安装包。它把转换能力拆成两层：

一层是内置的。ImageMagick（Magick.NET）、PDFsharp、PDFium、Svg.Skia、ACadSharp、Markdig、SharpGLTF 这些库直接编进主程序，图片互转、图片转 PDF、PDF 合并拆分与压缩、PDF 转图片、SVG 转 PDF 与 DXF、DWG 转 PDF、字体格式互转、JSON/YAML/TOML/XML 互转、3D 模型互转都在这一层完成；压缩包用了随安装包附带的 7-Zip 组件（约 2.5 MB）。

另一层是可选的，装在 Filee 自己的目录里，可以随时删除：FFmpeg（约 100 MB，负责全部视频音频）、LibreOffice（约 420 MB，负责 DOC、PPT、ODT、RTF 等旧格式）、Pandoc（约 42 MB，负责 LaTeX、Org、AsciiDoc 这类标记语言）、Ghostscript（约 20 MB，负责 EPS/PS 与部分 PDF/A）、Calibre（约 216 MB，负责少见电子书格式）。docs/ENGINES.md 里还列了 Tesseract（OCR，约 50 MB，语言包另算）、Whisper（语音转字幕）、ExifTool（元数据读写）、WeasyPrint（HTML 转 PDF，目前仅 Windows）。

这套分层的好处很直接：只转图片和 PDF 的人，装完就够用；要处理视频的人再补一个 FFmpeg。而且如果电脑上已经有 FFmpeg、calibre、Pandoc、Ghostscript，Filee 会直接在 PATH、Scoop 或 Program Files 里找出来用，不再重复下载，也可以在「设置 → 引擎 → 使用我的程序」里手动指定。

### 3. 不装 Office 也能转 Word、Excel、PowerPoint

这是 Filee 最有辨识度的一块。DOCX、XLSX、PPTX 转 PDF 走的是内置读写器加 rhwp 渲染，不调用 Microsoft Office，装了 Office 也不会去用；韩文 HWP/HWPX 同样不依赖 Hancom Office，HWP 与 HWPX 之间还能互相转。对国内用户更实际的一点是，OFD 格式（电子发票、公文）也在可读清单里。

不过这条路有一个明确的边界，官方文档写得很清楚：rhwp 渲染时逐个字符从左往右绘制，不做 OpenType 字形整形。所以含阿拉伯文、希伯来文、印度系文字、泰文这类需要整形的文本，Filee 会改走可选的 LibreOffice；没装 LibreOffice 时会转换失败并提示原因，而不是生成一份字形错乱的 PDF。中文、日文、韩文的常规排版不在此列——这是官方对复杂文字的处理策略，不是所有语言都会遇到。

![Filee 环形工具栏：每个类别一个圆环，格式可拖放排序](/GitBoy/images/filee-offline-file-converter-review/03-donut-editor.jpg)

### 4. 批量、预设与预设广场

圆环里的每一格都可以是一个预设，而预设能改的东西比想象中多：缩放尺寸、旋转翻转、DPI、灰度、保留或剥离 EXIF、透明背景色、去除背景、描摹成 SVG、TIFF 压缩、ICO 尺寸、PDF 合并/拆分/页码范围/压缩/拼长图、720p 与 HEVC/AV1、硬件编码、提取视频帧、MP3 码率、输出目录与文件名规则。

批量转换时，选中多少个文件都能一次拖过去：并行执行，单个文件失败不影响其余文件，也可以把所有结果合并成一个 PDF 或一个 ZIP。2.5 版新增的「预设广场」把别人调好的参数搬到应用里——先在广场里看清这个预设会对文件做什么，再一键安装；自己调好的也能导出成 preset.json 提交。

同一个版本还加了两个小功能：预设可以在转换完成后把原文件移进回收站（不是删除，随时能恢复），以及 Windows on Arm 的原生支持。

![Filee 预设编辑器：质量、DPI、元数据与输出选项](/GitBoy/images/filee-offline-file-converter-review/04-presets.jpg)

### 5. 命令行与自动转换文件夹

装 Windows 版时勾选一下，`filee` 命令就会进 PATH。它复用应用里的同一套引擎和预设：

```
filee convert photo.heic --to jpg
filee convert *.png --to webp --quality 80 -o converted
filee watch D:\Inbox --to pdf --move-originals
```

`filee watch` 盯住一个目录，往里丢文件就自动转，还能把原文件挪走，等于把文件夹变成收件箱。对脚本和计划任务更友好的是，命令支持 JSON 输出和退出码，方便判断成败。Linux 上还有 Yazi 文件管理器的集成。

## 二、适合哪些使用场景？

- **iPhone/相机照片要进 Windows 或旧版软件**：HEIC、HEIF、相机 RAW（CR2、CR3、NEF、ARW、DNG）转 JPG/PNG/TIFF，不用先找在线转换站。
- **日常办公文档互转**：Word 转 PDF、PDF 转 Word/Excel（表格按线条分到不同工作表）、PPT 转 PDF 或逐页图片，电脑上没有 Office 也能做。
- **国内电子发票与公文**：OFD 读取后转 PDF 或图片，省掉专用阅读器。
- **视频、音频的轻量加工**：MOV 转 MP4、MP4 抽 MP3、截一段转 GIF、导出某一帧当封面、把字幕从 SRT 转成 ASS。
- **群里要发的一堆截图**：多张图合并成一个 PDF，或打包成一个 ZIP，一次拖完。
- **需要保密的文件**：合同、病历、身份证照片这类不该上传的东西，本地转换是唯一稳妥的做法。
- **固定流程的重复劳动**：设好预设，往「自动转换文件夹」里一丢就走，适合扫描件、下载目录。

## 三、优点与注意事项

**优点**

- 交互设计是真正的差异点：格式圆环贴在光标上，转换这件事从「打开一个软件」变成「一个拖放动作」，日常用起来比功能更全的工具更省事。
- 完全本地、开源、免费：MIT 许可，无广告、无水印、无账号、无试用期，也不限制文件数量和大小；隐私说明写明只收更新检查与引擎下载的网络请求，不做使用统计。
- 格式覆盖面在同体量工具里很宽：18 大类、255 种格式，从 HEIC、PSD、XCF、RAW 到 DWG、Gerber、G-code、Shapefile 都进了清单，冷门格式不是靠在线服务兜底。
- 引擎按需下载，主程序不必背上几百 MB 的 LibreOffice；机器上已有的引擎还能被复用。
- 覆盖三个桌面系统，Windows 正式版带代码签名（Certum 开源开发者证书；2.0.0 及更早的版本未签名），上架了 Microsoft Store，也能用 WinGet 装。
- 命令行与文件夹监听把「手动转」升级成「自动转」，这一点是很多图形化转换工具缺的。

**注意事项**

- 平台成熟度不一致：Windows 10/11（x64、ARM64）与 Linux（Ubuntu 22.04 以上，x64、ARM64）是正式版，macOS 13 及以上仍是预览版，且未做 Apple 公证，首次启动需要到「隐私与安全性」里点「仍要打开」放行。
- Linux 上的拖动手势需要 X11 会话；Wayland 下请用拖放区或文件管理器右键菜单，KDE Plasma 的 Wayland 拖拽被标为实验功能。
- Windows 安装需要一次管理员权限（装到 Program Files）；不想给权限可以用便携版 ZIP，解压即用。长期没更新的 Windows 10 且处理器支持 CET 的机器可能启动即退出，官方给的方案是打系统补丁，或只对 Filee 关闭 UserShadowStack。
- 格式数量口径不统一：官网格式页与概览写 18 大类共 255 种、内置 147 种，仓库 README 写 270 种，GitHub 仓库简介写 263 种。以官网格式目录为准确认具体某个格式是否支持更稳妥。
- 可选引擎要额外占磁盘：LibreOffice 解压后约 1.3 GB、Calibre 约 660 MB、FFmpeg 约 272 MB（均为官方文档给出的数字），装在系统盘紧张的小容量机器上要留意。
- 仓库本身很年轻：2026-09-29 建仓，两个月冲到三万多星，版本迭代快（当前 2.5.0 发布于 2026-11-16），接口与预设格式在版本间仍可能调整。
- 界面截图取自仓库 docs/media，截图内显示的版本是 2.3.0，功能位置与 2.5.0 一致，但具体菜单项以你安装的版本为准。

## 四、安装方式

### Windows 10/11（x64 与 ARM64）

到 Releases 下载 `Filee-2.5.0-win-Setup.exe` 直接安装，或解压 `win-Portable.zip` 后双击 `Filee.exe` 免安装使用。ARM 机器（设置 → 系统 → 系统信息里显示「基于 ARM 的处理器」）请选 `win-arm64` 版本，原生运行而不是走 x64 仿真。也可以用 WinGet 或 Microsoft Store：

```powershell
winget install KnifeLemon.Filee
```

安装程序是 Filee 自己的，界面语言跟随系统即可，安装时可以顺便添加资源管理器右键菜单、开机启动、`filee` 命令和可选引擎。静默部署沿用 Inno Setup 的参数：

```powershell
Filee-2.5.0-win-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES
```

### macOS 13 及以上（预览版）

解压 `osx-arm64` 或 `osx-x64` 包后运行 `./install.sh`（`filee` 命令由它添加），或打开 `.dmg` 把 Filee 拖进「应用程序」。首次启动被系统拦下时，到「系统设置 → 隐私与安全性」点「仍要打开」。

### Linux（Ubuntu 22.04 以上，x64 与 ARM64）

解压后运行安装脚本，不需要 root，但需要 Python 3：

```bash
tar -xzf Filee-2.5.0-linux-x64.tar.gz
cd Filee-2.5.0-linux-x64
./install.sh
```

### 从源码构建（可选）

需要 .NET 10 SDK，Windows、macOS、Linux 都能编：

```bash
git clone https://github.com/KnifeLemon/Filee.git
cd Filee
dotnet run --project src/Filee.App
dotnet test
```

## 五、综合评价

文件转换是个被在线网站做烂了的品类，多数产品的思路是「你上传，我转完，你下载」，代价是隐私、文件大小限制和网速。Filee 换了个方向：把转换器做成一个贴在手边的系统级工具，圆环出现在光标上，格式只显示用得上的那几个，转完的文件就躺在原文件旁边。这个交互层面的改动，比再堆二十种格式更能决定它会不会被天天用。

工程上也看得出取舍。内置引擎承担高频格式，重引擎按需下载、可删可换，还优先复用系统里已有的 FFmpeg 和 Pandoc；Word、Excel、PPT 转 PDF 绕开了 Office 授权，代价是复杂文字需要 LibreOffice 补位——这条边界它写在文档里，而不是等你转出错版才发现。

需要留意的是成熟度不均：Windows 这是主战场，Linux 正式但拖拽依赖 X11，macOS 还在预览阶段、未公证。如果你的日常在 Windows，Filee 基本可以替代掉收藏夹里那几个在线转换站；如果你主要在 Mac 上，把它当预览版试用更合适。

**一句话评价：** 一个把「转换格式」压缩成一个拖放动作的免费开源工具，255 种格式本地处理、不装 Office 不上传，Windows 上已经够日常用，macOS 还在预览期。

---

*资料来源：*

- [Filee 官方 GitHub 仓库](https://github.com/KnifeLemon/Filee)
- [Filee 官网中文页](https://filee.sh/zh-cn/)
- [Filee 官方 Releases（v2.5.0）](https://github.com/KnifeLemon/Filee/releases)
- [Filee 格式目录（18 大类 255 种）](https://filee.sh/zh-cn/formats/)
- [Filee 转换引擎说明 docs/ENGINES.md](https://github.com/KnifeLemon/Filee/blob/main/docs/ENGINES.md)
- [Filee 命令行指南](https://filee.sh/zh-cn/cli/)
- [Filee MIT 许可证](https://github.com/KnifeLemon/Filee/blob/main/LICENSE)
