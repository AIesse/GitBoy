---
title: "Horizon：用 AI 把十来个信息源汇成一份每日简报的开源新闻雷达"
description: "Horizon 是 MIT 开源的 AI 新闻雷达：汇总 RSS、Hacker News、Reddit、GitHub 等 11 类信息源，按 Profile 打分筛选并生成多语言日报，可推送到邮箱、飞书、企业微信与微信。"
pubDate: 2026-12-29T08:20:06+08:00
tags: [开源软件, 效率工具, 自部署]
---

![Horizon 每日速递总览：从 38 条内容里筛出 16 条，每条带 0–10 分评分](/GitBoy/images/horizon-ai-news-radar-review/01-overview.jpg)

每天想跟上自己关心的领域，往往要在好几个 App 之间来回切：RSS 阅读器里堆着几百条未读，Hacker News 和 Reddit 的热榜刷完一遍要半小时，Telegram 频道、GitHub Release、财经新闻又各占一块。真正想看的可能就十来条，但为了找出这十来条，得先把噪音全过一遍。Horizon 想解决的就是这件事：把分散的信息源接到一处，让 AI 按你自己定的标准打分、筛选、补背景，最后把一份干净的每日简报送到你本来就会打开的地方。

**Horizon** 是一套 MIT 开源、用 Python 编写的个人 AI 新闻雷达。它从 RSS、Hacker News、Reddit、Telegram、X、Bluesky、Mastodon、GitHub、OpenBB、GDELT、Google News 等 11 类信息源采集内容，按 Profile 路由到不同的评分标准，用 0–10 分评估后经过阈值过滤、主题去重和配额均衡，再为入选条目补充背景、参考链接与社区讨论，生成中文、英文等多语言 Markdown 日报，投递到本地目录、GitHub Pages、邮箱、飞书、钉钉、企业微信、Slack、Discord 或微信。仓库 `Thysrael/Horizon` 目前有 22,630 Star、2,959 Fork、616 次提交和 98 位贡献者（含匿名），最新正式版 v2.1.0 发布于 2026-12-28。

> 本文属于资料型评价：内容依据 Horizon 官方 GitHub 仓库的中英文 README、docs 目录下的配置指南、评分说明、Processing Profiles 与提取器文档、CHANGELOG 以及 v2.0.0、v2.1.0 发布说明整理（2026-12-29）。作者没有在本机实际部署运行，功能、限额与版本细节均以官方仓库为准；配图 5 张取自仓库 `docs/assets/`，流程图 1 张为自绘。官方登记的 horizon1123.top 在本文检查时返回 HTTP 500，README 中的在线演示站在本机网络无法直连，这两处内容未做核验。

## 一、核心功能

### 1. 一个入口收拢 11 类信息源

Horizon 把「去哪看」和「看什么」拆开了：信息源在 `config.json` 里按类型配置，抓回的内容统一进入后面的处理流程。英文 README 列出的来源包括 RSS / Atom（任意订阅源，可选全文提取）、Hacker News（按分数排序的热门文章与评论）、Reddit（Subreddit 与用户动态，可带评论）、Telegram（公开频道消息）、Twitter / X（用户时间线，关键词搜索仅 Apify 模式）、Bluesky（公开用户动态与关键词搜索，无需登录）、Mastodon（公开账号动态与话题标签，无需登录）、GitHub（用户动态、仓库 Release 与 Trending）、OpenBB（按观察列表抓取金融公司新闻）、GDELT（按查询词搜索新闻）与 Google News（通过 RSS 搜索）。其中 Bluesky、GitHub Trending 和企业微信群机器人投递是 v2.1.0 新增的。

长文抓取也做了区分：基础安装自带 `trafilatura`，可以只对指定 RSS 源开启全文提取，失败时回退到订阅源摘要；如果页面需要 JavaScript 渲染，文档还提供 Firecrawl、Outcrawl 等需要 API Key 的可选提取器。对普通读者来说，这意味着你不必每个源都单独写爬虫，常见信息源基本都在支持列表里。

![Horizon 在终端里的运行日志：依次抓取 GitHub、Hacker News、RSS、Reddit、Telegram，统计条数并进入 AI 评分与富化](/GitBoy/images/horizon-ai-news-radar-review/05-terminal.jpg)

### 2. 用 Profile 决定「什么值得读、怎么写」

