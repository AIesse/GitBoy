---
title: "MonitorControl：给 Mac 外接显示器补上键盘亮度键，菜单栏滑杆也能直接调亮度和音量"
description: "MonitorControl 是免费开源的 macOS 菜单栏工具，让 Mac 的键盘亮度键和音量键也能控制外接显示器，支持 DDC 硬件调光、软件调暗、多屏同步与自定义快捷键。本文整理核心功能、适用场景、兼容性说明与安装方式。"
pubDate: 2027-01-02T08:07:35+08:00
tags: [开源软件, 效率工具, macOS]
---

![MonitorControl 主界面：菜单栏展开每块显示器的亮度与音量滑杆，左侧是「通用」设置页](/GitBoy/images/monitorcontrol-external-display-brightness-review/01-hero.jpg)

在 Mac 旁边接一块第三方显示器，是很多人提升效率的第一步，麻烦也跟着来了：键盘上的亮度键、音量键只对内置屏或 Apple 显示器起作用，外接屏想调亮一点、暗一点，得伸手到显示器背面右下角去摸那排实体按键，按一次跳一格；接了两块屏，还要先分清是哪个。显示器自带的音量控制同样难找，更别提让它跟着房间光线自动变亮变暗了。

**MonitorControl** 就是为这个场景写的免费开源 macOS 小工具：装上以后菜单栏多一个亮度图标，点开就是每块显示器的亮度、音量滑杆；键盘上 Apple 风格的亮度键、音量键与自定义快捷键，也能像控制内置屏一样控制外接显示器，并弹出 macOS 原生的 OSD 提示。

> 本文依据 MonitorControl 官方 GitHub 仓库的 README、发布说明、许可证文件、Info.plist 与简体中文界面文案整理，属于资料型评价，没有在本机逐项实测。功能、兼容性与系统要求以官方仓库为准。

## 一、核心功能

### 1. 菜单栏滑杆：每块屏幕一组亮度、音量、对比度

点击菜单栏图标，弹出的面板里为每块显示器列出自己的滑杆（首图里分别是外接的 LG Ultra HD 和内置的 Color LCD），面板底部还有齿轮、刷新和关闭三个图标按钮。

在设置里的「App menu」页可以调整这些行为：菜单栏图标可设为永久显示、永久隐藏、只有当至少一个滑杆可用时显示，或仅当存在外接显示器时显示；菜单项样式可选图标或文字；亮度滑杆可以同时覆盖苹果品牌与内置显示器；音量滑杆、对比度滑杆（官方注明仅适用于硬件 DDC 控制的显示器，结果可能有差异）分别开关；多个显示器可以各自显示滑杆、用一根滑杆控制全部，或只显示当前显示器的滑杆界面。

滑杆行为也有三个开关：吸附到 0%、25%、50%、75% 和 100%，显示刻度，以及在滑杆旁显示百分比。

![App menu 设置页：菜单栏图标显示时机、菜单项样式、附加滑杆开关与滑杆行为](/GitBoy/images/monitorcontrol-external-display-brightness-review/02-app-menu.jpg)

### 2. 四种控制方式：硬件 DDC 优先，软件兜底

MonitorControl 按显示器与连接方式选择控制协议，官方文档列出的有四种：

- 硬件 DDC：多数现代外接 LCD，通过 USB-C、DisplayPort、HDMI、DVI、VGA 连接，可调亮度、对比度和音量。
- Apple 原生协议：Apple 显示器与 Mac 内置屏。
- 软件调暗（伽马）：修改 gamma 表压暗画面，用于电视、不支持 DDC 的显示器以及部分 Mac 的 HDMI 接口。
- 软件遮罩（shade）：在虚拟屏上盖一层半透明遮罩，用于 AirPlay、Sidecar、DisplayLink 这类设备。

![四种控制方式示意：硬件 DDC、Apple 原生协议、软件伽马与软件遮罩](/GitBoy/images/monitorcontrol-external-display-brightness-review/03-control-methods.jpg)

「通用」页里的「结合硬件与软件的亮度控制」把两种方式接起来：硬件亮度降到 0 之后继续用软件往下压，最暗可以到全黑。另有「启用流畅亮度转换」，让亮度变化平滑过渡而不是瞬间跳变。

