---
title: "Koodo Reader：散在各处的电子书，收进一个电脑手机都能读的书库"
description: "开源电子书阅读器 Koodo Reader：30 多种格式进一个书库，增量同步、PDF 转文本、听书与标注导出，含免费版与专业版差异、安装方式。"
pubDate: 2026-12-10T09:07:24+08:00
tags: [开源软件, 效率工具, 自部署]
---

![Koodo Reader 书库主界面：封面网格、左侧书架与顶部搜索栏](/GitBoy/images/koodo-reader-ebook-manager-review/01-library-grid.jpg)

电脑里的电子书大概是这么一副局面：下载文件夹躺着几本 epub，网盘里存着扫描版 PDF，手机里还有几十兆的 mobi 和一堆漫画包。想接着读昨天那一章，得先想起文件在哪个目录，再自己拖进度条找回位置。文件本身都没问题，问题是没有任何东西把它们当成「一个书库」来管：封面、目录、读到哪、划了哪些线，全都散在不同的 App 里。

**Koodo Reader 是一款开源（AGPL-3.0）的跨平台电子书阅读器兼书库管理器。** 它把本地电子书导入同一个书库，统一生成封面、目录、书架和阅读进度，桌面端、网页版与手机端共用一套账号和数据，再通过网盘、WebDAV 或对象存储把变化增量同步过去。

> 本文依据 Koodo Reader 的 GitHub 仓库、官网定价页与官方帮助文档整理（2026-12-10 核对），属于资料型使用评价，未对全部功能做逐项实机测试；功能、价格与平台差异均以官方页面为准。文中的截图取自官方仓库与官网。

## 一、核心功能

### 1. 一个书库装下 30 多种格式，PDF 与漫画同样对待

官网口径是「30 多种常见电子书格式」，仓库 README 列出的扩展名覆盖 EPUB、PDF、无 DRM 的 MOBI/AZW3/AZW、TXT、FB2、UMD、CHM、CBZ/CBR/CBT/CB7 漫画包、PPTX/PPT、XPS/OXPS、DjVu、OFD、CAJ，以及 Markdown、DOCX、DOC、RTF 和 HTML/XML/XHTML。CAJ 在导入时会转成 PDF，所以知网下来的文献也能进同一个库。

PDF 是固定版式，字体字号行距那套排版设置对它无效，但工具栏给了缩放、四边裁剪和「将 PDF 转为文本」。裁剪只影响显示，不改原文件；转文本后可以选 OCR 引擎：内置离线的 Tesseract 与 Paddle（官方说法是 Paddle 中文效果好），也能调系统 OCR 或通过插件接入云端 OCR，官方云端 OCR 属专业版权益。转换只对当前这本书生效，不会生成新的 TXT，转完就能接着用听书和全文翻译。漫画包按页渲染，支持双页与从右往左翻页。

### 2. 书架、合集与增量同步

左侧栏固定为书库、收藏、笔记、高亮和回收站，下面能自建书架（官方截图里是学习、工作、娱乐），v2.4.7 又加了「合集」，用来把多本书捆成一组。导入方式不只本地文件：文件夹递归扫描、云端网盘、OPDS 目录、URL、手机的 Wi-Fi 传输，桌面端还有「自动导入文件夹」，同一本书不会重复入库，回收站里的也算已存在。

书库视图可以在封面网格与列表之间切换，列表模式直接摊开作者、出版社和简介，深色界面下同样清楚——书多的时候，靠简介认书比靠封面快。

![列表模式下的书库，作者、出版社与简介一并展示](/GitBoy/images/koodo-reader-ebook-manager-review/05-dark-list.jpg)

同步走增量：只传发生变化的数据，同步过的图书不重复上传；同步时比对本地与云端，上传本地变化、下载云端新增，最后两边一致。数据源包括 Dropbox、OneDrive、Google Drive、百度网盘、115 网盘、阿里云盘、Box、pCloud、MEGA、Yandex Disk、WebDAV、S3 兼容对象存储、FTP、SFTP、SMB、iCloud（仅 macOS 与 iOS）以及自建 Docker。官方文档列了一张平台支持表，网页版不支持 FTP/SFTP/SMB 和几个国内网盘，选之前先对一眼。

![同一个书库在桌面、平板与手机上的界面](/GitBoy/images/koodo-reader-ebook-manager-review/02-multi-device.jpg)

### 3. 排版、标注与导出

阅读页支持单栏、双栏与滚动三种模式，双栏可以设页间距、从偶数页开始渲染、从右往左翻；字体、字号、行距、段距、边距、背景色、文字色、亮度都能单独调，另有夜间模式和主题色，竖排书也支持。v2.4.9 把「自动朗读、速读模式、阅读尺、段落模式」改成按书单独配置，几本书来回切换时不用每次重设。

![目录、阅读选项与底部进度条：排版参数都在侧栏里调](/GitBoy/images/koodo-reader-ebook-manager-review/04-reading-options.jpg)