这是 Horizon 2.0 之后最核心的设计。一个 Profile 就是一套可复用的编辑规则，每个 Profile 是 `profiles/<id>/` 下的一个文件夹，包含四个文件：`profile.json` 定义输出区块、字数预算、采样方式与可用工具，`match.md` 说明什么内容属于它，`analysis.md` 写 0–10 分的评分标准，`enrichment.md` 规定每个区块怎么写。仓库内置 6 个 Profile：`tech-news`（科技新闻）、`tech-blog`（工程长文）、`finance-news`（财经新闻）、`ai-creator`（AI 创作素材）、`flightsim-news`（飞行模拟动态）、`science-news`（科研进展）。

每条内容先路由到一个 Profile：可以给信息源固定指定，也可以给一个候选列表让 AI 从中选择，或者留空交给 AI 按所有 `match.md` 自动匹配。想改成自己的标准，复制一份现有 Profile 改 Markdown 即可，不需要改 Python 代码。比如同样一条内容，`tech-news` 关心「发生了什么、和过去有什么关联」，`tech-blog` 关心「问题、方案和可借鉴的经验」，两者互不打扰。

![Horizon 六个处理步骤：采集、路由、打分、筛选、富化、投递](/GitBoy/images/horizon-ai-news-radar-review/06-pipeline.jpg)

### 3. 打分、去重与配额：把噪音挡在日报之外

每个 Profile 在自己的 `analysis.md` 里定义评分细则，模型返回分数、理由、一句话摘要和标签。官方文档给出 `tech-news` 的档位示例：9–10 分为重大突破或范式变化，7–8 分为高价值，5–6 分为有意思，3–4 分为低优先级，0–2 分为噪音。每个 Profile 可以单独设置 `threshold`（0–10，设为 `null` 或省略即不做分数过滤），并默认开启同 Profile 下的主题去重；如果开启 Twitter 回复扩展，只有出现新回复的推文才会重新评分。

入选数量还能按分类组分配额：`digest.max_items` 限制总数，`category_groups` 可以给 AI、财经等分类组分别设上限，`default_group_limit` 限制未归类内容，也可以用 `group_by: "profile"` 按 Profile 而不是分类来分组。官方文档说明配额在分数过滤和去重之后、富化之前执行，所以不会为注定进不了日报的条目浪费模型调用。示例里把总条数压到 20 条、AI 与财经各 5 条，适合不想被单一热点刷屏的人。

### 4. 富化：标题之外多写一层背景

通过筛选的条目会进入富化阶段，按 Profile 里定义的区块生成内容：可能是摘要，可能是背景，也可能是参考链接和社区讨论。区块需要工具时，必须在自己的 `tools` 列表里声明；内置工具是 `web_search`（外部网络搜索）和 `history_search`（在你过往的 `horizon-YYYY-MM-DD*.md` 日报里做本地 BM25 检索）。每次富化按语言生成标题、区块和引用，最后按 Profile 分组渲染成 Markdown 日报，不再额外调用一次 AI。最终读到的就不只是一串标题，而是带出处、带前因后果、带讨论摘要的条目。

![Horizon 单条资讯详情：正文摘要、来源、背景、参考链接、社区讨论与标签](/GitBoy/images/horizon-ai-news-radar-review/02-detail.jpg)

### 5. 投递：到你已经在用的地方

Horizon 的投递渠道在同类工具里算铺得很全的。官方文档列出的方式包括：

- **本地 Markdown 归档**：默认保存到 `data/summaries/`，自己留档或二次处理最直接。
- **GitHub Pages 日报站点**：把生成的 Markdown 复制到 `docs/`，由 Pages 发布成每日更新的静态站点；仓库里带了默认禁用的定时工作流模板 `.github/workflows/daily-summary.yml.disabled`，改名启用即可定时跑。
- **邮件订阅**：走 SMTP 发日报、走 IMAP 读取订阅与退订邮件（默认关键词 `SUBSCRIBE` / `UNSUBSCRIBE`），收件人存在 `subscribers.json`；不想收信可以用只发不读的 SMTP 服务（文档给了 Resend 示例）。
- **Webhook 通知**：支持飞书 / Lark、钉钉、Slack、Discord、企业微信群机器人和自定义地址，可选 `summary`（一条完整消息）或 `summary_and_items`（总览加逐条）两种发送方式；飞书 / Lark 还能用 `collapsible` 卡片把每条折进可展开面板。遇到 HTTP 429 会按 `Retry-After` 最多重试三次，单批总等待预算 60 秒。企业微信群机器人有 4096 字节的单条限制，超长日报会自动改发一张 `text_notice` 卡片：配了 `published_url` 就链到 Pages 日报，没配就把 Markdown 文件当附件上传。
- **微信通知**：通过 iLink Bot（按腾讯 `openclaw-weixin` 客户端协议）推送，`uv run horizon-wechat login` 扫码后给机器人发一条消息完成绑定；`chunk_size` 默认 4000 字符，长日报按段落或行拆分。文档明确写了实测观察到的限制：一个用户消息上下文大约能换 10 条回复，额度低时会提醒，用尽后需要再给机器人发一条消息刷新上下文；是否按天重置尚未确认。
- **运行摘要**：v2.1.0 起每次运行结束会在终端汇总采集、保存与投递结果，比如 `Webhook 2/3` 表示三条消息发出两条。

