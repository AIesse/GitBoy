---
title: "Mole：在终端里敲一条命令，清掉堆了两年的 Mac 垃圾"
description: "Mole 是免费开源的 Mac 清理工具，一条 mo 命令覆盖深度清理、应用卸载、磁盘分析、系统维护与实时状态，附安装方式与使用前提。"
pubDate: 2026-12-06T08:23:26+08:00
tags: [开源软件, 效率工具, macOS]
---

![Mole 官方 README 里的清理结果：不同机器一次清出的空间从几十 GB 到 120 GB 不等](/GitBoy/images/mole-mac-cleaner-review/01-mole-cleanup-results.jpg)

Mac 用久了都会遇到同一个场面：系统设置里存储条一路变红，「系统数据」占掉几十 GB，点进去却只有一个模糊的数字；想删点什么，又不知道 `~/Library/Caches` 下面哪个是能删的缓存、哪个是某个软件赖以启动的配置。装一个清理软件吧，先要接受按月订阅、几百兆的体积和一次全盘扫描，卸载时还得再找工具清残留。

Mole 走的是另一条路：把这件事交给终端里的一条命令。

**Mole 是一个免费开源的 macOS 清理与系统维护工具，主体是一条名为 `mo` 的命令行程序，源码以 GPL-3.0 许可发布。** 它把深度清理、应用卸载、系统维护、磁盘分析、实时状态监控和项目产物清理收进同一个命令的不同子命令里，扫描和删除都在本机完成；除此之外还有一支用 SwiftUI 独立重写的付费图形界面版 Mole for Mac，两个产品可以同时安装。

> 本文依据 Mole 官方 GitHub 仓库（README 中文版、SECURITY.md、Releases）、官网 mole.fit 中文站、官方功能文档与「CLI 和 Mac 版该选哪个」一文整理，核对时间为 2026-12-06。涉及执行效果的部分以官方文档和发布说明为准，属资料型使用评价，并未在本机逐条运行全部命令。

## 一、核心功能

### 1. 深度清理：缓存、日志与卸载残留

`mo clean` 扫描的是几类已知可以安全删除的内容：用户应用缓存与日志、App Store 缓存、浏览器缓存、开发工具缓存（npm、pnpm 等包管理器的下载缓存）、已经卸载但留下的残留文件，以及废纸篓。

官方文档写明的分组顺序是：先列 App 缓存（合并了浏览器、云盘客户端缓存与 App 日志），开发工具、AI 工具、通讯和设计工具各自成组，之后是卸载残留、在下载和桌面里放了两周以上的安装包，以及系统数据——后者包括本地 Time Machine 快照、系统缓存与日志、旧 macOS 安装器和过期壁纸下载，最后才是废纸篓。

有两个细节值得提前知道。一是 `mo clean` 默认会清空 `~/.Trash`，想保留就在 `mo clean --whitelist` 里勾上 Trash；各卷的废纸篓（如 `/Volumes/*/.Trashes`）不会跟着清。二是「系统数据」是 macOS 的存储分类，不是某个文件夹，Mole 量出来的大小不会和系统设置里的数字完全一致，硬链接共享的文件也不会重复计算。

![免费开源部分的核心是一条 mo 命令，六个子命令分别对应清理、卸载、维护、分析、状态与项目产物](/GitBoy/images/mole-mac-cleaner-review/02-cli-commands.png)

### 2. 卸载与维护：把装完就不管的软件收拾干净

`mo uninstall` 移除已安装的应用，同时处理 Mole 能确认属于这个应用的相关文件。它有两个比较克制的设计：如果同一应用的另一个已安装副本还在使用这些文件，会自动保留；如果应用此前已被手动删掉，运行 `mo clean` 去扫残留即可。

以 App 自己标识命名的数据（容器、设置、网页存储）随 App 一起移除，按名称匹配到的其他个人数据默认保留。想连个人数据一起清，用 `mo uninstall --with-data`，或者在卸载预览页按 `D` 逐项选择要删的路径；反过来，`--keep-data` 会全部保留。浏览器配置文件和 App Group 容器在预览里单独列出。卸载完如果发现 shell、Hook 或 MCP 配置里还引用着已删除的路径，Mole 只提示文件和行号，不改动这些配置——这点对装过一堆命令行工具的人挺重要，配置被自动改写往往比残留更麻烦。

