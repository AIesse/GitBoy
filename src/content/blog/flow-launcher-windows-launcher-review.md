---
title: "Flow Launcher：给 Windows 装一个键盘启动器，找应用、文件、书签只敲几个字"
description: "开源免费的 Windows 启动器 Flow Launcher：按 Alt+Space 搜应用、文件、书签和系统命令，插件清单 387 条，附功能、场景、安装方式与注意事项。"
pubDate: 2026-12-17T09:20:03+08:00
tags: [效率工具, 开源软件, 工具]
---

![Flow Launcher 主搜索窗口：输入 visual studio 后列出已安装程序，右侧显示当前选中项的图标与名称](/GitBoy/images/flow-launcher-windows-launcher-review/01-main-search.jpg)

在 Windows 上找一样东西，路径总是很固定：点开开始菜单翻应用列表，打开资源管理器一层层进文件夹，想算个数得开计算器，想关机得点开始菜单再点电源，想搜个网页要开浏览器。这些碎事单件只花十几秒，可每天重复几十次，窗口切来切去，桌面就被切乱了。Everything 能秒搜文件名，但它只管文件；开始菜单能启动程序，却不能搜文件内容、不能算数、不能执行系统命令。

**Flow Launcher 是一个面向 Windows 的开源键盘启动器。** 按一下热键（默认 `Alt + Space`）弹出搜索框，敲几个字就能启动程序、搜索文件和文件内容、做计算、查浏览器书签、搜网页、执行关机锁屏这类系统命令。功能通过插件扩展：仓库内置 12 个核心插件，官方插件清单里共有 387 条插件记录（含这 12 个内置项），来自 271 位作者。项目采用 MIT 许可证，GitHub 上 16,326 星、716 个 fork，最新正式版为 v2.1.4（2026-09-20），仓库最近一次提交在 2026-12-12。

> 本文依据 Flow Launcher 官方 GitHub 仓库 README、官网 flowlauncher.com、官方文档站 flowlauncher.com/docs 与 GitHub Releases 资料整理，属于资料型使用评价。作者未在 Windows 上逐项实机测试每个插件，操作效果以官方文档说明为准；配图取自官网与官方仓库 README。

## 一、核心功能

### 1. 一个搜索框，应用、文件、计算、网页搜索都在里面

官方快速上手把核心流程总结成三步：按热键、打字、回车。默认热键是 `Alt + Space`，可在 Settings → Hotkeys 里修改。打开后直接输入就能同时匹配应用、文件与文件夹、计算器、网页搜索和系统命令：输入 `chr` 找 Chrome，输入文件名找文件，输入 `14 * 3` 立即出结果，输入 `cats` 选中 Google 结果去搜索，输入 `shutdown`、`lock`、`sleep` 执行关机、锁屏、睡眠。

程序搜索支持缩写与模糊匹配：官方使用技巧里举例，`gk` 可以匹配 GitKraken，`acr` 可以匹配 Acrobat Reader DC。内置的 12 个核心插件包括浏览器书签、计算器、资源管理器搜索、插件指示器、插件管理器、结束进程、程序启动、命令行、系统命令、URL 打开、网页搜索和 Windows 设置。

部分插件用「动作关键词」唤醒，避免每次查询都被无关结果刷屏：在搜索框输入 `?` 会列出当前生效的全部关键词，再往下敲一两个字符就能筛选。官方例子有 `wiki <查询词>` 搜维基百科、`> <命令>` 执行 shell 命令、`doc: <文本>` 搜索文件内容。关键词和结果优先级都能在 Settings → Plugins 里按插件单独改。

### 2. 文件搜索：接 Windows 索引或 Everything，还能带预览面板

![在搜索框浏览 c:\wallpapers 目录，右侧 F1 预览面板显示选中图片的缩略图](/GitBoy/images/flow-launcher-windows-launcher-review/02-file-preview.jpg)

