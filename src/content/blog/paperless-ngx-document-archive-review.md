---
title: "Paperless-ngx：一柜子票据合同，扫进来就能搜到"
description: "Paperless-ngx 是开源自托管的文档管理系统，扫码文件自动 OCR 成可全文检索的档案。本文整理它的功能、适用场景、注意事项与部署方式。"
pubDate: 2026-12-08T09:33:38+08:00
tags: [自托管, 效率工具, 开源软件]
---

![Paperless-ngx 文档列表：缩略图卡片式布局，标签以彩色方块标在右上角](/GitBoy/images/paperless-ngx-document-archive-review/01-documents-list.jpg)

家里的纸，几乎没有人真的整理过：装修合同在抽屉最底下，家电保修卡塞在说明书里，体检报告和发票混在一个塑料袋，孩子的入学材料又是一摞。等到要用的时候，翻箱倒柜找不到，只好去翻手机相册——相册里倒是拍了，但按拍摄日期堆着，和几千张生活照混在一起，靠肉眼一张张划。

**Paperless-ngx 是一款开源自托管的文档管理系统**，用 Python（后端 Django）和 Angular（前端）写成，遵守 GPL-3.0。它做的事说得很直白：把纸质文件变成可以搜索的线上档案——扫描件、手机拍的 PDF、Word 和 Excel 文件都能收进来，自动做 OCR，自动打上标签、通信方和文档类型，然后在浏览器里用关键词直接搜出来。文件本身以普通形式存在你自己的硬盘上，数据库只记录索引和元数据。

> 本文依据 Paperless-ngx 官方 GitHub 仓库、官方文档站 docs.paperless-ngx.com 与 GitHub Releases 的发布说明整理，属于资料型使用评价：功能、默认值和配置项以官方文档为准，未在本机逐项部署实测。文中提到的 AI、邮件摄取等可选功能均以官方文档描述为准，实际效果取决于你的模型与邮箱环境。

## 一、核心功能

### 1. 四条入口，把文件送进档案库

最常用的入口是**消费目录**（consume directory）：一个后台进程持续监视这个文件夹，往里丢文件，它就会自动解析、OCR、建索引，然后归档到媒体目录。配合 Samba 共享或者 FTP，老式扫描仪按一下扫描键，纸上的东西就直接进了档案库，不用开电脑操作任何软件。

第二条是**网页上传**：仪表盘上有上传按钮，也支持把文件拖到应用任意位置。第三条是**邮件摄取**：在设置里配好邮箱账户和邮件规则，系统会定期拉取新邮件，把匹配的附件消费掉，然后按规则把邮件标记为已读、删掉、加旗标、移动到文件夹，或者打上自定义标签。文档写明邮件检查默认每 10 分钟一次，可用 `PAPERLESS_EMAIL_TASK_CRON` 调整。第四条是 REST API，适合把别的系统接进来。

需要提前知道一点：文件被消费之后会从消费目录里消失，被移进 Paperless 自己管理的文件结构。所以消费目录只能当临时中转站，别把它当长期存放的地方。

### 2. OCR 与 PDF/A 归档

没有文字层的扫描件，会交给 Tesseract 做 OCR，文档写明支持**一百多种语言**。OCR 结果直接嵌入 PDF，所以你搜到的词能被高亮定位到页面上。

默认 OCR 语言是英文（`PAPERLESS_OCR_LANGUAGE` 默认 `eng`）。处理中文资料要显式改成 `chi_sim`——文档特别提醒，语言代码里带横线的写法要用下划线，写成 `chi_sim` 而不是 `chi-sim`；如果要同时识别中英混排，可以组合成 `chi_sim+eng`，代价是更吃 CPU。不是默认装的语言，还要在 `PAPERLESS_OCR_LANGUAGES` 里声明，Docker 部署才会在启动时下载对应语言包。

归档方面，系统会为每份文档生成一份 **PDF/A** 副本（PDF/A 是为长期保存设计的格式），**原始文件始终保留、不被覆盖**。`PAPERLESS_ARCHIVE_FILE_GENERATION` 默认是 `auto`：对本来就是数字生成的文档不额外生成归档版本，扫描件才会生成。

### 3. 搜索：先想起关键词，再去找文件

Paperless-ngx 的检索不是"按文件名找"，而是全文搜索：输入关键词，结果按相关度排序，命中的片段直接高亮，输入时还有自动补全提示文档里出现过的词。除了关键词，"More like this" 能拿一份文档去找内容相近的其他文档。

![搜索结果页：左侧是筛选器，右侧列表标出命中片段与相关度](/GitBoy/images/paperless-ngx-document-archive-review/03-search.jpg)

