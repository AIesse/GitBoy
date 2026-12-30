---
title: "Calibre：开源免费的电子书管家，32 种格式互转、传进 Kindle，手机浏览器也能读"
description: "Calibre 是 GPL-3.0 开源的跨平台电子书管理软件：32 种输入格式互转、元数据与封面抓取、内置阅读器与朗读、EPUB 编辑校对，还能用内容服务器让手机浏览器直接看书。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2026-12-30T08:31:05+08:00
tags: [开源软件, 工具, 效率工具]
---

![Calibre 9.0 起新增的书架视图：书籍按书脊排在虚拟书架上，可通过右下角 Layout 按钮切换](/GitBoy/images/calibre-ebook-manager-review/01-bookshelf.jpg)

买过 Kindle 或电纸书的人，多半都经历过这套流程：下载的电子书是 AZW3 或 MOBI，换台设备读又得先转成 EPUB；攒到几百本以后，文件散在好几个文件夹，同一个作者有五种写法，封面有的没的，想找「那本讲二战的书」只能凭记忆翻目录；想躺床上用手机看，还得先拷进手机……换电脑时又是一次搬家。

**Calibre** 是一款开源免费、跨平台的电子书管理软件。它由 Kovid Goyal 于 2006 年 10 月 31 日发起，以 GPL-3.0 许可发布，支持 Windows、macOS 和 Linux。它更像一套电子书工作台：把书收进统一书库、自动补全书名作者与封面、在 32 种输入格式和 20 种输出格式之间互转、内置阅读器和编辑器，还能启动一个网页服务，让手机和平板用浏览器直接读。GitHub 仓库 `kovidgoyal/calibre` 目前有 26,907 Star、2,837 Fork、约 547 条贡献者记录（含匿名）、360 个 Release，最新稳定版 v9.21.0 发布于 2026-12-18。

> 本文属于资料型评价：内容依据 calibre 官方 GitHub 仓库（README、Changelog.txt、manual/ 用户手册）、官网 calibre-ebook.com、v9.21.0 发布说明与下载页系统要求整理。本文没有在作者电脑上实际安装运行，功能、版本与界面细节以官方页面为准。配图 3 张取自官方手册截图，另 4 张为自绘示意图。

## 一、核心功能

### 1. 书库：书、元数据和封面都归到一个文件夹

第一次启动 calibre 会进入欢迎向导，让你选界面语言、默认阅读设备和书库文件夹，之后也能从菜单重新运行向导修改。此后每次「添加书籍」，calibre 都会把文件复制进书库，按「作者 / 书名 (编号)」自动建好目录；书名、作者、标签、评分、简介和封面则统一记录在根目录的 `metadata.db`（SQLite 数据库）里。官方手册反复提醒：书库文件夹由 calibre 全权管理，不要手动往里放文件；想附带额外文件应通过「编辑元数据」窗口添加。换电脑时可用「导出/导入所有 calibre 数据」把书库、设置和插件一并搬走；也能管理多个书库，或用「虚拟书库」把大库切成若干小视图。

![自绘示意图：一座书库就是一个文件夹，书目信息存在 metadata.db，同一本书可以挂接多个格式](/GitBoy/images/calibre-ebook-manager-review/02-library-folder.jpg)

书库有三种呈现方式，用窗口右下角的 Layout 按钮切换：表格、封面网格，以及 9.0 新增的书架视图——书按书脊排成一排，背景、书脊文字和字体都能在「首选项 → 外观 → 书架」更换。9.21 又给封面网格加了选项，可把封面渲染成带圆角书脊和阴影的「立体书」效果。

![Calibre 官方手册截图：封面网格视图，按封面浏览整个书库；9.21 可在 Look & feel 里为封面加上书脊圆角与阴影](/GitBoy/images/calibre-ebook-manager-review/03-cover-grid.jpg)

左栏的标签浏览器会按作者、系列、标签、出版社自动建树；搜索框支持字段、正则表达式、日期等条件组合。在搜索条左侧点开 FT（全文索引）按钮开启索引后，calibre 会在后台为全库建立全文索引，新书自动跟进，之后能直接搜「哪本书里出现过这个词」并跳到正文。

