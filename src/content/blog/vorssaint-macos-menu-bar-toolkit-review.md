---
title: "Vorssaint：免费开源的 macOS 菜单栏工具箱，一个图标集齐分应用调音量、窗口切换与剪贴板历史"
description: "Vorssaint 是免费开源的 macOS 菜单栏工具箱，把分应用音量混音、系统监控、窗口切换与布局、剪贴板历史、截图录屏、卸载清理等 37 项功能收进一个图标，可单独安装，无账号无订阅。本文整理核心功能、适用场景、注意事项与安装方式。"
pubDate: 2027-01-01T08:12:44+08:00
tags: [开源软件, macOS, 效率工具, 工具]
---

![Vorssaint 设置的「Features」页面：37 项功能按需安装，顶部提供 Essentials、Windows、Battery and quiet 三个预设](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/01-features-hub.jpg)

Mac 好用，但总有一些小地方得靠第三方工具补：想把某个 App 的音量单独调低，想用快捷键切换窗口、悬停 Dock 预览窗口，想翻看刚才复制过的文字，想给截图打码、给录屏去背景，想彻底卸载一个 App 连缓存一起清掉，想合上盖子继续下载……这些需求单拎出来都不大，却是十几款小工具、十几份授权和十几个菜单栏图标。装得越多，Mac 越像一块贴满胶带的拼图。

**Vorssaint** 是一款免费开源的 macOS 菜单栏工具箱：它把这些分散的小工具收进同一个菜单栏图标里，涵盖分应用音量混音、系统监控、窗口切换与布局、剪贴板历史、截图录屏、卸载清理和保持唤醒等几十项功能，并且允许按需安装——用不到的模块可以卸载，卸载后直接从界面消失、不再加载。官方对它的定位是一句话：“One menu bar icon doing the job of a dozen paid Mac apps.”

> 本文依据 Vorssaint 官网、GitHub 仓库 README、CHANGELOG、隐私与权限文档整理，属于资料型评价，并未在本地逐项实测。功能、版本与系统要求以官方仓库和文档为准。

## 一、核心功能

### 1. 模块化功能中心：37 项功能，用哪个装哪个

Vorssaint 最有辨识度的设计是「模块化」。打开设置里的 Features 页面，顶部写着当前安装状态（官方截图显示 37 of 37 features installed），下面可以按单个功能安装或卸载，也可以一键套用官方预设：

- **Essentials**：音量混音、系统监控与保持唤醒；
- **Windows**：App 切换器、窗口布局与 Dock 相关功能；
- **Battery and quiet**：精简的监控（电池、内存、处理器），并注明「Nothing listens to input」，即不监听键鼠输入。

官方 README 写明，被卸载的功能会停止加载并从整个界面消失，重新安装后原有设置会恢复；初始设置只会申请你所选功能需要的权限。面板里的分区可以重新排序或隐藏，也提供紧凑布局，设置可以导出到另一台 Mac，或者放进 dotfiles 里同步。仓库内的本地化资源覆盖 18 种语言，界面包含简体中文、繁体中文（香港／台湾）。

![Vorssaint 面板的音量混音页：Discord 调到 42%，音乐 App 单独拉到 173%](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/02-volume-mixer.jpg)

### 2. 声音：分应用音量、输出切换与麦克风静音

音量混音（Volume mixer）是很多人对 Vorssaint 的第一印象。它按 App 单独设置音量，安静的声音可以「增压」到 100% 以上（官方截图里出现过 173% 与 187% 两档数值），常用 App 可以置顶、重新排序；README 特别注明「No audio driver required」，即不需要额外安装音频驱动。这一功能依赖 macOS 的系统音频录制权限（System Audio Recording）。

围绕声音还有一组配套能力：

- **按应用指定输出**：音乐走音箱、通话走耳机，互不打扰；
- **输出切换器**：用快捷键切换音频输出，耳机断开时自动把音量调低；
- **麦克风工具**：选定偏好的输入设备并调整电平；一键麦克风静音会「尝试拨动所有可用的静音开关，并把每个可调的输入音量归零」，菜单栏图标同步显示静音状态；
- **音乐 App 拦截器**：阻止耳机播放键误触后自动拉起音乐 App，需要辅助功能权限。

关于麦克风静音，README 自己也把边界说清楚了：如果某个麦克风的控制项无法确认已静音，界面会给出警告；而且即使控制项报告静音，Siri 和部分 App 仍有可能听到声音。这点在使用时值得留意。

### 3. 系统监控与「让 Mac 别睡」

Vorssaint 在同一个面板里提供了系统监控（System monitor）：CPU、GPU、内存、温度、电池健康与功耗，带历史曲线，还能看到「耗电明显的 App」。此外还有几个周边功能：