搜索之上还有**保存视图**：把一套筛选条件（比如"未付款的账单""税务文件""最近添加"）存下来，钉在仪表盘或侧边栏上，下次点一下就到位。仪表盘右侧是统计面板：收件箱里还有几份、总文档数、累计字符数、各文件类型的占比、标签与通信方的数量。

![仪表盘：保存视图、最近添加的文档卡片与右侧统计面板](/GitBoy/images/paperless-ngx-document-archive-review/02-dashboard.jpg)

### 4. 自动分类：先用机器学习，AI 是可选项

新文档入库前，系统会用**基于机器学习的分类器**（不是大模型）猜测它该属于哪个标签、哪个通信方、哪种文档类型、哪条存储路径。这个分类器是拿你库里已有的文档训练出来的，所以用得越久越准。带 inbox 标签的文档打开时会自动请求一次建议，如果觉得吵，可以在设置里关掉自动请求，改成手动点"Suggest"。

v3 系列把**大模型能力**做成了可选功能，且默认关闭：可以启用 AI 增强建议（让 LLM 建议标题、日期、标签、通信方、类型和存储路径）、文档对话，以及基于 embedding 的相似文档检索。后端支持本地 Ollama，也支持任何 OpenAI 兼容 API；嵌入后端另可选 `huggingface`，完全本地跑，首次使用会下载模型到数据目录。

这里有一条必须讲清楚的前提：官方文档明确写着，启用 AI 会把**文档内容和元数据发送给你配置的 LLM 后端**。用远程 API 就意味着文件离开自己的服务器，还可能有调用费用。想守住"文件不出门"这条线，就用 Ollama 或自建的兼容网关。另外，文档内容是以"不可信数据"的身份交给模型的，如果有内网地址泄露的顾虑，可以把 `PAPERLESS_AI_LLM_ALLOW_INTERNAL_ENDPOINTS` 设为 `false`，禁止请求内网端点。

### 5. 多人、权限与流程

它不是单人玩具。系统带一套完整的**多用户权限**：既能给全局权限，也能精确到单份文档或单个对象。支持自定义字段（多种数据类型）、同一份文档存多个版本、可设置过期时间的公开分享链接、回收站（默认保留 30 天，`PAPERLESS_EMPTY_TRASH_DELAY`）。

流水线还能用**工作流**细化：在什么条件下、对哪类文档、自动执行哪些动作。v3.5.0 的发布说明里有一项 `Feature: manual workflow trigger`，也就是工作流除了自动触发，也能手动跑一次。审计日志从 2.7 起默认开启，谁改了哪份文档有记录可查。

![批量编辑：一次给多份文档设置标签、通信方、文档类型与权限](/GitBoy/images/paperless-ngx-document-archive-review/04-bulk-edit.jpg)

手机端不用装 App，网页本身就是响应式的：同一套仪表盘、保存视图和文档卡片，在手机浏览器里会自动收成单列，适合在外面拍完发票直接上传。

![手机浏览器里的同一套界面：保存视图、最近添加与文档卡片自动改为单列](/GitBoy/images/paperless-ngx-document-archive-review/05-mobile.jpg)

## 二、适合哪些使用场景？

- **家里纸质文件长期堆积：** 合同、发票、保修单、体检报告、学历材料，想一次性扫进来，以后靠搜的。
- **小公司或工作室要归档票据：** 报销单、采购发票、租赁合同按通信方和类型归好，报税和查账时不用翻箱子。
- **已经有扫描仪或 NAS：** 想给扫描仪配一个"按下就归档"的后端，文件留在自己盘上。
- **手机拍照代替扫描：** 用手机拍完上传，靠 OCR 把照片里的文字变成能搜的内容。
- **不想把家庭财务、医疗记录放到第三方云笔记：** 数据目录在自己手里，删库就是删库。
- **需要多人共用又怕乱：** 家人或同事各用各的账号，权限按文档分配。

如果一年只有几张纸要存、也没有检索需求，手机相册加文件夹其实够用，专门部署一个服务反而是负担。

## 三、优点与注意事项

**优点**

- 开源、免费、许可清楚（GPL-3.0），数据存在自己的硬盘上，不经过第三方云。
- OCR 覆盖一百多种语言，中文可以按 `chi_sim` 单独配置；识别结果内嵌进 PDF，搜到就能定位到页面。
- 原始文件永不覆盖，同时生成 PDF/A 长期保存副本，归档这件事有备份思路。
- 检索体验完整：全文搜索、自动补全、相关度排序、高亮、相似文档、保存视图。
- 入口多：消费目录、拖拽上传、邮件、API，扫描仪和手机都能接进来。
- 自动分类用本地机器学习，不联网也能用；AI 功能独立开关，不强绑模型。
- 多用户权限、工作流、审计日志、回收站齐全，家庭用到小团队都够。
- 官方有在线演示站（demo.paperless-ngx.com，账号密码都是 demo），可以先看界面再决定装不装。

