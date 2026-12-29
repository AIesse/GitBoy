---
title: "UniGetUI：把 WinGet、Scoop、Chocolatey 等包管理器装进同一个图形界面"
description: "UniGetUI 是 MIT 开源的包管理器图形前端，把 WinGet、Scoop、Chocolatey、Homebrew、APT 等收进一个窗口，支持批量安装更新、包列表备份与命令行。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2026-12-29T08:11:34+08:00
tags: [开源软件, 效率工具, 工具]
---

![UniGetUI 官方截图：在 Discover Packages 页面按来源筛选，一次搜索 WinGet、Chocolatey、Scoop 等仓库里的软件](/GitBoy/images/unigetui-package-manager-gui-review/01-discover.jpg)

在 Windows 上装软件，很多人都有过两种体验：要么在浏览器里搜官网、找下载按钮，一不小心点进带捆绑的下载站；要么装上了 WinGet、Scoop、Chocolatey 这类包管理器，却发现每家命令不一样、包名不一样、更新也得各敲各的。命令行确实干净，但对不想背命令的人来说，门槛始终在那里。

**UniGetUI** 是一个开源的包管理器图形前端。它最早叫 WingetUI，由 Martí Climent 创建，2026 年 3 月起由 Devolutions 接手维护，项目仍以 MIT 许可开源。它自己不是软件仓库，而是把电脑里已有的 WinGet、Microsoft Store、Scoop、Chocolatey、Homebrew、MacPorts、APT、DNF、Pacman、Snap、Flatpak 等包管理器统一接到一个窗口里，让搜索、安装、更新、卸载和备份都变成点鼠标的事。仓库 `Devolutions/UniGetUI` 目前有 28,175 Star、1,046 Fork、184 位贡献者（含匿名）、8,555 次提交和 130 个 Release，最新稳定版 v2027.1.0 发布于 2026-12-09。

> 本文属于资料型评价：内容依据 UniGetUI 官方 GitHub 仓库、README、docs 目录下的命令行与包管理器文档、v2027.1.0 发布说明以及 Devolutions 官网整理。配图 6 张取自官方仓库 `media/` 目录，另 1 张位置示意图为自绘。本文没有在作者电脑上实际安装运行，功能、平台限制与版本细节均以官方页面和最新版本为准。

## 一、核心功能

### 1. 跨包管理器搜索与安装

打开软件后的第一页是 Discover Packages。左侧「Sources」列出当前平台可用的软件源，可以只勾选 WinGet、Microsoft Store（列表里显示为 WinGet: msstore）、Chocolatey、Scoop、npm 等其中几个；右侧表格逐行给出软件名、Package ID、版本和来源。搜索模式提供了按包名、按 ID、两者都匹配、精确匹配以及「显示相似包」几档，还可以要求区分大小写或忽略特殊字符。

勾选一个包后，上方「Install selection」下拉菜单能选择普通安装、以管理员身份安装、交互式安装、跳过哈希校验，或者只下载安装包不安装；把多个包一起勾上再点安装，就是批量安装。点开某个软件的名称会进入详情页，能看到发布者、许可、主页、安装包直链、SHA256、依赖项、发行说明，以及本机是否已装、装的是哪个版本。

![UniGetUI 官方截图：软件详情页列出发布者、许可、安装包直链、SHA256、依赖项，以及「Update to version」按钮](/GitBoy/images/unigetui-package-manager-gui-review/02-details.jpg)

给每个包单独定制安装方式也很方便。在「installation options」窗口里，可以指定要安装的版本（例如回退到旧版）、架构、安装目录、是否以管理员运行、是否跳过哈希校验，还能设置跳过小版本更新、自动更新，并预览即将执行的完整命令行。

![UniGetUI 官方截图：单个包的安装选项窗口，可固定版本、指定架构与安装位置，并实时预览将要执行的 winget 命令](/GitBoy/images/unigetui-package-manager-gui-review/03-options.jpg)

官方文档说明，这些按软件保存的安装选项会在后续升级时继续沿用。需要提前知道的是，UniGetUI 是「前端」：除 Scoop 外它不会替你安装包管理器，而是调用系统里已经装好的 WinGet、Chocolatey、Homebrew 等；首次检查时找不到的管理器会被自动关闭，装好对应工具后到它的页面点一下「Enable」重新扫描即可。

![UniGetUI 官方截图：Package manager preferences 页面逐个显示 WinGet、Scoop、Chocolatey、npm 等是否就绪，可单独开关和查看配置](/GitBoy/images/unigetui-package-manager-gui-review/06-managers.jpg)

