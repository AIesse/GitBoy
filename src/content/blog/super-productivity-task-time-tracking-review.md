---
title: "Super Productivity：把待办、时间记录和专注计时放进一个本地应用"
description: "开源待办与时间追踪工具 Super Productivity 的功能、适用场景、注意事项与安装方式，基于官方文档与发布说明整理。"
pubDate: 2026-12-02T12:05:43+08:00
tags: [效率工具, 开源软件, 自托管]
---

![Super Productivity 的 Today 视图，右侧是同一天的日程时间轴](/GitBoy/images/super-productivity-task-time-tracking-review/01-today-view.jpg)

大多数人的一天是这样过去的：待办写在便签或某个 App 里，时间记在另一个工具里，番茄钟又是第三个应用，到了周末想复盘“这周到底干了什么”，只能靠回忆拼凑。工具越多，切换越频繁，记录反而越难坚持。

**Super Productivity** 是一款把待办清单、时间追踪和日程规划合在同一个界面里的开源桌面应用。它把任务、时间估算、计时器、日历和工时统计放在一处，数据默认只存在本机，不需要注册账号。

> 本文依据 Super Productivity 官方 GitHub 仓库说明、官方文档站（super-productivity.com/docs）与 v20.2.0 发布说明整理，并参考了官方商店页面的界面截图，属于资料型使用评价，没有对全部功能做逐项实机测试。功能描述以官方仓库与文档为准。

## 一、核心功能

### 1. 任务捕捉：一行文字带出标签、项目和时间

添加任务时可以直接在标题里写短语法。官方文档列出的形式有六类：`#标签`、`+项目`、`1h 30m` 这类时间估算、`@` 开头的日期、`!` 开头的截止日期，以及 `p1`–`p3` 优先级。日期位置还接受重复短语，例如 `@every friday`、`@daily`。语法要求符号前有一个空格，否则整段短语法不生效。

任务支持子任务、项目、标签、备注、附件和项目级书签。计划日期、截止日期和具体时间是三个不同的字段：计划日期说明你打算哪天做，截止日期说明必须哪天前完成，两者不会互相占据时间。

![Planner 视图按天排列任务，顶部显示当天已排工时与可用工时](/GitBoy/images/super-productivity-task-time-tracking-review/02-planner.jpg)

### 2. Planner 与 Schedule：一个决定哪天做，一个看排不排得下

Planner 是一个滚动窗口，官方文档写的是通常约 15 天，具体随工作日设置变化。每天一列，列出当天计划的任务、剩余估算工时、日历事件和重复任务投影，并按你设置的工作时长给出容量百分比。

Schedule 是时间轴视图，默认展示未来 30 天。有具体时间的任务固定在时间点上，没有时间的任务按估算时长“流动”填充在空档里；排不下时该任务会标出超载。前一天没做完的任务会出现在 “From previous days” 一行，可以直接拖到时间轴上给它一个时间。

这两个视图的分工，是这款应用跟普通待办列表最不一样的地方：多数工具只告诉你“今天有 8 件事”，它还会告诉你“这 8 件事需要 5 小时 40 分，而你今天只有 4 小时”。

![Schedule 视图把任务铺在周时间轴上，与日历事件并排](/GitBoy/images/super-productivity-task-time-tracking-review/03-schedule.jpg)

### 3. 计时与专注模式

任务的计时和专注模式是打通的。把某个任务设为当前任务后开始计时，专注会话也会跟着这个任务走。专注模式提供三种计时方式：Pomodoro、Flowtime 和倒计时（countdown），可选的滴答声、开始前的准备页和会话结束提醒都在设置里。

专注会话结束后会按天记录，出现在当天的日报和指标里。这意味着“专注了多久”和“这个任务花了多久”是两份可以互相对照的数据，而不是各自孤立。

断点提醒（break reminder）绑定的是实际追踪到的工作时间，不是墙上时钟：只有正在计时的时长才会累积到阈值。官方文档给出的默认值是工作 60 分钟后提醒、贪睡 15 分钟，并且新安装默认是关闭状态，需要自己去设置里打开。

