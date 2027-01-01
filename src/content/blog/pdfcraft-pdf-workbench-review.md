---
title: "PdfCraft：纯 Rust 从零写的开源 PDF 工作台，合并拆分、填表签名和 OCR 都免费"
description: "免费开源的 PDF 工作台 PdfCraft：纯 Rust 从零编写，阅读批注、页面整理、合并拆分、填表签名、加密脱敏与 OCR 一站完成，支持 Windows、macOS、Linux、FreeBSD 和网页版。"
pubDate: 2027-01-01T08:19:12+08:00
tags: [开源软件, 效率工具, 工具]
---

![PdfCraft 主界面：左侧「所有工具」列表、中间的示例 PDF 封面，以及右侧 20 条线程式批注](/GitBoy/images/pdfcraft-pdf-workbench-review/01-viewer.jpg)

合同、发票、论文、说明书、证件扫描件，到手几乎都是 PDF。想删掉空白页、把几个文件并成一个、在表格里填上名字、给文档加条批注、给图片盖个章、把扫描件变成能搜索的文字——事情都不大，可系统自带的预览常常只能看不能改，在线工具又要把文件传上去，桌面 PDF 软件大多要订阅。很多人真正想要的东西很朴素：一个免费、离线、打开就能读也能改，处理完文件还留在自己电脑上的 PDF 工作台。

**PdfCraft 是 ArtCraft 团队用纯 Rust 从零编写的免费开源 PDF 阅读与编辑工作台**：原生运行在 macOS、Windows、Linux 和 FreeBSD 上，另有一个 WebAssembly 网页版和命令行工具 `pdfcraft-cli`。项目 2026-09-30 建仓，截至 2027-01-01 核对：GitHub 星标 25,116、fork 8,287，最新稳定版 v0.23.2（2026-12-02），共 43 个发行版（29 个稳定版、14 个 nightly 预发布），代码按 MIT 或 Apache-2.0 双许可发布；未关闭 issue 3,007 个、PR 2,366 个，官方在 README 中自述仍处于 alpha 阶段。

> 本文依据 PdfCraft 的 GitHub 仓库 README、docs 目录下的官方文档（localization、target-app-parity 等）、GitHub Releases 与官网 getartcraft.com/apps/pdfcraft 的资料整理，属于资料型使用评价。作者未逐项实机操作，功能状态、性能数字与准备度估计均以官方说明为准；6 张配图全部取自官方仓库 docs/images，界面为英文，截图里软件仍显示早期名称 PrintCraft。官方自述为 alpha，文中「已实现」与「仍薄弱」按 README 原文口径列出，口径不一致处（如构建所需 Rust 版本）已在正文并列写明。

## 一、核心功能

### 1. 阅读与检索：按作者排的样子把 PDF 显示出来

PdfCraft 的渲染强调保真：README 写明它处理字距与连字、从右到左与复杂文字、竖排中日文、彩色 emoji、渐变、混合模式、软蒙版和可选内容；大页面分块渲染，放大后文字依然清晰。版式有连续滚动、单页、双页、页面旋转、全屏和无干扰的 Read 模式，配色有浅色与深色两套。

查找是随输随搜，⌘G 逐个跳到下一处；划选复制按文档真实阅读顺序出字，多栏、从右到左和中文都算在内。长篇文档有书签、页面缩略图和文档自带的页码标签（i、ii、1、2……），缩略图大小可在 50%–150% 之间调。官方用 pdf.js 的 983 个测试文件做语料：963 个能正常打开并渲染，0 次崩溃；每个页面独立渲染，损坏的文档也会尝试修复。

![PdfCraft 双页阅读模式与深色主题：左侧是 Foreword，右侧是 Setting Text 章节，带首字下沉和引文](/GitBoy/images/pdfcraft-pdf-workbench-review/02-twoup.jpg)

### 2. 页面整理与安全保存：像摆卡片一样改页面

「Organize pages」把每一页摊成缩略图卡片，点击、⌘ 点击或 Shift 点击多选，就能旋转、删除、插入空白页、从别的文件插页，或把页面往前、往后挪。每一步都是撤销历史里的一步，菜单会写明「Undo Rotate pages」这样的动作名，保存之后仍然可以撤销。