### 2. 更新集中处理：忽略、跳过版本与批量更新

第二页 Software Updates 把所有包管理器报告的可用更新汇总在一张表里，同时显示当前版本、新版本和来源。顶部「Update selection」支持一键更新选中项，也可以对某几个包执行以管理员身份更新、跳过哈希校验、只下载安装包、先卸载再更新，或者「忽略所选软件的更新」。右键或下拉菜单里还能对单个包「跳过这个版本」「暂停更新」或只看详情。

![UniGetUI 官方截图：Software Updates 页面汇总所有可用更新，并在「Update selection」菜单里提供更新、卸载后更新、忽略更新等选项](/GitBoy/images/unigetui-package-manager-gui-review/04-updates.jpg)

批量操作不会立刻把电脑卡住，而是进入操作队列：已安装页面、更新页面和 Bundles 页面里的任务会在底部队列里显示进度，可以单独取消。官方说明操作历史会保留最近 1,000 次操作，每次操作最多保存 5,000 行日志，排错时可以回看。系统托盘图标在有更新时也会给出提示，并可在托盘中直接更新或卸载。

![UniGetUI 官方截图：更新任务进入底部队列依次执行，每项可暂停或取消](/GitBoy/images/unigetui-package-manager-gui-review/08-queue.jpg)

### 3. 已安装软件管理、包列表与分享

Installed Packages 页面把各包管理器已安装的软件列在一起，支持按来源筛选、批量卸载、忽略更新。更实用的是 Package Bundles（包组合）：把想保留的软件勾成一个列表，可以导出为文件、导出为 `.ps1` 脚本，或者导入到另一台电脑一次性装回——官方说明导入时会保留包来源，并恢复之前跳过或固定的版本。

![UniGetUI 官方截图：Package Bundles 页面把常用软件做成列表，可批量安装、导出或生成 .ps1 脚本](/GitBoy/images/unigetui-package-manager-gui-review/05-bundles.jpg)

Bundles 还能生成「软件包链接」分享给朋友，对方在装好 UniGetUI 的电脑上打开链接就能看到同一份清单。v2027.1.0 的更新说明提到，Bundles 现在会保留来自本地来源（例如 Microsoft Store 或 Steam）的包，并在导入时恢复此前跳过的版本。

### 4. 备份恢复与定时维护

在备份方面，UniGetUI 支持把软件清单备份到本地文件，换新电脑时一键恢复。默认每次备份会覆盖上一份文件，但可以打开「按时间戳命名」保留多份，并设置只保留最近若干份。备份还可以同步到私有的 GitHub Gist：登录一次 GitHub 账号后，新电脑上就能拉取清单恢复。

自动更新和定时维护也做成了可选项：更新检查可以按间隔执行，也可以每天或每周在指定时间执行；发现更新后可以直接自动安装，或者按天、按周定时安装；本地备份与云端备份同样可以设置为启动时或每天、每周执行。哪些软件参与自动更新、哪些跳过，都可以按软件单独设置。

### 5. 命令行、终端界面与自动化接口

虽然主打图形界面，UniGetUI 也保留了完整的自动化出口。安装包会附带一个 `uniget` 启动器，提供交互式终端界面（TUI）和一套子命令：

- `uniget tui` 在终端里搜索、安装、更新和卸载软件，界面和桌面端共用同一套包管理器、安装选项和操作历史；加 `--fake-data` 可以进入演示模式，用假数据把玩界面而不改动真实系统。
- 命令行覆盖 `package search / install / update / uninstall / update-all`、`bundle import / export / install`、`backup local create`、`backup cloud create` 等操作，支持 PowerShell 脚本调用。
- 以 `--headless` 参数启动时，程序不开窗口，只暴露本地自动化接口；文档同时给出了 IPC 参考和各管理器的稳定 ID。
- Windows 正式安装会注册 `unigetui://` 协议，软件包链接可以直接唤起客户端。

另外，设置里的扩展页默认关闭，按需打开后还可以管理 Git 仓库，或在 Windows 上查看驱动、在 macOS 13 及以上管理 Xcode 版本；这些属于附加能力，不了解的话保持关闭即可。

![自绘示意图：UniGetUI 位于用户与包管理器之间，不自建仓库，最终安装仍由 WinGet、Scoop、Homebrew、APT 等完成](/GitBoy/images/unigetui-package-manager-gui-review/07-position.jpg)