`mo optimize` 处理的是另一类事：刷新 Finder 的快速预览缩略图与图标缓存、刷新 DNS 缓存、优化系统数据库、做磁盘校验。官方说明里明确写了「非必要、当前执行不安全或不可用的任务会跳过并说明原因」，比如 Safari 开着时数据库优化会被跳过。可用 `mo optimize --whitelist` 排除某些任务或路径。

![Mole for Mac 的清理页：扫描完成后先给出一个总量，再让你查看明细](/GitBoy/images/mole-mac-cleaner-review/03-app-clean.jpg)

### 3. 磁盘分析：在终端里看清空间去哪了

`mo analyze` 是一个终端里的交互式磁盘浏览器：方向键与 Vim 快捷键浏览、快速过滤、多选标记、Finder 预览、把选中的东西移进废纸篓。它先给一个概览，按占用比例列出主目录、用户资源库、应用程序、系统资源库这些大项，再逐层下钻。

几个实际会用到的开关：外置磁盘默认不出现在概览里，要单独看就 `mo analyze /Volumes` 或指定挂载路径；`mo analyze /private/tmp` 只检查临时目录，不会把它变成自动清理目标；`mo analyze --json /path` 输出结构化结果，每一项都带 `scan_status`，取值为 `complete`、`partial` 或 `unavailable`——脚本要判断结果是否完整，看这个字段，不要看退出码，未完成的扫描同样返回 0。

官方文档也交代了它的边界：逐文件扫描时，共享全部数据块的 APFS 克隆只计一次，但文件夹的快速估算仍可能重复计算共享块；macOS 不允许终端读取的文件夹会一直标为部分扫描；终端界面只列出最大的 30 项，读不到的条目可能不在其中，但 JSON 输出包含全部条目。

![Mole for Mac 的分析页：矩形树图按色块展示磁盘占用，左侧是当前目录的层级](/GitBoy/images/mole-mac-cleaner-review/04-app-analyze.jpg)

### 4. 状态看板：CPU、内存、磁盘、网络一屏看完

`mo status` 是一个只读的系统仪表盘，涵盖 CPU 与负载、内存、磁盘读写与余量、网络流量、电源与进程。健康评分综合了 CPU、内存、磁盘余量、SMART 状态、I/O 读写、温度、电池状况和运行时间。看板里按 `k` 可以切换看板小猫，按 `c` 调整显示的 CPU 核心数，按 `q` 退出，这些设置会自动保存。

对脚本友好的一面是 JSON：`mo status --json` 输出一次快照，输出被管道重定向时会自动切换成 JSON，`mo status --watch --interval 2s` 则持续输出换行分隔的 JSON（NDJSON）。僵尸进程诊断是只读的，不会结束进程，也不影响健康分。当默认 IPv4 路由走 VPN 或隧道接口时，流量图表统计的是这个接口，避免和物理网卡重复计算。

![Mole for Mac 的状态页：顶部是健康评分与 CPU、GPU、内存、电池、磁盘、网络、风扇卡片，下方是可排序的进程列表](/GitBoy/images/mole-mac-cleaner-review/05-app-status.jpg)

### 5. 项目产物与安装包：开发者顺手，普通人也用得上

这一组命令是命令行版独有的，图形界面版没有对应入口。

`mo purge` 找的是可以随时重新构建的项目生成目录，比如 `node_modules`、`target`、`.build`、`build`、`dist`。结果按项目归类展示，只永久删除你勾选确认的产物，最近 7 天内有改动或无法确认改动时间的默认不勾选。扫描优先用 `fd`，没有时回退到 `find`；包含部署密钥、嵌套 Git 仓库或 Git 追踪文件的目录会受保护；扫描深度是配置根目录下 6 层，更深的项目可以加一个更近的根目录。

