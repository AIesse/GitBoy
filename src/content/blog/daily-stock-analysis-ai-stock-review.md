---
title: "Daily Stock Analysis（DSA）：每天自动生成自选股 AI 分析报告的开源工具"
description: "DSA 是 MIT 开源的 AI 股票分析系统，覆盖 A 股、港股、美股等七大市场，可生成每日决策仪表盘与大盘复盘，并通过桌面客户端、GitHub Actions 或 Docker 推送到企微、飞书、Telegram 等渠道。"
pubDate: 2026-12-26T08:24:07+08:00
tags: [开源软件, 效率工具, 工具, 自部署]
---

![DSA Web 工作台：个股决策仪表盘、历史记录与市场情绪评分](/GitBoy/images/daily-stock-analysis-ai-stock-review/01-hero.jpg)

买了几只股票，收盘后想认真复盘一次，往往要打开好几个软件：行情页看 K 线，公告页翻消息，论坛和新闻里找利好利空，再把支撑位、止损位抄到备忘录里。真做起来，每天要花二三十分钟；坚持不下来的人，索性只看看涨跌数字，复盘变成了看心情。

**Daily Stock Analysis（DSA，中文名「股票智能分析系统」）** 是一套基于大语言模型的股票分析工具，作者 ZhuLinsen，MIT 许可证开源。它把行情、技术指标、新闻公告、基本面与资金流等数据汇总起来，交给用户自己配置的 AI 模型，按策略生成一份结构化的「决策仪表盘」：结论、评分、买卖点位、风险警报、利好催化和操作检查清单都有。项目提供 Windows / macOS 桌面客户端、Web 工作台、GitHub Actions、Docker、本地命令行和 API，官方口径是「每日自动分析并推送」到企业微信、飞书、Telegram 等渠道。

> 本文依据 DSA 官方 GitHub 仓库（README、docs）、官网 dsa.zhulinsen.tech、v3.37.0 等 Release 说明及官方公开截图整理，数据核对日期为 2026-12-26；属资料型评价，未在本地安装运行或调用模型 API，功能与边界以官方仓库为准。文中截图来自官方仓库与官网，每日链路示意图为自绘。项目本身不构成任何投资建议。

## 一、核心功能

### 1. 决策仪表盘：一份报告讲清「怎么办、为什么、风险在哪」

DSA 最核心的产出是一份个股 AI 决策报告。按 README 的说明，报告包含核心结论、评分、趋势判断、买卖点位、风险警报、催化因素和操作检查清单。官方截图里可以看到建议（观望、持有等）、趋势（看多、震荡）、情绪综合评分、「狙击点位」卡片（理想买入、次级买入、止损价位、止盈目标），以及关联板块和相关资讯。

![DSA 推送到通知渠道的决策仪表盘样例（官方 README 配图）](/GitBoy/images/daily-stock-analysis-ai-stock-review/02-report-card.jpg)

推送样例的样式是：标题为「决策仪表盘」，先列出本轮买入、观望、卖出的数量，再逐只给出建议、风险与利好和检查清单。

v3.37.0（2026-12-20）又补了两处细节：标准个股分析会参考同一只股票近 30 天内最多 3 份历史报告的评分、建议和关键价位；报告会展示最近两个已收盘交易日确认的 K 线形态。在 Web 或桌面端打开历史报告，还可以按需加载「价格点位图」，叠加 MA5、MA20 等均线与理想买入、止损、止盈价位。这些是官方发布说明与文档的原话，实际效果取决于数据与模型。

### 2. 七个市场、多源数据，免费源开箱即用

按官网与 README，DSA 覆盖 A 股、港股、美股、日股、韩股、台股、澳股（ASX）以及 ETF，数据包括行情、K 线、技术指标、新闻、公告、基本面与报告辅助数据。行情默认内置 AkShare、Baostock、YFinance 等免费源，可以零配置跑起来；想要更稳定，可以再加 Tushare、Longbridge 等 Token 型数据源。新闻搜索可选 SerpAPI、Tavily、Bocha、Brave、MiniMax、SearXNG；官方说明搜索源会明显影响舆情、公告和事件驱动的质量，但不配置也能生成基础分析。

![DSA 每日链路示意图：数据层、AI 分析层、输出层与四种跑法](/GitBoy/images/daily-stock-analysis-ai-stock-review/06-daily-flow.jpg)

不过，各市场的支持程度并不一样，官方在 docs/market-support.md 里写得比较细：

- **A 股**覆盖最完整；但 A 股 ETF 暂不提供个股资金流数据。
- **美股**以及日股、韩股、台股、澳股的个股基本面链路不提供资金流数据。
- **日股、韩股、台股**目前是「后缀识别」：需要手动输入 Yahoo Finance 后缀代码，例如 `7203.T`、`005930.KS`、`2330.TW`（上柜用 `.TWO`），裸代码不会被当成这些市场；澳股用 `.AX`。
- **大盘复盘**里，日韩只覆盖主要指数与新闻，不提供涨跌家数、板块排行；台股不提供市场宽度、涨跌停统计；澳股不提供市场宽度、资金流或板块排行，也没有 Market Light 评分与告警。

