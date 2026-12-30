---
title: "Easydict：Mac 上的开源词典与翻译工具，划词、截图、AI 解释一个窗口搞定"
description: "Easydict 是免费开源的 macOS 词典与翻译应用：划词翻译、截图 OCR、20 多种词典与翻译服务同窗对照，还能用命令行和本地接口调用。"
pubDate: 2026-12-30T08:24:48+08:00
tags: [macOS, 效率工具, 开源软件]
---

![Easydict 查询窗口：输入一句英文后，有道词典、DeepL、内置 AI 与 Codex 同时给出结果](/GitBoy/images/easydict-macos-dictionary-translator-review/01-query-window.jpg)

读英文资料，真正花时间的往往不是「看不懂」，而是来回折腾：在网页里选中一句，复制，切到翻译网站，粘贴，等结果；碰到一张英文截图，只能把字敲出来再查；想看看同一个词在不同词典里怎么解释，又要同时开好几个标签页。macOS 自带的词典和系统翻译能应付一部分，但入口是散的——词典只管释义，翻译只管整句，截图里的文字还得另想办法。把这些入口收进一个窗口、一次选中就同时出结果，是 Easydict 想解决的事。

**Easydict 是一款免费开源（GPL-3.0）的 macOS 词典与翻译应用。** 它常驻菜单栏，用快捷键或鼠标划词唤起，把输入的词句、选中的文字或截图中识别出的文字，同时交给多个词典、翻译服务和 AI 模型查询，结果在同一个窗口里上下排列。项目 2022 年 11 月创建，目前在 GitHub 上有 15,804 星、864 个 fork，累计发布 62 个版本，最新稳定版为 2.30.0（2026-12-16），12 月 27 日发布了带命令行工具的 2.31.0 预发布版，仓库最近一次提交在 2026-12-29。

> 本文依据 Easydict 官方 GitHub 仓库 README、docs 使用指南、服务总览、命令行工具文档、GitHub Releases 发布说明与官网 easydict.app 整理（2026-12-30），属于资料型评价。作者未在实机上逐项测试每个服务；快捷键、权限与功能状态以官方文档为准，各在线服务的可用性、价格与免费额度以其当前说明为准。配图取自官方仓库、发布说明与官网。

## 一、核心功能

### 1. 四种查词入口：输入、划词、截图与静默 OCR

一次查询的入口有四个，官方文档给出的默认快捷键分别是：

- 输入翻译 `⌥ + A`：弹出输入窗口，键入单词或整句后按回车查询。
- 快捷键划词 `⌥ + D`：直接查询当前选中的文字；也可以选中后把鼠标悬停在出现的查询图标上点击。
- 截图翻译 `⌥ + S`：框选屏幕区域，识别区域内的文字并翻译。
- 静默截图 OCR `⇧ + ⌥ + S`：只识别、不翻译，文字直接进入剪贴板。

此外还有一个迷你窗口（`⌥ + F`），用于不打开完整窗口时快速查询。这些快捷键都能在「设置 → 翻译 → 更多快捷键」和「设置 → 截图 → 更多快捷键」里修改；剪贴板翻译、翻译并替换、润色并替换等操作默认不占用快捷键，可以按需分配。

划词和截图分别对应两项系统权限：辅助功能用于读取选中文字与文本替换，屏幕录制用于截图翻译和 OCR，配合浏览器或快捷指令时还会用到自动化权限。官方文档提醒，重装或更换签名后可能需要重新授权；划词图标没有出现时，先检查「设置 → 划词」里的排除语言和最小字符长度——官方口径是默认不排除任何语言，这两项只影响图标是否自动显示，不影响快捷键划词。

![一次查词的路径：四个入口、系统权限、识别与查询、结果去向](/GitBoy/images/easydict-macos-dictionary-translator-review/02-workflow.jpg)

### 2. 一个窗口，对照 20 多种服务

Easydict 最有辨识度的设计是「同题多解」：同一段文字可以同时交给多个服务，结果一张卡片接一张卡片排在同一个窗口里，方便横向对照，而不是关掉一个页面再开另一个。官方服务总览把这些服务分成几类：

