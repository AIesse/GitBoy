---
title: "last30days-skill 真机实测：一条指令能扫回多少真实讨论"
description: "在本机安装并运行 last30days v4.8.1，先跑 keyless 路径，再免费启用 X 与 GitHub 来源；记录一个会让来源悄悄变少的 --quick 参数差异。"
pubDate: 2026-12-02T18:48:51+08:00
tags: [开源工具, AI Agent, 研究工具, Skill, 实测]
---

# last30days-skill 真机实测：一条指令能扫回多少真实讨论

写一篇技术文章前，真正的调研往往要开十几个标签页：Reddit 翻评论、YouTube 找字幕、Hacker News 看争论。last30days 把这件事压成一条指令，宣称只搜最近 30 天、按真实互动排序、每条结论都带出处。这类工具最容易让人犯的错，是把 README 的清单当成实际能用的能力——所以我装到本机，先用不登录、不填 key 的状态跑，再补上免费可用的 X 与 GitHub 来源，逐条看真实输出。

下面严格分开三件事：官方声称了什么、我在本机看到了什么、以及这些结果能支持什么判断。

## 官方能力

按项目 README，last30days 是一个 Agent Skill，装进 Claude Code、Codex、Cursor 等宿主后，用 `/last30days 主题` 发起研究：并行检索 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub 等平台，按点赞、upvote、播放量乃至预测市场赔率排序，再由智能体合并同一事件、写成带引用的简报。项目采用 MIT 许可证，作者 Matt Van Horn，仓库为 `mvanhorn/last30days-skill`。

README 给出的上手门槛是 Python 3.12+；Reddit、Hacker News、Polymarket、GitHub 四个来源零配置可用；X、YouTube 字幕、TikTok、Instagram 等来源需要浏览器 Cookie 或各自的 API key。还有发现模式、对比模式、招聘信号、本地资料库与周期简报等进阶用法，本文只转述，不做结论。

## 直接测试

测试环境：macOS 27.2（arm64），Python 3.12.14，last30days v4.8.1，2026-12-02 CST。技能已安装在 `~/.agents/skills/last30days`。首次配置选择「不读浏览器 Cookie」，写入 `SETUP_COMPLETE=true` 与 `BROWSER_CONSENT=false`；第一轮全程未配置任何 API key 或 `gh` 登录。

先跑只读诊断：

- `last30days.py --diagnose` 返回 8 个可用来源，包括 reddit、youtube、hackernews、polymarket、github 与 grounding（Web），配置来源为 `env_only`。
- `--resolve-save-dir` 返回默认 `~/Documents/Last30Days`；本次用 `--save-dir` 定向到实测目录，没有写进默认文档目录。

![运行环境与保存目录](/GitBoy/images/last30days-skill-mx606d9t19pc/01-runtime.txt.png)

![诊断：keyless 可用来源](/GitBoy/images/last30days-skill-mx606d9t19pc/02-diagnose.txt.png)

![首次配置：选择不读浏览器 Cookie](/GitBoy/images/last30days-skill-mx606d9t19pc/03-setup-diagnose.txt.png)

然后做一次完整研究运行，主题就是 last30days 本身：`last30days.py "last30days skill AI research" --emit=compact --plan -`，并传入 GitHub 仓库、subreddit 与话题标签等实体定位参数。

结果 87.0 秒完成，输出带徽章、证据聚类、Stats、Partial Coverage、Source Coverage 与引擎页脚：

- Reddit：15 帖，合计 4,482 upvotes、1,218 comments
- YouTube：7 个视频，5 个拿到字幕，合计 202 views
- dev.to：12 篇文章，988 reactions、1,081 comments
- 证据按故事合并成 6 个聚类，榜首是「我用 last30days 挑下一条视频选题」（score 57）

![真实研究运行：来源覆盖统计](/GitBoy/images/last30days-skill-mx606d9t19pc/04-research-run.txt.png)

![运行日志：87 秒完成与来源降级说明](/GitBoy/images/last30days-skill-mx606d9t19pc/05-run-log.txt.png)

### 免费启用 X 与 GitHub

第一轮只跑 keyless 路径。要补齐 X 与 GitHub，两条都是免费方式，不需要买 API 额度：

- GitHub：`setup --store-key GITHUB_TOKEN` 把本机已有的 token 写入技能配置。诊断从 `has_github: false` 变成 `true`；直接调用搜索接口也验证了匿名档就能返回 10 条 issue/PR，token 档把搜索限额从 10 次/分钟提到 30 次/分钟、核心接口提到 5000 次/小时。
- X：`setup --allow-browser-cookies` 在本机 Safari 找到 x.com 登录态，只保存浏览器名称，不保存 cookie 值。配置写入 `BROWSER_CONSENT=true` 与 `FROM_BROWSER=safari`，诊断的来源列表随之出现 `x`。