标注这块：高亮、笔记、书签，笔记可以用 Markdown 或 HTML 写；笔记与高亮能一键导出成 CSV、Markdown、HTML、TXT、PDF，也能同步到 Readwise、Notion、Obsidian、Joplin 等第三方服务，生词还能自动进 Anki 和欧路词典。v2.4.7 起可以把「书 + 笔记 + 高亮 + 书签 + 查词历史」打包成一个书库包，换设备或分享给别人时一次带走。

![阅读页：双栏排版与悬浮工具栏](/GitBoy/images/koodo-reader-ebook-manager-review/03-reading-page.jpg)

### 4. 听书、翻译与自带密钥的 AI

朗读有三种声音来源：系统语音（离线可用）、官方在线语音、插件或 API 接入的自定义语音。官方语音来自 Azure 与 Kokoro，定价页写的是 82 种语言、569 种真人语音，部分语音每天有 2.5 万字符的免费额度，Azure 的消耗是普通语音的 5 倍；小说可以用「多角色朗读」，给旁白、男声、女声、童声各挑一个音色，这项要专业版。

AI 能力包括 AI 问书（针对当前章节）、AI 助手、AI 翻译、AI 词典和 AI 百科，全部用你自己添加的模型：填 API Key、填 OpenAI 兼容的 Endpoint 或选自建网关，配置存在本地。官方文档明确写了请求直连服务商、Koodo Reader 不记录内容，费用按服务商 token 结算。全文翻译和生词释义走官方服务，属专业版。

### 5. 插件市场与自建服务

桌面端和网页版有插件市场，分翻译、词典、语音、OCR 四类。官方插件仓库 koodo-reader/plugins 现在有 80 个插件——翻译 26、词典 21、语音 17、OCR 16（2026-12-06 更新），中文可用的有汉典、汉语国学、百度、有道、欧路这几家的词典条目。插件本质是 JSON 加脚本，写一个粘贴进去就能装。移动端没有插件市场，同样的能力改在「设置 > API 设置」里填。

不想依赖任何网盘的话，可以用 Docker 跑一份：镜像 `ghcr.io/koodo-reader/koodo-reader:master`，网页版默认 80 端口、数据源 8080、KOReader 同步服务器 7200。开了 OPDS 之后，书库能以目录形式喂给别的阅读器；KOReader 同步服务器用的接口和 KOReader 官方一致，墨水屏设备和电脑之间也能对进度。

## 二、适合哪些使用场景？

- **电子书散在下载文件夹、网盘和手机里：** 想合成一个带封面、目录和书架的库，而不是靠文件名认书。
- **电脑看到一半，通勤路上想在手机上接着读：** 进度、高亮、笔记都要跟着走。
- **手上有扫描版 PDF、DjVu 教材或 cbz 漫画：** 希望用同一个阅读器打开，顺手把扫描件转成可重排的文本。
- **想自己掌握同步位置：** 坚果云、群晖、WebDAV、S3 兼容存储都能当数据源，官方文档按网盘给了逐步配置。
- **有 NAS：** Docker 部署一份网页版，顺带拿到 OPDS 和 KOReader 进度同步。
- **笔记要进 Obsidian、Notion、Readwise，生词要进 Anki 或欧路词典：** 官方提供了对应的同步入口。
- **不希望阅读数据被上传：** 桌面书库就是一个普通文件夹，本地优先。

如果只是偶尔看一两本 PDF，系统预览或浏览器其实够用，再装一个客户端反而多一层。

## 三、优点与注意事项

**优点**

- 格式覆盖是它最实在的一项：30 多种格式进同一个库，CAJ、OFD、DjVu 这类国内常见的学术格式也认。
- 本地优先且数据结构简单：桌面书库落在 `~/Library/Application Support/koodo-reader/uploads/data`（macOS）这样的普通目录里，book、cover、config、snapshot 分开存放，备份就是复制文件夹；存储位置可改，也能切换书库。
- 同步渠道多，而且走增量，换设备不用整库重传。
- 中文环境做了细节：界面有简繁中文，词典插件里有汉典、汉语国学、百度、有道，OCR 内置 Paddle。
- 授权清楚：AGPL-3.0，源码公开，可以 Docker 自建，也可以自己写插件。
- 更新节奏稳：v2.4.9 发布于 2026-11-28，从 v2.4.7 到 v2.4.9 补了 OCR 插件、书库包导出、按书配置阅读模式等一批实用项。

**注意事项**

