---
title: "BentoPDF：文件不用上传，上百个 PDF 工具在浏览器里跑"
description: "BentoPDF 是纯浏览器端处理的 PDF 工具箱，合并、压缩、格式转换、OCR、电子签名都能用，可 Docker 自托管，也能放进内网离线运行。"
pubDate: 2026-12-05T08:13:48+08:00
tags: [效率工具, 开源软件, 自托管]
---

![BentoPDF 首页：工具入口与搜索框](/GitBoy/images/bentopdf-privacy-first-pdf-toolkit-review/01-bentopdf-home.jpg)

处理 PDF 这件事，麻烦往往不在操作本身，而在「把文件交给谁」。装一套桌面软件，为了合并两份文件不值当；用在线转换站，合同、发票、身份证扫描件要先上传到别人的服务器，页面底部还写着「文件 1 小时后自动删除」——删没删、有没有留副本，你无从验证。免费站还常带页数限制、排队、导出带水印。

**BentoPDF** 是一款纯浏览器端运行的 PDF 工具箱。它的做法是把处理逻辑搬到你的浏览器里：文件选中后不离开本机，解析、合并、压缩、转格式、识别文字都在页面内完成，处理完直接下载结果。它既能直接打开官网使用，也能用一条 Docker 命令自托管，或者打包成静态文件丢进内网，完全离线运行。

> 本文依据 BentoPDF 官方 GitHub 仓库的 README、官网工具页、最新发布说明整理，并对官网界面与各工具页做了浏览核对（2026-12-05），属于资料型使用评价，没有逐项跑完上百个工具。功能范围、许可与版本以官方仓库为准。

## 一、核心功能

### 1. 处理链路在浏览器内完成，文件不上传

这是 BentoPDF 与其他在线 PDF 站最本质的区别，也是它整个设计的出发点。官方 README 的说法是「所有处理都发生在你的浏览器里，文件从不上传到服务器」；打开任意工具页，上传区下方也直接写着 "Your files never leave your device"。

支撑这件事的是一组 WebAssembly 模块：页面渲染用 PDF.js，PDF 的创建与改写用 pdf-lib 与 PDFKit，底层结构检查与修复用 qpdf 的 WASM 版本，图像编码用 wasm-vips，Office 文档转换用 LibreOffice 的 WASM 构建，扫描件识别用 Tesseract。这些模块在浏览器里本地执行，服务器只负责把静态页面和脚本发给你，不接触文件内容。

![BentoPDF 的处理链路示意](/GitBoy/images/bentopdf-privacy-first-pdf-toolkit-review/04-local-processing.png)

具体到操作上，这意味着三件事：文件大小不受「上传限制」约束，只受你电脑内存约束；没有排队等待上传下载的时间；断网之后已经加载过的页面仍能继续处理。对经常要处理合同、病历、证件、财务单据的人来说，这一条比功能数量更有价值。

### 2. 页面组织：合并、拆分、排序、拼版

最常用的那批操作都在：合并多个 PDF（保留书签）、按页码范围拆分、拖拽重排或删除页面、提取指定页、旋转单页或全部页面、按任意角度旋转、把多页拼到一页（N-Up）、把一份 PDF 拆成多张纸打印的海报模式、按双面装订顺序重排成小册子、把两个 PDF 交替插页合并、把所有页面拼成一张长图、把多份 PDF 打包成 ZIP。

还有一个「PDF 多工具」页面，把合并、拆分、整理、删除、旋转、加空白页、提取、复制集中在同一个界面里，避免在十几个页面之间来回跳。此外提供 PDF 对比功能，可以把两份文件并排比对差异，适合核对改版前后的合同或标书。

![合并 PDF 工具页：拖入文件即开始处理](/GitBoy/images/bentopdf-privacy-first-pdf-toolkit-review/02-merge-pdf.jpg)

### 3. 格式互转：图片、Office、电子书、邮件

转进 PDF 这一侧，官方列出二十多个入口：JPG、PNG、WebP、BMP、TIFF、SVG、HEIC、PSD 等图片格式，Word、Excel、PowerPoint 与 ODF 系列（ODT/ODS/ODP/ODG）、RTF、CSV、Markdown、纯文本、JSON、XML，以及 EPUB、MOBI、FB2、CBZ 等电子书与漫画格式，还包括 EML、MSG 邮件和 Apple Pages、WordPerfect、WPS、Visio 文档。

转出这一侧同样完整：PDF 转图片（JPG、PNG、WebP、BMP、TIFF）、转 SVG 矢量、转灰度、转文本、转 Markdown、转 JSON、转 CSV、转 Excel、提取表格、提取内嵌图片、转 CBZ 给漫画阅读器用。

值得说明的是 Office 转换的实现方式：它用的是 LibreOffice 的 WebAssembly 版本，因此需要浏览器支持 `SharedArrayBuffer`。官方文档特别提示，这意味着页面必须同时满足跨源隔离与安全上下文两个条件——`http://localhost` 可以，但通过局域网 IP（比如 `http://192.168.x.x`）访问时，通常需要配上 HTTPS 才能用这类转换。自托管时这是最容易踩的一个坑。