### 2. 格式转换：32 种输入、20 种输出，还能顺手补元数据

官方手册列出，calibre 的转换器支持 32 种输入格式（AZW、AZW3、AZW4、CBZ、CBR、CB7、CBC、CHM、DJVU、DOCX、EPUB、FB2、FBZ、HTML、HTMLZ、KEPUB、LIT、LRF、Markdown、MOBI、ODT、PDF、PRC、PDB、PML、RB、RTF、SNB、TCR、Textile、TXT、TXTZ）和 20 种输出格式（AZW3、EPUB、DOCX、FB2、HTMLZ、KEPUB、OEB、LIT、LRF、MOBI、PDB、PMLZ、RB、PDF、RTF、SNB、TCR、TXT、TXTZ、ZIP），且「任意输入都能转成任意输出」。在图形界面里选中书点 Convert books，会看到输入/输出格式、元数据、Look & Feel、Page setup、Structure detection、Table of contents、Search & replace 等一列标签页，封面、作者、系列、简介都能在转换这一步顺手修改。

![自绘示意图：格式转换是一条固定流水线，从解析、元数据、排版、结构检测、目录到输出，每一步都能单独调整](/GitBoy/images/calibre-ebook-manager-review/04-conversion-pipeline.jpg)

手册点名 PDF 是「最不适合当源格式」的一类，近几个版本改得最多的也恰好是它：9.19 重做段落、标题和分栏识别，跨栏跨页的段落会拼接、折行标题会合并、行尾连字符会去掉；9.20 能直接利用 ABBYY FineReader、OCRmyPDF 等工具生成的可搜索 PDF 隐藏文字层，并新增「images」引擎把每页转成图片（适合无文字层的扫描版）；9.21 把重排识别出的标题写入目录，并优化 DOCX 分节脚注编号、DjVu 封面读取和 FB2 输出链接。

元数据与封面也能自动补。手册写明「下载元数据」会从 Google Books 和 Amazon 取回书名、作者、系列、标签、评分、简介、ISBN 与封面（仓库源码里还内置了 Open Library 数据源）；封面可搜索、选本地文件，或让内置生成器生成基础封面，9.21 起生成封面的文字会自动缩小以适配版面。选中多本还可批量下载、批量编辑；9.21 给批量「搜索替换」加了按顺序执行多条保存规则并预览的能力。

### 3. 内置阅读器与可选的 AI 辅助

点「View」按钮或单独启动 E-book viewer，就能用内置阅读器看书。默认交给内置阅读器打开的格式包括 EPUB、MOBI、AZW、AZW3、KEPUB、FB2、LIT、HTML 等；PDF 默认不归内置阅读器处理，可用「View specific format」（Alt+V）挑格式或交给外部程序。阅读器分「分页」和「流式」两种模式（Ctrl+M 切换），字体、行距、配色都能调，EPUB 的书签会直接写回文件里。

朗读和查词是它最常被提到的两项。点控制栏的「Read aloud」就能让书念出来，当前读到的词句会高亮，语音可选 Piper 神经语音或系统自带的 TTS，9.20 起还能设「睡眠定时」到点自动暂停。阅读时双击（或长按）单词可以查词典，内置 Google dictionary、Wordnik 等来源，也能添加基于 URL 模板的自定义查词源，`{word}` 会替换成选中的词。此外还有滑动、覆盖、淡入等翻页动画（9.20 加入，桌面版另有「翻页卷角」），9.21 让编辑后位置变动的高亮能重新定位。