`mo installer` 在下载目录、桌面、Homebrew 缓存、iCloud、Mail、Telegram 等位置找 DMG、PKG、MPKG、ISO、XIP 和安装器 ZIP，清理前列出各文件大小与来源。扫描有总时长上限，出错或超时就放弃，不会在不完整的数据上动手；最终删除前还会再校验一次文件没变。

`mo slim` 只在 Apple Silicon Mac 上工作，用来移除通用应用里的 Intel 代码。它只列出归你所有、带 Developer ID 签名的应用及各自的 Intel 代码大小，先在副本上瘦身，副本保留 Apple Silicon 代码并通过代码签名与 Gatekeeper 检查后才替换原应用，原应用进废纸篓。App Store 应用、Apple 应用、设为 Rosetta 打开的应用和正在运行的应用都不处理。应用更新后 Intel 代码会回来，这是正常的——它不是一次性省空间的手段。

## 二、适合哪些使用场景？

- **Mac 存储常年告急：** 系统数据越吃越多，想知道到底是哪些缓存和日志在占地方，而不是对着「其他」猜。
- **装过一堆软件又懒得清残留：** 卸载时希望应用本体、配置、自启动项一次处理完，不用再去找残留清理工具。
- **不想为清理功能订阅付费：** 命令行版免费开源，扫描、预览、清理全都能用。
- **习惯用终端、想留证据：** 每次清理都写进 `~/Library/Logs/mole/operations.log`，`mo history` 可以回看删了什么。
- **需要把清理接进脚本或 Raycast / Alfred：** 有 `--json`、`--dry-run` 和现成的快捷启动器脚本。
- **写代码的人：** `node_modules`、`target` 这类构建产物堆积如山时，`mo purge` 能按项目整理出来给你逐项确认。

如果只是偶尔删几个大文件、也从不用终端，那么系统自带的存储管理加上 Finder 就够用了，未必需要引入一个命令行工具。

## 三、优点与注意事项

**优点**

- 免费开源，GPL-3.0，官方明确说明两款产品都不发送遥测。
- 覆盖面集中：清理、卸载、维护、分析、状态、项目产物，一个 `mo` 记住就行，不必为每件事装一个软件。
- 删除前有安全阀：`clean`、`uninstall`、`optimize`、`purge`、`installer`、`slim` 全支持 `--dry-run` 预览，`--debug` 可以看详细诊断。
- 日常运行不需要 `sudo`，只有触及系统级清理时才按需请求管理员权限。
- 操作有日志：默认写在 `~/Library/Logs/mole/operations.log`，`mo history` 或 `mo history --json` 都能查。
- 更新很勤：截至 2026-12-06，macOS 版最新发布是 V1.76.0（2026-12-05），Windows 分支同日发到 1.48.0、Linux 分支到 0.9.0。
- 文档齐全，README 有完整中文版，官网另有功能文档和常见问题。

**注意事项**

- 命令行版面向终端，界面就是文字。想要图形界面得用 Mole for Mac，那是独立闭源应用，$19 一次买断、可用于两台 Mac、含持续更新，要求 macOS 14 或更高；命令行版要求 macOS 12 或更高，兼容 Intel 与 Apple Silicon。
- 删除方式不一致：`mo uninstall`、`mo analyze`、`mo slim` 确认后默认移入废纸篓，而 `clean`、`purge`、`installer` 是永久删除；`mo uninstall --permanent` 会跳过废纸篓。想留后路就先用 `--dry-run` 看清单。
- `mo clean` 默认清空 `~/.Trash`，删完就没有回收站可找了。
- 白名单文件读不到时，`clean`、`purge`、`optimize` 会直接停止，不会在没有白名单的情况下继续执行——这是刻意设计，但意味着配置文件权限出问题时会「什么都不做」。
- 安装渠道只有三个：Homebrew、官方仓库、mole.fit。官网点名 molemac.com、moleapp.net、molefit.com 都不是 Mole，`mole.bluecatbot.com` 上的 Windows App 是同名社区项目。
- Windows 与 Linux 版是各自独立的分支和版本号，支持范围与 macOS 版不完全一致，装之前看对应分支的 README。