![专注模式：当前任务、环形计时器与暂停/完成/笔记/停止按钮](/GitBoy/images/super-productivity-task-time-tracking-review/05-focus-mode.jpg)

### 4. 空闲检测与工时记录

桌面端会读取系统的键鼠活动来判断你是否真的在电脑前。一旦超过阈值没有输入，应用会暂停当前任务、把这部分时间从任务总计里扣掉，等你回来时弹窗让你决定：算到某个任务上、算作休息，还是直接丢弃。

这个设计解决的是时间追踪最常见的失真问题——开着计时器去吃饭，回来发现任务多了一小时。是否要这个弹窗、阈值多少，都可以在设置里调。

工时记录（History）按年、月、周、日四级展开，列出每一天在哪个任务上花了多少时间。官方文档明确说明它不是单独存一份时间数据，而是从任务和归档任务的每日用时计算出来的，所以改了任务数据，历史也会跟着变。基于这份记录可以生成工时表，导出后填进公司的工时系统。日报里还可以填当天的投入评分（1–4）、精力状态（1–3）和文字反思，指标页再基于这些字段出汇总和图表。

![Eisenhower Matrix 视图，四象限内可直接添加和拖动任务](/GitBoy/images/super-productivity-task-time-tracking-review/04-eisenhower.jpg)

### 5. 外部系统集成与同步

任务侧集成（官方称 issue providers）覆盖 Jira、GitHub、GitLab、Gitea、OpenProject、Linear、ClickUp、Trello、Redmine、Azure DevOps、Nextcloud Deck、CalDAV、iCal 和 Plainspace。功能是把分配给你的 issue 拉进来当任务、保持标题与状态同步，部分 provider 支持把工时回写到原系统。

同步侧同一时间只能配一个 provider，可选项包括 Nextcloud、WebDAV、Dropbox、OneDrive（官方标注为实验性）、SuperSync 和本地文件夹同步（实验性且已标记弃用）。文件类 provider 在上传时可以选择客户端加密；SuperSync 是官方自建的同步服务，端到端加密，目前仍是 beta，官方明确建议生产环境先用 Nextcloud、WebDAV 或 Dropbox。

界面本身可以扩展：支持插件、自定义 CSS 主题，桌面端还提供本地 REST API 和面向 AI 助手的 MCP 端点，以及从外部触发任务动作的 URL Scheme。组织方式也不止列表一种，内置 Kanban 和 Eisenhower Matrix 两类视图，可以自己新建视图并按规则筛选。据 v20.0.0 发布说明，这个版本加入了 Smart Lists、多标签筛选和重做的视图编辑器；v20.1.0 把原来的 Boards 正式改名为 Views。

## 二、适合哪些使用场景？

- **要按小时向客户或公司交代工时：** 需要知道每个任务花了多久，并导出工时表。
- **同时挂着 Jira、GitHub 等多个系统：** 不想在四五个网页之间来回切换看分配给自己什么。
- **一天里事情多、时间碎：** 需要一个能把任务铺到时间轴上、看清是否排得下的视图。
- **在意数据归属：** 不希望待办和工作记录存在别人的服务器上，能接受自己配同步。
- **想同时做时间记录和专注管理：** 不愿在番茄钟、待办、计时器三个应用之间切换。
- **跨平台使用：** 办公室 Windows、家里 Mac、手机 Android 都要能用同一套数据。

如果你只需要一个极简的打卡清单，或者团队协作、共享任务看板是主要诉求，它并不合适——官方自己就写明这是为个人专注工作设计的，不是团队管理工具。

## 三、优点与注意事项

**优点**