AI 部分可以完全跳过。从 8.11.1 在查词面板加「Ask AI」标签页开始，calibre 陆续添了几项 AI 能力，但每项都可选：8.16.2 支持右键点 View 按钮选「Discuss selected book(s) with AI」（快捷键 Ctrl+Alt+A），或右键书籍用「Similar books」让 AI 推荐下一本读什么，并新增连接本机 LM Studio 的插件；9.14 可以「AI 生成封面」（编辑元数据窗口的「AI Generate」），可选言情、科幻、纸浆小说等风格；9.15 加入「Create your own Adventure」互动故事小游戏；9.21 又补上 NVIDIA 的免费托管模型 API。源码里内置的后端有 LM Studio、Ollama、OpenAI 兼容接口、OpenAI、Anthropic、Google、Grok、OpenRouter、NVIDIA 和 Venice。官方发布说明强调，在配置 AI 提供方之前 AI 相关代码根本不会被加载；9.0 起还能在首选项 → Tweaks 里一键隐藏全部 AI 功能。

![自绘示意图：Calibre 的 AI 能力都是可选项，不配置提供方就不会加载，不想要还能一键隐藏](/GitBoy/images/calibre-ebook-manager-review/05-ai-optional.jpg)

### 4. 编辑与校对：把 EPUB / AZW3 拆开修

右键任意一本书选「Edit book」，会打开内置电子书编辑器，支持 EPUB、KEPUB（Kobo）和 AZW3（Kindle）。左边列出书内文件（HTML、样式表、图片、字体），中间改代码，右边是实时预览；动手前可以打「检查点」，改坏了能回退。对普通读者最有用的是几项自动化工具：

- **Check book（检查图书）**：扫描可能让书在阅读器上出问题的地方，能自动修的给出修复链接。
- **拼写与语法**：9.19 起加入语法、样式和排版检查，英文还能对句子给出更通顺的改写建议；官方发布说明写明这些处理全部在本机完成，不使用 AI。
- **无障碍工具**：9.18 加入，可给整本书和每个 HTML 文件设置语言、集中编辑图片替代文本、填写 EPUB 无障碍元数据；Check book 会报告缺替代文本的图片、跳级标题等问题并支持自动修复。
- **清理与压缩**：9.20 在 Polish books 里加了「清理书内部」动作，修复 HTML、移除没用的图片；9.21 集中修了压缩图片、移除未使用 CSS、管理字体等多处问题。
- **对照修改**：9.21 给「Compare books」加了忽略空白差异的选项，比较两个版本时不会被空格和换行淹没。

![Calibre 官方手册截图：编辑器里的「比较图书」功能，左右对照修改前后的文本、样式与图片差异](/GitBoy/images/calibre-ebook-manager-review/06-compare-books.jpg)

命令行里对应的是 `ebook-edit`（编辑器）和 `ebook-polish`（一键修饰），适合对成批的书做统一处理。

### 5. 内容服务器与跨设备阅读：手机浏览器直接看

「Connect/share → Start Content server」会在本机起一个网页服务，默认地址 `http://127.0.0.1:8080`；手机、平板和电脑在同一个局域网时，用浏览器打开 `http://电脑IP:8080` 就能看到书库、点进详情、按「Read」直接在浏览器里读。官方文档写明读过的书会缓存在本机、断网也能看，还能给不同用户建账号并区分只读或可写权限。服务器支持 OPDS 1 和 OPDS 2：9.18 起 OPDS 2.0 可流式阅读 CBZ 漫画并用全文索引搜索书内正文；9.20 起网页版阅读器也有翻页动画；9.21 让侧栏的虚拟书库真正生效，封面缩略图能跨重启保留。用 KOReader 的话，在它的「Progress sync → Custom sync server」里填 `http://服务器地址:8080/kosync` 并登录服务器账号，就能在设备间同步阅读进度（9.18 新增）。

![自绘示意图：同一座书库的四种打开方式——本机阅读器、手机浏览器（内容服务器）、Kindle/Kobo 与 KOReader](/GitBoy/images/calibre-ebook-manager-review/07-four-ways-to-read.jpg)

设备连接方面，calibre 内置了 Kindle、Kobo、Nook、Sony 等主流电纸书驱动，USB 连上就能查看设备里的书、把书拖进去，也能反向导入书库；不认识的设备可用「连接到文件夹」按 U 盘方式接入。官网 About 页写明，发送到设备时 calibre 会自动挑选最适合该设备的格式，需要时先转换。不方便插线时，可在「首选项 → 共享 → 通过邮件分享图书」配置发信邮箱把书发到 Kindle 邮箱；FAQ 也提醒 Amazon 已不接受邮件发送的 MOBI，需要把格式改成 EPUB。