换句话说，「七个市场」指的是能看、能分析，但不同市场的字段完整度和降级规则不同。买 A 股的用户体验最完整，做港美股或亚太配置的用户需要接受部分数据缺位。

### 3. 20 种内置策略的 Agent 问股

除了每天定时跑一遍的自选股报告，DSA 还有一个 Web `/chat` 页面做「策略问股」：配置任意可用模型 Key 后，可以围绕个股多轮追问，系统会调用实时行情、K 线、技术指标、新闻与风险信息来回答，并支持会话导出、把结果发到通知渠道和后台执行。

内置策略一共 20 个，仓库 `strategies/` 目录下是 20 个 YAML 文件，可以直接核对。除了大家熟悉的均线金叉、缠论、波浪理论、默认多头趋势，还有布林带收口突破、底部放量、箱体震荡、龙头策略、情绪周期、事件驱动、预期重估、成长质量、热点题材、动量低波复合因子、一阳夹三阴、RSI/KDJ 均值回归、缩量回踩、海龟唐奇安趋势、VCP 波动收敛突破、放量突破。官方文档写明，自定义策略只需要新建一个 YAML 文件，用自然语言写清入场、出场条件即可，不需要写代码；多 Agent 编排在 README 里仍标注为实验性功能。

对使用外部 AI 客户端的人，项目还提供只读 MCP 服务，可以把行情、历史报告、异步分析和内置策略作为资源接进去；也能在 OpenClaw、Grok 等 Bot 环境里以技能方式调用。这部分偏进阶，普通用户用 Web 工作台就够了。

### 4. 持仓、实时告警与事后回测

自选股报告解决的是「每天看一眼」，DSA 另外搭了一套前后衔接的闭环：

- **持仓**：支持导入或读取真实持仓作为分析列表，官方已接入 IBKR（盈透）的 Flex 报表与 Futu（富途）持仓；文档强调只读取账户与持仓，不执行下单、改单、撤单或交易解锁。v3.37.0 起持仓页会记住上次选择的账户与成本口径。
- **实时告警**：官网写明可以管理价格突破、均线穿插与 RSI 阈值规则，并聚合持仓风险暴露；界面截图的示例包括 MA20 上穿、MACD 金叉/死叉和 RSI 上穿 70。Web 端有独立的「告警中心」，能看到规则列表、触发历史与通知尝试记录。
- **事后回测**：系统会把历史 AI 分析记录拿出来做事后验证，按 T+N 的方向是否命中、止盈止损是否触发来评估建议质量；默认只回测 14 天前的记录，避免数据不完整。v3.36.0 加入了回测 v1.2 的夏普、回撤看板，以及 ETF 轮动等量化策略。

![DSA 告警中心：价格突破、均线穿过与 RSI 阈值规则](/GitBoy/images/daily-stock-analysis-ai-stock-review/04-alerts.jpg)

这些功能的前提是数据源稳定。官方 FAQ 直言东方财富、新浪等免费接口有反爬机制，短时间大量请求会被限流，项目内置了多源切换与熔断保护。

### 5. 四种跑法，从零代码到自托管

DSA 提供了四种运行方式，官方文档给的建议很明确：

- **桌面客户端**：面向非技术用户，下载即用，无需 Python，内置完整工作台。Windows 有安装版 `.exe` 和免安装 `.zip`，macOS 分 Apple Silicon（arm64）与 Intel（x64）两个 DMG。客户端基于 Electron，启动时自动拉起内置后端；系统设置按模块管理基础设置、AI 模型、数据源、通知渠道、Agent、回测等，还能导入导出 `.env` 备份。
- **GitHub Actions**：只希望每天定时收推送、不想挂服务器的人选它。Fork 仓库、配置 Secrets 和自选股、启用 Actions 即可，默认每个工作日 18:00（北京时间）自动执行，非交易日跳过。
- **Docker Compose**：适合 NAS 或云服务器 7×24 托管，一条命令拉起 Web 工作台与 API。
- **本地 Python**：适合想调试模型、数据源和回测的人，要求 Python 3.10+，提供 `--webui`、`--stocks`、`--market-review`、`--schedule`、`--doctor` 等命令。

![DSA 桌面客户端（官方演示动图截帧）：左侧导航、历史分析与决策仪表盘](/GitBoy/images/daily-stock-analysis-ai-stock-review/03-desktop.jpg)