合并（Combine files）把任意多个 PDF 并成一个，每个来源文件自动生成一个书签，来源文件自己的书签挂在它下面。提取（Extract）把选中的页复制成新文档；拆分（Split）可以每 n 页一份，也可以在指定页之前切开。官方写明链接、命名目标、表单域、图层默认开关和附件都会重连或保留，合并出来的每一页渲染结果与源文件一致。

保存策略是这套工具最讲究的地方：普通保存采用增量更新，原文件的字节原封不动地留在文件里；写入是原子的——先写临时副本再替换；CI 每次运行都用 qpdf 独立校验。文档每分钟自动保存，意外退出后下次打开会提示恢复；加密文档保存后仍然加密。

![PdfCraft 的 Organize pages 视图：13 页缩略图网格，3 页被选中，上方是旋转、删除、插入、移动等页面工具](/GitBoy/images/pdfcraft-pdf-workbench-review/03-organize.jpg)

### 3. 批注、表单、加密与 OCR：日常「改 PDF」的几件事

批注在右侧以线程式对话显示：便签、高亮、下划线、文本框、形状、手写墨迹、印章等，支持回复与状态。表单方面，页面里的域会高亮标出，右侧 Fields 面板列出字段名和当前值，复选框、单选按钮、列表和签名域按作者设计的样式绘制，改完重新生成外观；README 的「目前做得好（Good today）」清单里还写到带沙箱 JavaScript 的表单制作。图层可以一键开关，页面立即重绘；附件能打开或另存。

加密实现了 PDF 标准安全处理器的各个修订版本，从 40 位 RC4 到 AES-256，支持用户密码与所有者密码（Unicode 密码按 SASLprep 规范化）、加密过滤器与仅附件加密。受作者限制的文档会明确提示并遵守权限，输入所有者密码即可解除；编辑过的加密文档仍以同一密钥加密保存。文档属性里可以改标题、作者、主题、关键词，也能看到字体是否嵌入、PDF 版本、页面尺寸、域、图层、附件，以及加密方式和每一项权限。官方清单里的可用项还包括涂黑脱敏（redaction）与清理（sanitizing）、基础数字签名、打印和无障碍检查器，左侧工具列表里另有「Compress a PDF」。

扫描件用「Scan & OCR ▸ Recognize text」处理：当前页、页面范围或一整个文件夹都能输出可搜索副本，识别前可选自动旋转、纠偏、去噪、二值化；除内置引擎外，还能接上本机已安装的 Tesseract，按策略合并结果。官方推荐的流程是先校对再应用——可编辑文本的输出会打开 OCR Verify 界面，每个词按置信度上色（官方截图图例：高 ≥90%、中 70–89%、低 <70%），可疑词可以逐个跳转，支持用户词典以及局部或整页重新识别，确认后作为一步可撤销的编辑写入文档。

![PdfCraft 表单页：表单域高亮显示，右侧 Fields 面板列出 13 个字段名与当前值，包括复选框、单选按钮、列表和签名域](/GitBoy/images/pdfcraft-pdf-workbench-review/04-forms.jpg)

![PdfCraft 的 OCR 校对界面：识别出的每个词按置信度着色，顶部显示平均置信度 95%，底部是阈值图例](/GitBoy/images/pdfcraft-pdf-workbench-review/05-ocr-verify.jpg)

### 4. 纯 Rust 内核、多平台与中文界面

PdfCraft 是一个 Cargo workspace：滤镜、加密、对象层、页面整理、字体、批注、表单、渲染、引擎、自动化、界面各自成 crate，核心不依赖界面；桌面端与网页版共用同一套 Rust 代码，界面层基于 egui。README 也坦承，页面目前由 hayro crate 绘制，自己的渲染器仍在编写中。每个改动要过格式化、Clippy（警告即错误）、200 多个单元/属性/UI 测试、crate 分层规则、WebAssembly 构建检查和素材许可审计；输出用 hayro 与 qpdf 交叉验证，poppler 按需跑全量语料。