- 分免费版与专业版两档。定价页当前显示专业版 **￥25/年**（标注限时优惠、按年一次性付费、不自动续费），免费版在 Android/iOS 上最多 20 本，桌面端与网页版不限量；全文翻译、生词释义、多角色朗读、官方云端 OCR 属专业版权益。续费与试用条款要看清渠道：定价页顶部写「7 天免费试用和 30 天无理由退款」，而账户文档的退款表里，支付宝/微信渠道（发卡喵、链动小铺）写的是「不支持退款」，App Store 找 Apple、Google Play 48 小时内申请。
- 桌面端是 Electron 应用，安装包 110–150MB，内存占用按 Electron 的常态预期比较稳妥，不适合追求极轻的场景。
- macOS 版没有通过 Gatekeeper 检查，Homebrew 官方 cask 因此从 2026-09-01 起标为停用；从 Releases 下 dmg 安装后，首次打开需要在「系统设置 > 隐私与安全性」里手动放行一次。
- 移动端功能是裁剪过的：没有插件市场，翻译/词典/听书/OCR 走 API 设置；在 PDF 上画批注只在桌面端与网页版提供。
- 账号分「全球」与「中国」两个服务器地区，注册后不互通，切换会退出登录；登录方式为邮箱验证码加 Google、Microsoft、GitHub、Apple 授权，没有密码。
- 网页版若只用浏览器存储，空间不足或被清理时书和笔记会一起丢，官方建议授权本地文件夹或配置同步。
- Android APK 早期用的是开发框架默认密钥签名，官方建议按文档备份书库后换到新签名版本，需要先卸载旧版。
- iOS 与 Google Play 走应用内购买，续费和退款要在商店里办，兑换码入口只在桌面端、网页版和 Android APK 版提供。
- 上面这些来自官方文档与发布说明；同步在弱网下的表现、超大 PDF 的实际渲染速度这类体验项，本文没有实机数据。

## 四、安装方式

### Windows

从官网下载安装包，或用包管理器：

```PowerShell
winget install AppByTroye.KoodoReader
```

```PowerShell
scoop bucket add extras
scoop install extras/koodo-reader
```

另有 x64 便携版 exe 与 zip 包，不想安装可以直接解压运行。

### macOS

从官网或 Releases 下载 dmg，Apple Silicon 与 Intel 分开打包（arm64 / x64）。安装包未公证，首次打开若被拦截，到「系统设置 > 隐私与安全性」点「仍要打开」。

### Linux

```Bash
flatpak install flathub io.github.troyeguo.koodo-reader
```

```Bash
sudo snap install koodo-reader
```

也提供 deb、rpm 与 AppImage。

### Android、iOS 与网页版

Android 有 universal 与 arm64 的 APK（另有 signed 版本）；iOS 走 App Store；不想装客户端，可以先开 web.koodoreader.com 看一眼界面和导入流程，再决定装不装。

### Docker 自建

```Bash
docker run -d --name koodo-reader -p 80:80 -p 8080:8080 -p 7200:7200 \
  -e ENABLE_HTTP_SERVER=false \
  -e SERVER_USERNAME=admin -e SERVER_PASSWORD=换成你的密码 \
  -e ENABLE_OPDS=false -e ENABLE_KOREADER_SERVER=false \
  -v /path/to/host/uploads:/app/uploads \
  ghcr.io/koodo-reader/koodo-reader:master
```

要启用数据源、OPDS 或 KOReader 同步，把对应的 `ENABLE_*` 改成 `true`；自建网页版要连数据源，还得配 `ALLOWED_ORIGINS`，否则网页版连不上任何数据源。官方文档另有 `docker-compose.yml` 与 Docker Secrets 的写法。

## 五、综合评价

Koodo Reader 解决的不只是「读」，而是「读的东西归谁管」。它把散在各处的文件收进一个书库，封面、目录、进度、高亮、笔记都跟着书走，换设备靠增量同步接上；同步位置可以选自己的网盘、NAS 或对象存储，桌面书库本身就是能直接复制的文件夹。对本地电子书多、又不愿意把阅读记录交给某个商店账号的人来说，这套结构比多装一个阅读器有用得多。

功能面上它早过了「能打开 epub」的门槛：PDF 能裁剪、能 OCR 转文本，漫画、DjVu、OFD、CAJ 都进同一个库，标注能导出成 PDF 或 Markdown，听书有真人语音，AI 用自己的密钥。专业版 ￥25/年 换来的主要是官方翻译、生词释义、多角色朗读和云端 OCR，属于「用得上再买」的类型，免费版在桌面端并不限制书库容量，先用桌面端加手机端 20 本的额度试一遍也够判断。

需要提前有心理准备的地方同样明确：macOS 版未公证，首次安装要手动放行；手机端能力是桌面端的子集；两个服务器地区的账号不互通。这些是使用前提，不是功能缺陷——知道就不会在第一次安装时被挡住。

**一句话评价：** 一款把本地电子书真正当书库来管、同步位置由你自己决定的跨平台阅读器，适合书多又不愿意来回折腾文件的人。

---

*资料来源：*

- [Koodo Reader 官方 GitHub 仓库](https://github.com/koodo-reader/koodo-reader)
- [Koodo Reader 官网（简体中文）](https://koodoreader.com/zh)
- [官方定价页：免费版与专业版权益对比](https://koodoreader.com/zh/pricing)
- [官方帮助文档](https://koodoreader.com/zh/document)
- [官方 Releases（v2.4.9）](https://github.com/koodo-reader/koodo-reader/releases)