![Horizon 通过飞书机器人投递的日报：总览卡片加逐条详情](/GitBoy/images/horizon-ai-news-radar-review/03-feishu.jpg)

![微信里的 Horizon 每日速递：总览与逐条展开](/GitBoy/images/horizon-ai-news-radar-review/04-wechat.jpg)

## 二、适合哪些使用场景？

- **每天要跟进行业动态的普通从业者**：想读 AI、科技、财经或科研新闻，但不想同时装一堆客户端，希望一份日报里只留值得看的条目。
- **手上有一批 RSS 订阅的人**：订阅源太多、每天读不完，想让 AI 先打分过滤，再补上背景和出处。
- **习惯在聊天软件里看资讯的人**：每天固定时间想在企业微信、飞书、钉钉、Slack、Discord 或微信里收到日报，而不是再去打开一个网站。
- **想做一个公开每日简报站点的人**：用 GitHub Pages 发布成网页，别人也能访问，不需要自己维护服务器。
- **关注领域比较小众的人**：比如飞行模拟、科研、特定行业，内置 Profile 不合口味就复制一份改 Markdown，把「什么算好内容」写清楚。
- **想省点模型费用的人**：配额上限在富化前生效，模型提供方也能配多条回退，按自己的预算取舍。

如果只是偶尔看看新闻、也不打算申请模型 API 或折腾命令行，手机里现有的资讯 App 可能已经够用，没必要专门部署一套。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可；22,630 Star，创建于 2026-02-20，12 月 24 日和 28 日连续发布 v2.0.0、v2.1.0，更新节奏快，贡献者近百人。
2. 信息源覆盖广，从 RSS、Hacker News、Reddit 到 Telegram、Bluesky、Mastodon、GitHub Trending 都有支持，还能带评论与讨论。
3. Profile 把「选稿标准」和「写作结构」做成 Markdown 和 JSON，普通用户改文字就能定制，不用动 Python 代码。
4. 投递渠道贴合国内用户习惯：飞书、钉钉、企业微信群机器人、微信（iLink Bot）、邮箱、GitHub Pages 一站配齐，同时支持 Slack、Discord 与自定义 Webhook。
5. 模型选择多：配置文档列出 Anthropic、OpenAI、Azure OpenAI、Gemini、MiniMax、阿里云 DashScope、豆包、DeepSeek、Atlas Cloud、Ollama 等提供方，支持 `ai.models` 有序回退；符合条件的 ChatGPT 订阅用户还能走 `openai-chatgpt` 官方授权登录，不必单独买 API Key。
6. 对 AI 助手友好：自带 MCP 服务（`hz_validate_config`、`hz_fetch_items`、`hz_score_items`、`hz_filter_items`、`hz_enrich_items`、`hz_generate_summary`、`hz_run_pipeline` 等工具），并提供 Agent Skill，可让 Claude Code、Codex、OpenCode 或 OpenClaw 帮忙安装和改 Profile。

**需要留意**

1. 需要自备大模型 API Key（或符合条件的 ChatGPT 订阅授权），以及 Python 3.11.5+ 与 `uv`，或者 Docker；没有桌面双击安装包，对完全不想碰命令行的人有门槛。
2. 中文 README 的信息源与投递渠道表格更新略滞后于英文 README 和发布说明：中文表里还没列 Bluesky、Mastodon、GitHub Trending 和企业微信群机器人，实际以英文 README、docs 与 CHANGELOG 为准。
3. 微信通知依赖 iLink Bot 协议与登录会话，文档写明单个上下文约 10 条回复的上限，且「是否每天重置尚未确认」；长日报或多语言日报可能中途用尽额度，需要再发消息刷新。
4. Twitter / X 的关键词搜索只能用 Apify（付费服务），不走 Apify 的用户时间线模式需要 Playwright 加已登录账号的 Cookie，维护成本更高。
5. 部分来源受第三方服务状态影响：文档提到 GDELT 会返回 429、Reddit 有抓取限速与重试预算；OpenBB 是需要单独安装的可选依赖，个别机器可能缺预编译 wheel。
6. 企业微信群机器人单条 Markdown 有 4096 字节上限，超长日报会改发 `template_card` 卡片加链接或附件；如果希望完整长文直接出现在群里，需要接受这种降级形态。
7. 官方登记的官网 horizon1123.top 用于分享信息源，本文检查时返回 HTTP 500；不影响 GitHub 仓库、文档和安装使用。

