---
title: "Firecrawl 真机实测：哪些能力免密钥能用，哪些必须登录"
description: "在本机安装 CLI 与 Local 二进制并逐条执行 scrape、search、parse、map、crawl 后，记录真实可用的边界与接入方式。"
pubDate: 2026-12-02T17:23:02+08:00
tags: [开源工具, AI Agent, 网页抓取, MCP, 实测]
---

# Firecrawl 真机实测：哪些能力免密钥能用，哪些必须登录

给 Agent 接网页数据，最麻烦的往往不是抓，而是抓回来的一堆导航、脚本和广告。Firecrawl 把网页变成干净的 Markdown，再交给 Agent 使用。但"开源"和"免密钥"不是一回事：哪些命令真能裸跑，哪些会卡在登录，只有实际敲一遍才知道。

这次我在本机装了官方 CLI 和 Local 二进制，在完全不登录、不填 API key 的状态下逐条测试，并把命令输出留了档。下面只写跑过的结果和官方文档能对应的部分，两者严格分开。

## 官方能力

按项目 README，Firecrawl 提供三种使用方式：Local（本机一个二进制，含 scrape / crawl / map 与 MCP server）、Cloud（云端 API，额外提供 search 和 Alexandria）、以及从 `apps/api` 自托管完整服务端。SDK 覆盖三种方式，Cloud 支持结构化 JSON、摘要和截图。

README 还写明 Keyless 每月提供 1,000 免费 credits，覆盖 MCP、CLI 和 API，不需要注册。这句话容易让人以为所有命令都能裸跑——实测发现需要更细的区分。

## 直接测试

测试环境：macOS 27.2（arm64），Node.js v24.14.0，Firecrawl CLI v1.30.0，Local 二进制 v0.1.1，2026-12-02 CST。`view-config` 显示 Not authenticated，全程未配置 API key。

Cloud CLI 能跑通的三条：

- `firecrawl search "firecrawl mcp server" --limit 3`，约 4.7 秒返回 3 条结果，包含官方文档页、官方 MCP 仓库和用例页。
- `firecrawl parse sample.html --full-page`，约 4.7 秒把一个本地 HTML 的导航、标题、段落、列表、链接和页脚完整转成 Markdown。
- `firecrawl scrape https://docs.firecrawl.dev/mcp-server --format markdown`，返回 Scrape ID，正文和 Markdown 链接都保留下来。

Cloud CLI 需要登录的三条：

- `firecrawl map https://docs.firecrawl.dev`
- `firecrawl crawl https://docs.firecrawl.dev/mcp-server --limit 2`
- `firecrawl batch-scrape ... --wait`

这三条都以同一错误退出：`Not authenticated. Run "firecrawl login --browser" ... Or set FIRECRAWL_API_KEY`，耗时约 2 到 3 秒，没有进入实际抓取。

补测 Local 二进制的三条：

- `firecrawl-local scrape https://docs.firecrawl.dev/mcp-server --markdown --browser never`，输出干净 Markdown，标题层级与链接都保留。
- `firecrawl-local map https://docs.firecrawl.dev --limit 8 --browser never`，返回 8 条文档 URL。
- `firecrawl-local crawl https://docs.firecrawl.dev/mcp-server --limit 2 --max-depth 1 --browser never`，2 页完成，`creditsUsed: 0`、`errors: []`，约 2.8 秒。

命令输出已逐条保存，并转录成带命令与设备标注的图片：

![search 免密钥实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/04-search.txt.png)

![parse 本地 HTML 实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/06-parse.txt.png)

![scrape 文档页实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/07-scrape-links.txt.png)

![map 需要登录的实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/auth-boundary-map.png)

![crawl 需要登录的实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/auth-boundary-crawl.png)

![batch-scrape 需要登录的实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/auth-boundary-batch.png)

![Local scrape 实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/11-local-scrape.txt.png)

![Local map 实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/12-local-map.txt.png)

![Local crawl 实测输出](/GitBoy/images/last30days-skill-mx5x47nlo635/13-local-crawl.txt.png)

## 解读

最有用的结论是要按入口看分界线：Cloud CLI 免密钥状态下，Search、Scrape、Parse 可以直接用；Map、Crawl、Batch Scrape 需要先登录或提供 key。Local 二进制则是另一条路径，scrape / map / crawl 都能在本机直接跑，本次 crawl 也没有消耗云端 credits。官方文档说的是额度层面"覆盖 MCP / CLI / API"，但没有逐命令列出认证要求，实测把入口差异补全了。

这决定了上手路径。只是想把几个页面或本地文件变成 Agent 可读的 Markdown，用免密钥 CLI 就能开始；要做整站遍历又不想先接账号，可以先用 Local 二进制在本地跑 map 和 crawl；要走云端批量任务，再完成登录。对"先验证效果再决定要不要接"的场景，这个边界很实用。

## 未测边界

本次没有测试 Local 二进制的 `serve` HTTP API、`mcp` stdio 模式、`init` 集成与 `find-tools` / `data`，也没有做自托管部署、结构化 JSON 输出、Alexandria 数据调用，以及长时间运行、复杂动态站点和大规模批量任务。上述能力来自官方 README，本文只做转述。

测试期间 GitHub API 返回 403 限流，因此没有引用未经复核的精确 star 数值。所有结论只基于本机的九条 CLI 命令与四条 Local 命令输出，以及官方 README。

客观前提一并说明：项目许可为 AGPL-3.0；Local 二进制需要 Rust 与 C 编译器来完成编译安装；MCP server 需要 Node.js 22 或更新版本；自托管需要 Docker Compose 及配套的 Redis、PostgreSQL 与浏览器服务；免密钥额度有每月上限。

## 结论

Firecrawl 把网页整理成 Agent 可读输入这件事是成立的，Cloud CLI 的 scrape、search、parse 与 Local 二进制的 scrape、map、crawl 都能免密钥验证。Cloud CLI 的整站与批量入口需要登录，这是上手前要先知道的一步。

一句话判断：想快速让 Agent 读懂网页，先用免密钥 CLI 跑 scrape 和 parse；要上整站抓取，先用 Local 二进制在本地跑 map 和 crawl，再决定是否接云端登录。

---

*资料来源：*

- [仓库](https://github.com/firecrawl/firecrawl)
- [README](https://github.com/firecrawl/firecrawl/blob/main/README.md)
- [MCP 配置文档](https://docs.firecrawl.dev/mcp-server)
- [免密钥说明](https://docs.firecrawl.dev/mcp-server/keyless)
- [自托管指南](https://docs.firecrawl.dev/contributing/self-host)