### 4. 编辑、表单与签名

PDF 编辑器支持在页面上加批注、高亮、涂黑遮盖、评论、插入图形与图片，也能搜索与浏览。比较少见的是「编辑 PDF 文字」：直接在原文上改字，复用文档里已嵌入的字体，其余版面保持不动——这类功能在桌面软件里常见，在网页工具里不多。

表单方面，可以新建可填写的 PDF 表单（文本框、复选框、下拉框、单选按钮、签名域），也可以直接在浏览器里填写已有表单，官方说明支持 XFA 类型。签名提供两条路径：手写或输入签名图片的普通电子签名，以及基于 X.509 证书（PFX/PEM）的数字签名，官方强调私钥不离开浏览器；另有签名验证工具，可校验证书有效性与文档完整性，并检测文档时间戳。

### 5. 压缩、加密与 OCR

安全与优化这一组工具相当齐全：压缩体积、加密码、去密码、修改打印与复制权限、清除限制、永久涂黑敏感内容、编辑或清除元数据、清理注释与脚本（Sanitize）、修复损坏文件、线性化以便网页快速打开、统一页面尺寸、检测页面尺寸与方向、字体转轮廓、反色、调整背景与文字颜色、加页码与 Bates 编号、页眉页脚、水印、印章、目录生成、书签编辑。

OCR 用 Tesseract 实现：对扫描件识别文字并生成带隐形文字层的新 PDF，识别后可搜索、可复制，同时保留原始外观；支持白名单过滤字符、支持多语言混合文档。工具页写明了它的工作原理，属于官方文档层面的说明，不是我的实测结论。

另外两个值得一提的功能：一个是「PDF 转 PDF/A」，用于长期归档；另一个是「Prepare PDF for AI」，把 PDF 内容抽取成 LlamaIndex 格式的 JSON，供 RAG 或大模型流水线使用。后者算是个前沿小功能——把自己的资料喂给 AI 之前，先在本机把 PDF 转成结构化数据，不用上传原件。

![OCR 工具页：Tesseract 识别与隐形文字层说明](/GitBoy/images/bentopdf-privacy-first-pdf-toolkit-review/03-ocr-pdf.jpg)

## 二、适合哪些使用场景？

- **文件敏感，不能上传：** 合同、发票、证件、病历、内部报表要合并或压缩，不想交给第三方在线站。
- **只是偶尔处理，不想装软件：** 一个月用两三次，装一套几百兆的桌面软件不值当，打开网页就能做。
- **公司或团队需要统一入口：** 用 Docker 起一个内部实例，同事都从内网访问，文件不出公司网络。
- **内网或离线环境：** 医院、政务、金融这类不能连外网的场景，可以打包成离线部署包放进去。
- **要把纸质扫描件变成可搜索文本：** OCR 加隐形文字层，之后能检索、能复制。
- **要给 PDF 加密码、去密码、改权限：** 或者需要基于证书的数字签名与验签。
- **要把文档喂给 AI：** 先在本机转成 Markdown、JSON 或 LlamaIndex 格式，再交给模型处理。

如果只是想把 Word 另存为 PDF，系统自带的打印功能已经够用；这套工具的价值在于「一批零散、格式杂、又不想上传」的处理需求。

## 三、优点与注意事项

**优点**

1. 免费开源，主许可为 AGPL-3.0；需要闭源商用时可另购 79 美元的一次性商业许可。
2. 隐私模型清楚：文件在浏览器内处理，服务端不接收内容，这一点在官网、README 和每个工具页上都一致。
3. 功能面极宽：官网首页实际挂出 118 个工具入口（含同格式的细分入口），官方文档的口径是 50 多个工具，覆盖合并拆分、格式转换、编辑表单、签名加密、OCR、归档。
4. 部署形态灵活：官网直接用、Docker 单容器、静态文件托管、离线内网包四种方式，功能面一致。
5. 维护活跃：截至 2026-12-05，仓库 16,616 星、1,504 个 fork、约 80 位贡献者；最新版本 v2.8.12 于 2026-11-19 发布，代码在 2026-12-04 仍有提交。
6. 界面有简体中文，多语言文案在仓库里维护，中文覆盖标注为完整。
7. 自托管有细节照顾：容器以非 root 的 nginx 运行，支持自定义端口与 PUID/PGID，可按需关闭个别工具、可去掉 GitHub 星标请求。

**需要注意**

