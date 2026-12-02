---
title: "Linkwarden：把收藏的网页一起存下来的自托管书签库"
description: "自托管开源书签管理器 Linkwarden 的存档机制、协作权限、全文搜索与部署方式，附优缺点与安装步骤。"
pubDate: 2026-12-02T09:16:03+08:00
tags: [自托管, 效率工具, 开源软件]
---

![Linkwarden 网页端仪表盘与移动端界面](/GitBoy/images/linkwarden-bookmark-manager-review/01-linkwarden-hero.jpg)

浏览器收藏夹里塞几百条链接之后，它基本就失去作用了：名字是随手起的，目录是三层嵌套的，真正想找回某篇文章时，还是得靠搜索引擎重新搜一遍。更麻烦的是，收藏夹存的其实只是一个地址——站点改版、域名过期、文章被下架，这条记录就变成一行打不开的死链。Pocket 在 2025 年停止服务时，不少人才第一次意识到，自己那份"稍后读"清单一直寄存在别人的服务器上。

**Linkwarden 是一个自托管的开源协作书签管理器**，它在保存链接地址的同时，把页面本身也抓下来，存成可读正文、单文件 HTML、整页截图和 PDF 四种副本，再配上集合、标签、全文搜索与多人协作。换句话说，它想解决的不是"把网址记在哪里"，而是"页面消失之后还能不能看到内容"。

> 本文依据 Linkwarden 官方 GitHub 仓库（README、docker-compose.yml、LICENSE）、官方文档站 docs.linkwarden.app、v2.17.0 发布说明与官网定价页整理，属于资料型评价。笔者未在自建实例上跑通完整流程，因此不写"实测"结论；凡涉及具体行为，均以官方文档写明的内容为准，版本号与价格以查询当日（2026-12-02）官方页面为准。

## 一、核心功能

### 1. 存下来的不只是网址，而是页面副本

这是 Linkwarden 与其他书签工具最本质的差别。按官方文档的说法，每条链接保存后会被后台 worker 放进队列，用一个真实浏览器打开，然后按设置产出四种格式：

- **Readable**：只留正文，去掉导航和广告，供阅读视图与全文搜索使用；
- **Webpage**：一个自包含的单文件 HTML，样式和图片都在里面；
- **Screenshot**：整页 JPEG，不是只截当前屏幕那一屏；
- **PDF**：把页面打印成 PDF。

Archive.org 快照是另一回事：Linkwarden 只把地址提交给 Wayback Machine，副本存在 archive.org 一侧，不占自己的存储。新账户默认四种格式全开，可以在设置里全局关闭，也可以按标签单独指定——比如资讯类链接只存正文，教程类链接存全套。

![保存与存档链路：保存只写队列，worker 用真实浏览器生成四种格式](/GitBoy/images/linkwarden-bookmark-manager-review/05-preserve-pipeline.jpg)

有两点值得提前知道。第一，点保存的那一刻什么都不会生成，链接详情会显示"排队中"，格式是一个个陆续出现的，所以刚存完就去看存档会扑空。第二，抓取是以匿名访客身份进行的，需要登录或付费的页面只会把登录墙存下来；官方给的解法是在已登录的浏览器里用扩展上传页面副本，或走 SingleFile 上传。另外还有几种失败情形：页面太慢超时、单个格式超过体积上限、地址在服务器侧不可达（包括内网地址），这些格式会被标记为不可用而不是一直挂着。

还有一个容易被忽略的细节：对某条链接点"重新存档"时，旧副本会先被删除再去抓取，页面若已经消失，你什么也拿不回来，自己上传的副本也会一并丢。这个操作需要集合的 Admin 权限或链接所有者身份。

### 2. 阅读视图与标注

Readable 格式不只是为了搜索。在阅读视图里可以调整字体样式、划词高亮、加批注，把"读完之后的想法"和原文放在同一个地方。对于靠收集长文做研究的人，这比另开一个笔记工具再贴链接要省事——文献和笔记不再分居两处。

### 3. 集合、子集合与三种协作角色

每个链接只属于一个集合，没指定集合的会落到自动创建的"Unorganized"。集合可以嵌套成子集合，侧边栏里能直接拖拽调整顺序和层级；父集合侧边栏上的链接数包含子集合，而集合卡片上的数字只算直接放在里面的。集合图标支持搜索图标库、改颜色、切换描边粗细，这类装饰性细节做得比多数同类工具细。

![集合页：卡片可拖拽排序，2.17 起成为默认排序方式](/GitBoy/images/linkwarden-bookmark-manager-review/02-custom-order.jpg)

