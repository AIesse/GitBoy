---
title: "Reactive Resume：免费开源的简历制作工具，写简历、查 ATS、投递跟踪和求职信一个网页全包"
description: "免费开源的简历制作与求职管理工具 Reactive Resume：18 套模板、PDF/Word 导出、ATS 可读性检查、投递追踪和自带密钥的 AI 助手，也能 Docker 自托管。"
pubDate: 2026-12-22T08:21:02+08:00
tags: [效率工具, 开源软件, 自部署]
---

![Reactive Resume 编辑器：左侧填写资料，右侧实时显示简历页面](/GitBoy/images/reactive-resume-free-resume-builder-review/01-editor.jpg)

找工作改简历，麻烦几乎都一样：Word 里调好的排版，换台电脑就串行；导出的 PDF 自己看着正常，招聘系统解析出来却顺序错乱；不少在线简历工具免费模板只有一两套，想下载干净文件得先开会员；同时投十几家公司，哪份简历发给了哪家、下一轮该跟进谁，只能靠表格和记忆。

**Reactive Resume** 是一款免费开源的简历制作与求职管理工具。它在浏览器里提供左右分栏的实时编辑器：左侧写内容，右侧就是最终页面。内置 18 套模板，支持导出 PDF、Word、OpenDocument、Markdown 和 JSON，提供按招聘系统（ATS）解析规则做的可读性检查、独立的求职信、投递记录看板和可选的 AI 助手。官方托管版 rxresu.me 免费使用，也可以用 Docker 跑在自己的服务器上。

> 本文依据 Reactive Resume 官方 GitHub 仓库说明、官方文档 docs.rxresu.me 与发布信息整理（数据核对时间 2026-12-22），属于资料型使用评价，未逐项实机测试，界面与功能以官方最新版本为准。

## 一、核心功能

### 1. 一个编辑器，四种模式

v6 版本把编辑界面收成一个编辑器，顶部用 Write、Design、Check、Share 四个模式切换（也可以按数字键 1–4）：

- **Write** 管内容：左侧是章节大纲，从 Basics（姓名、照片、联系方式、自定义字段）到 Summary、Education、Experience 等章节；在右侧页面上点某一块，左侧会自动跳到对应位置编辑。
- **Design** 管外观：Template、Layout、Entries、Typography、Color、Page、Custom CSS 分组排列，右侧页面随输入实时更新。
- **Check** 做投递前检查，下一节展开。
- **Share** 负责发布公开网页链接。

官方文档写明，编辑时自动保存，支持最多 200 步撤销，未保存的草稿可在本地恢复，还能给版本命名（比如“发给某某公司的版本”）并随时恢复。

![自绘示意图：Reactive Resume 从新建到导出或分享的五个环节](/GitBoy/images/reactive-resume-free-resume-builder-review/09-workflow.jpg)

### 2. 18 套模板与页面定制

![Design 模式的模板库：18 套模板用你自己的内容实时预览](/GitBoy/images/reactive-resume-free-resume-builder-review/03-templates.jpg)

模板库按单栏（10 套）、双栏（8 套）、ATS 友好（10 套）筛选，每张缩略图都用当前简历的真实内容渲染，切换模板不会改动内容。官方文档写明，可以调整字体（含自定义字体）、颜色、A4 或 Letter 纸张、左右侧栏、行距和字号；内容超出一页时，可通过密度、页边距、字号收进页面；Custom CSS 支持在页面上直接选取元素写自定义样式。

文档库（Documents）把简历和求职信放在同一个页面，用 All、Resumes、Letters 标签切换，支持搜索、按最近编辑排序、标签筛选、网格或列表视图。删除的文档进入回收站，30 天内可以恢复，也能提前彻底删除。

![Documents 文档库：多份简历用同一个账户管理，支持标签与网格、列表视图](/GitBoy/images/reactive-resume-free-resume-builder-review/02-documents.jpg)