1. 它是纯网页应用，没有 Windows / macOS 原生客户端，也不提供移动端 App；离线使用依赖浏览器缓存。
2. Office 文档转换需要 `SharedArrayBuffer`，因此自托管时页面必须处于安全上下文并做跨源隔离；用局域网 IP 直连通常要配 HTTPS。
3. 高级处理模块（PyMuPDF、Ghostscript、CoherentPDF、Tesseract）默认从 jsDelivr CDN 加载，首次使用要联网；完全离线部署需要按文档改成本地路径，仓库提供 `prepare-airgap.sh` 脚本辅助打包。
4. 数字签名工具在需要抓取证书链时依赖一个 CORS 代理，官方给的是 Cloudflare Worker 方案，且默认只允许 bentopdf.com 域名，自托管必须自己改 `ALLOWED_ORIGINS` 再部署。
5. AGPL-3.0 有网络服务条款：如果你把它改造成对外提供的服务，需要按许可公开修改后的源码；闭源场景走商业许可。
6. 发布说明提到 v2.8.11 及更早的 Docker 镜像里带的 nginx 存在若干上游漏洞，v2.8.12 已修复，用镜像部署的应升级到该版本。
7. 「HTML 转 PDF」在官方路线图里，尚未发布，不要当成已有功能。

## 四、安装方式

### 直接用官网

打开 [bentopdf.com](https://www.bentopdf.com/)，选工具、拖文件即可。官网标注免注册、无使用次数限制，页面加载完成后即使断网也能继续处理已打开的工具。

### Docker 自托管（推荐给团队）

官方区分两个镜像：`bentopdf-simple` 是去掉营销页面的自托管版，功能不缩水；`bentopdf` 是带完整首页的商用版，官网自己用的就是后者。

```bash
docker run -p 3000:8080 ghcr.io/alam00000/bentopdf-simple:latest
```

启动后访问 `http://localhost:3000`。容器内监听 8080，以非 root 的 nginx 运行；需要指定用户时可用 `Dockerfile.nonroot` 构建并传入 `PUID` / `PGID`。想关掉某些工具（比如不允许签名），可以在构建时传 `DISABLE_TOOLS="sign-pdf,encrypt-pdf"`，或运行时挂一个 `config.json` 写 `disabledTools`。

### 静态文件托管

从 [Releases](https://github.com/alam00000/bentopdf/releases) 下载 `dist-2.8.12.zip`（约 136 MB，另有 simple 版），解压后用任意静态服务器托管即可，因为整套东西本来就是静态文件：

```bash
cd dist-2.8.12
npx http-server -c-1
```

部署到 Vercel、Netlify、GitHub Pages 也行，仓库另附 `STATIC-HOSTING.md` 说明。注意 Office 转换所需的跨源隔离头要由托管方或反向代理补上。

### 从源码构建

```bash
git clone https://github.com/alam00000/bentopdf.git
cd bentopdf
npm install
npm run build
npm run preview
```

需要 Node.js 18 以上。想改品牌名、Logo、页脚，用 `VITE_BRAND_NAME`、`VITE_BRAND_LOGO`、`VITE_FOOTER_TEXT` 三个构建变量；想让 WASM 文件走内网地址，改 `VITE_WASM_*` 系列变量。

### 完全离线 / 内网部署

仓库带了 `scripts/prepare-airgap.sh`，在有网的机器上把 WASM 包、镜像和静态资源一起下载打包，再拷进隔离网络安装，适合不能连外网的机构环境。

![三种使用方式：官网、Docker、静态文件](/GitBoy/images/bentopdf-privacy-first-pdf-toolkit-review/05-deploy-options.png)

## 五、综合评价

BentoPDF 解决的不是「PDF 功能不够用」，而是「不敢把文件传上去」。市面上的在线 PDF 站功能都很全，但它们的商业模式要求文件先经过自己的服务器；BentoPDF 反过来，把处理能力用 WebAssembly 塞进浏览器，服务器退化成纯粹的文件分发者。这个取舍带来的好处很直接：没有上传等待、没有体积限制、没有「文件 1 小时后删除」的模糊承诺。

功能覆盖面是它另一个强项。上百个工具入口意味着绝大多数零散的 PDF 需求都能在同一个地方解决，不用为合并装一个软件、为转 Word 再装一个。自托管形态也做得比较实在——非 root 运行、可关闭指定工具、提供离线打包脚本、区分自托管版与商用版镜像，这些都是实际部署时才会被想到的细节。

需要提醒的是它的边界：纯网页形态意味着没有原生客户端，重度批处理不如命令行工具顺手；Office 转换依赖浏览器的跨源隔离，局域网部署不配 HTTPS 就会失效；数字签名要额外部署一个 CORS 代理。这些都不是功能缺陷，而是「纯前端」这条路线必然带来的使用前提，部署前先看清就不会踩坑。

**一句话评价：** 一个把「文件不上传」当成架构前提而不是营销话术的开源 PDF 工具箱，功能面够宽，自托管和离线部署都有现成路径，适合手头常有敏感文档要处理的人。

---

*资料来源：*

- [BentoPDF 官方 GitHub 仓库](https://github.com/alam00000/bentopdf)
- [BentoPDF 官网](https://www.bentopdf.com/)
- [BentoPDF 官方文档](https://www.bentopdf.com/docs)
- [BentoPDF Releases（含静态部署包）](https://github.com/alam00000/bentopdf/releases)
- [BentoPDF 许可说明](https://www.bentopdf.com/licensing)