![免费启用 X 与 GitHub 来源](/GitBoy/images/last30days-skill-mx606d9t19pc/06-source-config.txt.png)

### 一个参数差异：--quick 会悄悄裁掉来源

补完配置后第一次复测，我带了 `--quick` 想要快一点，结果输出只有 `Sources: 2 active (Reddit, YouTube)`——X 和 GitHub 一行日志都没有，等于根本没执行。

查 stderr 里的规划日志才看到原因：`[Planner] sq1 ... sources=[youtube,reddit]`。`--quick` 有自己的来源优先级，会把计划裁成少数几个来源；而在默认深度下，同一份计划变成 `sources=[x,reddit,youtube,github,hackernews,devto]`，六个来源全部进入执行。

去掉 `--quick` 重跑，94.6 秒完成，5 个来源真正返回内容：dev.to、GitHub、Reddit、X、YouTube。其中 X 16 帖、GitHub 项目模式 1 条结果，X 的证据带真实 x.com 链接和互动数，可以直接作为引用。

![对比：--quick 与默认深度的来源差异](/GitBoy/images/last30days-skill-mx606d9t19pc/07-quick-pitfall.txt.png)

这个差异值得单独记一笔：配置里显示某个来源可用，并不代表这次运行真的会去搜它。`--quick` 是速度优先模式，规划器会替你做减法；想要完整覆盖，用默认深度，并在 stderr 的规划日志里核对一次最终 sources 列表。

命令原始输出、两轮 stderr 日志和完整报告都已存档，并把 6 条网页检索结果追加到原始报告的补充区段。

## 解读

最直观的收获是：keyless 状态下，这个工具确实能把分散的讨论收回成一份有出处的简报。Reddit 的 upvote 数、YouTube 字幕、dev.to 的 reactions 都是真实返回的字段，不是从模型记忆里编出来的；聚类把同一故事的多条结果并在一起，读起来比逐条搜索更接近「一份调研」。

补齐 X 与 GitHub 后，能明显看到证据密度上来了：X 的帖子直接给出平台内的互动数据，GitHub 项目模式返回的是实时仓库信息，两类来源都能和 Reddit、视频里的说法互相印证。整个过程没有购买任何 API 额度——GitHub 用本机 token 提额，X 用已经登录的浏览器会话。

按来源看覆盖边界也很清楚。第一轮只有 Reddit、YouTube、dev.to 返回内容；X 未启用，GitHub 项目模式因为没装 `gh` 被跳过，TikTok 与 Instagram 因为没提供 URL 清单且没有 key 报 discovery empty。这些状态写在 Partial Coverage 里，和「这个平台没人讨论」是两件事。对读者来说，这比一句「支持十几个平台」更有用：知道哪些来源当场能跑，才能判断要不要做额外配置。

还有一处细节值得说明：输出带有「From your library」段落，因为本机此前保存过同一主题。按技能规范，这段只作为历史背景，不能算本次新鲜证据。工具把两类信息明确标开，这一点在写作时很关键。

## 未测边界

本次只做了主题研究，没有测试发现模式三段式协议、`--competitors` 对比、`--hiring-signals`、`--drill` 追问与 JSON 输出，也没有测试自托管/托管 API、本地资料库和周期简报。TikTok、Instagram、Bluesky、Perplexity 等需要凭据的来源未配置，因此不对它们的覆盖能力下结论。

两轮运行分别耗时 87 秒和 94.6 秒，只支持「本次可用」的初始观测，不构成长期稳定性、性能或成本结论。文中出现的 star 数来自视频字幕与第三方帖子，未经 GitHub API 逐条复核，因此不作为本文论据。

客观前提一并说明：项目许可为 MIT；引擎需要 Python 3.12+；YouTube 字幕依赖 `yt-dlp`；读浏览器 Cookie 需要显式授权，引擎只保存浏览器名称、不保存 cookie 值；macOS 钥匙串可能在后续运行时再次询问，选择「始终允许」可保持授权；报告默认保存在本地目录，不会自动上传。

## 结论

last30days 把「最近 30 天真有人在聊什么」这件事做成了一条可复现的指令。keyless 下，Reddit、YouTube、dev.to 就有足够的内容量形成一份带引用的简报；再花几分钟用本机 token 和浏览器会话补上 GitHub 与 X，覆盖能扩到五个来源，全程不需要付费。

一句话判断：写稿前的社区调研，先用免配置路径跑一遍看覆盖，再补免费凭据扩来源；跑的时候留意深度参数，用默认深度才能拿到完整来源。

---

*资料来源：*

- [仓库](https://github.com/mvanhorn/last30days-skill)
- [README 中文](https://github.com/mvanhorn/last30days-skill/blob/main/README.zh-CN.md)
- [运行时规范](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md)
- [中文项目综述](https://tokenfly.club/zh-TW/products/last30days)
- [技术拆解](https://quibbler.cn/post/1940)