### 3. 导入、导出与版本记录

导入支持几种常见来源：Reactive Resume 自己的 JSON、JSON Resume 标准文件、LinkedIn 数据导出包（zip）、PDF 和 Word（.docx）。官方文档写明：

- JSON、JSON Resume 和 LinkedIn 导出不需要 AI；
- PDF 在网页端可以选择“在本机读取（免费）”，也可以交给已连接的 AI 服务读取，文件上限 10 MB、文本层最多 30 页；
- Word（.docx）必须由已连接的 AI 服务读取，上限 10 MB，旧版 .doc 不支持；
- 扫描版 PDF（整页是图片）没有文本层，无法用本地读取方式导入。

导出方面，编辑器右上角的 Download PDF 一键下载 PDF，下拉菜单里还有 Word（.docx）、OpenDocument（.odt）、Markdown 和 JSON，文件名按简历上的姓名自动生成，例如 David-Kowalski-Resume.pdf。文档写明 PDF 保留模板、字体、颜色和分页；Word 与 OpenDocument 是可编辑的简化版式，不含照片；JSON 保存全部内容、设计设置与私有备注，适合当备份，不适合发给招聘方。

版本方面，历史记录可以查看、命名、预览和恢复；恢复到旧版本后，恢复前的状态会自动存成 Before restore 版本，可以再退回来。官方还说明，投递记录关联简历或求职信并进入 Applied 及之后阶段时，会自动保存一份“Sent to 公司”的版本，之后修改不影响已发出的版本。

### 4. Check：ATS 可读性检查与岗位匹配

![Check 模式：先给出可读性结论，再把每条问题钉在对应行上](/GitBoy/images/reactive-resume-free-resume-builder-review/04-check.jpg)

这是 Reactive Resume 区别于普通简历排版工具的地方。Check 模式共有 23 项检查，分成五类：联系方式、日期、版式、章节标题和写作。比如姓名、邮箱、电话、所在地是否齐全，经历和学历是否都有日期且日期没有倒退，正文顺序是否整齐（侧栏或多栏会不会被打散），标题是不是招聘系统常见的 Experience、Education、Skills，每段经历有没有写清做了什么。文档特别说明，章节标题检查只对英文简历运行，所以非英文简历是 22 项。官方文档也写明：这个分数衡量的是软件能否可靠读取简历，和“会不会被录用”没有直接关系。

每条问题会以编号卡片列出，并在页面边缘用相同的编号标出来；不少问题能一键修复，比如隐藏照片、改成单栏、换成标准标题，修完可以撤销。不想改的可以选择 Ignore 或 Keep，被忽略的项不再计入分数。底部的“See what a parser reads”能把简历 PDF 被解析出来的纯文本按顺序显示出来，方便看有没有内容跑到错误的位置。还可以勾选“Also check the exported PDF”，在浏览器里本地生成真正的 PDF 再跑一遍完整文件检查，报告给出 100 分制总分和五项分类得分。

同一屏里的 Job match 标签用来对照岗位描述：把招聘信息粘贴进来，它会列出哪些关键词在简历里已经出现、哪些还没出现。文档说明这是词项比对，不是匹配度判断，招聘方名称、岗位名称、地点以及薪资福利之类的内容会被排除。缺失项可以一键加到技能栏，或者交给助手改写，也可以标记“对我不成立”后隐藏。

官方还提供一个免登录的公开 ATS 检查器 rxresu.me/ats-checker：PDF 在浏览器本地解析、不上传，支持任意工具导出的 PDF（不超过 25 MB、非加密文件，只检查前 30 页）。

### 5. 求职信与投递记录

![求职信是独立文档，可引用关联简历的发件人信息与设计](/GitBoy/images/reactive-resume-free-resume-builder-review/06-cover-letter.jpg)

