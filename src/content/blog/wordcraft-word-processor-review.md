---
title: "WordCraft：纯 Rust 写的开源文字处理软件，.docx 读写、修订、目录和 PDF 导出都齐了"
description: "用纯 Rust 从零写的开源文字处理软件 WordCraft：原生界面、读写 .docx、修订批注、目录引用、邮件合并与 PDF 导出，覆盖 Windows、macOS、Linux、FreeBSD 与 Web，附功能、场景和安装方式。"
pubDate: 2026-12-22T08:14:03+08:00
tags: [开源软件, 效率工具, 工具]
---

![WordCraft 主界面：功能区、实时样式库、左侧导航窗格与《The Open Studio Handbook》示例文档](/GitBoy/images/wordcraft-word-processor-review/01-hero.jpg)

写报告、改合同、填表、交论文，绕来绕去都绕不开 .docx。可选的工具就那么几个：桌面 Office 要订阅，在线文档要联网和账号，系统自带的编辑器对 Word 样式和修订支持有限。很多人想要的东西其实很朴素——一个免费、离线、打开就能写 .docx，改完还能把修订、目录、批注原样带走，最后导出 PDF 的文字处理软件。

**WordCraft 是 ArtCraft 团队用纯 Rust 从零编写的一款开源文字处理软件**：界面走熟悉的 Ribbon 功能区加导航窗格、实时样式库的路子，直接读写 .docx，原生运行在 macOS、Windows、Linux、FreeBSD，另有一个 WebAssembly 版本可以放在浏览器里跑，还提供命令行工具和 MCP 接口给智能体调用。项目于 2026-10-07 创建，截至 2026-12-22 核对：GitHub 星标 19,563、fork 5,414，最新稳定版 v0.21.0（2026-12-09），共 44 个发行版（其中 25 个稳定版），12-17 至 12-21 连续有每日 nightly 构建；代码按 MIT 或 Apache-2.0 双许可发布，未关闭 issue 2,807 个、PR 1,608 个。

> 本文依据 WordCraft 官方 GitHub 仓库 README、ROADMAP.md、docs/gaps.md、PRIVACY.md 与官网 getartcraft.com 的资料整理，属于资料型使用评价。作者未逐项实机操作，性能数字、准备度估计与功能状态均以官方说明为准；配图取自官方仓库 docs/images，README 写明这些截图由 WordCraft 自己的界面测试工具离屏渲染，不是概念图。官方资料里口径不一致的地方（下文标注了命令数量与 Windows 32 位安装包）按原文并列写出。

## 一、核心功能

### 1. 熟悉的 Ribbon 与 .docx 读写

WordCraft 的定位是「换了引擎、不换操作习惯」：顶部标签页、分组、快捷键和实时样式库都按常见文字处理软件的方式排布——Enter 接着列表写、Tab 降级、Ctrl/⌘+B 加粗光标所在的词、F4 重复上一步、F7 拼写检查、F8 扩展选区。文件方面，README 列明它读写 .docx（OOXML），导入旧版 97-2003 .doc，导入导出 .odt、.rtf、.html、.md、.tex、.txt，还能导出带可选文字、链接和书签的 PDF；官网的概括是「打开和保存 .docx 原生格式，导入导出 .odt、.rtf、.html、.md 和 .txt，导出干净、可选文字的 PDF」。

![WordCraft 的 File 起始页：空白文档、示例手册、信件、简历和报告模板，以及最近文档列表](/GitBoy/images/wordcraft-word-processor-review/06-backstage.jpg)

起始页（File）提供空白文档与几套内置模板（示例手册、信件、简历、报告），最近文档、打印、导出和选项都在同一列，风格接近常见的办公套件。

### 2. 排版、样式与长文档

官方把「快」归功于段落布局缓存：README 与官网都写明，在 188 页的文档里打字，重新排版约 1.4 ms，页面按需渲染。排版功能覆盖了长文档常用的一整套：页边距、纸张方向与大小、分栏、分页与分节、页眉页脚（首页不同、奇偶页不同）、页码、水印、页面边框、行号、垂直对齐、首字下沉、自动断字；段落有对齐、缩进、间距、行距、制表位、边框底纹、与下段同页、孤行控制；对象有图片（缩放、裁剪、重着色、亮度对比度、透明、背景移除、图片样式、旋转）、形状、文本框，以及四周、上下、衬于文字下方、浮于文字上方的文字环绕。