## 四、安装方式

### 让 AI 助手代劳（Agent Skill）

在 Node.js 22.20+ 环境下，可以为 Claude Code、Codex、OpenCode 或 OpenClaw 安装 Horizon Skill：

```bash
npx skills add Thysrael/Horizon --skill horizon -g
```

装好后直接对助手说「帮我安装并配置 Horizon」，或者让它帮你写一个自定义 Profile。

### 命令行三步上手

需要 Python 3.11.5+，官方推荐使用 uv：

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
```

第二步，运行交互式向导。它会询问你的关注方向（例如「LLM 推理」「嵌入式」「web 安全」），自动推荐信息源并生成 `data/config.json`：

```bash
uv run horizon-wizard
```

第三步，运行一次日报：

```bash
uv run horizon --hours 24
```

常用参数有 `--hours N`（抓取最近 N 小时，默认 24）、`-d`（状态目录，默认 `data`）、`-c`（单独指定配置文件）、`-l`（日志级别）。生成的日报默认保存在 `data/summaries/`。如果想用 GitHub Actions 定时跑，把 `.github/workflows/daily-summary.yml.disabled` 改名启用并按自己的仓库情况配置即可。

### Docker 部署

需要常驻在 NAS 或小主机上时用 Docker 更省事：

```bash
docker compose build --build-arg EXTRAS=openbb horizon
docker compose run --rm horizon
```

基础镜像已内置 `trafilatura` 全文提取；`twitter` 额外组件需要 Playwright 浏览器和系统依赖，默认 Dockerfile 不会安装，需要的话要自行补进镜像。

### 手动配置（可选）

不想用向导的话，可以复制示例文件后编辑：

```bash
cp .env.example .env
cp data/config.example.json data/config.json
```

最小配置里要填三块：`ai`（模型提供方、模型名、存放 Key 的环境变量名）、`sources`（例如若干条带 `profile` 的 RSS）、`processing`（`profiles_dir`、默认 Profile、各 Profile 的阈值与去重开关）。`api_key_env` 填的是环境变量名而不是 Key 本身，任何配置值都支持用 `${VAR_NAME}` 引用环境变量，方便把密钥留在 `.env` 里。

官方项目地址：[github.com/Thysrael/Horizon](https://github.com/Thysrael/Horizon)

## 五、综合评价

Horizon 切中的是一个很具体的日常问题：信息源太多、注意力太少，而普通的聚合器只负责把标题堆到你面前。它把「收集、判断、写作、送达」拆成了一条可配置的流水线——来源可以按需增减，评分标准和输出结构写在 Markdown 里，预算和配额用 JSON 卡住，最后把成品送到邮件、飞书、企业微信或微信里。对每天确实要花时间追资讯的人来说，省下的是筛选和切换的功夫，而不是又多了一个需要主动打开的网站。

值得肯定的是它的产品完成度：11 类信息源、6 个内置 Profile、5 类投递方式、模型回退链、MCP 与 Agent Skill 都在官方文档里写清楚了，v2.0.0 到 v2.1.0 只隔了四天，社区也已经有第三方补充的本地控制台和安卓客户端。需要提前接受的也很明白——它面向愿意配环境变量和配置文件的用户，模型 API 要自己准备，微信通道有回复额度上限，个别信息源依赖第三方服务。把这几条想清楚再动手，部署过程会顺很多。

**一句话评价：** 一款开源、可自托管的个性化新闻雷达，用 Profile 把「什么值得读」写成可编辑的规则，适合每天要追多个信息源、又想把简报送到手边常用软件里的普通用户。

---

*资料来源：*

- [Horizon 官方 GitHub 仓库](https://github.com/Thysrael/Horizon)
- [Horizon 中文 README](https://github.com/Thysrael/Horizon/blob/main/docs/i18n/README.zh.md)
- [Horizon 配置指南（docs/configuration.md）](https://github.com/Thysrael/Horizon/blob/main/docs/configuration.md)
- [Horizon 评分说明（docs/scoring.md）](https://github.com/Thysrael/Horizon/blob/main/docs/scoring.md)
- [Horizon Releases 与 v2.1.0 发布说明](https://github.com/Thysrael/Horizon/releases/tag/v2.1.0)
- [Horizon LICENSE（MIT）](https://github.com/Thysrael/Horizon/blob/main/LICENSE)