分发方面，macOS 提供 Apple Silicon 与 Intel 通用的 dmg，用 Developer ID「Learning Machines LLC」签名并公证；Windows 的 MSI 和可执行文件走 Azure Trusted Signing 签名（证书签发给 Learning Machines Inc），便携版靠身边的 portable.txt 把设置、日志和恢复数据留在程序目录，不写 %APPDATA%；Linux 提供 x86_64、aarch64、riscv64 的 AppImage、Flatpak、deb、rpm、tar.gz 和 Arch 包；FreeBSD 15.1+ 有 tar.gz 和官方包仓库；另有一个 47.2 MB 的 WebAssembly 静态站压缩包，可以托管在任意静态服务器上。v0.23.2 的体积参考：Windows x64 安装包 123.8 MB、macOS 通用 dmg 198.0 MB、Linux x86_64 deb 156.8 MB。

界面语言共 32 种（另有「自动」跟随系统语言），包含简体中文与繁體中文；简体中文在桌面版内嵌 LXGW WenKai Lite 字体（最多 16 MiB），繁體中文则使用系统已装字体。隐私方面官方写明：不需要账号、没有遥测、没有云端处理，离线可用。

![PdfCraft 首页：左侧是全部工具目录，中间是推荐工具卡片与最近打开的文件，底部注明离线、无遥测](/GitBoy/images/pdfcraft-pdf-workbench-review/06-tools.jpg)

### 5. 命令行、MCP 与 Web 版：给脚本和智能体的同一套能力

引擎的每个功能都能脱离界面调用。`pdfcraft-cli` 有 `info`（输出结构 JSON）、`text`（按阅读顺序取文字）、`edit`（旋转、删除、改标题等）、`combine`、`extract`、`split`，还有 `run` 用 JSON 脚本批量执行；`pdfcraft-cli tools` 列出全部工具及 JSON Schema。MCP 服务器是显式开启的：PdfCraft 不会自己启动它，也不开网络端口，只有智能体主动运行 `pdfcraft-cli mcp` 时才通过标准输入输出通信，可配合 `--headless` 与读写根目录限制范围；`--compact` 模式让工具清单只返回约十个核心工具加 `tool_search` 与 `tool_call`，节省上下文。想用脚本或 AI 批量处理 PDF，这条路是现成的。

## 二、适合哪些使用场景？

- **收合同、发票、保单、证件扫描件：** 需要打开、阅读、批注、填表，又不想把文件传到别人的服务器上。
- **合并与拆分：** 把几份 PDF 并成一份、把一本说明书按章节拆开、只抽出其中几页发给别人。
- **整理扫描件：** 旋转放反的页面、删掉空白页、调整页序。
- **填表与签名：** 申请书、报名表、报销单里的文本域、复选框、签名域，直接在电脑上填好。
- **给文档留痕：** 高亮、便签、文本框、印章；敏感内容先涂黑脱敏再外发。
- **扫描件转可搜索文字：** 英文等拉丁字母的扫描件识别成可搜索 PDF，并逐词校对。
- **跨系统一族：** 家里 Mac、公司 Windows、服务器 Linux，想用同一个免费工具处理 PDF。
- **内网或批量自动化：** 用 `pdfcraft-cli` 写脚本，或把 Web 版放到内网静态服务器上。

## 三、优点与注意事项

**优点**

1. 免费、开源、离线：代码按 MIT 或 Apache-2.0 双许可，不要账号、没有遥测、不做云端处理。
2. PDF 日常主线齐：阅读、查找、页面整理、合并拆分、批注、表单、加密、脱敏、基础签名、打印、OCR 都在官方「目前做得好」的清单里。
3. 纯 Rust 原生，不用 Electron：桌面端与网页版同源代码，分块渲染，Windows 安装包 123.8 MB、Web 静态站 47.2 MB。
4. 保存机制让人放心：增量保存保留原始字节、原子写入、CI 用 qpdf 校验、每分钟自动保存、崩溃可恢复、保存后仍可撤销。
5. 平台和分发齐全：Windows（x64 / ARM64）已签名、macOS 通用包已签名并公证、Linux 三种架构、FreeBSD 15.1+、网页版、命令行工具；发行包附 SHA256SUMS 与 `.asc` / `.sig` 签名文件。
6. 自评透明、迭代快：ROADMAP.md、docs/gaps.md、docs/target-app-parity.md 公开写明已做、未做和估计；从建仓到 v0.23.2 不到三个月，已发 43 个发行版。
7. 界面 32 种语言，含简体中文与繁體中文，默认跟随系统。

