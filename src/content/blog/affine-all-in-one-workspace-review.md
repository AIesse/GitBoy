---
title: "AFFiNE 0.27 评测：把文档、白板与数据库合成一个开源工作台"
description: "AFFiNE 把文档、白板与数据库块放在同一个编辑器里，支持 Docker 自托管。本文依据官方仓库与文档整理其功能、许可边界、自托管要求与安装方式。"
pubDate: 2026-12-01T12:07:43+08:00
tags: [开源软件, 自托管, 效率工具]
---

![AFFiNE 页面模式：顶部可切到白板模式，正文里嵌套数据库表格，右侧是斜杠命令的块类型菜单](/GitBoy/images/affine-all-in-one-workspace-review/01-page-mode-slash-menu.jpg)

写方案用文档，理思路用白板，排期用表格——这三件事在大多数团队里分属三个软件。文档里的人名和任务清单和白板上的流程图对不上，白板上的框架拆到表格里要重新敲一遍，等到季度复盘想把「当时怎么想的」和「后来怎么做的」摆在一起看，只能靠截图和记忆。

**AFFiNE 是一个把文档、白板和数据库放进同一个编辑器的开源工作台。** 它的做法不是把三个功能拼在一个侧栏里，而是让它们共用同一套「块」（Block）：同一个块在页面模式下是顺排的正文，切到无边界模式就变成画布上可任意摆放的卡片，再套一层数据库视图就成表格、看板或日历。这种设计让它同时对上 Notion 和 Miro 的位置，官方仓库的描述就是「Notion 与 Miro 的开源替代」。

> 本文依据 AFFiNE 官方 GitHub 仓库、docs.affine.pro 文档与 GitHub Releases 的发布说明整理，配图为官网与发行说明中的官方截图，以及按官方文档绘制的一张部署示意图。文中不包含本人实机部署与逐项功能验证，属于资料型使用评价；涉及许可、席位与价格的部分以官方条款页面为准。

## 一、核心功能

### 1. 一套块系统，两种阅读模式

AFFiNE 的每个文档都同时拥有页面模式（Page Mode）和无边界模式（Edgeless Mode）。页面模式是线性、响应式的阅读版面，适合写长文；无边界模式是一块无限画布，块可以按任意尺寸放在任意坐标上，适合做脑图、演示和视觉协作。官方文档给的定义很直接：块在纵向（y 轴）规则排列就是页面，在空间（x+y+z）里任意摆放就是无边界。

这套设计里有两个细节值得单独说。一是阅读顺序会被保留——无边界模式下每张便签左下角有编号，表示它在页面模式里的阅读位置，右侧栏可以查看和调整，所以「画布上随便摆」和「文档要能顺着读」不冲突。二是可见性面板：在无边界模式里做的演示页，可以只让其中一部分文本块出现在页面模式里，不必因为两种模式共用内容而互相干扰。

![AFFiNE 无边界模式：便签、投票、清单、嵌入网页与地图同时铺在画布上，右侧是 Copilot 对话面板](/GitBoy/images/affine-all-in-one-workspace-review/03-edgeless-canvas-copilot.jpg)

块之间可以互相转换也是这套系统的关键。官方文档的说法是「任何块都能从文档搬到画布上」，实现上靠的是把页面本身也当成一种数据库——「页面就是一个带偏好视图的块数据库」。理解了这句话，后面数据库、视图、集合这些概念就顺了。

### 2. 数据库块：表格、看板、日历三种视图

在页面里输入 `/` 可以插入数据库块，一条记录就是一页文档，字段可以是文本、数字、日期、标签、成员、进度条等。同一批记录可以切换视图：表格视图按行列展示并支持筛选、排序、分组；看板视图按某个字段分组分列；日历视图在 0.27.0 的发布说明里被列为新增项。

视图之上还有「集合」（Collection）。官方文档对它的定义是「文档的智能文件夹」：按 Doc info 里的标签等属性设规则，符合条件的文档自动收进来，也可以在侧栏手动往里加；加了筛选条件之后点「Save as New Collection」就能把当前筛选固化成集合。文档同时说明，数据库是「基于规则的块管理器」，集合是「基于规则的页面管理器」，未来版本才会把集合变成文档里的数据库块。官方文档目前把表格视图和看板视图标为已完成，卡片视图和列表视图仍标着 WIP，这是判断功能成熟度的直接依据。

![AFFiNE 数据库块：表格视图带筛选规则、进度条与状态标签，右侧是标签字段的下拉选择](/GitBoy/images/affine-all-in-one-workspace-review/02-database-table-view.jpg)

需要说明的是数据库的定位。AFFiNE 的数据库不是 Airtable 那种独立的多表关联系统，它的记录依附于文档块，强项是「把文档变成可索引的结构」，而不是做复杂的关系型数据建模。

### 3. 本地优先与实时协作

AFFiNE 自称 local-first：桌面端可以在不连服务器的情况下建本地工作区，数据存在本机；需要多人协作时再连到云端或自托管服务端，走实时同步。文档和画布都是多人同时编辑的，光标和选区会显示协作者身份。