- 待办、估算、计时、日历、工时统计在同一个界面，数据互相打通，不需要在多个应用之间搬运。
- Planner 与 Schedule 分开处理“哪天做”和“几点做”，配合时间估算能提前发现排不下的一天。
- 空闲时间检测和归类弹窗，把时间记录里最常见的失真挡在源头。
- 本地优先，无账号、无遥测，桌面端数据放在本机用户目录，同步方式可选且支持自建。
- MIT 许可，2017 年开源至今，v20.2.0 于 2026 年 11 月 28 日发布，迭代节奏稳定。
- 平台覆盖完整：Linux、macOS、Windows、Android、iOS 和浏览器，安装包与包管理器条目齐全。

**注意事项**

- 断点提醒新安装默认关闭；不主动打开就永远不提醒。
- 网页版功能受限，官方文档单列了插件系统、日历集成、本地文件系统、URL Scheme 等在浏览器里不可用或受限，重功能建议用桌面端。
- SuperSync 仍是 beta，官方建议生产环境先用手头已有的 WebDAV 或 Nextcloud。
- 备份和导出是明文 JSON，即使开了同步加密也一样，官方提醒要当作敏感数据保管；issue 集成的 token 也在其中。
- 一次只能启用一个同步 provider，多设备切换方案时要逐台改配置。
- 功能密度高，设置项多，第一次打开需要花时间关掉用不上的模块；官方专门有一篇“关掉不需要的功能”的文档。

## 四、安装方式

### macOS（Homebrew）

```bash
brew install --cask superproductivity
```

也可以从官网下载页取 DMG，分 Intel 与 Apple Silicon 两个包。

### Windows

```powershell
winget install -e --id JohannesMillan.superProductivity
```

或者用 Scoop：`scoop bucket add extras; scoop install extras/super-productivity`，微软商店也有上架版本。

### Linux

```bash
flatpak install flathub com.super_productivity.SuperProductivity
```

Snap、Arch 仓库、AppImage、DEB、RPM 均有对应包。Flatpak 版数据在沙箱目录内，需要同步到沙箱外的文件夹时要额外授权。

### Docker（自托管网页版或同步服务）

官方文档区分三种用法：只自建 SuperSync 同步服务、网页版加同步、以及直接接已有的 WebDAV。自建同步服务目前只提供 linux/amd64 镜像，需要一个能拿到 HTTPS 证书的域名和可用的 SMTP 账号（注册要邮件验证），官方也注明自建属于“支持有限”的范围。

### 直接试用

不想装的话，官方网页版 app.super-productivity.com 可以直接打开，数据存在浏览器本地存储里。

官方项目地址：[github.com/super-productivity/super-productivity](https://github.com/super-productivity/super-productivity)

## 五、综合评价

Super Productivity 的价值不在于把待办做得比谁漂亮，而在于它把“计划—执行—记录—复盘”这条链子接在了一个应用里。任务上的时间估算会进 Planner 的容量计算，计时的结果会进 History 和 Metrics，专注会话和投入评分又回到当天的日报。这条链路闭合之后，复盘不需要再靠回忆。

它也有明确的取舍：功能密度高、设置项多，新用户第一周大概率要花时间做减法；网页版是桌面端的缩减版，真正的完整体验在 Electron 客户端上；同步方案虽然多，但最省心的那个（SuperSync）还在 beta。这些都属于使用前提，不是缺陷——知道自己在什么场景下用它，比把它当全能工具更实际。

如果你的痛点正是“事情记在不同地方、时间算不清楚”，它是一个值得花一个下午配置的选项。数据在自己手里、许可证是 MIT、迭代还在继续，这三点对长期使用的工具来说比功能列表更重要。

**一句话评价：** 一款把待办、时间追踪与专注计时真正打通的本地优先开源工具，适合需要按任务算工时、又想把数据留在自己设备上的人。

---

*资料来源：*

- [Super Productivity 官方 GitHub 仓库](https://github.com/super-productivity/super-productivity)
- [Super Productivity 官网](https://super-productivity.com/)
- [官方文档：Planner 视图](https://super-productivity.com/docs/explanation/planner-view/)
- [官方文档：同步方式对比](https://super-productivity.com/docs/reference/sync-integration-comparison/)
- [官方 Releases（最新 v20.2.0）](https://github.com/super-productivity/super-productivity/releases)