- **菜单栏读数**：把选定的读数、占用条、电池时间或风扇转速直接显示在菜单栏；
- **网络**：实时流量、本次会话累计、本机 IP，以及测速；
- **提醒**：持续高 CPU 负载、高温、内存压力、磁盘空间不足或电量低时通知；
- **风扇控制（Fan Control，标注为 beta）**：手动设定风扇转速或按温度曲线调速，并实时查看 RPM。

![Vorssaint 的系统页：CPU、GPU、电池温度，硬件占用曲线与内存压力一目了然](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/05-system-monitor.jpg)

「保持唤醒」（Keep awake）解决的是另一类日常问题：下载大文件、渲染视频、跑长任务时，Mac 到点就睡。README 写明它可以让 Mac 按计时器、合盖，或在选中 App、接通电源、连接外接显示器时保持工作。设置里有「Active until you turn it off」和「Keep going with the lid closed」两个开关，后者在界面上直接提醒「Sleep fully disabled. Mind the power」。官方权限文档说明，合盖不休眠需要一次性输入管理员密码。

![Keep awake 页：两个开关，分别对应「一直保持到手动关闭」与「合盖继续运行」](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/06-keep-awake.jpg)

### 4. 窗口、Dock 与键鼠增强

这一块是替代「窗口管理 + 切换器 + 鼠标增强」几类收费工具的部分，官方 README 列出的功能包括：

- **App 切换器**：带实时预览、搜索和显示器筛选，也提供不依赖屏幕录制的精简模式；
- **窗口布局**：用快捷键、贴边或修饰键拖拽把窗口吸附到布局，移到另一块屏幕，并恢复之前的位置；
- **Dock 预览**：悬停 Dock 图标预览各桌面上的窗口，可以在预览里切换、关闭、移动或吸附窗口；
- **Dock 点击**：点击正在运行的 App 的 Dock 图标，可以最小化、隐藏或在它的窗口间循环；
- **最大化窗口**：绿色按钮直接铺满屏幕，而不是新建一个桌面空间（Space）；
- **固定空间顺序**：让「调度中心」里的桌面保持你设定的顺序，不被「最近使用」打乱；
- **关闭窗口即退出、防误触保护**：可以为指定 App 设置关闭最后一个窗口时退出；⌘Q、⌘W 支持长按、双击或加按修饰键确认，按 App 单独设置。

键鼠方面则是一长串细节开关：文字片段（Snippets）把短触发词展开成带剪贴板、日期、时间变量的长文本；平滑滚动、关闭鼠标加速、线性滚动（每一格滚轮滚动相同行数）、鼠标悬停即聚焦（Focus follows mouse）、独立反转鼠标滚动方向、按住某键把纵向滚轮变横向、鼠标侧键前进后退、给额外按键和侧滚轮分配快捷键、触控板三指轻点变中键、按键防抖过滤老旧键盘的连击、把 Caps Lock 或右侧修饰键变成 Super 组合键，以及统一的快捷键管理页。

![Vorssaint 的 Controls 页：Windows 分区里 6 个开关全部打开，包括 App 切换器、Dock 预览与点击 Dock 图标最小化](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/03-window-controls.jpg)

### 5. 剪贴板、日常工具与系统维护

如果前面几组是「专项工具」，这一组更像是每天都会碰到的顺手活：