- 词典：Apple 系统词典、用户自己导入的 MDict 词典、有道词典。
- 通用翻译：DeepL、Google 翻译、Bing 翻译、Apple 翻译无需密钥；百度翻译、火山翻译、阿里翻译、豆包翻译需要自备凭据；小牛翻译、彩云小译由项目内置。
- AI 翻译：内置 AI；OpenAI、DeepSeek、Groq、智谱 AI、MiniMax、腾讯 TokenHub、Gemini、Claude、百度千帆需要填写自己的 API Key；自定义 OpenAI 接口可以添加多个实例；Ollama 可以直接连接本机模型。
- 命令行服务：Claude Code、Codex、GitHub Copilot、Antigravity，先在终端登录即可复用对应账号。
- AI 工具：润色、总结、「这是什么」三项内置功能。

新安装后，查询窗口默认启用有道词典、DeepL 和内置 AI 三个服务，其余需要到「设置 → 服务」里自行添加、启停和排序。官方还允许为主窗口、悬浮窗口和迷你窗口分别勾选服务——比如主窗口只看词典和 AI，迷你窗口只留一个翻译。README 写明可选翻译语言有 52 种，但官方服务总览同时提示，不同服务的语种覆盖并不一致。

![多个服务同时对照：同一句英文分别由 OpenAI、DeepL、有道词典、系统翻译、Google、百度、火山给出结果](/GitBoy/images/easydict-macos-dictionary-translator-review/03-multi-services.jpg)

### 3. AI 不止翻译：解释、润色与公式识别

除了把 AI 当作又一个翻译通道，Easydict 还内置了三种 AI 工具：润色、总结，以及「这是什么」——用首选语言解释不熟悉的词、术语或代码。AI 结果支持 Markdown 渲染，可以复制、重新查询或折叠卡片。2.29.0 的发布说明在「近期亮点」里回顾 2.28.0 时写明：截图翻译可以处理数学公式并编辑 LaTeX，同时加入了「这是什么」用来解释陌生术语或代码。

截图 OCR 的引擎也能换成视觉模型：默认用 Apple Vision 在本机识别文字和二维码，官网文档提到可在「设置 → 截图」启用有道回退，或改选支持图片输入的 OpenAI、Codex、Claude、Gemini、DeepSeek 以及自定义 OpenAI 服务中的模型。这里有一条边界要写清楚——一旦改用远程模型，截图就会发送给该服务，不再是纯本机处理。

![DeepL、内置 AI、GitHub Copilot 与「这是什么」解释并排显示在同一窗口](/GitBoy/images/easydict-macos-dictionary-translator-review/04-ai-explain.jpg)

### 4. 本机词典、离线翻译与朗读：哪些能不出网

如果在意隐私，或者经常在没有网络的场景下使用，官方文档给出的路径是：优先使用 Apple Dictionary、自己导入的 MDict 词典、Apple 离线翻译或 Ollama 里运行的本机模型，并停用会联网的服务。Apple 翻译从 macOS 15 开始可以开启离线翻译，未开启或使用 macOS 14 时需要安装快捷指令配合。官方仓库的 docs 里为这三类本机能力各准备了一篇专题指南。

朗读（TTS）支持 Apple、百度、Bing、Google 和有道五种语音，可以在 TTS 设置里切换默认语音与是否自动朗读。隐私方面，官方口径写得比较直接：查询历史默认关闭，要开启「设置 → 通用」里的「收藏与历史记录」才会记录；2.30.0 把这组开关移到了「通用」页，新用户默认关闭，升级用户沿用原来的设置。同一版发布说明还提醒，即使关掉历史记录，应用仍会在本地日志目录保留最近 10 张诊断截图，分享日志前要检查是否含敏感信息；2.31.0 的更新说明则称，这一数量已从 10 张减到 5 张。

![「通用」设置页：语言、外观、字体大小、开机启动，收藏与历史记录默认关闭，Anki Connect 显示未启用](/GitBoy/images/easydict-macos-dictionary-translator-review/05-settings.jpg)