文件搜索由内置的 Explorer 插件负责。它默认使用 Windows 自带的搜索索引，也可以切换成第三方工具 Everything。官方文档写得很直白：Everything 通常更快、搜索语法更多，但要额外安装；在 Flow 里选中 Everything 作为搜索引擎后，如果本机没装，搜索结果里会出现「Everything 未运行」的提示，点一下 Flow 就会自动下载安装（文档写明自动下载的版本是 1.4.1.1009，想用 1.5 alpha 需要按文档改 ini 配置）。

Explorer 插件把文件搜索拆成几种模式：按文件名走索引、按内容搜索（默认关键词 `doc:`，因为较慢所以默认关闭）、按目录递归列子目录，每条都可以自定义关键词。常用的文件夹可以加入 Quick Access 固定下来，也能在设置里添加排除目录，让某些文件夹不出现在结果里。在结果上按 `Ctrl + Enter` 打开所在文件夹，在目录内按 `Ctrl + Backspace` 返回上一级。

结果太多、光看文件名认不出来时，按 `F1` 展开或收起右侧预览面板：图片可以直接看大图，部分结果会显示图标与说明，或者渲染带代码高亮的 Markdown。预览区太窄时，用 `Ctrl + ]` / `Ctrl + [` 调搜索窗宽度，用 `Ctrl + +` / `Ctrl + -` 调高度，都不用进设置。

### 3. 插件商店与插件管理：需要什么功能自己装

![Flow Launcher 设置里的插件商店页面，卡片式列出可安装的插件](/GitBoy/images/flow-launcher-windows-launcher-review/04-plugin-store.jpg)

Flow 的能力边界基本由插件决定。官方插件清单仓库 Flow-Launcher/Flow.Launcher.PluginsManifest 的 `plugins.json` 共 387 条记录，来自 271 位不同作者，清单最近一次更新在 2026-12-16。官方文档写「200+ 第三方插件」，这个数字偏保守，以清单实际条目为准更接近现状。

