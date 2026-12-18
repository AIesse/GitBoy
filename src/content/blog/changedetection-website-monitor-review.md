---
title: "changedetection.io 评测：盯商品降价、补货和网页更新，一有变化就通知你"
description: "changedetection.io 是 Apache-2.0 开源的网页变化监控工具：盯商品降价补货、公告与 PDF/JSON 更新，支持 AI 变化摘要、MCP 与 175 种通知服务，附功能、场景和安装方式。"
pubDate: 2026-12-18T08:20:57+08:00
tags: [开源软件, 自托管, 效率工具, 工具]
---

![changedetection.io 监控面板：顶部是全局 AI 变化摘要，下方是一个商品监控的降价曲线与历史记录](/GitBoy/images/changedetection-website-monitor-review/01-main-ui.jpg)

想买的显卡总在半夜悄悄补货，等刷到消息早就没货了；机票和酒店价格一天变三次，不知道哪个时间点下单最划算；学校招生简章、小区停水通知、软件安全公告，每隔几天就要手动点进去看一眼。靠人反复刷新不现实，交给来路不明的订阅服务又不放心。

**changedetection.io 是一款开源的网页变化监控工具**，用 Python 写成，采用 Apache-2.0 许可证。你把要盯的网址加进它的面板，它按设定的间隔去抓取页面，只在内容出现你关心的变化时，通过邮件、Telegram、Discord、Slack、Webhook 等渠道通知你。除了普通网页，它还能盯 PDF 文件的文字变化、JSON 接口返回的数据，以及需要登录或点击按钮才能看到的页面。项目从 2021 年开始持续更新，GitHub 上有 36,495 个 star、2,347 个 fork，最新版本 0.71.4 于 2026-12-17 发布。

> 本文依据 changedetection.io 官方 GitHub 仓库的 README、docker-compose.yml、LICENSE、Releases 说明（0.70.x 至 0.71.4）、PyPI 页面以及官网与官方 MCP 页面（2026-12-18 读取）整理，属于资料型使用评价，未在实机上逐项部署测试；功能、默认值与版本以官方仓库和最新发布为准。

## 一、核心功能

### 1. 添加网址就能盯，检查节奏自己定

在主界面输入网址、选择抓取方式点保存，一个监控就建好了。检查间隔可以按周、天、小时、分钟、秒来设置；也可以打开时间表，只在工作日、周末或每天某个时段检查，并指定按哪个时区计算。比如只想在北京时间上午 9 点到晚上 10 点之间盯促销页，或者按国外时区追一条海外新闻，都能在界面里直接配。

批量添加也方便：可以一次粘贴一串网址，也可以导入 Excel（.xlsx）表格，把分组标签一起带进去。官方还提供了 Chrome 扩展，浏览到想盯的页面时点一下扩展里的「Sync」，就能把当前页同步进自己的实例。

### 2. 过滤：只盯网页里真正关心的那一段

整页比较会被导航栏、广告和轮播图淹没。changedetection.io 内置了 CSS 选择器、XPath、JSONPath、jq、正则和关键词等过滤方式，可以只取某个区块的文字、把不重要的行忽略掉、或者只在页面出现某个词时才触发。

它还能识别藏在 HTML 里的结构化数据：不少电商页面会把商品价格、库存状态写在 `application/ld+json` 这类脚本里，启用 `json:` 或 `jq:` 过滤后就能直接把字段提出来比较，比对着整页源码找变化省心得多。对 PDF 文件，它支持监控文字变化，也能留意文件大小与校验值；对 JSON 接口，则可以用 JSONPath 或 jq 只保留需要的字段，再把结果整理成易读的格式。

### 3. 差异、条件与降价补货：判断该不该叫你

每次检查都会留下历史记录，差异可以按词、按行或按字符高亮显示，新增和删除一目了然，还能开启截图以及按条件给差异上色。光看差异还不够时，可以用「条件」规则做判断：比如「提取后的数值」大于等于 38 且小于等于 -10，或者页面包含 / 不包含某个关键词，就触发通知。