表格支持网格插入、合并拆分、带底纹的表格样式、边框、跨页重复表头、行跨页拆分、排序、公式和文本与表格互转。样式系统有内置样式集、实时样式库、样式窗格，以及主题、样式集、段落间距等「设计」页功能。

![WordCraft 的 Layout 标签：三行首字下沉、被文字环绕的圆形对象、左侧行号与页面边框](/GitBoy/images/wordcraft-word-processor-review/04-layout.jpg)

![WordCraft 的 Design 标签：样式集预览、衬线主题、带细下划线的标题与淡淡的 DRAFT 水印](/GitBoy/images/wordcraft-word-processor-review/05-design.jpg)

### 3. 审阅、修订与参考资料

审阅页（Review）把修订和批注做成了常见的样子：修订模式下插入内容用洋红色标出、删除内容加删除线，批注以右侧边栏气球或窗格显示，支持接受与拒绝修改、比较文档、限制编辑；拼写和语法检查随文字语言运行（README 写明支持英语和波兰语），另有同义词、字数统计、无障碍检查与文档检查器。参考资料部分包括目录、脚注尾注、APA / MLA / Chicago / IEEE 四种格式的引用与书目、题注、图表目录、交叉引用、索引和权威表。

![WordCraft 的 Review 标签：修订标记、右侧批注气球与底栏「Track Changes: On」状态](/GitBoy/images/wordcraft-word-processor-review/02-review.jpg)

![WordCraft 的 References 标签：带点线前导符的目录，以及表格、编号列表和超链接](/GitBoy/images/wordcraft-word-processor-review/03-references.jpg)

邮件功能支持从 CSV 做邮件合并：合并字段、地址块、问候语、规则与预览，最后生成新文档，另有信封和标签。

### 4. 原生内核、离线与多平台

WordCraft 的技术路线是「不用 Electron、不用 Tauri」：桌面界面直接基于 Rust 的 egui 在 GPU 上绘制，拼写、语法和其他功能都在本地离线运行。平台覆盖 Windows（v0.21.0 提供 x64 与 ARM64）、macOS（Universal 包，签名并公证）、Linux（x86_64、aarch64、riscv64，提供 AppImage、Flatpak、deb、rpm、tar.gz 与 Arch 包）、FreeBSD 15.1+ 以及 WebAssembly 静态站。v0.21.0 的资产里，Windows x64 安装包 `.msi` 136.22 MB、macOS Universal `.dmg` 352.93 MB、Web 版压缩包 44.09 MB；该版本 Windows x64 安装包这一个文件就已累计下载 245,761 次。

界面语言方面，README 的「View」一行列出 28 种界面语言，包含简体中文、繁體中文、日本語、한국어、English、Français、Deutsch、Español、Русский、العربية 等，默认跟随系统语言。

### 5. 命令行与 MCP：同一套命令给人和给智能体

WordCraft 把每个动作都做成带编号的命令。README 写的是 422 条命令，官网首页写的是 389 条，两处口径不一致，但都强调同一套命令同时驱动功能区、快捷键、命令搜索、命令行工具、JSON 控制通道和 MCP 服务器。`wordcraft-cli` 提供 `convert`（docx、pdf、odt、rtf、html、md、tex、txt、png 互转）、`text`、`inspect`、`run --cmd` / `--script`、`validate` 等子命令，并支持 `--strict` 在「有字符画不出或有图片被丢下」时直接报错退出。MCP 服务器需要显式指定可读、可写两个根目录（`--automation-read-root` 与 `--automation-write-root`），工具包括 `list_commands`、`execute`、`batch`、`type_text`、`select_text`、`inspect_document`、`render_page`、`save_document`，还支持录制和回放宏（`tools.recordMacro`、`tools.macros`）。

## 二、适合哪些使用场景？

- **日常写文档、改合同、写报告：** 主要文件是 .docx，想要一个不订阅、不带广告、离线可用的文字处理软件。
- **经常收发别人发来的 Word 文件：** 需要打开 .docx 和旧版 .doc，保留样式、表格、目录和修订，并把成品导出成 PDF。
- **写论文、标书这类带引用和目录的长文：** 目录、脚注、APA / MLA / Chicago / IEEE 引用、题注、交叉引用和邮件合并都在同一套界面里。
- **需要多人审稿的文档：** 修订、批注、接受与拒绝、文档比较，对应常见的审阅流程。
- **Mac、Linux 或 FreeBSD 用户：** 官方提供 Apple Silicon 与 Intel 通用的签名公证 dmg，Linux 有 AppImage、Flatpak、deb、rpm 与 Arch 包，FreeBSD 有 15.1+ 的包和压缩包。
- **想用脚本或智能体批量处理文档：** `wordcraft-cli convert report.docx report.pdf` 这类命令，或者通过 MCP 让智能体读写、检查、渲染文档。
- **想在内网放一个网页版：** 官方 Web 版是 WebAssembly 静态站压缩包，可以自己托管在任意静态服务器上。