## 二、适合哪些使用场景？

- **不想背命令的 Windows 用户**：想用 WinGet、Chocolatey 的软件源，又希望像应用商店一样点鼠标搜索、安装、更新。
- **同时用多种包管理器的人**：WinGet 装一批、Scoop 装一批、Chocolatey 装一批，以前要记三套命令，现在在一个窗口里统一查看和更新。
- **刚重装系统或换新电脑的人**：用包列表导出一份清单，到新机恢复；或者用 GitHub Gist 备份随时拉回。
- **懒得逐个点更新的人**：把更新检查和安装交给定时任务，只对个别软件跳过指定版本。
- **需要批量装软件的人**：装机、给家人朋友装常用软件时，勾选多个包一次装完，或直接把包列表分享出去。
- **用 Mac 或 Linux 但想要统一界面的人**：macOS 上的 Homebrew、MacPorts，Linux 上的 APT、DNF、Pacman、AUR、Snap、Flatpak 也能在同一界面管理。
- **习惯终端和脚本的人**：用 `uniget tui` 或子命令写进自动化流程，`--headless` 模式适合跑在后台。

## 三、优点与注意事项

**优点**

1. **MIT 开源，更新勤快**：28,175 Star、184 位贡献者、130 个 Release，最新版 v2027.1.0 于 2026-12-09 发布，距离上一稳定版仅一周；仓库内有 59 份语言文件，包含简体中文（99%）与繁体中文（100%），界面有中文可用。
2. **一个窗口管多套包管理器**：Windows 端集成 WinGet、Microsoft Store、Scoop、Chocolatey、PowerShell、pip、uv、npm、Bun、Cargo、.NET Tool、vcpkg 等；macOS 与 Linux 也有对应构建，省去在几套命令和包名之间来回切换。
3. **细节考虑得比较全**：单包的版本、架构、安装位置、静默参数会保存并在升级时沿用；批量安装、批量更新、操作队列、最近 1,000 条历史记录都齐备。
4. **迁移与分享成本低**：包列表可以导出、导入、生成脚本，生成链接分享给朋友，还能备份到私有 GitHub Gist。
5. **图形界面之外留足了自动化出口**：TUI、CLI、无窗口模式和本地 IPC 接口都有公开文档，Windows 安装器还能选择是否把 `uniget` 加入 PATH。
6. **本地优先**：配置与缓存保存在本机用户目录（Windows 为 `%LOCALAPPDATA%\UniGetUI`，macOS 为 `~/Library/Application Support/UniGetUI`，Linux 为 `$XDG_DATA_HOME/UniGetUI` 或 `~/.local/share/UniGetUI`），密钥交给 Windows 凭据管理器或系统安全存储，不依赖某个云端账号。

**注意事项**

1. **平台与系统前提**：主打 Windows 10 / 11，同时为 macOS（Apple Silicon 与 Intel）和 Linux（x64、arm64）提供构建；Linux 要求 glibc 2.27 及以上（Ubuntu 18.04+、Debian 10+、RHEL 8+、Fedora 28+），旧系统会在启动时报 GLIBC 版本错误。Windows 的 `.zip` 与 Linux/macOS 的压缩包默认不是便携模式，需要便携时按文档在程序旁放置 `ForceUniGetUIPortable` 标记文件；便携版不会注册 `unigetui://` 协议，也不会修改 PATH。
2. **它只是前端，管理器要自己装**：除 Scoop 外，包管理器需要预先存在于系统中；Windows 上如果没有可用的系统 WinGet，会回退到随软件附带的 Pinget；Microsoft Store 管理器依赖近期版本 Microsoft Store 自带的 `store.exe` 预览工具，官方注明仅在 Windows 11 测试过，且默认关闭，需要在包管理器页面手动启用。
3. **软件包来自第三方**：README 明确说明 UniGetUI 与各个包管理器没有隶属关系，包由第三方提供，安装前应核对来源与发布者，只从可信渠道安装软件。
4. **部分能力有平台差异**：桌面快捷方式与开始菜单规则仅 Windows 可用；Xcode 页面仅 macOS 13 及以上；驱动页仅 Windows；便携模式标记在 macOS 上会在应用更新后被替换，需要重新创建。

## 四、安装方式

### 1. Windows

官方推荐通过 Microsoft Store 安装（商店页 ID 为 `xpfftq032ptphf`）。也可以用安装包或包管理器：

