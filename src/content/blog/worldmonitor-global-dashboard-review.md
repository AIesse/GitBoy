---
title: "World Monitor 评测：免费开源，一个网页把全球新闻、行情和灾害放到一张地图上"
description: "免费开源的实时全球动态看板 World Monitor：一张地图看新闻、行情、航运与灾害，支持网页、桌面端、终端看板与 Docker 自托管，附功能、价格与安装方式评价。"
pubDate: 2026-12-16T10:39:55+08:00
tags: [开源软件, 效率工具, 自托管, 工具]
---

![World Monitor 一图看懂：数据来源、统一看板与几种打开方式](/GitBoy/images/worldmonitor-global-dashboard-review/01-overview.jpg)

早上想知道外面发生了什么，通常得开一圈网页：国际新闻在一个 App，油价、金价和股指在另一个页面，地震和台风要查气象网站，航班有没有延误、海运堵没堵又是另外几个入口。信息都在，却分散在十几个标签页里，看完一圈还是拼不出全貌。

**World Monitor 是一款免费开源的实时全球动态看板。** 它把新闻、行情、航运、航班、灾害和基础设施等几十类公开数据源汇进同一张世界地图和一组数据面板：打开一个网页，就能看到此刻全球在发生什么、市场怎么走、哪些地方有灾害或中断。项目由 Elie Habib（koala73）在 2026 年 1 月开源，采用 AGPL-3.0-only 许可；截至 2026 年 12 月 16 日，GitHub 上有 95,026 Star、14,775 Fork，最新版本 v2.11.11（2026-12-07）。

> 本文依据 World Monitor 官方 GitHub 仓库 README 与中文 README、docs 目录下的功能、定价、自托管、桌面端、终端看板等文档、SELF_HOSTING.md、LICENSE，以及 GitHub Releases 与仓库元数据（2026-12-16 读取）整理，属于资料型使用评价；官网在本机网络环境下无法直接访问，功能与价格均以仓库文档和源码为准，未对每项功能逐条实机测试。

## 一、核心功能

### 1. 一张地图装下新闻、灾害、航运与基础设施

World Monitor 的主界面是一张可以切换 3D 地球和平面地图的世界地图，由 globe.gl 加 Three.js、deck.gl 加 MapLibre GL 两套引擎驱动，桌面端用 WebGL 渲染，手机端自动回退到 D3.js 加 TopoJSON 的 SVG 地图。地图上方按时间范围（1 小时、6 小时、24 小时、48 小时、7 天）筛选事件，密集区域的标记会自动聚合成带数字的圆点，点开能看到聚合了哪些内容。

图层按组排列：自然事件类有 USGS 的 4.5 级以上地震、NASA EONET 的风暴与山火、各国官方天气预警、NASA FIRMS 的火点、水库水位；交通类有 AIS 船舶定位、FAA 机场延误与地面停飞、航空器紧急状况、主要海峡的油轮位置（能源变体）；基础设施类收录了 98 条海底光缆、88 条油气管道、约 11,600 个来自 OpenStreetMap 与 451 Research 的站点，以及 Epoch AI 的 GPU 集群和前沿数据中心；此外还有 19 条全球贸易航线、昼夜分界线、军事基地与核设施等图层。官方文档写明，核心功能（新闻、行情、地震、天气）不需要配置任何密钥，只有部分数据源需要自己申请免费 Key。

### 2. 行情与预测市场：和新闻摆在一起看

普通看新闻的工具很少同时给出价格。World Monitor 把市场数据做成了独立面板：主要股指与科技股来自 Finnhub（Yahoo Finance 兜底），原油、黄金、天然气、铜和 VIX 等大宗商品单独成组，加密货币通过 CoinGecko 取比特币、以太坊、Solana 的价格，11 个 SPDR 行业板块用热力图展示涨跌，还有 FRED 的经济指标、EIA 的原油产量与库存、USASpending 的联邦合同，以及 Polymarket 的预测市场概率。看板里可以维护自己的自选列表，最多 50 个代码。

这些面板和新闻流、地图共用同一个屏幕，不用在行情软件和资讯 App 之间来回切。CoinGecko、Yahoo Finance、Polymarket、FRED 等来源无需密钥，Finnhub 则需要免费注册后填 Key，不填只是隐藏对应部分，不影响其余内容。