装插件有三条路：在 Settings 的 Plugin Store 页面浏览、搜索、点安装；在搜索框里输入 `pm install <插件名>`、`pm uninstall <插件名>`、`pm update <插件名>`；或者下载插件压缩包放进 `%APPDATA%\FlowLauncher\Plugins\`。每个插件都有一个 Priority 权重，数字越大，它的结果越靠前；插件没触发时，优先检查它是不是设了专用关键词而不是 `*`。装完或改完设置，按 `F5` 或输入 `reload plugin data` 就能重载，不必重启整个程序。

对普通用户来说，插件清单里值得先看的几类包括：翻译（如 YoudaoTranslate、Leo Translate）、剪贴板历史（Clipboard History / Clipboard+）、Emoji 查找、单位与货币换算、系统清理类（Desktop Cleanup）、AI 助手类（AI Assistant、Gemini Actions）等。插件支持 C#/.NET、Python、JavaScript/TypeScript 与可执行文件几种开发语言，社区里也有现成的插件开发文档。

### 4. 浏览器书签、系统设置与「打开/保存」对话框跳转

![输入 b 后直接检索浏览器书签，列出标题与网址](/GitBoy/images/flow-launcher-windows-launcher-review/03-bookmarks.jpg)

内置的 Browser Bookmarks 插件让书签变成可搜的：输入 `b` 再敲关键词，结果里直接列出书签标题和网址。文档为 Brave、LibreWolf、Zen Browser 等浏览器给出了自定义书签目录的填写方式；v2.1.4 的更新修掉了 Firefox `profiles.ini` 换行符不同导致书签加载失败的问题。同属「自动感知变化」的还有 Program 插件，新装的软件不用手动刷新索引，过一会儿就能搜到；实在搜不到时按 `F5` 强刷一次。

系统层面的杂事也被塞进了搜索框：内置的 System Commands 插件提供关机、重启、进入高级启动、注销、锁定、睡眠、休眠、清空回收站、打开回收站、切换游戏模式、切换主题等命令；Shell 插件可以跑 cmd 或 PowerShell 命令，在结果上按 `Ctrl + Shift + Enter` 即以管理员身份运行；Windows Settings 插件能直接搜系统设置项，省去在设置窗口里翻半天。

Dialog Jump 是给经常上传附件、另存文件的人准备的：在「打开/保存」对话框获得焦点时按 `Alt + G`，对话框会直接跳到最近一次文件资源管理器窗口所在的路径。在 Settings → General 里展开 Dialog Jump 并打开「Show Dialog Jump Window」，每次弹出打开/保存对话框都会顺带弹出 Flow 搜索框，搜到文件夹回车就跳过去，搜到文件回车就把文件名填进输入框。

### 5. 外观、语言、游戏模式与便携

![Flow Launcher 内置的多套主题配色](/GitBoy/images/flow-launcher-windows-launcher-review/05-themes.jpg)

外观上，Flow 提供多套内置主题和深浅配色，也可以自己写主题，官方文档专门有一页 How To Create A Theme；窗口大小、动画和音效也能在设置里调。语言方面，仓库 Languages 目录下有 27 个语言文件，包含简体中文（zh-cn）与繁体中文（zh-tw），并支持拼音搜索；v2.1.2 修过「拼音搜索默认选项不正确」的问题。

游戏模式用来避免打游戏时误触热键：在搜索窗按 `Ctrl + F12` 或输入 `Toggle Game Mode` 切换，开启后热键暂时失效。便携性方面，Flow 被做成自包含程序，不需要本机预装 .NET 运行时，便携版可以放在网盘目录里直接跑。设置、主题、插件和搜索历史都保存在用户数据目录：漫游安装是 `%APPDATA%\FlowLauncher`，便携版默认在 `%localappdata%\FlowLauncher\app-<版本号>\UserData`，在搜索框里输入 `flow user data` 能直接打开这个文件夹，整个拷走就是一份完整备份。

## 二、适合哪些使用场景？

- **Windows 日常办公用户：** 每天要反复打开固定几款软件、几个项目文件夹，用键盘启动比翻开始菜单和桌面图标快得多。
- **文件多、目录深：** 想按文件名或内容找文件，又不想记 Everything 的查询语法，可以用 `doc:` 之类现成关键词，或者直接接上 Everything 当后端。
- **经常用浏览器书签：** 收藏夹里存了几百个网址，与其翻书签栏，不如敲 `b` 加关键词直接打开。
- **讨厌记系统菜单路径：** 关机、锁屏、清空回收站、开某个 Windows 设置页，都可以直接打命令或关键词完成。
- **要频繁上传、另存文件：** Dialog Jump 让「打开/保存」对话框直接跳到目标文件夹，或者边搜边填文件名。
- **喜欢换主题、装插件的人：** 380 多条插件和自定义主题足够把启动器改成顺手的样子。

如果电脑只用来看看网页、偶尔打几个字，或者已经很习惯单一功能的 Everything，Flow 不一定非装不可。它的价值在于把「找、开、算、搜、关」这几类高频小动作收进同一个入口。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可证，代码托管在 GitHub，16,326 星，63 个发行版累计资产下载量约 2,822 万次。
2. 一个热键覆盖应用启动、文件搜索、计算器、网页搜索、书签、系统命令，减少窗口切换。
3. 插件生态成规模：插件清单 387 条记录、271 位作者，内置 12 个核心插件，商店里装插件不用碰命令行。
4. 文件搜索可自由选后端，Windows 索引开箱即用，装了 Everything 还能自动接管；预览面板、Quick Access、排除目录这些细节都有。
5. 文档完整：安装、快速上手、快捷键、设置、文件管理器、Dialog Jump、使用技巧、常见问题、插件开发各有独立页面。
6. 维护活跃：最近一次提交在 2026-12-12，v2.1.4 在 2026-09-20 发布，issue 区有 290 个未关闭 issue 与 74 个待合并 PR，社区仍在更新。

**需要留意**

1. 只支持 Windows 10 及以上（2.0.0 起的最低要求），没有 macOS 或 Linux 版本。
2. 安装包未做代码签名，首次运行会出现 Microsoft Defender SmartScreen 提示，官方说明从官网或 GitHub 仓库下载后点「更多信息 → 仍要运行」即可；部分第三方杀毒软件可能误报。截至仓库 README 当前版本，Flow 尚未上架 Microsoft Store，官方称正在提交。
3. 体积不算小：v2.1.4 的安装包 `Flow-Launcher-Setup.exe` 约 101.8MB，便携版压缩包约 206MB，文档说明安装后约占 250MB，因为把 .NET 组件一起打包了。
4. 想要 Everything 级别的搜索速度，需要额外安装 Everything；自动下载的是 1.4.1.1009 正式版，不用或想用其它版本得手动配置。
5. 全局关键词（`*`）插件装得越多，每次输入都要跑的插件越多，官方常见问题建议精简，遇到卡顿可逐个禁用排查。
6. 社区插件质量参差不齐，部分插件需要自备 API Key 或额外配置（如翻译、AI、账号类插件），安装前先看插件说明。

## 四、安装方式

### 安装包与便携版

从 [GitHub Releases](https://github.com/Flow-Launcher/Flow.Launcher/releases) 下载最新版（当前 v2.1.4）的 `Flow-Launcher-Setup.exe`（约 101.8MB）双击安装，或下载 `Flow-Launcher-Portable.zip`（约 206MB）解压即用。也可以从官网 [flowlauncher.com](https://flowlauncher.com) 的下载入口获取，官网下载实际跳转的就是 GitHub 仓库的最新发行包。

### 命令行安装

```powershell
# Winget
winget install "Flow Launcher"