这件事的技术底子是 BlockSuite——AFFiNE 自己开源的块编辑器框架，用 CRDT 做冲突合并（仓库 topics 里的 `crdt` 就是这个），所以断网修改后重新连上不会互相覆盖。客户端覆盖 macOS、Windows、Linux、iOS、Android 和 Web，官网首页的下载入口把这六个平台都列了出来。

### 4. 自托管：四个组件，一条命令

自托管是 AFFiNE 相对多数同类产品最实在的一点。官方推荐的部署方式是 Docker Compose，一条 `docker compose up -d` 会把四样东西拉起来：AFFiNE 服务端（Web 界面、API、同步与协作）、PostgreSQL（官方文档写明是唯一支持的数据库）、Redis（缓存与后台任务）、以及存放图片附件的 Blob 存储。

![自托管 AFFiNE 的组件关系：客户端经反向代理进入 AFFiNE 服务端，服务端依赖 PostgreSQL、Redis 与 Blob 存储](/GitBoy/images/affine-all-in-one-workspace-review/04-self-host-topology.jpg)

自托管的自由度是真的：域名、HTTPS、Postgres 参数、Redis、存储后端、邮件通知、OAuth 登录、用户管理都在自己手里，官方文档为此单列了「Domain and HTTPS」「Backup and Restore」「OAuth 2.0」「Email Notifications」等章节。代价也同样真实——这些组件都要自己维护，官方文档给的自托管前置清单里明确要求：首次启动前就固定好 `DB_DATA_LOCATION`、`UPLOAD_LOCATION`、`CONFIG_LOCATION`，先设强密码，装完立刻从 `/admin` 建管理员账号，配好域名和 HTTPS，备份 Postgres、Blob 和导出后的配置文件，并且「验证能恢复」而不只是「备份过」。

### 5. AI：官方服务与自带密钥两条路

AFFiNE 的 AI 能力叫 AFFiNE AI，官方定位是多模态写作助手：续写、改写、润色、翻译、把大纲生成演示页（官网标注 Beta）、把文章总结成脑图，官网标价 8.9 美元/月（按年计费）。

自托管部署则走 BYOK（Bring Your Own Key）：在 `config/config.json` 里开启 `copilot.byok`，然后在工作区的「设置 → Integrations → AI BYOK」里添加自己的密钥。官方文档写明当前支持 OpenAI、Anthropic、Gemini 和 FAL 四家，密钥可以存服务端（多设备共用）或只存本机（仅桌面端该设备可用），多个密钥按列表顺序做失败回退。0.27.0 的发布说明把 BYOK 标为实验性功能，并提示升级版本时可能需要重新配置——这一点得留意，别把它当稳定接口用。

## 二、适合哪些使用场景？

- **小团队的知识库与项目空间**：文档、任务看板、周会记录放在一个工作区里，任务和文档之间用数据库块互链，省掉「文档在 A、任务在 B」的割裂。
- **需要数据不出内网的团队**：有服务器、有 Docker、有人管备份，就可以把整套东西搬到内网，用户、存储、同步全在自己的网段里。
- **产品与设计的前期推演**：无边界模式下贴参考图、画流程、放竞品截图，再切成页面模式整理成可读的方案文档。
- **个人笔记与写作**：桌面端本地工作区不需要服务器，本地优先，联网后再同步到自建实例。
- **想摆脱订阅制的重度 Notion 用户**：日常的页面、数据库、看板需求基本能覆盖，且编辑器是 MIT 许可。

反过来，如果你要的是严格排版（页边距、分栏、页码那种），官方文档自己写明了「AFFiNE 不是排版系统，喜欢 Word 里标尺和对齐按钮的人不要用」；如果你只需要一个纯 Markdown 文件夹，AFFiNE 这套块系统的复杂度是多余的。

## 三、优点与注意事项

**优点**

- 文档、白板、数据库共用一套块模型，内容在三种形态间自由转换，不用在软件之间搬内容。
- 编辑器与前端代码是 MIT 许可，BlockSuite 独立开源，可以 fork、可以自己构建。
- 自托管路径完整且文档详细：Docker Compose、Postgres、Redis、Blob、HTTPS、备份恢复、OAuth、用户管理都有单独章节。
- 本地优先 + CRDT 同步，断网可用，桌面端六个平台全覆盖。
- 更新频率极高：2026 年 11 月 30 日当天还有 canary 构建（2026.11.30-canary.907），稳定线 0.27.4 于 2026-08-18 发布。
- 社区规模大，GitHub 约 8.1 万星，2022 年 7 月建仓，TypeScript 编写。

**注意事项**