针对商品页，官方做了「Re-stock & Price detection」选项，直接读取页面里的商品元数据：可以选「仅在缺货转有货时提醒」或「任何库存状态变化都提醒」，也可以跟踪价格变化，设置低于多少通知、高于多少通知、相对首次检查价格波动超过百分之多少才通知。面板里还会画出价格随时间变化的走势图，方便判断什么时候下手。

![条件规则页面：按全部满足或任一满足组合多条判断，例如提取的数值大于等于 38 且小于等于 -10](/GitBoy/images/changedetection-website-monitor-review/03-conditions.jpg)

### 4. AI 变化摘要与规则，加上 MCP

近几个版本最实用的新能力是把大模型接进来。用自己的 API Key 连接 OpenAI、Gemini、Anthropic、OpenRouter 等提供商，或者在本地跑 Ollama、vLLM、LM Studio，把地址指向兼容 OpenAI 的 `/v1` 接口即可，底层通过 LiteLLM 支持上百种提供商。

接入后有两条用法：一是「AI 变化摘要」，通知里不再是一堆原始差异，而是一句人话，比如「价格从 89.99 降到 67.00」；二是「AI 变化检测规则」，用一句自然语言写下你的意图，例如「只在价格低于 50 时通知我」「忽略导航栏和页脚的变化」，AI 会按规则判断每次差异，把无关变化静默过滤掉。规则可以全局生效，也能单独给某个监控设置，提示词可以自己改。

另一个值得关注的是 MCP 支持。据官方 MCP 页面介绍，自 0.70.1 版本（2026 年 11 月）起内置了 MCP 服务器，接入地址是实例的 `/mcp/v1`，Claude、ChatGPT、Cursor、VS Code 等支持 MCP 的客户端都能连。MCP 默认关闭，开启后通过 OAuth 2.1（PKCE、动态客户端注册）用本实例密码登录授权，共提供 27 个工具，可以查「哪些页面变了」「这个月某个页面改过什么」，也能新增监控和标签。权限按监控项、分组、通知、系统信息分开设置无权限、只读、读写，系统信息最多只读，还支持在地址后加 `?readonly=1` 生成只读连接；每个连接都能单独撤销。配合完整的 REST API 与 OpenAPI 文档，这套变化历史不仅能在面板里看，也能被其他工具拿去做二次处理。

![AI 变化摘要：逐条列出每个监控页面的变化，并用一句自然语言概括改动内容](/GitBoy/images/changedetection-website-monitor-review/02-ai-summary.jpg)

### 5. 通知渠道与浏览器步骤：发到你在的地方，还能先点几下

通知基于开源的 Apprise 库，官网首页列出的可用服务有 175 种，包括邮件、Telegram、Discord、Slack、Microsoft Teams、ntfy、Gotify、Pushover、Matrix、Home Assistant、企业微信、钉钉、飞书、ServerChan、通用 JSON Webhook 等。每个监控可以单独填一个或多个通知地址，标题和正文还能用 Jinja2 模板自定义。0.71.1 起通知改走带重试的文件队列，失败记录收进「设置 > 通知」里统一查看，0.71.4 又加了「Failed (n)」标签页，并让每条记录带锚点链接直接定位，排查漏发更直接。

有些页面不点开根本看不到变化。Browser Steps（浏览器步骤）允许在检查前执行填输入框、点按钮、登录账号、加购物车、接受 Cookie、选日期、提交搜索等操作，之后再到 Visual Selector 里框选要监控的具体元素。这两项功能以及整页截图需要连接 Playwright 抓取器；自托管时可按官方 docker-compose.yml 里的注释启用 `sockpuppetbrowser` 容器，并把 `PLAYWRIGHT_DRIVER_URL` 指向它，官方云订阅则自带 Chrome 浏览器。每个监控还能单独设置代理、视口尺寸（手机版 / 桌面版）以及覆盖请求头、GET/POST 方法。

![官方 Chrome 扩展：在商品页点扩展图标，就能把当前页面同步到自己的 changedetection.io 实例](/GitBoy/images/changedetection-website-monitor-review/04-chrome-extension.jpg)