## 四、安装方式

### macOS：Homebrew

```bash
brew install mole
```

装完直接敲 `mo` 打开交互式菜单，或者 `mo --help` 看全部子命令。

### macOS：脚本安装

Homebrew 不再支持你的 macOS 版本时，用官方脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash
```

脚本默认装到 `/usr/local/bin`，可能会要一次管理员密码。希望以后 `mo update` 不用输密码，可以装到用户目录：

```bash
mkdir -p "$HOME/.local/bin"
curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash -s -- --prefix "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"
```

想把 `export PATH` 写进 `~/.zshrc` 才会长期生效。也可以用 `bash -s -- 1.75.0` 指定版本，`bash -s -- main` 跟开发分支（官方提醒它可能不稳定）。Nix 用户则可以用 `nix profile install github:tw93/mole/main#mole`。

### Windows 与 Linux

Windows 命令行版：

```powershell
iwr -useb https://raw.githubusercontent.com/tw93/Mole/windows/quick-install.ps1 | iex
```

Linux 命令行版：

```bash
curl -fsSL https://raw.githubusercontent.com/tw93/Mole/linux/install.sh | bash
```

### 想用图形界面

Mole for Mac 从 [mole.fit](https://mole.fit/zh/) 下载，或 `brew install --cask mole-app`。官方说明里有个值得知道的细节：扫描是免费的，付费只针对执行删除等操作，每项破坏性工具在激活前可以用两次，足够先比较扫描结果。

### 装完先做这几件事

```bash
mo clean --dry-run       # 先看会删什么，不动手
mo uninstall --dry-run   # 卸载预览，同样不动手
mo analyze               # 空间去哪了
mo status                # 机器状态如何
mo completion            # 配好 Tab 补全
```

官方还提供了一键给 Raycast 和 Alfred 添加启动项的脚本，以及给 Claude Code、Codex、Cursor 这类编程 Agent 用的 skill：装上后 Agent 删东西前会先用 `--dry-run` 把清单给你看，卸载 App 和要管理员权限的步骤留给你自己跑。

## 五、综合评价

Mole 解决的是 Mac 用户一个反复出现、却没有标准答案的问题：空间被缓存和残留吃掉了，但不敢随便删。它的答案是先把「删什么」摊开给你看，再用一条命令去执行，并且把每次操作记进日志。`--dry-run` 和 `mo history` 这两个设计，比多清几个 GB 更能让人敢用。

它另一处值得关注的地方是边界划得清楚：哪些命令进废纸篓、哪些是永久删除、哪些任务会因为不安全而跳过、脚本安装和 Nix 安装分别怎么升级，官方文档都写出来了。对于一款会删除文件的工具，把「它不会做什么」讲清楚，比堆功能更重要。

从社区反馈看，这款工具的热度不是靠营销堆出来的：截至 2026-12-06，仓库有 77,281 个 star、2,809 个 fork，官网标注 188 位贡献者，macOS 版的发布节奏基本是一周多次。对普通用户来说，最省事的路径是先 `brew install mole`，跑一次 `mo clean --dry-run` 看看清单长什么样——如果那份清单里的东西你都不认识，那正好说明你需要它。

**一句话评价：** 一个把「清理 Mac」拆成看得见清单的免费开源命令行工具，适合愿意敲一行命令、换取删除前先看清楚的人。

---

*资料来源：*

- [Mole 官方 GitHub 仓库](https://github.com/tw93/Mole)
- [Mole 官网（中文）](https://mole.fit/zh/)
- [Mole 官方功能文档](https://mole.fit/zh/docs)
- [官方说明：CLI 和 Mac 版该选哪个](https://mole.fit/zh/blog/mole-cli-vs-mac-app)
- [Mole 官方 Releases](https://github.com/tw93/Mole/releases)
- [Mole 的 GPL-3.0 许可证](https://github.com/tw93/Mole/blob/main/LICENSE)