**需要留意**

1. 官方自述仍是 alpha。README（2026 年 10 月口径）写明功能目录覆盖 57%、核心必备功能 94%，日常使用就绪度约 55%、专业全流程约 49%、只要基本功能约 66%；docs/target-app-parity.md（2026-11-15 更新）的加权口径是功能覆盖约 67%、P0 必备功能 94.2%。处理重要文件的 PDF 之前，建议先留一份原件。
2. 官方列出的薄弱项：已有内容的文字编辑（尤其中文和从右到左文字）仍不可靠；超出拉丁字母的 OCR 仍薄，中文扫描件的识别不能按成熟引擎预期；没有 Office 文档转 PDF，导出 .docx 会丢版式；数字签名不含令牌与在线长期验证；Preflight、PDF/X 等专业流程未齐。
3. 中文界面的字体依赖：桌面版简体中文内嵌 LXGW WenKai Lite，繁體中文靠系统已装字体；Web 版只内嵌日文字体和少量其他文字字体，官方文档写明中文界面在网页版可能出现替代方块。网页版建议用英文界面，或直接用桌面版。
4. 系统与体积前提：面向 Windows 10/11，macOS 与 Linux 原生包（glibc 2.35+，RISC-V 2.39+），FreeBSD 15.1+；安装包在 116–198 MB 之间。README 下载表列了 32 位 x86 的 Windows 包，但 v0.23.2 的实际资产只有 x64 与 ARM64，下载以 Releases 文件为准。
5. 从源码构建需要 Rust：README 写 Rust 1.95 或更高，官网写 1.90 或更高，两处口径不一致；OCR 模型发布包里已带，自己构建要跑 `cargo xtask models` 下载。
6. 项目年轻、社区体量大：截至核对时未关闭 issue 3,007 个、PR 2,366 个，问题排队可能较长；nightly 更新频繁，求稳请用 Releases 里的稳定版。
7. 许可边界：代码与渲染引擎是 MIT / Apache-2.0，但 ArtCraft 名称、字标和 logo 是商标，不在这两个许可内，修改版需要移除；字体、图标、图片各自保留许可，清单在 ATTRIBUTION.md。

## 四、安装方式

### 从 GitHub Releases 下载（推荐）