### 3. AI 简报与提醒：免费版看摘要，Pro 才有对话和定时摘要

免费版就能看到 AI 合成的新闻简报和按主题归类的头条，浏览器端还内置了 Transformers.js 与 ONNX Runtime Web 做的离线推理，缓存好的简报和摘要不依赖托管 AI 对话。提醒方面，免费用户在应用内能看到突发提醒；注册一个免费账号后，可以增加关键事件的网页推送和邮件提醒，最多覆盖 3 个国家。

付费的 Pro 档（$39.99/月或 $359.99/年）才开放 WM Analyst 带引用的对话、Scenario Engine 情景推演、Route Explorer 路线浏览器、自定义小组件和 Resilience 图层，以及 AI 定时摘要——可按每日、每日两次或每周生成，通过 Slack、Discord、Telegram、Microsoft Teams、邮件或 webhook 发出。免费账号通过 OAuth 每天可以用 5 次缓存数据的 MCP 调用（每个 UTC 日最多 3 个请求窗口，空闲 15 分钟开启新窗口），Pro 提升到每天 50 次并解锁实时数据工具。

![四档方案对照：免费托管、Pro、Pro Business 与自托管，价格与额度均取自官方定价文档](/GitBoy/images/worldmonitor-global-dashboard-review/04-pricing.jpg)

另外两个不显眼但实用的功能：全局搜索（Cmd+K）可以直接搜面板、图层、地区、国家和近 24 小时的头条；自定义监控（Custom Monitors）填几个关键词，比如某个公司名或品类，匹配到的新闻会在面板里高亮，设置保存在浏览器本地。

![官方文档示例：AI 助手通过 MCP 查询后返回的原油、黄金、美股指数与亚洲市场快照](/GitBoy/images/worldmonitor-global-dashboard-review/02-mcp-answer.jpg)

### 4. 六套站点变体，28 种界面语言

同一套代码部署了六个站点：world（综合）、tech（科技）、finance（金融）、commodity（大宗商品）、happy（正能量）和 energy（能源）。每个变体有自己的默认面板和图层组合，比如 energy 变体默认打开水库水位并带油轮位置图层，tech 变体则多了科技公司、科技事件等科技向图层与面板。桌面端只有一个安装包，在应用内就能切换变体，不需要按变体分别下载。

界面语言方面，仓库 `src/locales` 目录下有 28 份语言文件，包含简体中文、繁体中文、阿拉伯语、日语、韩语、俄语、西班牙语等，阿拉伯语等从右到左书写的语言做了 RTL 适配；README 提供中、日、俄三种语言版本，文档站也有中文页面。

### 5. 不止网页：桌面端、终端看板、MCP 与 API

除了浏览器，World Monitor 还提供几种打开方式。桌面端基于 Tauri 2（Rust）打包，带一个本地 Node.js sidecar 运行 API 处理程序；API Key 存在系统钥匙串（macOS Keychain、Windows Credential Manager、Linux Secret Service）而不是明文文件里，sidecar 每次启动生成随机会话令牌防止其它本地进程访问，本地处理失败时会自动回退到云端接口；应用每 6 小时检查一次更新，按 Cmd+, 打开设置，可以配置 Ollama 或 LM Studio 地址并自动发现可用模型。

终端里可以直接运行完整看板：`npx worldmonitor` 不需要安装，也不需要 API Key，提供概览、地图、简报、新闻、市场、冲突、空海、网络、气候、预测、直播、情报、系统共 13 个视图，支持鼠标和真彩色；装了 mpv 和 yt-dlp 还能在终端里播放直播频道，否则用浏览器打开。命令行客户端 `worldmonitor`（别名 `wm`）已发布到 npm，版本 v0.2.2，单独采用 MIT 许可，过去一个月下载约 1,100 次；官方另有 Python、Ruby、Go 三个 SDK，以及运行在 `https://worldmonitor.app/mcp` 的 MCP 服务（Streamable HTTP），AI 助手可以通过它查询新闻聚类、国家风险等数据。

## 二、适合哪些使用场景？