- **剪贴板历史**：本地保存文本、图片和文件记录，可搜索、置顶、预览并用快捷键粘贴；「粘贴为纯文本」在去掉格式的同时保留原来的剪贴板内容；「自动清空剪贴板」可在延时、睡眠或锁屏后清空系统剪贴板，但保留已保存的历史。官方隐私文档补充，来源 App 标记为机密的内容不会被记录，按文本猜测敏感内容的功能默认关闭。
- **文件架（Shelf）**：拖拽文件、文字或链接时先暂存在光标旁，回头再放下或分享。
- **Finder 快捷键**：⌘X/⌘V 移动文件、F2 重命名、把复制的图片粘贴成 PNG 文件。
- **Clean URL**：手动或自动去掉链接里的跟踪参数。
- **命令栏（Command Bar）**：一个输入框搜索 App、窗口、文件、剪贴板历史、片段和 App 菜单命令，也能做计算与单位换算（v3.4.5 起支持 `100 km / 2 h to km/h`、`5 ft 11 in in cm` 这类带单位的算式）、找 emoji、运行保存的脚本。
- **快捷开关与清理**：快速面板（⌃⌘V）、快速切换深色模式/隐藏桌面图标/推出磁盘/清空废纸篓、一键退出 App 列表、可自定义的轮盘菜单（Radial menu）、带标签页与 Markdown 预览的便签（Scratchpad）、锁住键盘方便擦屏幕的 Cleaning Mode（连按五次 Esc 解锁）。
- **灵动岛（Dynamic Island，可选）**：刘海屏 MacBook 上显示音乐、通知、日历、计时器、下载进度、歌词和「接下来播放」；没有刘海的 Mac 也可以开启一个模拟的灵动岛；还能把任意窗口的一块区域设为实时活动（Watch）。其中 **AI Agents** 一项可以在灵动岛里跟踪 Claude、Codex、OpenCode、GitHub Copilot 与 Cursor 的额度、重置时间、Token、API 价值与正在进行的任务，长任务结束时给出提醒。
- **截图与录屏**：截图支持区域、窗口、整屏和滚动页面，可标注、裁剪、打码、加背景和水印、钉在屏幕上或生成限时分享链接；录屏可把系统声音和麦克风分成两条轨道，支持剪辑、自动缩放、模糊隐私内容，并导出视频或 GIF；另外还有「从屏幕复制文字」（用 Apple Vision 离线识别，识别后立即删除临时截图）、扫二维码、取色器（复制 HEX/RGB/HSL/SwiftUI 代码）、摄像头预览，以及本地的视频压缩、图片批量转换、加水印、做 GIF、提取文字等媒体工具。
- **App 管理与清理**：App 更新（商店应用、包管理器应用与支持的开发者源集中列出）、Cleaner（清理缓存、日志与残留，可手动或定时）、整理消息 App 的下载文件、Uninstaller（先检查关联缓存、偏好设置和辅助进程再移到废纸篓）、Homebrew 管理器（不打开终端就能搜索、安装、卸载 formula 和 cask）、端口管理器（查看监听端口，并需同时安装 Kill Process 来结束对应进程）。
- **显示与能耗**：逐台控制显示器亮度（支持硬件控制、半档/四分之一档调光、低于显示器最低亮度的额外压暗）、调节显示器内置扬声器音量与静音、MacBook Pro XDR 屏幕的「额外亮度」、睡眠时断开蓝牙并在唤醒后恢复。

![Vorssaint 的 Utilities 页：快速面板、Cleaner、Homebrew、媒体工具、剪贴板、窗口布局、卸载器、Clean URL、Cleaning Mode、屏幕取字](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/04-utilities.jpg)

## 二、适合哪些使用场景？

- **不想装一堆小工具的 Mac 新用户**：一个图标覆盖音量、窗口、剪贴板、截图、卸载、清理，用不到的功能直接卸掉。
- **边开会边听歌、边看视频边语音**：按 App 单独调音量，可以把安静的声音增压到 100% 以上，也能让不同 App 走不同输出设备。
- **窗口多、桌面多**：App 切换器带预览和搜索，Dock 悬停预览窗口，窗口布局吸附、绿色按钮直接最大化，⌘Q/⌘W 防误触。
- **频繁复制粘贴**：剪贴板历史置顶常用内容，粘贴为纯文本，自动清空剪贴板，Shelf 临时寄存文件。
- **下载、渲染、跑长任务**：Keep awake 定时或合盖保持运行，监控页随时看 CPU/GPU 温度与内存压力。
- **截图、录屏与「屏幕上的字」**：滚动截图、打码水印、分轨录屏、离线取字、扫码和取色。
- **想给 Mac 做次大扫除**：Cleaner 清缓存日志、Uninstaller 连残留一起检查、App 更新与 Homebrew 集中管理。
- **用 AI 编程工具的人**：在灵动岛里看 Claude、Codex、OpenCode、GitHub Copilot、Cursor 的额度与任务进度。
- **需要提前知道的边界**：只支持 Apple 芯片与 macOS 14 及以上，Intel Mac 没有安装包；也没有 Windows 版。

## 三、优点与注意事项

**优点**

1. **免费开源，无订阅无账号**：许可证为 GPL-3.0-or-later，官方隐私文档写明没有账号、没有订阅、没有自动遥测，应用免费且不设付费档。
2. **一个图标替代十几个小工具**：声音、监控、窗口、键鼠、剪贴板、截图录屏、卸载清理、保持唤醒都在同一处，菜单栏不再拥挤。
3. **模块化安装**：37 项功能可按需装、按需卸，卸载即停止加载并从界面消失，重新安装恢复原设置。
4. **权限说明透明**：每项权限都是可选的，设置里逐条解释它给哪些功能用；如果某项权限已经没有任何功能需要，还会提示并给出撤销入口。
5. **安装省心**：官方构建使用 Apple Developer ID 签名并通过公证，提供 Homebrew cask（`brew install --cask vorssaint`）与 DMG 两种方式。
6. **迭代活跃、社区参与度高**：仓库 40,643 星、2,332 个 fork（截至 2027-01-01），CHANGELOG 从 2026-06-11 的 1.1 一路更新到 2026-12-21 的 3.4.7，每个版本的 Added/Changed/Fixed 都写得很细；v3.4.7 的 DMG 下载量为 204,489 次。
7. **中文界面**：本地化资源包含 zh-Hans、zh-HK、zh-TW。