## 三、优点与注意事项

**优点**

1. 免费、开源（MIT 或 Apache-2.0 双许可），离线工作；隐私政策写明本地处理文档、不需要账号、不上传文档内容，更新检查只向 getartcraft.com 或 GitHub 拉取签名目录与版本信息。
2. 原生性能路线清晰：纯 Rust 加 egui，无 Electron、无 Tauri；官方称 188 页文档重新排版约 1.4 ms，页面按需渲染。
3. 格式和功能面广：.docx 读写、旧版 .doc 导入、PDF 导出（可选文字、链接、书签）、修订批注、目录引用、邮件合并、表格公式和样式集都在「What works today」清单里。
4. 平台和分发渠道齐全：Windows、macOS、Linux（含 RISC-V）、FreeBSD、WebAssembly，外加 `wordcraft-cli` 与 MCP 接口；发行包附带 SHA256SUMS 与签名文件（`.asc` / `.sig`），另有 `release-signing-key.asc` 可校验。
5. 迭代很快：2026-10-07 建仓，到 2026-12-09 已发布 v0.21.0，44 个发行版中 25 个稳定版，nightly 几乎每天一份；界面语言 28 种。
6. 文档透明：ROADMAP.md、docs/gaps.md、docs/parity-checklist.md 把已做、未做和差距逐条列出，README 直言当前是 alpha、离「真实工作」还有距离，并写明估计值。

**需要留意**

1. 官方自述仍处于 alpha：README 写明当前命令覆盖功能目录中 97% 的功能区与菜单项，但综合深度、保真和稳定性，估计约 60% 可用于真实工作、55% 适合普通专业人士的每周工作、63% 满足日常基本需求；Beta 阶段还要拿真实 .docx 做往返测试（图表、SmartArt、分页保真）和原生打印。
2. Windows 64 位版本默认只用 DirectX 12 初始化，官方列出部分显卡驱动（如 AMD 的 `atio6axx.dll`）会崩溃的情况；遇到打不开可用 `WGPU_BACKEND="vulkan"` 或 `"gl"` 排障，32 位版本走 OpenGL；老机器若只能用软件渲染器会明显变慢，日志里有 `graphics:` 记录。官网对安装包的标注是面向多数 Windows 10 和 11 电脑。
3. README 的下载表还列有 32 位 x86 的 Windows 安装包与便携包，但截至 v0.21.0（2026-12-09）的发行资产里只有 x64 与 ARM64 的 Windows 包（v0.16.0 及更早版本仍有 x86 包），下载前以 Releases 实际文件为准。
4. 拼写检查内置英语和波兰语；波兰语及俄语、葡萄牙语、捷克语、意大利语、克罗地亚语、土耳其语的拼写使用系统安装的 Hunspell 词典（未随包内置），需要先装好对应词典。Read Aloud 依赖系统的 espeak-ng、espeak 或 Speech Dispatcher，Flatpak 版暂不支持朗读。
5. Linux 下 Wayland 与 XWayland 有取舍：默认走 XWayland 以保留文件拖放，原生 Wayland 需在高级选项里切换（可获更清晰的文字但失去拖入文件）；XWayland 需要 libX11、libXcursor 等库，部分包只把它们列为推荐依赖。
6. 许可与品牌：代码与资产按 MIT 或 Apache-2.0 双许可，ArtCraft 名称、字标和 logo 属商标，不在这两个许可内，修改版需要去掉；随包字体与素材各自保留许可，可在 ATTRIBUTION.md 查。
7. 项目很新、社区很大：截至核对时未关闭 issue 2,807 个、PR 1,608 个，问题排队可能较长；nightly 每天更新、稳定版隔几周发一版，求稳应以 Releases 里的稳定版为准；从源码构建需要 Rust 1.90 或更新。

## 四、安装方式

### 从 GitHub Releases 下载（推荐）