推送渠道是它区别于「本地看板」的关键。README 列出的基础渠道包括企业微信、飞书、Telegram、Discord、Slack 和邮件；官方通知文档还列了钉钉、Pushover、ntfy、Gotify、PushPlus、Server 酱 3、自定义 Webhook 等，长消息支持自动分片，邮件和部分 IM 支持卡片或 Markdown 转图片。

![DSA 系统设置：AI 模型、数据源、通知渠道、Agent 与回测等配置分类](/GitBoy/images/daily-stock-analysis-ai-stock-review/05-settings.jpg)

## 二、适合哪些使用场景？

- **有自选股但没时间盯盘的人**：希望收盘后固定收到一份「结论 + 理由 + 风险点 + 关键价位」的推送。
- **不会写代码的人**：下载客户端，填一个模型 Key 和股票代码，在首页点「分析」就能用，无需 Python 和服务器。
- **不想维护服务器的人**：Fork 到自己的 GitHub 账号，用 Actions 定时跑，只在手机或企业微信里看结果。
- **有 NAS 或云服务器的人**：用 Docker Compose 自托管，开 Web 工作台、REST API 与只读 MCP，数据落在自己的 SQLite 里。
- **做多市场配置的人**：同时看 A 股、港股、美股，或需要日韩台澳、ETF 轮动的辅助信息。
- **想复盘自己判断的人**：用持仓记录、告警规则和回测，把「当时为什么买」和「后来对不对」留档对照。
- **不太适合**：想要自动下单、做高频交易的人——项目明确不下单，也不承诺实时行情；完全不愿意申请模型 API Key 或承担调用费用的人，用起来会受限。

## 三、优点与注意事项

**优点**

1. **免费、开源、门槛低**：MIT 许可证，没有付费版；桌面客户端零代码可用，官方还专门写了面向「不会代码」用户的小白安装指南。
2. **热度与维护都在线**：截至 2026-12-26 仓库 78,750 星、60,401 Fork，最新版本 v3.37.0 于 2026-12-20 发布，仓库在核对当天仍有提交；Fork 数接近星数，和「Fork 后跑 Actions」的用法相符。
3. **闭环完整**：从数据聚合、AI 报告、大盘复盘、策略问股，到持仓、告警、回测和渠道推送，几乎覆盖了散户复盘的整个流程。
4. **可替换性强**：模型支持 Gemini、DeepSeek、Claude、OpenAI 兼容、通义千问、Ollama 本地模型等；数据源、搜索源、通知渠道都能换，不锁死在一家服务上。
5. **边界写得诚实**：docs 里逐市场列出不支持和降级项，README 和官网多处标注「不构成投资建议」，数据缺失时也会在报告里提示，而不是硬编一个结论。
6. **文档齐全**：小白教程、配置指南、市场边界、通知渠道、LLM 配置、FAQ 都有中英文文档，官网还有可搜索的文档中心。

**注意事项**

1. **报告不是投资建议**：官方免责声明写明项目仅供学习研究，不构成任何投资建议，作者不对使用产生的损失负责。AI 报告的质量取决于模型能力与数据质量，只能当辅助材料，不能当买卖指令。
2. **模型调用要自己掏钱或找免费额度**：项目本身不收钱，但需要填至少一个模型 API Key；Gemini 免费额度有速率限制（FAQ 提到约 15 RPM，容易 429），付费模型按量计费；不想花钱可以在本地或 Docker 部署里接 Ollama，但需要本机性能。
3. **免费数据源不保证稳定**：默认的 AkShare、Baostock、YFinance 可能被限流、字段缺失或接口变动，官方明确不保证稳定性；长期定时或批量分析，文档建议加配 Tushare、Longbridge 等。
4. **市场能力有边界**：A 股 ETF 没有资金流；美股与日韩台澳个股没有资金流；日韩台是后缀识别，代码必须写全；台股、澳股的大盘复盘和告警覆盖有限。别把 A 股的报告口径套到其他市场。
5. **桌面安装包未公证**：macOS 的 DMG 只有 ad-hoc 签名，没有 Apple Developer 签名与公证，浏览器下载后可能被 Gatekeeper 拦截，需要在「隐私与安全性」里点「仍要打开」，且只应从官方 Releases 下载；v3.37.0 安装包体积不小，Windows 安装版 188.8 MB、macOS 两版 224.4 / 236.8 MB。
6. **GitHub Actions 有两个小坑**：Fork 仓库的定时工作流默认关闭，要手动去 Actions 启用；GitHub 对连续 60 天无活动的仓库会自动暂停 schedule；非交易日默认跳过，想强制跑要在手动触发时选 `force_run=true` 或关闭交易日检查。
7. **升级前要备份数据**：v3.37.0 升级说明要求先完整备份 SQLite 数据库，替换数据库文件前要停止写入；密钥请只放在本地 `.env` 或 GitHub Secrets，不要提交进仓库。

## 四、安装方式

### 桌面客户端（Windows / macOS）