### 5. 终端、脚本与其他应用怎么用它

2.31.0 预发布版带来的主要新功能是命令行工具：在「设置 → 通用 → 应用集成」中打开「启用命令行工具」后，会在 `/usr/local/bin` 下创建 `easydict` 和 `edict` 两个软链接，不用开启 HTTP 服务器，通过本地 Unix Socket 就能调用翻译、润色、OCR、朗读、取词、历史收藏与 Anki 制卡。同一版本还新增了韩语、法语、德语、意大利语、俄语、巴西葡萄牙语和土耳其语七种界面语言。官方文档给出的命令行示例包括：

```bash
edict translate "Hello, world!" --to zh-Hans
edict t "hello" -s deepl -s google
edict t --clipboard --copy
edict ocr example.png --translate
edict summary -i article.md -o summary.md
edict t "serendipity" -s apple --type dictionary --anki
```

对普通用户更常用的可能是 Anki 联动：在设置里启用 Anki Connect 后，查到的词条可以通过 `--anki` 直接做成 Anki 卡片，2.31.0 还改进了卡片中对词典格式的保留。此外还有两类集成方式：其他应用可以通过 `easydict://query?text=hello%20world` 这样的 URL Scheme 发起查询，官方文档给了配合 PopClip 使用的 AppleScript 片段；开发者可以在「设置 → 通用 → 应用集成」开启本地 HTTP 服务器（默认端口 8080），向 `POST /translate` 或 `POST /streamTranslate` 发送请求，把 Easydict 当作本机翻译接口来用。HTTP 服务默认授权列表为空，需要到「设置 → 服务 → HTTP」逐个添加并开启。

![CLI 服务同窗对照：Google、内置 AI、Codex、Claude Code、GitHub Copilot 与 Antigravity](/GitBoy/images/easydict-macos-dictionary-translator-review/06-cli-services.jpg)

## 二、适合哪些使用场景？

- **经常读英文网页、论文和文档：** 选中一句按 `⌥ + D`，或在输入框里敲词，多个翻译与 AI 的解释一次看全。
- **想同时看词典释义、整句翻译和 AI 解释：** 查一个词既想知道中文意思，也想看英文例句和语境说明。
- **经常处理截图里的文字：** 用 `⌥ + S` 框选翻译，或用 `⇧ + ⌥ + S` 把文字直接送进剪贴板。
- **习惯 macOS 系统词典或 MDict：** 复用系统「词典」App 里已启用的词典，或导入自己的 MDX/MDD 词库。
- **手上有 API Key 或本机 Ollama：** 把 OpenAI、Gemini、Claude、DeepSeek 或本地模型接进同一个查询窗口。
- **要在终端或脚本里查词：** 用 `edict` 做管道翻译、文件批处理，或者通过本地 HTTP 接口给其他程序调用。

如果只是偶尔查一两个单词、很少碰到英文长句和截图，macOS 自带的文本查词与系统翻译可能已经够用，未必需要另外安装。

## 三、优点与注意事项

**优点**

1. 免费开源，GPL-3.0 许可证，没有付费版本；15,804 星、62 个版本，最近一次提交在 2026-12-29，维护活跃。
2. 一个窗口对照多个词典、翻译与 AI 服务，比在浏览器标签页之间来回切换省事得多。
3. 入口齐全：输入、划词、截图翻译、静默 OCR、迷你窗口、URL Scheme、PopClip、命令行、本地 HTTP 接口都覆盖到了。
4. 服务清单可自己裁剪：每个窗口单独勾选服务，能用系统词典、MDict、Apple 离线翻译和本机 Ollama 组合出纯本地用法。
5. 文档细致：中文使用指南、服务总览、命令行工具参考和专题教程都在仓库 docs 里，权限、快捷键与隐私口径写得清楚；Homebrew Cask 可直接安装。

**需要留意**