![商品补货与价格监控：列表里直接显示当前价格、上次变化的时间与价格走势入口](/GitBoy/images/changedetection-website-monitor-review/05-restock-overview.jpg)

## 二、适合哪些使用场景？

- **盯商品降价、补货与限量发售：** 鞋、显卡、演唱会门票、补货快的日用品，用价格上下限或「缺货转有货」规则提醒，不必一直刷页面。
- **盯公告与政策更新：** 政府部门、学校、物业、组织官网的通知常常只改几行字，用关键词或区域过滤后只报真正相关的变化。
- **盯价格波动辅助决策：** 用走势图回看某件商品一段时间的价格曲线，判断当前是不是合适的入手时机。
- **盯软件发布与安全公告：** 不想订阅邮件列表时，直接监控 Releases 页面或安全公告页，有新版本或新条目就提醒。
- **盯 PDF 与 JSON 数据：** 招投标文件、报告、接口返回的库存或汇率数据，只比较文字、大小或指定字段。
- **盯租房、招聘等列表页：** 房源、岗位一有新增就通知，适合需要抢先看新信息的场景。

![一次监控的完整链路：添加网址、抓取页面、过滤内容、比较差异、判断是否通知、发出通知](/GitBoy/images/changedetection-website-monitor-review/06-workflow.jpg)

## 三、优点与注意事项

**优点**

1. **开源免费且许可清楚：** Apache-2.0 许可证，代码公开在 GitHub，36,495 星、2,347 个 fork、贡献者列表 198 位（含匿名账号）；Docker Hub 镜像累计拉取约 1,247 万次。
2. **更新非常勤：** 2026-12-17 刚发 0.71.4，12 月内已连发四个小版本，近期集中补强了通知重试与失败排查、登录会话管理，以及若干安全问题修复。
3. **抓取与过滤手段齐全：** 快速 HTTP 抓取器开箱即用，需要 JavaScript 渲染再切到 Chrome；CSS、XPath、JSONPath、jq、正则、关键词、PDF 与 JSON 都能处理。
4. **对普通买家很友好：** 降价 / 补货检测有现成开关和阈值，价格走势图直接看趋势；条件规则可以组合出「低于多少且库存恢复才提醒」这类具体需求。
5. **AI 与 MCP 走在前沿：** 自带大模型摘要和自然语言规则，本地模型也能接；MCP 按监控项、分组、通知细粒度授权，支持只读连接，默认关闭。
6. **通知覆盖面广：** 175 种通知服务几乎覆盖日常用的聊天与推送工具，支持按监控单独配置和 Jinja2 自定义模板。
7. **界面有中文：** 仓库内置 18 个翻译目录，含简体中文与繁体中文。

**注意事项**

1. **运行前提：** 用 Docker 最省事；用 pip 安装需要 Python 3.11 及以上，当前 PyPI 版本 0.71.4。
2. **端口与数据目录：** Docker 默认只监听 `127.0.0.1:5000`，数据存放在 `datastore` 卷；macOS 上 5000 端口可能被 AirPlay 占用，官方 compose 注释建议改成 `5050:5000`。
3. **浏览器类功能要额外容器：** Browser Steps、Visual Selector 和截图依赖 Playwright 抓取器，自托管需取消 compose 中 `sockpuppetbrowser` 相关注释并启用 `PLAYWRIGHT_DRIVER_URL`；不启用时普通 HTTP 抓取照常工作。
4. **AI 功能需自备模型额度：** 启用后页面差异或提取文本会发给所选模型提供商（或本地模型），API 费用由自己承担；官方提示 AI 输出可能不准确，重要判断仍需人工复核。MCP 默认关闭，开放权限时按需给只读。
5. **官方云订阅价格按地区显示：** README 写的是 8.99 美元/月，本次访问官网首页按地区显示为 S$12.75/月，包含最多 5,000 个监控、Chrome 浏览器与代理，实际价格以官网结算页为准。
6. **升级与合规：** 0.71.1 起登录与当前密码绑定，升级后所有人会被登出一次，可设 `KEEP_OLD_SESSIONS=true` 保留旧会话；官方也提醒使用者自行确保监控行为符合目标网站条款与 `robots.txt`。