硬件 DDC 并非每条线都通。README 专门列了例外：2018 款 Intel Mac mini 的内置 HDMI，所有 M1 Mac（MacBook Pro 14/16 英寸、Mac mini、Mac Studio）的内置 HDMI，以及入门级 M2 Mac mini 的内置 HDMI 都不支持 DDC，只能软件调暗，官方建议改用 USB-C 连接；部分显示器（尤其 EIZO，通过 USB 上的 MCCS 或自定义协议）也只支持软件调暗；DisplayLink 扩展坞和转换头在 Mac 上同样不提供 DDC；电视通常不实现 DDC。

![连接与硬件 DDC 支持速查：哪些接口只能软件调暗](/GitBoy/images/monitorcontrol-external-display-brightness-review/04-ddc-compat.jpg)

### 3. 键盘控制：Apple 亮度键、自定义快捷键与原生 OSD

默认情况下 MonitorControl 接管 Apple 键盘上的亮度键、音量键与静音键，按一下就在屏幕中央弹出系统原生的 OSD。使用 macOS 原生按键需要在「系统设置 → 隐私与安全性 → 辅助功能」里勾选 MonitorControl；README 写明只打算用菜单栏滑杆的话，这一步可以跳过。

「键盘」设置页可以进一步定制：

- 亮度与对比度快捷键可选「标准的键盘亮度键」「自定义快捷键」或两者并用，对比度快捷键标注为 DDC；音量控制（仅 DDC）同理，包含静音。
- 控制的显示器可选取决于鼠标指针位置、以当前窗口决定或所有显示器；界面文案说明指针位置模式在没有原生音量控制的音频设备被选中时也能用。
- OSD 刻度：默认按一次键盘改变一格，按 Shift+Option 可精细调整；勾选「使用精细的 OSD 刻度」后默认即为精细刻度；开启「结合硬件与软件」后还可把刻度拆成两段，完整 OSD 刻度只覆盖硬件范围，0 以下由软件调整。
- 在 PC 键盘上，MonitorControl 用 F14/F15（对应 Scroll Lock 和 Pause 键）作为替代亮度键，部分罗技键盘的亮度键也在此列，不需要时可勾选「禁用替代按键」。

内置的中文文案写明，Apple 键盘亮度键直接按是调亮度，搭配 Control 调内置显示器、Control+Command 调外接显示器，Shift+Option 做精细调整，Control+Option+Command 调 DDC 兼容显示器的对比度。

![Keyboard 设置页：快捷键组合、控制的显示器、OSD 刻度与音量控制](/GitBoy/images/monitorcontrol-external-display-brightness-review/05-keyboard.jpg)

### 4. 通用设置与多屏同步

「通用」页集中了几个影响体验的选项：

- 启用流畅亮度转换、结合硬件与软件的亮度控制。
- 同步苹果和内置显示器的亮度设置：把环境光传感器、Touch Bar、控制中心、系统设置触发的亮度变化同步到全部显示器。README 给出的用法是：在 macOS 系统设置里打开内置屏的「自动调节亮度」，掀开 MacBook 上盖分别设好两块屏的起始亮度，再开启这个开关，让外接屏跟着环境光一起变。两块屏的滑杆起始百分比可以不同，MonitorControl 会按外接屏的当前亮度做相对调整，调整期间应用要保持运行。
- 允许通过软件或组合调光实现零亮度（官方提醒：开启后可能把自己置于黑屏又关掉键盘控制的尴尬处境）。
- 启动或唤醒后：默认「假设之前的设置可用（建议）」，也可选择读取显示器设置（可能不兼容部分硬件）。启动时按住 Shift 可进入安全模式，恢复默认设置并停止 DDC 读取。
- 登录时启动、自动检查更新，以及「重置设置」。

![通用设置页：平滑过渡、软硬结合调光、同步亮度、零亮度、启动行为与登录启动](/GitBoy/images/monitorcontrol-external-display-brightness-review/06-general.jpg)

### 5. 「显示器」页：每台屏幕单独调的高级选项

在设置里打开「显示高级选项」后，每块显示器会有详细的「显示器」页：顶部显示名称、识别码、显示器类型（外接、内置、虚拟、其他）与控制方式（硬件 DDC、硬件 Apple、软件伽马、软件遮罩、没有控制）。