v6 里求职信（Cover Letter）是独立文档，有自己的 Write 和 Design 模式、导出选项和历史记录。你可以把求职信关联到某份简历，发件人信息、联系方式和版式会跟着简历同步，也可以让它用自己的设计。从某条投递记录里新建求职信时，收件人（公司、联系人）会自动带入，只需要写正文；新信件还可以选择沿用之前某封信的正文，原信件不受影响。

Applications（投递管理）提供 List、Board、Calendar、Insights 四种视图。默认阶段是 Saved（已收藏未投）、Applied（已投递）、Screening（筛选初聊）、Interview（面试中）、Offer（已发录用），结束的投递用原因关闭（接受 offer、未通过、自己撤回、接受别家、没有回复）。阶段可以改名、改色、重排，也能新增自定义阶段。文档写明，列表会按“下一步”排序：即将到来的面试、offer 截止日期、需要跟进的事项排在前面；超过 10 天没有回复，或在 Applied、Screening 停留满 10 天，会出现在跟进提醒里；Needs you 过滤器只显示需要你处理的那几条。日历里能看到面试安排，面试支持导出 .ics 文件放进自己的日历；投递记录支持 CSV 导入导出，选择多条还能批量打标签、移动阶段或关闭。

![Applications 列表视图：阶段、下一步、已发送的文件一目了然](/GitBoy/images/reactive-resume-free-resume-builder-review/05-applications.jpg)

Career 是 v6 延续出来的求职工作区，包含 Coach（对话式教练）、Knowledge（经历事实与偏好）、Offers（多个 offer 并排比较），以及每条投递记录自己的工作区（Fit、Apply、Interview prep、Practice、Debrief、Messages、Library）。官方文档强调，不接 AI 也可以手动使用其中的准备流程。

### 6. 可选 AI 助手与分享控制

![Assistant 面板停在编辑器右侧，它给出的是可逐条接受或拒绝的修改建议](/GitBoy/images/reactive-resume-free-resume-builder-review/07-assistant.jpg)

Reactive Resume 本身不内置 AI 模型。要用助手，需要到“设置 → AI”里添加自己的服务商：文档列出 OpenAI、Anthropic、Google Gemini、OpenRouter、Ollama 等，也支持 OpenAI 兼容的自定义地址，本地 Ollama 或 LM Studio 这类不需要 key 的服务可以留空；费用由你直接向服务商支付。自托管的实例，管理员可以配置共享的 AI 服务和网页搜索服务，普通用户不用自己填 key。助手会先给出改动文本和理由，由你逐条接受或拒绝；也可以对选中的文字点 Improve、在 Check 的 Writing 标签里做写作审阅（最多 120 条要点或段落），或根据简历和岗位描述起草求职信。文档明确，写作审阅的建议不会改变 Check 分数。

![Share 模式：发布公开链接、查看 30 天访问与下载统计、设置隐私选项](/GitBoy/images/reactive-resume-free-resume-builder-review/08-share.jpg)

Share 模式可以把简历发布成公开网页：自定义链接地址，可设置访问密码、隐藏联系方式、选择是否允许搜索引擎收录（默认关闭）、是否允许访客下载 PDF（默认允许）和 Word（默认关闭），并显示最近 30 天的浏览与下载次数。官方文档写明，一份简历可以设为主要简历（Primary resume），通过 rx.cv 短链接和绑定的自有域名打开；改地址后旧链接会继续跳转 30 天。

在账户层面，官方定位是免费、无广告、无追踪、没有付费档位（no paid tier）：支持 Passkey、两步验证、Google、GitHub、LinkedIn 等登录方式，可以导出账户全部数据，也可以随时删除账户。界面支持 55 种语言和浅色、深色主题。

## 二、适合哪些使用场景？