- **许可不是全 MIT。** 仓库 LICENSE 写得很清楚：`packages/backend` 与 `packages/common/native` 目录下的内容适用 `packages/backend/server/LICENSE`，也就是 AFFiNE Enterprise Edition 许可——生产环境使用需遵守其订阅条款；其余部分才是 MIT。官网定价页的措辞是「MIT 编辑器 + 源码可得的后端」，这两句话必须一起读。
- **自托管免费席位有上限。** 官方文档写明自托管实例自动获得最多 10 个席位，超出需要 Team 计划或购买可安装许可；内网部署（无法访问许可校验域名）也需购买可安装许可。
- **版本必须对齐。** 0.27 的发布说明明确：0.27 起的客户端只能连 0.27 及更高版本的服务端，0.27 起的服务端只接受 0.26 及以上的客户端。升级不能只升一半。
- **0.27 起配置方式变了。** 环境变量不再是服务端的首选配置来源，部分变量已不可用，需要迁移到 `config.json`。老部署照旧用 `.env` 升级会踩坑。
- **资源门槛不低。** 官方建议至少 4 核 CPU、2GB 内存（文档超过 1 万字建议 4GB），安装本身约占 1.5GB 空间；官方给出的实测参考是每 1000 篇文档 Postgres 增长约 100MB、每 1000 个附件 Blob 增长约 10GB。
- **桌面端与网页端的 AI 密钥存储方式不同**，本机存储只在桌面端有效，跨设备用要选服务端存储。
- 数据库不支持多表关联建模，复杂业务数据别指望它替代真正的数据库工具。

## 四、安装方式

### 1. 桌面客户端

官网下载页提供 macOS、Windows、Linux 安装包，iOS 与 Android 走各自应用商店，也可以直接用网页版 app.affine.pro。桌面端建本地工作区不需要任何服务端。

### 2. Docker Compose 自托管（官方推荐）

前置只需 Docker 与 Compose v2：

```bash
docker compose version
```

建立部署目录并准备配置目录：

```bash
mkdir affine
cd affine
mkdir -p config
```

下载当前发行版的 Compose 文件与配置样例：

```bash
curl -L -o docker-compose.yml \
  https://github.com/toeverything/AFFiNE/releases/latest/download/docker-compose.yml

curl -L -o config/config.json \
  https://github.com/toeverything/AFFiNE/releases/latest/download/config.json.example
```

编辑 `config/config.json`，把 `server.externalUrl` 改成实际的访问地址（本机默认是 `http://localhost:3010`，公网部署要写最终的 HTTPS 域名）：

```json
{
  "server": {
    "name": "AFFiNE Self-hosted",
    "externalUrl": "https://affine.example.com"
  },
  "copilot": {
    "enabled": true,
    "byok": { "enabled": true }
  }
}
```

启动并检查状态：

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=200 affine affine_migration
```

一次性迁移容器跑完退出属于正常，AFFiNE、PostgreSQL、Redis 三个容器应保持运行。随后打开配置里的地址，从 `/admin` 创建首个管理员账号。

### 3. 从源码构建

仓库根目录提供了构建说明（`docs/BUILDING.md`），服务端单独开发时进 `packages/backend/server`，安装依赖后用 `yarn dev` 起服务，GraphQL 端点在 `http://localhost:3000/graphql`。这条路适合要改代码或做深度定制的团队，普通使用没必要。

## 五、综合评价

AFFiNE 值得写的理由不是「又一个 Notion 克隆」，而是它真的把文档和白板当作同一批块的不同投影来实现，并且把这个投影关系写进了产品文档。这个选择带来的好处很实际：同一份内容，早上在画布上发散，下午切成页面给人读，中间不需要导出、不需要重排。

它也有清楚的边界。许可上，编辑器 MIT、后端 EE，商用自托管要看清条款；规模上，免费席位 10 个封顶；运维上，Postgres、Redis、备份、HTTPS 一样不少，官方文档的前置清单读起来更像一份「你确定要自己运维吗」的确认书。把它当个人和小团队的本地优先工作台，负担可控；把它当企业级知识中台，先算清许可和维护成本。

从 2022 年 7 月建仓到现在的 8.1 万星，四年多里它一直在快速迭代——canary 构建几乎每天都有，稳定版却停在 0.27.4。这个节奏说明功能推进很猛，也说明「稳定版」和「最新代码」之间有一段不小的距离。要用，就用 0.27.4 这条稳定线，别拿 canary 上生产。

**一句话评价：** 一个把文档、白板和数据库真正合成一套块系统的开源工作台，自托管路径完整、许可边界清晰，适合肯自己维护服务器的团队。

---

*资料来源：*

- [AFFiNE 官方 GitHub 仓库](https://github.com/toeverything/AFFiNE)
- [AFFiNE 官网](https://affine.pro)
- [AFFiNE 自托管文档总览](https://docs.affine.pro/self-host-affine)
- [Docker Compose 安装文档](https://docs.affine.pro/self-host-affine/install/docker-compose-recommended)
- [AFFiNE Releases](https://github.com/toeverything/AFFiNE/releases)
- [仓库 LICENSE（MIT 与 EE 许可的分界）](https://github.com/toeverything/AFFiNE/blob/canary/LICENSE)