打开 [PdfCraft Releases](https://github.com/storytold/pdfcraft/releases/latest) 或官网页面，按系统选择：

- **Windows：** `pdfcraft-0.23.2-windows-x64.msi`（123.8 MB）或免安装的 `pdfcraft-0.23.2-windows-x64-portable.zip`（158.1 MB）；ARM 电脑用 `pdfcraft-0.23.2-windows-arm64.msi`（115.9 MB）与对应便携包。MSI 默认按当前用户安装、不要管理员权限；安装时会加上右键菜单「Edit with PdfCraft」「Combine files in PdfCraft」，图片上另有「Create PDF with PdfCraft…」。
- **macOS：** `pdfcraft-0.23.2-macos-universal.dmg`（198.0 MB），Apple Silicon 与 Intel 通用，已签名并公证；只要命令行工具用 `pdfcraft-cli-0.23.2-macos-universal.zip`（98.7 MB）。
- **Linux：** x86_64 的 AppImage（144.3 MB）、Flatpak（107.2 MB）、deb（156.8 MB）、rpm（156.0 MB）、tar.gz、Arch 的 `.pkg.tar.zst`，以及 aarch64、riscv64 对应包；Flatpak 用 `flatpak install --user <文件>` 安装。
- **FreeBSD：** `pdfcraft-0.23.2-freebsd-x86_64.tar.gz` 与 aarch64 版本（需 FreeBSD 15.1+）。
- **Web 版：** `pdfcraft-web-0.23.2.zip`（47.2 MB），解压后放到任意静态服务器。

### 用 ArtCraft Launcher 安装

官网推荐的方式是先装 ArtCraft Launcher（v0.21.3），由它识别系统架构，安装包括 PdfCraft 在内的 Crafting Apps 并统一更新。

### 软件仓库与社区打包

Linux 的 Flatpak、APT、RPM 仓库地址在 getartcraft.com/linux，FreeBSD 包仓库在 getartcraft.com/freebsd。Gentoo 社区有 snakebyte overlay 的 `app-text/pdfcraft-bin`（非官方维护）：

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'app-text/pdfcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/pdfcraft
emerge --ask app-text/pdfcraft-bin
```

### 从源码运行

README 写明构建需要 Rust 1.95 或更高：

```sh
git clone https://github.com/storytold/pdfcraft
cd pdfcraft
cargo xtask models
cargo run --release -p pdfcraft -- some.pdf
```

### 命令行工具

```sh
pdfcraft-cli info form.pdf
pdfcraft-cli text paper.pdf --page 3
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli split report.pdf --every 10 --out-dir parts/
pdfcraft-cli edit in.pdf --rotate 1,2:90 --delete 5 --title "Q3" --out out.pdf
```

想接 MCP 的话，按 README 在智能体的 MCP 配置里登记可执行文件的绝对路径即可。例如：

```json
{ "mcpServers": { "pdfcraft": { "command": "/home/me/.cargo/bin/pdfcraft-cli", "args": ["mcp", "--headless", "--automation-read-root", "/path/to/your/pdfs", "--automation-write-root", "/path/to/your/pdfs/out"] } } }
```

## 五、综合评价

PdfCraft 挑的是 PDF 这个最普通、也最容易被订阅制卡住的场景。它的做法很实在：用纯 Rust 从头写解析、渲染和编辑，不套网页壳，也不做「只能看不能改」的轻量版；阅读、页面整理、合并拆分、批注、表单、加密、脱敏和 OCR 都在同一个界面里，同样的能力还开到了命令行和 MCP。保存策略尤其讲究——增量、原子、可校验、自动保存、崩溃恢复，这些正是处理「别人发来的重要文件」时真正会在意的细节。Windows、macOS、Linux、FreeBSD、网页版全覆盖，界面 32 种语言含简繁中文，免费且无账号无遥测，对普通用户已经足够有吸引力。

它也确实年轻。官方把 alpha、57% 的功能覆盖、中文与复杂文字编辑的不足、拉丁字母以外的 OCR 短板都写在 README 里，没有藏。拿它当日常 PDF 的阅读器、整理工具、合并拆分器和填表工具，是它现在最舒服的位置；涉及大面积改写已有中文文字、把中文扫描件转成可搜索文字，或者处理有法律效力的签名时，先留好原件、把结果与别的工具交叉核对一下更稳妥。项目迭代很快，桌面版简体中文界面与字体也已内置，对想在 Windows 或 Mac 上找一个免费离线 PDF 工作台的人来说，值得先装上试一试。

**一句话评价：** 纯 Rust 从零写的免费开源 PDF 工作台，阅读、整理、合并拆分、填表签名、脱敏和 OCR 一条线打通，官方自述 alpha、中文编辑与非拉丁文字 OCR 仍待完善，做日常 PDF 工具已经够用，值得装在电脑里备用。

---

*资料来源：*

- [PdfCraft 官方 GitHub 仓库](https://github.com/storytold/pdfcraft)
- [PdfCraft 官网页面（ArtCraft）](https://getartcraft.com/apps/pdfcraft)
- [PdfCraft GitHub Releases（全部版本与下载文件）](https://github.com/storytold/pdfcraft/releases)
- [PdfCraft docs/target-app-parity.md（功能覆盖与就绪度自评）](https://github.com/storytold/pdfcraft/blob/main/docs/target-app-parity.md)
- [PdfCraft docs/localization.md（界面语言与中文字体说明）](https://github.com/storytold/pdfcraft/blob/main/docs/localization.md)