**需要注意**

1. **系统门槛**：需要 Apple 芯片的 Mac 与 macOS 14 Sonoma 或更新版本；Homebrew cask 同样标注 `arm64` 与 `macOS >= 14`。Intel Mac 与更早的系统无法安装。
2. **许可证与商标是两件事**：GPL-3.0-or-later 覆盖源代码；Vorssaint 的名称、图标与外观由仓库的 TRADEMARKS.md 单独保护，官方说明正式构建只来自维护者，fork 需要换成自己的品牌与外观。
3. **权限按功能申请**：不授予辅助功能，窗口切换、窗口布局、滚动方向、三指中键等功能不会启用；不授予屏幕录制，窗口缩略图、截图与录屏不可用；音量混音需要「系统音频录制」权限；合盖不休眠需要一次性管理员授权。拒绝某项权限不影响其余功能。
4. **个别功能有标注**：Fan Control 在 README 中标注为 beta；麦克风静音会尝试所有可用的静音开关并提示无法确认的情况，官方也写明 Siri 和部分 App 在控制项报告静音后仍可能听到声音。
5. **下载渠道**：官方渠道为 GitHub Releases 与 Homebrew cask，官网 vorssaint.com 的下载按钮指向同一处；帮助项目的「Buy Me a Coffee」为自愿捐赠，官方明确所有人功能与更新一致、捐赠不带特权。
6. **可选联网项**：应用本地优先，联网只发生在更新检查、测速、Homebrew 操作、可选的在线歌词查询、临时截图/录屏分享链接以及你主动发送的反馈。

![Vorssaint 的 Permissions 页面：每项权限说明它给哪些功能用；已授权但当前没有功能需要的权限，会明确提示可以撤销](/GitBoy/images/vorssaint-macos-menu-bar-toolkit-review/07-permissions.jpg)

## 四、安装方式

官方提供 Homebrew cask、DMG 安装包与源码构建三种方式，均要求 Apple 芯片 + macOS 14 及以上。

### Homebrew

```
brew install --cask vorssaint
```

Homebrew cask 当前版本为 3.4.7，会自动跟随版本更新（`auto_updates`）。卸载：

```
brew uninstall --cask vorssaint
```

### DMG 安装包

从 [GitHub Releases](https://github.com/vorssaint/vorssaint-utils/releases) 下载 `Vorssaint-3.4.7.dmg`（官方数据约 31.3 MB），打开后把 Vorssaint 拖进「应用程序」。README 写明构建已用 Apple Developer ID 签名并公证，macOS 可直接打开，权限也能在更新后保留。

如需彻底删除设置与权限，仓库提供了脚本：

```
./Tools/uninstall.sh
```

### 从源码构建

只需要 Xcode Command Line Tools：

```
git clone https://github.com/vorssaint/vorssaint-utils.git
cd vorssaint-utils
./build.sh --dev            # 构建独立的 Developer 版本
./build.sh --dev --install  # 构建并安装启动
```

## 五、综合评价

Vorssaint 的思路很朴素：Mac 上那些「每个都要单独买、单独装、单独授权」的小修小补，其实完全可以装进一个菜单栏图标里，再让你用哪个开哪个。它把分应用音量混音、系统监控、窗口切换与布局、剪贴板历史、截图录屏、卸载清理、保持唤醒等 37 项功能收拢到同一个面板，用「功能中心」做模块化装卸，配上逐项可查的权限说明、无账号无订阅的免费开源模式，以及不算苛刻的硬件门槛（Apple 芯片 + macOS 14 起）。对一个每天都在用 Mac 的普通用户来说，它省下的不是某一项功能的时间，而是到处找工具、反复授权、菜单栏挤成一排的麻烦。

**一句话评价：** 免费开源、按需安装的 macOS 菜单栏工具箱，一个图标就能顶掉十几款日常小工具。

---

*资料来源：*

- [Vorssaint 官方 GitHub 仓库](https://github.com/vorssaint/vorssaint-utils)
- [Vorssaint 官网](https://vorssaint.com/)
- [Vorssaint v3.4.7 发布说明与下载](https://github.com/vorssaint/vorssaint-utils/releases/tag/v3.4.7)
- [Vorssaint CHANGELOG（版本更新记录）](https://github.com/vorssaint/vorssaint-utils/blob/main/CHANGELOG.md)
- [Vorssaint 权限说明（docs/PERMISSIONS.md）](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/PERMISSIONS.md)