另外两个常被忽略的能力：一是「Fetch news」，内置数百个新闻源，可以定时抓取并自动转成电子书，也能把任意 RSS 源做成自己的 recipe；二是「Get books」，内置 Project Gutenberg、Standard Ebooks、Internet Archive 等书店，能搜公版书和免费书直接下载（9.18 增加 DOAB、DOAJ，9.21 增加 Fireside Folio）。

## 二、适合哪些使用场景？

- **Kindle / Kobo 等电纸书用户**：书只在电脑上管一份，USB 或邮件推送到设备，设备不吃当前格式时自动转换。
- **下载了大量电子书的读者**：EPUB、MOBI、AZW3、TXT、PDF 混杂，一次性收进书库、抓元数据和封面、批量改作者名和系列。
- **用手机或平板看书的人**：开内容服务器，在家同 Wi-Fi 下用浏览器打开书库直接读，不装 App、不拷文件。
- **学生和研究者**：标签、虚拟书库和全文检索能在一堆资料里找句子；编辑器和校对工具适合修教材、讲义类 EPUB。
- **家里有 NAS 或常开电脑的人**：`calibre-server` 可以脱离图形界面单独跑在 Linux 服务器上，手册还给出了 systemd 服务示例。
- **爱折腾电子书的人**：把 DOCX、HTML、PDF 转成 EPUB 并生成目录；插件、模板语言、命令行和 `calibredb` 批量管理都有公开文档。

## 三、优点与注意事项

**优点**

1. **GPL-3.0 开源免费，没有付费档**：全部功能直接在官方安装包里，官网提供 Windows、macOS、Linux 与便携版下载，不靠订阅解锁。
2. **覆盖完整流程**：收书、整理、转换、阅读、编辑、校对、分享都在一个界面里完成，不用在几个小工具之间倒文件。
3. **界面有中文**：官网语言列表有二十多种界面语言，包含简体中文与正體中文，可在首选项里切换。
4. **更新节奏稳定**：仓库累计 360 个 Release，9.19、9.20、9.21 分别于 2026-11-21、12-04、12-18 发布，9.21 还新增 Windows ARM64 原生构建。
5. **数据在自己电脑上**：书库就是一个文件夹加一份 `metadata.db`，支持导出/导入整体迁移，也能自建联机书库。
6. **AI 完全可选**：不配置提供方就不加载相关代码，不想要还能一键隐藏。

**需要留意的使用前提**

1. **系统要求**：Windows 需 10（1809）及以上，9.21 起提供 ARM64 原生安装包；macOS 需 15（Sequoia）及以上，更老的 macOS 停在 9.19；Linux 用官方脚本安装，需先装好 xdg-utils、wget、xz-utils 和 Python，并有较新的 glibc 与 GL/EGL 库。
2. **书库文件夹由程序管理**：官方手册说明书库里的文件可能被自动移动或删除，不要手动往里放；FAQ 也提醒不要把书库放在网络驱动器或 NAS 上。
3. **带 DRM 的付费电子书打不开**：FAQ 说明带 DRM 的 EPUB 无法被 calibre 打开，只能存储和传输到阅读器。
4. **邮件发书要自己配置**：先在「首选项 → 共享 → 通过邮件分享图书」填好发信邮箱；给 Kindle 邮箱发书时，Amazon 已停止接收 MOBI，需改发 EPUB，且 Amazon 对 EPUB 校验较严，FAQ 给过「先转 MOBI 再转回 EPUB」的办法。
5. **PDF 作源格式有上限**：手册直言 PDF 是最不适合转换的源格式；扫描版要么依赖 OCR 文字层，要么用 9.20 的 images 引擎按页转图（文字不可选）。
6. **首次启动的默认设备要选对**：欢迎向导里选的设备会影响发送时的默认格式与转换参数，之后可重新运行向导修改。

## 四、安装方式