协作靠三种角色：**Viewer** 只能读，包括读存档内容；**Contributor** 可以在集合里新增链接；**Admin** 能增删改任意链接，还能建子集合。而改名、改图标、管理成员、公开分享、移动和删除集合，始终只有所有者能做。集合还能设为公开，链接形如 `https://your-instance/public/collections/<id>`，访客无需账号即可浏览、按标签筛选、切换卡片/瀑布流/列表视图，也会顺带生成 RSS。两个提醒：公开集合会一并暴露成员的用户名；公开不会级联到子集合，每个子集合要单独设置。

### 4. 全文搜索与本地 AI 打标

搜索能命中几个月前那篇文章正文中间的某句话，靠的是 Readable 抽出的文本进了 Meilisearch 索引。这也意味着一个前提：没有部署 Meilisearch 时，搜索只覆盖链接名称、地址、描述和标签，搜不到正文。官方还提供了高级搜索语法，用来组合条件过滤。

AI 打标从 2.9 版本开始提供，两种用法：保存时自动生成标签，或者在预设标签里让模型挑选。它需要你自备模型：接本地 Ollama，文档说 `phi3:mini-4k` 这类轻量模型就够用；也可以接任何 OpenAI 兼容端点（官方示例里给了 Gemini 的配置写法）。三种打标方式各自可以用环境变量替换 prompt，这点对中文内容比较实用——默认 prompt 生成的是英文标签。

![大库列表只渲染屏幕内的条目，一万条链接仍可顺畅滚动](/GitBoy/images/linkwarden-bookmark-manager-review/03-huge-lists.jpg)

### 5. 客户端、导入与数据迁移

客户端覆盖得比较全：原生 iOS 与 Android 应用（App Store 与 Google Play 均有上架）、独立的开源浏览器扩展、用 Floccus 与浏览器书签双向同步、iOS 快捷指令，以及给脚本用的 API key。2.17 版本里，移动端在保存前就能填名称、集合、标签、描述和横幅图，不用存完再改；浏览器扩展则支持在地址栏输入 `lw` 加空格直接搜库。

迁移路径也清楚：浏览器导出的书签 HTML（Chrome、Brave、Edge、Firefox、Safari 都行）、Pocket 的 CSV、Wallabag 的 JSON、Omnivore 的 ZIP，以及另一台 Linkwarden 的 `backup.json`。从浏览器导入时，文件夹会变成集合、嵌套文件夹变成子集合、原始添加日期会保留。要注意导入不做去重，同一个文件导两次就是两份；导入的链接同样会进存档队列，一次导入几千条要等一阵。导出的 `backup.json` 只含元数据，不含截图、PDF 和页面快照，想完整备份得连数据库和存储目录一起备。

![移动端保存前可设置名称、集合、标签与描述](/GitBoy/images/linkwarden-bookmark-manager-review/04-mobile-new-link.jpg)

## 二、适合哪些使用场景？

- **收藏夹长期只增不减：** 想按集合和标签重新组织，而不是靠记忆翻目录。
- **经常收藏会长腿的文章：** 政策文件、技术文档、深度报道，源站随时可能改版或下线。
- **要做资料留档：** 需要"当时看到的样子"，而不只是"当时看到的地址"。
- **小团队共同收集资料：** 一个集合多人维护，用角色区分只读、投稿和管理。
- **已经有 NAS 或 VPS：** 4 GB 内存、2 核的机器就能跑，数据留在自己手里。
- **想从 Pocket 之类服务迁出来：** 官方提供对应格式的导入入口。

如果只是随手存十几条链接、从不需要回头查，浏览器自带收藏夹就够用，再部署一套带数据库和搜索引擎的服务属于过度配置。

## 三、优点与注意事项

**优点**

1. 存档是核心设计而非附加功能：四种格式一次抓全，连正文文本都进了索引。
2. 免费开源，AGPL-3.0 许可，仓库 20,592 星，最新版本 v2.17.0（2026-11-10），12 月 1 日仍有提交。
3. 部署门槛低：官方 compose 就是 PostgreSQL 加 Meilisearch 加应用本体三个容器，镜像同时提供 x86-64 与 ARM64。
4. 协作模型比多数自托管工具完整：集合级权限、三种角色、公开只读页、RSS 输出都有。
5. 数据可带走：提供完整导入导出，官方也明确写了"无锁定、随时取消"。
6. 客户端齐全：原生移动端、浏览器扩展、Floccus 同步、API，不是"只有网页版"的半成品。

**需要留意**