- **关心国际新闻但不想刷十个 App：** 新闻流、地图标记和 AI 简报在同一页，几分钟就能扫完一轮。
- **同时盯着油价、金价和股指：** 市场面板和新闻同屏，看到一条消息就能顺手对照相关品种的走势。
- **做外贸、跨境电商、物流或经常出差：** 看海运航线、港口与海峡动态、机场延误、极端天气和国家风险评分（CII 覆盖 31 个一级国家，CRI 覆盖 196 个国家、72 项指标）。
- **想自己掌控数据：** 用 Docker 自托管整套服务，源码 AGPL-3.0 免费，还能接本机的 Ollama，不产生 API 费用。
- **让 AI 助手帮你查资料：** 通过 MCP、REST API 或官方 SDK，把新闻聚类、风险评分、行情快照接进自己的工作流。

如果只是每天扫一眼新闻标题，手机自带的新闻 App 或 RSS 阅读器可能更省事。World Monitor 的价值在于把“新闻 + 数据 + 地图”放在一起对照，适合需要看全貌而不是看单条的人。

## 三、优点与注意事项

**优点**

- **免费版就够用：** 网页版无需注册，除 Resilience 外的全部地图图层、3 个仪表盘标签、突发提醒都在免费范围内；注册免费账号还能加最多 3 个国家的网页推送和邮件提醒。
- **数据来源标得清楚：** 文档列出每个上游来源、是否需要密钥；核心功能开箱即用，缺 Key 只会隐藏对应图层。
- **打开方式足够多：** 网页、Windows / macOS / Linux 桌面端、终端看板、Docker 自托管，以及 MCP、REST API 和多语言 SDK。
- **更新勤、社区大：** 95,026 Star、14,775 Fork、55 个 Release、约 195 位贡献者、近 1.2 万次提交；v2.11 系列在 12 月上旬连续发布多个小版本。
- **中文支持完整：** 界面含简繁中文，文档站有中文页面，仓库还提供中文 README。

**注意事项**

- **自托管不等于一键全功能：** 实例启动时缓存是空的，需要按计划运行 seeders 灌入数据；Finnhub、EIA、ACLED、OpenSky、Cloudflare Radar 等第三方数据源要自己申请 Key；托管 API 和 MCP 不包含在自托管里；Redis 默认上限 256 MB，面板数据变少时要调高；需要 Docker 或 Podman 加 Compose，宿主机跑种子脚本需要 Node.js 22.19 以上（本地开发要求 Node.js 24）。
- **付费档位按人头授权：** Pro 是个人许可、限 1 名具名用户；用于客户交付、导出数据或团队看板要选 Pro Business（$49.99/月）或 API 档；REST API 从 API Starter（$99.99/月，每天 1,000 次请求）起，Pro 与 Pro Business 不含 API Key。
- **AGPL-3.0-only 有网络条款：** 自托管自用没问题，对外提供服务时需按 AGPL 履行源码义务；官方名称与标识另有商标政策，二次分发不要冒充官网。
- **终端看板有门槛：** 至少 80×24 的交互式终端，160×45 以上才能显示完整布局；需要真彩色和鼠标支持的终端（如 iTerm2、Ghostty、kitty、WezTerm、VS Code 终端），macOS 自带 Terminal 只有 256 色。
- **数据来自第三方公开源：** 实时性和准确性取决于上游，面板和评分只作参考，不构成投资或出行建议。
- **官网无法在本机验证：** 本次整理时 `worldmonitor.app` 在本机网络下不可达，价格、下载地址与页面描述均来自仓库文档与源码，实际以官网为准。

## 四、安装方式

![五种打开方式：网页版、桌面端、终端看板、Docker 自托管与 MCP / API](/GitBoy/images/worldmonitor-global-dashboard-review/03-ways-to-use.jpg)

### 1. 直接用网页版（免注册）

浏览器打开 `worldmonitor.app/dashboard` 即可，无需注册、没有试用倒计时。五个变体分别在同域名的子域：`tech.`、`finance.`、`commodity.`、`happy.`、`energy.`。手机浏览器访问会自动切换到移动端布局，也可以把网页安装成 PWA。

### 2. 安装桌面端（Windows / macOS / Linux）