1. 仅支持 macOS。当前稳定版 2.30.0 要求 macOS 13.0 及以上，macOS 11 和 12 用户需使用旧版 2.7.2；仓库开发分支的 README 已写明后续版本将要求 macOS 14，macOS 13 用户届时停在 2.31.0。
2. 2.31.0 目前在 GitHub 上标记为 Pre-release，带命令行工具等新功能；不想尝鲜可以直接装稳定版 2.30.0（Homebrew Cask 目前提供的也是 2.30.0）。
3. 默认启用的三个服务（有道词典、DeepL、内置 AI）都会把查询文本发往在线服务，要纯本机处理需手动停用；内置 AI 无需密钥，但官方说明上游限制变化时可能暂时不可用。
4. 2.29.0 移除了内置的 ChatGPT 登录，Codex 用户需要先安装 Codex CLI 并运行 `codex login`，GitHub Copilot 也需要支持 ACP 的 CLI 版本。
5. 开启本地 HTTP 服务器后，所有能访问该端口的本机程序都能使用已授权的翻译服务；应用还会在本地日志目录保留最近几张诊断截图（2.30.0 发布说明为 10 张，2.31.0 减至 5 张），分享日志前需要检查。
6. 仓库当前对外部 PR 实行邀请制，想贡献代码需先在 Issue 里与维护者沟通。

## 四、安装方式

### Homebrew 安装（推荐）

```bash
brew install --cask easydict
```

Homebrew Cask 当前提供 2.30.0，依赖 macOS 13 及以上。

### 手动下载 DMG

打开 [Easydict Releases](https://github.com/tisfeng/Easydict/releases)，下载最新稳定版 2.30.0 的 `Easydict.dmg`（约 41 MB，同页附 `SHA256SUMS.txt` 校验文件）或 zip 包；macOS 11、12 用户下载 2.7.2。首次打开后按提示到「系统设置 → 隐私与安全性」为 Easydict 打开辅助功能与屏幕录制权限，之后就可以用 `⌥ + A` 或 `⌥ + D` 开始查询。

### 启用命令行工具

安装 2.31.0 后，打开「Easydict → 设置 → 通用 → 应用集成」，开启「启用命令行工具」，按系统提示授权创建软链接，然后在终端运行：

```bash
easydict translate 'Hello, world!' --to zh-Hans
```

官方项目地址：[github.com/tisfeng/Easydict](https://github.com/tisfeng/Easydict)

## 五、综合评价

Easydict 抓的是一个很具体的日常场景：读英文资料时，查词、整句翻译、截图识字分散在不同入口，每查一次就要切换一次上下文。它的做法不算复杂，但组合得很实用——四个入口对应四种真实动作，一个窗口同时摆出词典释义、翻译和 AI 解释，再通过服务开关把 Apple 系统词典、MDict、离线翻译和本机模型串成可以完全不出网的方案。从 2022 年更新到现在，62 个版本、GitHub Releases 上各版本资产的累计下载计数合计超过 95 万次，说明它不是一时兴起的小工具，而是有人长期维护、按反馈补细节的项目。

对 Mac 用户来说，它的使用门槛只有两点：授权两项系统权限，以及按需配置服务与 API Key。如果你每天都要和英文资料打交道，或者经常需要从截图里抠文字，它值得装上一个试试；如果只是偶尔查词，系统自带的工具也够用。

**一句话评价：** 一款免费开源、入口齐全、更新勤快的 macOS 词典与翻译窗口，把查词、截图 OCR 和多服务对照做进了同一个界面。

---

*资料来源：*

- [Easydict 官方 GitHub 仓库](https://github.com/tisfeng/Easydict)
- [Easydict 官网](https://easydict.app/zh/)
- [Easydict 官方使用指南（中文）](https://github.com/tisfeng/Easydict/blob/dev/docs/user-docs/zh/GUIDE.md)
- [Easydict 官方服务总览](https://github.com/tisfeng/Easydict/blob/dev/docs/user-docs/zh/SERVICES.md)
- [Easydict Releases 与发布说明](https://github.com/tisfeng/Easydict/releases)