```powershell
# WinGet
winget install --exact --id Devolutions.UniGetUI --source winget

# Scoop
scoop bucket add extras
scoop install extras/unigetui

# Chocolatey
choco install unigetui
```

v2027.1.0 的 Windows 安装包 x64 约 42.3 MB、arm64 约 40.0 MB，便携版 `.zip` 约 63.7 MB（x64）与 60.7 MB（arm64）。常规安装时默认勾选「Add to PATH」，安装器还会注册 `unigetui://` 协议。

### 2. macOS

从 GitHub Releases 下载磁盘镜像或压缩包，Apple Silicon 选 `arm64`，Intel 选 `x64`（v2027.1.0 的 dmg 分别约 75.0 MB 与 81.3 MB）。把应用拖到「应用程序」后，命令行启动器位于：

```bash
/Applications/UniGetUI.app/Contents/MacOS/uniget tui
```

### 3. Linux

按发行版选择 `.deb`、`.rpm` 或 `.tar.gz`（x64 与 arm64 均有，v2027.1.0 的 x64 deb 约 45.5 MB）：

```bash
# Debian / Ubuntu
sudo apt install ./UniGetUI.linux-x64.deb

# Fedora / RHEL
sudo dnf install ./UniGetUI.linux-x64.rpm

# 免安装压缩包
tar -xzf UniGetUI.linux-x64.tar.gz
./UniGetUI
```

### 4. 命令行与终端界面

Windows 下在安装目录运行 `.\uniget.exe`，Linux 与 macOS 安装后命令为 `uniget`。常用示例如下：

```powershell
# 打开终端界面（加 --fake-data 进入演示模式）
.\uniget.exe tui --fake-data

# 在 WinGet 中搜索软件
.\uniget.exe package search --query chrome --manager winget

# 一次更新所有可用更新并等待结束
.\uniget.exe package update-all --wait true
```

官方项目地址：[github.com/Devolutions/UniGetUI](https://github.com/Devolutions/UniGetUI)

## 五、综合评价

UniGetUI 的价值，是把「命令行包管理器」这件对普通用户不太友好的事，变成了一套可以放心点鼠标的桌面体验：软件来源可见，版本和依赖可见，安装参数可改，批量操作有队列，换电脑还能用包列表一键恢复。它没有另起炉灶造应用商店，而是老老实实当一层统一界面，借 WinGet、Scoop、Chocolatey、Homebrew、APT 等成熟工具的力，这条路线让它的覆盖面比单一来源的软件管理器宽得多。

项目在 2026 年被 Devolutions 接手后仍保持 MIT 开源，版本节奏没有放慢，v2027.1.0 又补上了 Microsoft Store、uv 和 MacPorts 三个包管理器；Devolutions 官网首页标注其月活跃用户已达 30 万以上，也说明了这类工具的受众规模。对既想享受包管理器的干净卸载与集中更新、又不想天天敲命令的人来说，UniGetUI 是目前 Windows 上最值得先试的一个选择。

**一句话评价：** 一个 MIT 开源、持续高频更新、把十余种包管理器收进同一个窗口的图形前端，适合想让软件安装和更新变得省心的 Windows 用户，也照顾到了 Mac、Linux 与命令行党。

---

*资料来源：*

- [UniGetUI 官方 GitHub 仓库](https://github.com/Devolutions/UniGetUI)
- [UniGetUI 官网（Devolutions）](https://devolutions.net/unigetui/)
- [UniGetUI v2027.1.0 发布说明](https://github.com/Devolutions/UniGetUI/releases/tag/v2027.1.0)
- [UniGetUI 命令行参考（docs/CLI.md）](https://github.com/Devolutions/UniGetUI/blob/main/docs/CLI.md)
- [UniGetUI 包管理器配置文档（docs/PACKAGE_MANAGERS.md）](https://github.com/Devolutions/UniGetUI/blob/main/docs/PACKAGE_MANAGERS.md)
- [UniGetUI 便携模式说明（docs/PORTABLE.md）](https://github.com/Devolutions/UniGetUI/blob/main/docs/PORTABLE.md)
- [UniGetUI 翻译语言清单（TRANSLATION.md）](https://github.com/Devolutions/UniGetUI/blob/main/TRANSLATION.md)
- [UniGetUI MIT 许可证](https://github.com/Devolutions/UniGetUI/blob/main/LICENSE)
- [Devolutions 接手 UniGetUI 的公告](https://devolutions.net/blog/unigetui-enters-its-next-chapter-with-devolutions/)