上方是常规开关：启用该显示器的键盘控制、使用硬件 DDC 控制、禁用 macOS 音量 OSD、避免伽马表操作。下方是官方加了警告的区域——「更改这些设置可能导致系统崩溃或不可预期的结果」：软硬件控制交接点、覆盖音频设备名称、允许 DDC 静音指令、DDC 读取轮询模式与次数、延长 DDC 读取操作的延迟（弹窗提示可能冻结系统，并自动关闭登录时启动作为安全措施）、亮度/音量/对比度的 DDC 最小值与最大值、刻度控制曲线、反转以及 VCP 列表。这些选项是给个别显示器不听话时排错用的，日常使用保持默认即可。

![显示器高级设置页：控制方式、DDC 开关与逐项映射参数](/GitBoy/images/monitorcontrol-external-display-brightness-review/07-displays.jpg)

### 6. 版本、语言与维护状态

当前最新稳定版是 **v4.4.0**，发布于 2026-09-15，DMG 安装包约 19.4 MB。发布说明写明这是一次兼容性维护更新：恢复 macOS 26 Tahoe 与 macOS 27 Golden Gate 上传统的 OSD；修复操作 macOS 27 的 Siri 应用时设置窗口反复弹出的问题；修复 macOS 27 上自定义快捷键录制的问题；外加若干小修复。README 同时提示，macOS 27 需要 v4.4.0 或更新版本；在 macOS Tahoe 上原生 OSD 支持仍有限，控制中心的亮度或音量 OSD 会出现，但 OSD 百分比数值不会显示或更新。

按 GitHub API 统计，项目 2017-09-16 创建，2017-09-24 发布 v1.0，至今共 27 个版本，全部 Release 资产累计下载约 205 万次，其中 v4.4.0 约 28.5 万次；目前 35,139 star、1,078 fork，约 95 条贡献者记录（含匿名），最近一次提交在 2026-12-20（修复显示器重新配置后的 DDC 转换崩溃、把隐藏的 Apple 显示器移出菜单等）。

界面方面，仓库里有 20 种本地化语言，包含简体中文与繁体中文（zh-Hant-TW），本文配图使用仓库里的英文界面截图。应用以菜单栏图标驻留（Info.plist 中 LSUIElement 为 true），不占 Dock，自动更新由 Sparkle 负责，项目地址 monitorcontrol.app 目前直接跳转到 GitHub 仓库。

## 二、适合哪些使用场景？

- **MacBook 外接一台显示器：** 合盖或双屏办公时，调外接屏亮度不用再去摸显示器背面的实体键，直接按键盘或拖菜单栏滑杆。
- **Mac mini / Mac Studio 接多块屏：** 菜单栏里每块屏一组滑杆，亮度、音量一目了然，也能用一个滑杆统一调。
- **晚上觉得屏幕刺眼：** 单靠显示器自己的最低亮度还嫌亮，用「结合硬件与软件」继续往下压，直到接近全黑。
- **想跟着房间光线自动调：** 让外接屏跟随内置屏的环境光传感器同步变亮变暗，白天晚上不用手动来回调。
- **投屏与虚拟屏：** AirPlay、Sidecar、DisplayLink 扩展坞接的屏幕没有硬件亮度可调，用软件遮罩压暗。
- **习惯用快捷键的人：** 给亮度、对比度、音量配自定义快捷键，或继续用 Apple 键盘的原生按键。

## 三、优点与注意事项

**优点**

1. 免费开源：MIT 许可证，README 写明「Completely FREE」，没有付费档位和内购。
2. 一次性解决三个痛点：外接显示器的亮度、音量、对比度都能回到 Mac 的键盘和菜单栏里控制。
3. 协议照顾得全：硬件 DDC、Apple 原生、软件伽马、软件遮罩四种方式，老显示器、电视、虚拟屏都有对应方案。
4. 原生体验：调用 macOS 自带的 OSD，支持 Apple 键盘媒体键，界面按 macOS 风格设计，提供简体中文界面。
5. 多屏细节到位：每屏独立滑杆或单滑杆同步，可按鼠标指针或当前窗口选择屏幕，还能跟随环境光同步亮度。
6. 维护状态稳定：35,139 star、27 个版本、累计约 205 万次下载，2026 年 9 月仍为 macOS 26/27 发布兼容更新，年底还有提交。

**使用前需了解的前提**