1. 存档依赖后台 worker 用浏览器抓页面，内存和 CPU 是实打实的成本，官方建议 4 GB 起；小机器要按文档关掉部分格式。
2. 抓取是匿名访问，登录后内容、付费墙、反爬站点都可能存不下来，需要人工上传副本兜底。
3. "重新存档"会先删旧副本，对已经消失的页面是单向操作。
4. 全文搜索必须部署 Meilisearch，否则只能搜元数据。
5. AI 打标要自备模型端点，默认 prompt 产出英文标签，中文场景建议自定义。
6. 公开集合会暴露成员用户名，公开也不级联到子集合，分享前要逐项确认。
7. 云版是单一套餐，年付 3 美元/月/用户、每用户 30,000 条链接、14 天试用；自托管免费，代价是自己维护。

## 四、安装方式

### Docker Compose（推荐）

官方文档给出的就三步。先取两个文件：

```bash
mkdir linkwarden && cd linkwarden
curl -O https://raw.githubusercontent.com/linkwarden/linkwarden/refs/heads/main/docker-compose.yml
curl -L https://raw.githubusercontent.com/linkwarden/linkwarden/refs/heads/main/.env.sample -o ".env"
```

然后改 `.env` 里三个必须换掉的密钥，三项要互不相同：

```bash
NEXTAUTH_URL=http://localhost:3000/api/v1/auth
NEXTAUTH_SECRET=换成你自己的随机字符串
MEILI_MASTER_KEY=换一个不同的随机字符串
POSTGRES_PASSWORD=再换一个
```

最后启动：

```bash
docker compose up
```

跑完访问 `http://localhost:3000`。compose 文件里固定了三个服务：`postgres:16-alpine`、`getmeili/meilisearch:v1.13.3`、`ghcr.io/linkwarden/linkwarden:latest`，数据分别落在 `./pgdata`、`./meili_data` 和 `./data`。

一个安全细节：新实例上**第一个注册的账号会成为管理员**，务必在对外开放之前先把自己的账号建好，或者用 `NEXT_PUBLIC_ADMIN` 指定管理员。如果部署在域名下，`NEXTAUTH_URL` 要改成实际地址。

### 手动安装

适合不想用容器的人，要求 Git、Node 20+、启用 Corepack 的 Yarn、PostgreSQL 16+，以及用于单文件抓取的 Monolith。核心步骤是 `yarn workspaces focus linkwarden @linkwarden/web @linkwarden/worker`、配置 `DATABASE_URL` 与 `NEXTAUTH_SECRET`、执行 `yarn prisma:generate && yarn web:build && yarn prisma:deploy`，再单独起 Meilisearch，最后 `yarn concurrently:start`。

### 客户端

iOS 与 Android 在各自应用商店搜索 Linkwarden；浏览器扩展有独立仓库，Chrome、Firefox 等主流浏览器都能装。两者都需要先有一个实例账号——自托管的或官方的都行。

官方项目地址：[github.com/linkwarden/linkwarden](https://github.com/linkwarden/linkwarden)

## 五、综合评价

Linkwarden 抓住的是书签工具最容易被放过的一个问题：我们收藏的到底是内容，还是地址。多数工具默认后者，于是收藏夹越用越像一份逐渐腐烂的链接清单；Linkwarden 把前者当默认值，保存时顺手把页面按四种格式留档，再用全文索引把这些副本变成可检索的资料。这个设计决定了很多下游能力——搜索能搜到正文、阅读视图能标注、公开集合能当小型资料站——都不是后来硬加的。

它的代价也很清楚：你要维护 PostgreSQL、Meilisearch 和一个会开浏览器的 worker，机器不能太小，登录墙和反爬站点仍然要人工兜底。所以它更适合"确实需要留档"的人，而不是只想换个地方放链接的人。

如果你手上有一批值得留住的页面，又不愿意把这份资料交给会随时关停的服务，Linkwarden 是当前这一类工具里做得最完整的一个。可以先在官方 demo 上看一眼界面，再决定是在 NAS 上跑 compose，还是直接用云版。

**一句话评价：** 一个把"存内容"而不是"存网址"当默认行为的自托管书签库，适合需要长期留档、又愿意自己维护一套服务的人。

---

*资料来源：*

- [Linkwarden 官方 GitHub 仓库](https://github.com/linkwarden/linkwarden)
- [Linkwarden 官网](https://linkwarden.app)
- [Linkwarden 自托管部署文档](https://docs.linkwarden.app/self-hosting/setup)
- [存档机制说明（Preservation）](https://docs.linkwarden.app/usage/preservation)
- [v2.17.0 发布说明](https://github.com/linkwarden/linkwarden/releases/tag/v2.17.0)
- [AGPL-3.0 许可证文件](https://github.com/linkwarden/linkwarden/blob/main/LICENSE.md)