### 1. Windows

到官网下载页选 Windows 版本。v9.21.0 的安装包 `calibre-64bit-9.21.0.msi` 约 283 MB，`calibre-arm64-9.21.0.msi` 约 257 MB，另有一个把 calibre 装进 U 盘的便携安装器约 253 MB。也可以用 WinGet 安装：

```powershell
winget install --id calibre.calibre -e
```

### 2. macOS

到官网下载 `.dmg`，当前版本要求 macOS 15（Sequoia）及以上；官方下载页提示不能直接在 dmg 里运行，需先把应用拖到「应用程序」等文件夹。用 Homebrew 也可以：

```bash
brew install --cask calibre
```

### 3. Linux

官方推荐用安装脚本，64 位 Intel 或 ARM 机器通用：

```bash
sudo -v && wget -nv -O- https://download.calibre-ebook.com/linux-installer.sh | sudo sh /dev/stdin
```

也可以免 root 装到用户目录：

```bash
wget -nv -O- https://download.calibre-ebook.com/linux-installer.sh | sh /dev/stdin install_dir=~/calibre-bin isolated=y
```

卸载执行 `sudo calibre-uninstall`。如果终端启动时报 Wayland 相关错误，官方建议用 `QT_QPA_PLATFORM=xcb calibre` 启动。

### 4. 便携版与首次启动

Windows 用户可以用便携安装器把 calibre 装进 U 盘随身携带；Linux 也可以手动解压官方 tarball 到指定目录。首次启动在欢迎向导里选好界面语言、阅读设备和书库文件夹即可，之后都能在首选项里再改。

### 5. 命令行工具

安装后自带一组命令行入口，批量场景可以直接脚本化：

```bash
# 把电子书加入指定书库
calibredb add --with-library /path/to/library book.epub

# EPUB 转 MOBI（Kindle 配置）
ebook-convert book.epub book.mobi --output-profile kindle

# 扫描版 PDF 用图片引擎转 EPUB
ebook-convert book.pdf book.epub --pdf-engine images

# 查看或修改电子书内嵌元数据
ebook-meta book.epub
ebook-meta book.epub --title "书名" --authors "作者" --cover cover.jpg

# 脱离图形界面启动内容服务器
calibre-server --port 8080 "/path/to/calibre library"
```

项目地址：[github.com/kovidgoyal/calibre](https://github.com/kovidgoyal/calibre)

## 五、综合评价

Calibre 最难得的地方，是把电子书上零散的麻烦收进了一个打磨近二十年的软件里：书库把文件归位，元数据下载补齐作者、封面和简介，转换器处理格式壁垒，阅读器和编辑器负责看和修，内容服务器把书库变成手机浏览器也能访问的私人图书馆。它的界面信息密度高、选项多，但常用路径很短——加书、改元数据、转换、发送设备，四个大按钮就能解决大多数需求。

对普通读者来说，它最大的价值是让「买过、下载过的书有一个固定的家」，而且不依赖云账号和付费订阅；Windows、macOS、Linux 甚至 ARM 设备，官方都给了明确的版本和安装路径。GPL-3.0 许可、26,000+ Star、近二十年的持续更新，再加上完全可选的 AI 能力，让它在开源电子书管理这个位置几乎没有对手。

**一句话评价：** Calibre 是一款 GPL-3.0 开源、跨平台、把书库管理、格式转换、阅读、编辑与网页阅读服务做成一体的电子书管家，适合认真收藏电子书、用 Kindle 或 Kobo 读书、想自己掌控书库的人。

---

*资料来源：*

- [calibre 官方 GitHub 仓库](https://github.com/kovidgoyal/calibre)
- [calibre 官网（中文）](https://calibre-ebook.com/zh_CN)
- [calibre 用户手册（User Manual）](https://manual.calibre-ebook.com/)
- [calibre v9.21.0 发布说明](https://github.com/kovidgoyal/calibre/releases/tag/v9.21.0)
- [calibre GPL-3.0 许可证](https://github.com/kovidgoyal/calibre/blob/master/LICENSE)
