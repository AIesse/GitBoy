---
title: "last30days-skill 真机实测：一条指令能扫回多少真实讨论"
description: "在本机安装并运行 last30days v4.8.1，keyless 状态下实测 Reddit、YouTube、dev.to 的覆盖与认证边界，记录完整输出与截图。"
pubDate: 2026-12-02T18:28:58+08:00
tags: [开源工具, AI Agent, 研究工具, Skill, 实测]
---

# last30days-skill 真机实测：一条指令能扫回多少真实讨论

写一篇技术文章前，真正的调研往往要开十几个标签页：Reddit 翻评论、YouTube 找字幕、Hacker News 看争论。last30days 把这件事压成一条指令，宣称只搜最近 30 天、按真实互动排序、每条结论都带出处。这类工具最容易让人犯的错，是把 README 的清单当成实际能用的能力——所以我装到本机，用不登录、不填 key 的状态跑了一遍。

下面严格分开三件事：官方声称了什么、我在本机看到了什么、以及这些结果能支持什么判断。

## 官方能力

按项目 README，last30days 是一个 Agent Skill，装进 Claude Code、Codex、Cursor 等宿主后，用 `/last30days 主题` 发起研究：并行检索 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub 等平台，按点赞、upvote、播放量乃至预测市场赔率排序，再由智能体合并同一事件、写成带引用的简报。项目采用 MIT 许可证，作者 Matt Van Horn，仓库为 `mvanhorn/last30days-skill`。

README 给出的上手门槛是 Python 3.12+；Reddit、Hacker News、Polymarket、GitHub 四个来源零配置可用；X、YouTube 字幕、TikTok、Instagram 等来源需要浏览器 Cookie 或各自的 API key。还有发现模式、对比模式、招聘信号、本地资料库与周期简报等进阶用法，本文只转述，不做结论。

## 直接测试

测试环境：macOS 27.2（arm64），Python 3.12.14，last30days v4.8.1，2026-12-02 CST。技能已安装在 `~/.agents/skills/last30days`。首次配置选择「不读浏览器 Cookie」，写入 `SETUP_COMPLETE=true` 与 `BROWSER_CONSENT=false`；全程未配置任何 API key 或 `gh` 登录。

先跑只读诊断：

- `last30days.py --diagnose` 返回 8 个可用来源，包括 reddit、youtube、hackernews、polymarket、github 与 grounding（Web），配置来源为 `env_only`。
- `--resolve-save-dir` 返回默认 `~/Documents/Last30Days`；本次用 `--save-dir` 定向到实测目录，没有写进默认文档目录。

![运行环境与保存目录](/GitBoy/images/last30days-skill-mx5zgu1h20j1/01-runtime.txt.png)

![诊断：keyless 可用来源](/GitBoy/images/last30days-skill-mx5zgu1h20j1/02-diagnose.txt.png)

![首次配置：选择不读浏览器 Cookie](/GitBoy/images/last30days-skill-mx5zgu1h20j1/03-setup-diagnose.txt.png)

然后做一次完整研究运行，主题就是 last30days 本身：`last30days.py "last30days skill AI research" --emit=compact --plan -`，并传入 GitHub 仓库、subreddit 与话题标签等实体定位参数。

结果 87.0 秒完成，输出带徽章、证据聚类、Stats、Partial Coverage、Source Coverage 与引擎页脚：

- Reddit：15 帖，合计 4,482 upvotes、1,218 comments
- YouTube：7 个视频，5 个拿到字幕，合计 202 views
- dev.to：12 篇文章，988 reactions、1,081 comments
- 证据按故事合并成 6 个聚类，榜首是「我用 last30days 挑下一条视频选题」（score 57）

![真实研究运行：来源覆盖统计](/GitBoy/images/last30days-skill-mx5zgu1h20j1/04-research-run.txt.png)

![运行日志：87 秒完成与来源降级说明](/GitBoy/images/last30days-skill-mx5zgu1h20j1/05-run-log.txt.png)

命令原始输出、stderr 日志和完整报告都已存档，并把 6 条网页检索结果追加到原始报告的补充区段。

## 解读

最直观的收获是：keyless 状态下，这个工具确实能把分散的讨论收回成一份有出处的简报。Reddit 的 upvote 数、YouTube 字幕、dev.to 的 reactions 都是真实返回的字段，不是从模型记忆里编出来的；聚类把同一故事的多条结果并在一起，读起来比逐条搜索更接近「一份调研」。

第二个收获是要按来源看覆盖边界。本次只有 Reddit、YouTube、dev.to 三个来源返回内容；X 未启用，GitHub 项目模式因为没装 `gh` 被跳过，TikTok 与 Instagram 因为没提供 URL 清单且没有 key 报 discovery empty。这些状态写在 Partial Coverage 里，和「这个平台没人讨论」是两件事。对读者来说，这反而比一句「支持十几个平台」更有用：知道哪些来源当场能跑，才能判断要不要接 key。

还有一处细节值得说明：本次输出带有「From your library」段落，因为本机此前保存过同一主题。按技能规范，这段只作为历史背景，不能算本次新鲜证据。工具把两类信息明确标开，这一点在写作时很关键。

## 未测边界

本次只做了一次主题研究，没有测试发现模式三段式协议、`--competitors` 对比、`--hiring-signals`、`--drill` 追问与 JSON 输出，也没有测试自托管/托管 API、本地资料库和周期简报。X、TikTok、Instagram、Bluesky、Perplexity 等需要凭据的来源未配置，因此不对它们的覆盖能力下结论。

单次 87 秒运行只支持「本次可用」的初始观测，不构成长期稳定性、性能或成本结论。文中出现的 star 数来自视频字幕与第三方文章，未经 GitHub API 复核，因此不作为本文论据。

客观前提一并说明：项目许可为 MIT；引擎需要 Python 3.12+；YouTube 字幕依赖 `yt-dlp`；完整覆盖 X、TikTok、Instagram 需要对应的凭据或浏览器授权；报告默认保存在本地目录，不会自动上传。

## 结论

last30days 把「最近 30 天真有人在聊什么」这件事做成了一条可复现的指令。keyless 下，Reddit、YouTube、dev.to 就有足够的内容量形成一份带引用的简报；想要 X、TikTok、Instagram 等来源，再按官方来源矩阵补凭据。

一句话判断：写稿前的社区调研，先用免配置路径跑一遍看覆盖，再决定要不要为更多来源接 key。

---

*资料来源：*

- [仓库](https://github.com/mvanhorn/last30days-skill)
- [README 中文](https://github.com/mvanhorn/last30days-skill/blob/main/README.zh-CN.md)
- [运行时规范](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md)
- [中文项目综述](https://tokenfly.club/zh-TW/products/last30days)
- [技术拆解](https://quibbler.cn/post/1940)