- **同时投多个岗位：** 需要为不同岗位准备不同版本简历和求职信，又要清楚哪份发给了哪家公司。
- **担心简历过不了招聘系统：** 投递前想确认 PDF 的文本能不能被解析、标题和日期是否规范。
- **不想为下载 PDF 付费：** 官方明确没有付费档位，模板、导出、检查、投递追踪都在免费范围内。
- **求职季要跟进度：** 投递列表、面试日历、跟进提醒和简单的转化数据在一个地方看完。
- **在意隐私或想完全掌控数据：** 可以用 Docker 部署在自己的服务器或 NAS 上，数据存在自己的 PostgreSQL 里。
- **习惯在手机或平板上改简历：** 官方提供 iOS 和 Android 原生应用。

如果一年只改一次简历、对版式也没有要求，用熟悉的 Word 模板或现成文档可能更省事，不必专门迁到新工具。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可证，46,775 颗星；官方明确无广告、无追踪、没有付费档位，主要靠捐赠维持。
2. 写、排版、检查、分享收在一个编辑器里，左右分栏实时预览，自动保存，最多 200 步撤销，支持命名版本和恢复。
3. 导出格式齐全：PDF、Word、OpenDocument、Markdown、JSON；公开链接可以加密码、隐藏联系方式和关闭访客下载。
4. ATS 检查和岗位匹配不需要 AI，在浏览器里完成；还有免登录的公开 ATS 检查器，可以检查其他工具导出的 PDF。
5. 更新活跃、可选部署方式多：最新版本 v6.1.3（2026-12-17），Android 应用 1.0.3（2026-12-19）；除了官方托管站，还支持 Docker、Vercel、Cloudflare Workers、Kubernetes。

**需要留意**

1. AI 功能需要自己连接服务商并承担相应费用，官方托管站不内置模型；Word 导入与 AI 写作审阅依赖 AI 服务，不连接时其余功能照常可用。
2. 自托管需要 PostgreSQL 和上传存储（本地目录或 S3 兼容存储），官方建议至少 1 核 CPU、1 GB 内存，数据库同机时留 2 GB；对外提供服务还需要配置 HTTPS 反向代理。Cloudflare Workers 方案要求 Workers 付费计划。
3. Word 和 OpenDocument 导出是简化后的可编辑版式，不含照片，和 PDF 不会完全一致。
4. Check 的分数只表示软件读取简历文本的可靠程度，不代表录用概率；英文简历有 23 项检查，其他语言为 22 项。
5. 从 v5 升级到 v6 涉及数据库迁移，旧的视觉样式规则需要手动转换，API 和 MCP 集成也有变化，升级前应备份并按官方迁移文档操作。
6. 投递追踪会保存简历、求职信、联系人和面试记录，属于比较完整的个人求职档案，公开分享前要检查隐私选项。

## 四、安装方式

### 1. 在线版与手机应用