打开 [WordCraft Releases](https://github.com/storytold/wordcraft/releases/latest)，按系统选择：

- **Windows：** `wordcraft-0.21.0-windows-x64.msi`（136.22 MB）或免安装的 `wordcraft-0.21.0-windows-x64-portable.zip`（174.73 MB）；ARM 版有 `windows-arm64` 的 msi 与 portable 包。README 写明安装包与可执行文件均代码签名。
- **macOS：** `wordcraft-0.21.0-macos-universal.dmg`（352.93 MB），Apple Silicon 与 Intel 通用，签名并公证；另有命令行工具 `wordcraft-cli-0.21.0-macos-universal.zip`。
- **Linux：** `linux-x86_64` 的 AppImage（161.45 MB）、Flatpak（112.21 MB）、deb（176.69 MB）、rpm（175.69 MB）、tar.gz（173.58 MB）、Arch 的 `.pkg.tar.zst`（121.10 MB），以及 aarch64、riscv64 对应包；Flatpak 用 `flatpak install --user <文件>` 安装。
- **FreeBSD：** `freebsd-x86_64.pkg`、`freebsd-aarch64.pkg` 或对应的 tar.gz（需 FreeBSD 15.1+）。
- **Web 版：** `wordcraft-web-0.21.0.zip`（44.09 MB），解压后放到任意静态服务器；也可以按 README 在本地构建：`cd apps/wordcraft-web && trunk serve`，然后打开 `http://127.0.0.1:8771/?sample`。

### 包管理器与启动器

Arch Linux 的 AUR 有三个社区维护的包：`wordcraft-bin`（预编译）、`wordcraft`（从最新发行版源码构建）、`wordcraft-git`（跟踪 main 分支），例如 `yay -S wordcraft-bin`。Gentoo 的 snakebyte overlay 收录了 `app-office/wordcraft-bin` 与 `app-office/wordcraft`。官方另有 ArtCraft Launcher（仓库 `storytold/craft-launcher`），可以统一安装和更新包括 WordCraft 在内的 Crafting Apps。

### 从源码运行

需要 Rust 1.90 或更新：

```sh
git clone https://github.com/storytold/wordcraft.git
cd wordcraft
cargo run --release -p wordcraft -- --sample
cargo run --release -p wordcraft -- report.docx
```

界面翻译与拼写、断字数据来自独立仓库 craft-i18n，属于可选构建输入；不带它时构建为英文界面，只有保加利亚语、土耳其语和俄语按规则断字。

### 命令行工具

```sh
wordcraft-cli convert report.docx report.pdf
wordcraft-cli convert report.docx report.pdf --strict
wordcraft-cli text report.docx
wordcraft-cli inspect report.docx
wordcraft-cli run --template sample \
  --cmd 'select.text={"text":"Membership"}' --cmd format.bold --save out.docx
wordcraft-cli run --script job.json
```

## 五、综合评价

WordCraft 想做的事情很明确：把人们熟悉的 Ribbon、样式库、修订批注、目录引用和邮件合并保留下来，换掉底下的引擎——纯 Rust 编写、原生 GPU 渲染、离线运行，直接读写日常办公里最常见、也最难绕开的 .docx。它不是把网页包一层壳，也没有把功能砍成「只能看不能改」的预览器：从修订、批注到脚注、交叉引用、邮件合并，再到命令行和 MCP，官方给的功能清单和差距文档都写得相当具体。

它当前仍是 alpha，官方自己也把「约 60% 可用」写在 README 里，这意味着遇到复杂排版、图表 SmartArt 或特定显卡驱动时，可能要回到别的软件里核对一眼；但日常文档、审阅和 PDF 导出这条主线已经成型，而且更新节奏、平台覆盖和文档透明度在同类开源项目里都算扎实。如果你的电脑上 .docx 是刚需，又想要一个免费、离线、原生、没有订阅负担的选择，WordCraft 值得装一个放在手边，先用稳定版把日常文档跑一遍。

**一句话评价：** 纯 Rust 重写、免费开源、离线可用的文字处理软件，.docx 读写、修订批注、目录引用和 PDF 导出已在，当前处于官方坦言的 alpha 阶段，日常文档足够上手试。

---

*资料来源：*

- [WordCraft 官方 GitHub 仓库](https://github.com/storytold/wordcraft)
- [WordCraft 官网页面（ArtCraft）](https://getartcraft.com/apps/wordcraft)
- [WordCraft GitHub Releases（全部版本与下载文件）](https://github.com/storytold/wordcraft/releases)
- [WordCraft ROADMAP.md（开发路线与准备度估计）](https://github.com/storytold/wordcraft/blob/main/ROADMAP.md)
- [WordCraft docs/gaps.md（与 Word 的差距清单）](https://github.com/storytold/wordcraft/blob/main/docs/gaps.md)