到 [GitHub Releases](https://github.com/koala73/worldmonitor/releases) 下载 v2.11.11 的安装包：Windows 有 `World.Monitor_2.11.11_x64-setup.exe`（43.2 MB）和 `.msi`（61.6 MB）；macOS 分 `aarch64.dmg`（Apple Silicon，65.7 MB）和 `x64.dmg`（Intel，67.0 MB）；Linux 有 `amd64.AppImage`（221.3 MB）和 `aarch64.AppImage`（213.0 MB）。安装后在应用内切换变体即可。

### 3. 终端看板与命令行

```bash
npx worldmonitor            # 直接运行，无需安装
npm install -g worldmonitor # 或者全局安装，命令别名 wm
brew install worldmonitor   # macOS 也可以用 Homebrew
worldmonitor                # 打开终端看板
```

要求 Node.js 18 或更高版本，按 `q` 退出。命令行客户端调用托管 API 时需要 `wm_` 开头的 API Key，属于 API Starter 及以上档位。

### 4. 自托管（Docker）

官方给了一条命令装完：

```bash
curl -fsSL https://www.worldmonitor.app/install.sh | bash
```

脚本会把仓库克隆到 `./worldmonitor`（已有检出则复用），生成四个必需密钥写入 `.env`，拉起容器并灌入公开数据，完成后打开 `http://localhost:3000`。参数 `--dir`、`--port`、`--no-seed`、`--no-build` 要写在 `bash -s --` 之后，例如 `curl -fsSL https://www.worldmonitor.app/install.sh | bash -s -- --port 8080`。

手动部署的步骤也不复杂：

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
npm ci
echo "RELAY_SHARED_SECRET=$(openssl rand -hex 32)" >> .env
echo "REDIS_PASSWORD=$(openssl rand -hex 32)"      >> .env
echo "REDIS_TOKEN=$(openssl rand -hex 32)"         >> .env
echo "WM_SESSION_SECRET=$(openssl rand -hex 32)"   >> .env
docker compose pull && docker compose up -d
./scripts/run-seeders.sh
```

四个密钥缺一个 Compose 就拒绝启动。种子脚本可以换成 `docker compose --profile seeders up -d`，用官方镜像每 1800 秒跑一轮，宿主机就不需要 Node.js；要改端口在 `.env` 里设 `WM_PORT`。

![自托管结构：浏览器、worldmonitor 容器、Redis、seeders 与可选的本地 AI](/GitBoy/images/worldmonitor-global-dashboard-review/05-self-host.jpg)

本地开发则更简单，装 Node.js 24 后：

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
npm install
npm run dev    # http://localhost:3000
```

## 五、综合评价

World Monitor 切中的是一个真实但长期没人做好的需求：全球正在发生的事，本来就该在一张地图上按位置、时间和类别看，而不是散落在十几个信息流里。它用一套代码同时做出了网页、桌面端和终端看板，把新闻、行情、航运、航班、灾害和基础设施叠在同一张地图上，还免费开放了绝大部分图层——不需要注册，打开就能用。

它的取舍也很清楚：托管版靠 Pro、Pro Business 和 API 档位收费，付费买的是 AI 对话、定时摘要、导出和更高的调用额度，地图和基础看板本身不设门槛；自托管免费，但数据管道、第三方密钥和模型要自己配。对普通用户来说，先用免费网页版看几天，确认自己真的需要这些图层，再决定要不要注册账号、装桌面端或者折腾 Docker，是最稳妥的顺序。

**一句话评价：** 一款把全球新闻、行情、航运和灾害装进一张地图的免费开源看板，网页版免注册就能用，自托管和 API 给想更进一步的人留足了空间。

---

*资料来源：*

- [World Monitor 官方 GitHub 仓库](https://github.com/koala73/worldmonitor)
- [World Monitor 官方文档](https://www.worldmonitor.app/docs/documentation)
- [功能与界面文档](https://www.worldmonitor.app/docs/features)
- [方案与定价文档](https://www.worldmonitor.app/docs/pricing)
- [自托管指南（SELF_HOSTING.md）](https://github.com/koala73/worldmonitor/blob/main/SELF_HOSTING.md)
- [GitHub Releases](https://github.com/koala73/worldmonitor/releases)
- [LICENSE（AGPL-3.0-only）](https://github.com/koala73/worldmonitor/blob/main/LICENSE)
- [中文 README](https://github.com/koala73/worldmonitor/blob/main/README.zh-CN.md)