1. 仅支持 macOS。v4.x 官方兼容表写的是 macOS Catalina 10.15 起（部分功能受限，完整功能需要 macOS 11 Big Sur 或更新）；macOS 27 需要 v4.4.0 或更新版本。
2. 键盘快捷键依赖「辅助功能」权限；只用菜单栏滑杆可以不授权。
3. 在 macOS Tahoe（macOS 26）上，原生 OSD 的百分比数值暂不显示或更新，这是 README 写明的已知限制。
4. 部分连接只能软件调暗：2018 Intel Mac mini 与所有 M1 Mac、入门级 M2 Mac mini 的内置 HDMI；EIZO 等使用私有协议的显示器；DisplayLink 扩展坞、AirPlay、Sidecar 等虚拟屏；电视通常也没有 DDC。
5. 能调哪些参数取决于显示器本身：多数外接 LCD 支持 DDC/CI，但具体是否支持亮度、对比度、音量，以显示器的实现为准；对比度滑杆官方也标注「结果可能有差异」。
6. 高级设置里的 DDC 轮询、延迟等选项，官方明确警示可能导致系统卡顿、冻结或异常，非排错不要改动；同时运行 f.lux 这类修改伽马的应用时，应用可能弹出冲突提示，需要退出它或在 MonitorControl 里为该显示器关闭伽马值控制。
7. README 在提到 XDR/HDR 亮度放大与更多机型和显示器的支持时，指向了维护者 waydabber 开发并维护的 BetterDisplay；对日常调亮度、音量来说，MonitorControl 本身的功能已经完整。

## 四、安装方式

### 安装包（DMG）

到 Releases 页面下载最新稳定版 `MonitorControl.4.4.0.dmg`（约 19.4 MB），打开后把 MonitorControl 拖进「应用程序」文件夹，双击启动即可。

### Homebrew

已经装了 Homebrew 的话，一条命令：

```
brew install --cask monitorcontrol
```

### 首次设置

1. 启动后菜单栏出现亮度图标，点开就是每块显示器的滑杆，拖动即可调节。
2. 想用 Apple 键盘的原生亮度、音量键，按提示到「系统设置 → 隐私与安全性 → 辅助功能」勾选 MonitorControl。
3. 打开「设置…」按需调整，勾选底部的「显示高级选项」能看到「显示器」高级页。
4. 想让外接屏跟随内置屏的环境光：系统设置里打开内置屏的「自动调节亮度」，调好两块屏的起始亮度，再到「通用」里开启「同步苹果和内置显示器的亮度设置」。

### 安全模式与重置

启动时按住 Shift 会进入安全模式：恢复默认设置并停止 DDC 读取。设置页底部的「重置设置」可以恢复全部偏好。

官方项目地址：[github.com/MonitorControl/MonitorControl](https://github.com/MonitorControl/MonitorControl)

## 五、综合评价

MonitorControl 只做一件事：把外接显示器的亮度、音量和对比度，交回给 Mac 的键盘和菜单栏。它没有复杂的界面，也不打扰人，装上之后只是菜单栏多了一个亮度图标，但每天伸手去摸显示器实体按键、或者为了调一点音量翻遍系统设置的那些瞬间都会消失。

更值得肯定的是它对不同连接方式的照顾：有 DDC 就用硬件调，没有就软件压暗或遮罩兜底，还能软硬结合一路压到全黑。35,000 多 star、约 205 万次下载和持续近九年的维护，也说明它经得起日常使用。

**一句话评价：** 一个免费、专注、确实解决痛点的 macOS 菜单栏小工具，Mac 接了外接显示器就值得装。

---

*资料来源：*

- [MonitorControl 官方 GitHub 仓库](https://github.com/MonitorControl/MonitorControl)
- [MonitorControl README（功能、兼容性与安装说明）](https://github.com/MonitorControl/MonitorControl/blob/main/README.md)
- [MonitorControl v4.4.0 发布页](https://github.com/MonitorControl/MonitorControl/releases/tag/v4.4.0)
- [MonitorControl MIT 许可证](https://github.com/MonitorControl/MonitorControl/blob/main/License.txt)
- [MonitorControl 简体中文界面文案 Main.strings](https://github.com/MonitorControl/MonitorControl/blob/main/MonitorControl/UI/zh-Hans.lproj/Main.strings)
- [MonitorControl 简体中文界面文案 Localizable.strings](https://github.com/MonitorControl/MonitorControl/blob/main/MonitorControl/UI/zh-Hans.lproj/Localizable.strings)
- [MonitorControl Info.plist（LSUIElement 与更新源）](https://github.com/MonitorControl/MonitorControl/blob/main/MonitorControl/Info.plist)