1. 打开官方 Releases 页面，在最新版本（v3.37.0）的附件里下载对应安装包：Windows 选 `daily-stock-analysis-windows-installer-v3.37.0.exe`（不想安装选 `noinstall` 的 zip 解压后双击 exe）；macOS Apple 芯片选 `arm64` 的 DMG，Intel 芯片选 `x64` 的 DMG。不要下载 `latest.yml` 和 `*.blockmap`。
2. macOS 若提示无法打开，先到「系统设置 → 隐私与安全性」点「仍要打开」；仍不行时，确认文件来自官方 Release 后执行：

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Daily Stock Analysis.app"
   ```

3. 打开客户端，进入「系统设置 → AI 模型」，在快速添加里选一个服务商（或选聚合平台、OpenAI 兼容），粘贴 API Key，选模型，保存后点「测试连接」。
4. 进入「系统设置 → 基础设置」，填写自选股列表，例如 `600519,hk00700,AAPL`，多个代码用英文逗号隔开。
5. 回到首页输入股票代码，点击「分析」，等任务从排队、分析中变成分析完成，在历史记录里查看报告。新闻源可以之后再补，先跳过也能出基础报告。

### GitHub Actions（定时推送）

```bash
# 1. Fork 仓库后，在 Settings → Secrets and variables → Actions 配置：
#    Secrets：GEMINI_API_KEY（或 DEEPSEEK_API_KEY / OPENAI_API_KEY 等）
#             WECHAT_WEBHOOK_URL / FEISHU_WEBHOOK_URL / TELEGRAM_BOT_TOKEN 等通知凭据
#    Variables 或 Secrets：STOCK_LIST=600519,hk00700,AAPL
# 2. 在 Actions 标签页启用 Workflows
# 3. 每日股票分析 → Run workflow 手动验证一次
```

### Docker Compose

```bash
git clone https://github.com/ZhuLinsen/daily_stock_analysis.git
cd daily_stock_analysis
cp .env.example .env
# 编辑 .env，至少填写 STOCK_LIST 与一个模型 Key
docker-compose -f ./docker/docker-compose.yml up -d server
```

启动后访问 `http://127.0.0.1:8000` 打开 Web 工作台；需要外网访问时再按官方文档配置反向代理或认证。

### 本地 Python

要求 Python 3.10+：

```bash
git clone https://github.com/ZhuLinsen/daily_stock_analysis.git
cd daily_stock_analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # 填写 STOCK_LIST 与模型 Key
python main.py --doctor   # 检查环境、模型与数据源
python main.py --stocks 600519,hk00700,AAPL --serve
```

Windows 用户若遇到路径过长的安装报错，官方 FAQ 建议把项目克隆到较短的路径（如 `C:\dsa`）。更多参数与配置见官方完整指南。

## 五、综合评价

DSA 抓住的是一个很具体的需求：让收盘后的复盘不再靠意志力。它把取数、读新闻、算指标、写结论这些重复劳动打包成一条流水线，用固定结构的报告把「买不买、为什么、止损放哪、风险是什么」摊在面前，再推到你在用的聊天工具里。对普通人来说，它最大的优点不是功能有多全，而是**路径足够短**：不会代码可以下桌面端，不想开电脑可以扔给 GitHub Actions，有服务器可以上 Docker。

当然，它不是「AI 荐股稳赚」的神器。报告质量受制于模型、数据源和各市场的支持程度；免费源会限流，macOS 客户端还没公证，七个市场的字段完整度也参差不齐。官方把这些都写进了文档，没有藏起来。

如果你有一份长期跟踪的自选股，又想低成本把每日复盘固定下来，DSA 值得一试：先用桌面客户端填一个模型 Key 跑通第一份报告，觉得有用再考虑 Fork 到 Actions 或部署到 NAS。把它当「不会疲劳的分析助手」，而不是「替你做决定的人」，才是合适的使用方式。

**一句话评价：** 一款把「每日自选股复盘」做成自动化流水线的开源 AI 股票分析工具，桌面端零代码可用，四路部署齐全，前提是接受它只是辅助分析、不构成投资建议。

---

*资料来源：*

- [Daily Stock Analysis 官方 GitHub 仓库](https://github.com/ZhuLinsen/daily_stock_analysis)
- [DSA 官网](https://dsa.zhulinsen.tech)
- [官方文档：小白桌面客户端安装与配置](https://dsa.zhulinsen.tech/docs/getting-started/beginner-client/)
- [官方文档：7 大市场支持边界](https://dsa.zhulinsen.tech/docs/features/market-support/)
- [官方文档：通知渠道配置基线](https://dsa.zhulinsen.tech/docs/configuration/notifications/)
- [GitHub Releases](https://github.com/ZhuLinsen/daily_stock_analysis/releases)
- [MIT License](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/LICENSE)