## 四、安装方式

![三种用法：Docker Compose、Python pip 与官方云托管](/GitBoy/images/changedetection-website-monitor-review/07-three-ways.jpg)

### Docker Compose（推荐）

克隆官方仓库后一条命令启动，compose 默认使用 `ghcr.io/dgtlmoon/changedetection.io` 镜像，数据放进独立的 `changedetection-data` 卷：

```bash
git clone https://github.com/dgtlmoon/changedetection.io.git
cd changedetection.io
docker compose up -d
```

浏览器打开 `http://127.0.0.1:5000` 即可进入面板。macOS 上如遇 5000 端口冲突，把 `docker-compose.yml` 里的端口映射改成 `127.0.0.1:5050:5000`。需要 Chrome 浏览器抓取时，取消 `browser-sockpuppet-chrome` 服务和 `PLAYWRIGHT_DRIVER_URL=ws://browser-sockpuppet-chrome:3000` 的注释后重新启动。

### Docker 单条命令

```bash
docker run -d --restart always -p "127.0.0.1:5000:5000" \
  -v datastore-volume:/datastore --name changedetection.io \
  docker.io/dgtlmoon/changedetection.io
```

镜像的 `:latest` 标签对应最新稳定版，`:dev` 对应开发分支；也可以改用 `ghcr.io/dgtlmoon/changedetection.io`。更新时拉取新镜像后重建容器即可。

### Python pip

```bash
pip3 install changedetection.io
changedetection.io -d /path/to/empty/data/dir -p 5000
```

同样访问 `http://127.0.0.1:5000`。Windows 用户可按官方 wiki 的 Microsoft Windows 页面说明安装，其他常见问题在官方 wiki 里也有对应条目。

### 官方云托管与浏览器扩展

不想自己维护服务器，可以用官方提供的云端订阅：注册后通过浏览器登录，自带 Chrome 浏览器、代理与自动更新，最多 5,000 个监控。Chrome 扩展用于快速把当前页面加入自己的实例，开源代码在 `dgtlmoon/changedetection.io-browser-extension` 仓库。

## 五、综合评价

changedetection.io 抓住的是一个每天都在发生、却一直被交给人肉刷新的需求：网页什么时候变了，变了的那一点是不是我关心的。它把抓取、过滤、比较、条件判断和通知拆成一条清楚的链路，每一步都有现成开关，既能让普通买家只用「降价 / 补货」模板，也能让愿意折腾的人接上自己的模型、写 jq 过滤、用 MCP 让 AI 查历史。

更难得的是更新节奏和安全响应：12 月内四个版本，既有通知失败排查、登出所有会话这样的体验改进，也有多个安全公告的修复。自托管把监控列表和历史留在自己的数据卷里；不想运维也能直接用官方托管，两种入口跑的是同一套开源程序。对经常网购、关注公告或需要盯某些页面变化的人来说，它值得放进常驻工具箱。

**一句话评价：** 一款功能全面、更新勤快、把数据留在自己手里的开源网页变化监控工具，适合用它把「反复刷新」换成自动提醒的人。

---

*资料来源：*

- [changedetection.io 官方 GitHub 仓库](https://github.com/dgtlmoon/changedetection.io)
- [changedetection.io 官网](https://changedetection.io)
- [官方 MCP 介绍页面](https://changedetection.io/MCP)
- [官方 Releases 与更新日志](https://github.com/dgtlmoon/changedetection.io/releases)
- [官方 docker-compose.yml](https://github.com/dgtlmoon/changedetection.io/blob/master/docker-compose.yml)
- [Apache-2.0 LICENSE](https://github.com/dgtlmoon/changedetection.io/blob/master/LICENSE)
- [PyPI 包页面](https://pypi.org/project/changedetection.io/)
- [官方浏览器扩展仓库](https://github.com/dgtlmoon/changedetection.io-browser-extension)
- [Windows 安装说明（官方 wiki）](https://github.com/dgtlmoon/changedetection.io/wiki/Microsoft-Windows)
- [条件规则教程](https://changedetection.io/tutorial/conditional-actions-web-page-changes)