最省事的是直接用官方托管版：打开 [rxresu.me](https://rxresu.me) 注册免费账号。可以用邮箱注册，也可以选 Google、GitHub 等已有账号登录。

不想先注册的话，可以先看官方公开页面：

- 18 套模板与样例 PDF：`https://rxresu.me/resume-templates`
- 免登录 ATS 检查器：`https://rxresu.me/ats-checker`

README 提供了 App Store 和 Google Play 的下载入口（短链 go.rx.cv/ios、go.rx.cv/android）。官方文档说明，原生应用同样提供投递管理的四种视图，字体和图片已缓存时可离线导出本地 PDF。

### 2. Docker 自托管

官方 Docker 文档给出的最小部署是“应用 + PostgreSQL”两个容器，下面按文档步骤整理。

在服务器上建目录，准备 `.env`（`AUTH_SECRET` 用 `openssl rand -hex 32` 生成，数据库密码在 `POSTGRES_PASSWORD` 与 `DATABASE_URL` 里保持一致）：

```bash
mkdir reactive-resume && cd reactive-resume
openssl rand -hex 32
```

```
APP_URL="http://localhost:3000"
POSTGRES_PASSWORD="换成你的数据库密码"
DATABASE_URL="postgresql://postgres:换成你的数据库密码@postgres:5432/postgres"
AUTH_SECRET="把生成的值填进来"
```

在 `.env` 同目录写 `compose.yml`：

```yaml
services:
  postgres:
    image: postgres:19
    restart: unless-stopped
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d postgres"]
      interval: 10s
      timeout: 5s
      retries: 10

  reactive-resume:
    image: amruthpillai/reactive-resume:latest
    restart: unless-stopped
    ports:
      - "3000:3000"
    env_file: .env
    volumes:
      - reactive_resume_data:/app/data
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
  reactive_resume_data:
```

启动并等待健康检查通过：

```bash
docker compose up -d --wait --wait-timeout 180
curl http://localhost:3000/api/health
```

首次启动会自动建表。打开 `APP_URL`（示例里是 http://localhost:3000）创建第一个账号；确认自己的账号可用后，在 `.env` 加一行 `FLAG_DISABLE_SIGNUPS="true"` 并执行 `docker compose up -d`，关闭新用户注册。镜像同时发布在 Docker Hub（`amruthpillai/reactive-resume`）和 GitHub Container Registry（`ghcr.io/reactive-resume/reactive-resume`），提供 linux/amd64 与 linux/arm64 版本，树莓派 4 及以上（64 位系统）也能跑。对外使用时把 `APP_URL` 改成实际的 https 地址并配好反向代理，文档提醒 `APP_URL` 必须与浏览器地址栏完全一致，否则登录跳转和会话会出问题。

### 3. 从源码构建与其他平台

想直接从仓库起一套带 Redis 和 SeaweedFS 的环境，可以用仓库自带的 compose：

```bash
git clone --depth=1 https://github.com/reactive-resume/reactive-resume.git
cd reactive-resume
cp .env.example .env   # 填好 APP_URL、AUTH_SECRET、ENCRYPTION_SECRET
docker compose up -d --build
```

README 还列出 Vercel（自动开通 Neon PostgreSQL、Blob 存储、Upstash Redis）、Cloudflare Workers（需要 Workers Paid，自备 PostgreSQL）、Kubernetes 以及 Hostinger 一键部署模板（托管费用约 $6.49/月起，由第三方主机商提供）。Synology 与 UGREEN NAS 另有社区作者维护的 Docker 图文指南。

官方项目地址：[github.com/reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume)

## 五、综合评价

Reactive Resume 切中的是求职里最琐碎、又最容易吃亏的几件事：排版反复调整、不知道简历能不能被招聘系统读出来、为下载 PDF 付费、投递记录散落在各处。它把这些放进一个免费开源的应用里：左侧写、右侧看，Write 写完切到 Design 选模板，再用 Check 把格式问题逐条修掉，导出 PDF 之后还有投递列表、面试日历和跟进提醒接手后面的流程。

它的边界也写得很清楚：AI 只是可选项，需要用户自己接服务商；Check 的分数只针对“机器能否读懂文本”，不做录用保证。对大多数普通求职者来说，不用 AI、不付钱就能把简历做出来、检查好、发出去并跟踪进展；愿意自己部署的话，Docker 加 PostgreSQL 就能把整套工具和数据放到自己的服务器或 NAS 上。

**一句话评价：** 一款免费开源、没有付费墙的简历制作与求职管理工具，模板、ATS 可读性检查、投递追踪和可自托管都齐全，适合正在集中投递简历的人。

---

*资料来源：*

- [Reactive Resume 官方 GitHub 仓库](https://github.com/reactive-resume/reactive-resume)
- [Reactive Resume 官方在线版](https://rxresu.me)
- [Reactive Resume 官方文档](https://docs.rxresu.me)
- [Reactive Resume 官方 Releases](https://github.com/reactive-resume/reactive-resume/releases)
- [Reactive Resume 官方模板库](https://rxresu.me/resume-templates)