**注意事项**

- 官方推荐用 Docker 部署，需要先装好 Docker 和 Docker Compose；不想碰命令行的话，这个门槛是实打实的。
- 中文 OCR 不是默认配置，要自己设 `PAPERLESS_OCR_LANGUAGE` 并声明语言包，否则中文扫描件搜不出来。
- Word、Excel、PowerPoint 这类 Office 文档的解析依赖可选的 Apache Tika 服务，普通 compose 模板不带，要选文件名里带 `-tika` 的那份。
- 启用 AI 功能会把文档内容发给你配的模型后端；用远程 API 前，先想清楚这些文件能不能出门。
- 消费目录里的文件会被移走，别把唯一一份原始文件放在那里等它"处理"。
- 重复文件默认**不会**被拒绝，只会记一条警告日志；想恢复旧行为，得设 `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true`。
- 备份要做三份：媒体目录、数据目录、数据库。只备份扫描件，重建索引和元数据会很麻烦。
- 版本迭代很快，`main` 分支和最新 release 之间常有差异，配置项以对应版本文档为准。

## 四、安装方式

官方给了两条主要路线：交互式安装脚本，和手动 Docker Compose。

### 1. 一键安装脚本（推荐给大多数人）

前提是本机已经装好 Docker 和 Docker Compose。脚本会问几个问题，生成配置文件、拉镜像、起容器，并顺手建好超级用户：

```bash
bash -c "$(curl --location --silent --show-error https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/install-paperless-ngx.sh)"
```

装完访问 `http://127.0.0.1:8000`（端口按你的配置），用脚本里设的账号登录。macOS 上跑这个脚本，文档提示需要 GNU sed 和 wget。

### 2. 手动 Docker Compose

进仓库的 `docker/compose` 目录，按数据库选一份 `docker-compose.*.yml` 存成 `docker-compose.yml`，同时把 `docker-compose.env` 和 `.env` 放到同一目录。官方建议新装用 PostgreSQL，需要 Office 文档解析就选文件名带 `-tika` 的那份。

然后改两处最常见的配置：把 `consume`、`media` 的挂载路径换成自己机器上的目录，端口按需要改。

```yaml
volumes:
  - /home/you/paperless-inbox:/usr/src/paperless/consume
  - /home/you/paperless-media:/usr/src/paperless/media
ports:
  - 8010:8000
```

宿主用户和容器用户对不上时，还要在 `docker-compose.env` 里设 `USERMAP_UID` 和 `USERMAP_GID`（用 `id -u`、`id -g` 取），否则消费目录写不进去。之后拉镜像、起服务：

```bash
docker compose pull
docker compose up -d
```

### 3. 中文 OCR 的最小配置

在 `docker-compose.env` 里加上这两行，重建容器后中文扫描件才认得出来：

```bash
PAPERLESS_OCR_LANGUAGE=chi_sim+eng
PAPERLESS_OCR_LANGUAGES=chi_sim
```

注意：一旦通过 `PAPERLESS_OCR_LANGUAGES` 指定了额外语言，容器就不能以 rootless 方式运行——这是官方文档里明确写出的限制。

## 五、综合评价

Paperless-ngx 解决的是一个特别朴素的问题：纸上的东西，进了柜子就等于失踪。它没有把重点放在花哨的界面上，而是把"扫进来—认得出—找得到"这条链路做完整：消费目录解决入口，OCR 解决可搜索，标签和通信方解决归类，保存视图解决复用。

它也不是零门槛的工具。要装 Docker、要改配置、中文 OCR 要单独开、Office 文档要额外的 Tika 服务、想用 AI 还得自己准备模型后端。但对愿意花一个下午把它跑起来的人来说，之后的收益是持续的：找一份三年前的合同，从翻三个抽屉变成敲四个字。

这类自托管工具的价值不在功能数量，而在数据归属。文件留在自己的盘上，删掉一个目录就是真的删掉了，不用去后台找"注销账号"的入口。

**一句话评价：** 一个把纸质文件变成可搜索本地档案的开源系统，功能完整、更新勤快、数据自己拿着，代价是要愿意动手部署和调配置。

---

*资料来源：*

- [Paperless-ngx 官方 GitHub 仓库](https://github.com/paperless-ngx/paperless-ngx)
- [Paperless-ngx 官方文档站](https://docs.paperless-ngx.com/)
- [官方功能与截图说明](https://docs.paperless-ngx.com/#features)
- [官方 Releases（最新 v3.5.1，2026-11-18）](https://github.com/paperless-ngx/paperless-ngx/releases)
- [GPL-3.0 许可证原文](https://github.com/paperless-ngx/paperless-ngx/blob/main/LICENSE)