# Scoop
scoop install Flow-Launcher

# Chocolatey
choco install Flow-Launcher
```

三条命令均出自官方 README；winget 清单仓库里 Flow-Launcher.Flow-Launcher 已收录到 2.1.4。

### 首次设置

1. 安装后确认托盘有 Flow 图标，按 `Alt + Space` 呼出搜索框；若热键被其它软件占用，打开 Settings → Hotkeys 换一个。
2. 日常找文件想更快，可在 Settings → Plugins → Explorer 里把索引引擎切成 Everything，按提示让 Flow 自动下载安装。
3. 去 Plugin Store 挑几个常用插件装好，按 `F5` 重载；把插件结果优先级按自己的习惯调一下。
4. 换电脑或重装前，在搜索框输入 `flow user data` 打开数据目录，备份整个文件夹即可迁移设置、主题、插件和搜索历史。

官方项目地址：[github.com/Flow-Launcher/Flow.Launcher](https://github.com/Flow-Launcher/Flow.Launcher)

## 五、综合评价

Flow Launcher 没有发明新概念，它做的事情是把启动器该有的功能做全、做细，再交给社区用插件不断加料。打开是一个 580 像素宽的输入框，背后接的是 Windows 索引或 Everything、27 种界面语言、387 条插件记录，以及从关机锁屏到对话框跳转的一堆高频小功能。和同类工具相比，它的优势不在单项极限速度，而在于「装一次，什么都能顺手办一点」。

它的代价也写在明面上：只支持 Windows 10 以上，安装包没签名会被 SmartScreen 拦一下，体积两百多兆，想要极致文件搜索还得额外装 Everything。这些都属于可以接受的使用前提，不是隐藏的坑。对每天被窗口切换打断很多次的 Windows 用户来说，按一次 `Alt + Space` 把找、开、算、搜、关收到一个框里，是性价比很高的一次折腾。

**一句话评价：** Flow Launcher 是一个免费开源、插件生态成熟、文档齐全的 Windows 键盘启动器，适合想用键盘替代鼠标翻找的普通办公与家用用户，前提是接受 Windows 10+ 和未签名的安装提醒。

---

*资料来源：*

- [Flow Launcher 官方 GitHub 仓库](https://github.com/Flow-Launcher/Flow.Launcher)
- [Flow Launcher 官网](https://flowlauncher.com)
- [Flow Launcher 官方文档](https://flowlauncher.com/docs/)
- [Flow Launcher Releases 与发行说明](https://github.com/Flow-Launcher/Flow.Launcher/releases)
- [MIT 许可证原文](https://github.com/Flow-Launcher/Flow.Launcher/blob/dev/LICENSE)
