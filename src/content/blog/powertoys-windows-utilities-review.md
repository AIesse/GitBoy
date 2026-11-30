---
title: "PowerToys：微软维护的 31 个 Windows 小工具，装一次省一堆小事"
description: "Microsoft PowerToys 是微软开源的 Windows 增强工具集，含 FancyZones、PowerToys Run、PowerRename 等 31 个模块。功能、限制、安装与适用场景。"
pubDate: 2026-11-30T12:58:53+08:00
tags: [效率工具, 开源软件, 工具]
---

![PowerToys 设置首页：模块开关列表与快捷键总览](/GitBoy/images/powertoys-windows-utilities-review/01-settings-home.jpg)

Windows 上让人烦的从来不是大功能缺失，而是一堆五分钟就能解决、却一直没解决的小事：窗口想并排三个却只能左右对半；想启动一个程序得翻开始菜单；批量改文件名只能一个个 F2；想知道某个文件被谁占用，只能重启。

这类需求通常会引出一堆第三方小工具：窗口管理装一个、启动器装一个、重命名工具再装一个。结果是托盘里挤满图标、开机启动项越堆越多，还得逐个担心捆绑安装和弹窗。

**Microsoft PowerToys** 是微软自己开源的 Windows 工具集，把这类零碎需求收进一个安装包：目前包含 31 个模块，官方描述是「a collection of utilities that help you customize Windows and streamline everyday tasks」——定制 Windows、把日常操作变短。全部模块共享一个设置界面，可以单独开关、单独设快捷键。

> 本文依据 PowerToys 官方 GitHub 仓库 README、Microsoft Learn 官方文档与 v0.102 版本说明整理，界面截图取自 Microsoft Learn 与仓库文档。文中不含本机逐项实机验证，模块行为与系统要求均以官方文档为准，属资料型评价。

## 一、核心功能

### 1. FancyZones：把窗口塞进自定义格子

Windows 自带的贴边只能二分、四分。FancyZones 让你自己画布局：横向三等分、主区加侧栏、上下叠放，甚至不规则的画布布局。画好之后按住 Shift 把窗口往里拖，松手就吸附到对应区域；多显示器可以各用一套布局。

![FancyZones 布局编辑器：三个自定义区域与「保存并应用」](/GitBoy/images/powertoys-windows-utilities-review/02-fancyzones.jpg)

设置页的快捷键总览里写着两件事：按住 Shift 拖动窗口激活区域，Win 加反引号键打开布局编辑器。对每天开着编辑器、终端、浏览器三窗的人来说，这个模块本身就值回安装成本。

### 2. PowerToys Run 与接班的 Command Palette

PowerToys Run 是 Alt+Space 唤出的启动器：输入几个字母就能找到应用、文件、计算结果和系统命令，支持插件扩展。官方文档明确指出它「正在升级到 v2」，继任者是 Command Palette——同样是 Alt+Space，但界面上多了搜索建议、快捷操作和更完整的扩展体系。

![PowerToys Run：输入 Visual 后列出应用与可执行的操作图标](/GitBoy/images/powertoys-windows-utilities-review/03-powertoys-run.jpg)

两者目前都在，默认快捷键会撞。实际用法是选一个留着，把另一个的快捷键改掉或直接关掉。如果你只需要「敲两个字母打开程序」，Run 已经够用；想要更接近 Spotlight 的体验，可以考虑切到 Command Palette。

Run 的另一层价值是插件：官方文档把它描述为模块化、支持附加插件，搜索结果可以扩展到应用和文件之外的来源。换句话说它不只是个启动器，更像一个可插拔的搜索框。

### 3. 批量文件操作：PowerRename、Image Resizer、File Locksmith

PowerRename 是在资源管理器右键里调出的批量重命名窗口，支持正则表达式、区分大小写、匹配全部出现位置，改之前先在列表里预览「原名 → 新名」，确认无误再点应用。

![PowerRename：正则 foo 替换为 foobar，右侧逐条预览结果](/GitBoy/images/powertoys-windows-utilities-review/04-powerrename.jpg)

窗口左侧还有一层控制：应用范围可以选文件名、扩展名或两者（截图里是 Filename + extension），下面一排是文本格式化按钮，用于大小写转换一类处理。规则写错时先看右栏预览，比改完再一个个改回来省事。

同一个右键菜单里还有两个实用项：Image Resizer 批量改图片尺寸，File Locksmith 查某个文件正被哪些进程占用。后者解决的是「删不掉又不知道谁在用」这个经典问题，不用再装第三方解锁工具。

### 4. 键盘与鼠标：能改的比想象中多

Keyboard Manager 支持两类重映射：单个键改键（比如把 Insert 改成 IME 非转换键），以及快捷键改快捷键，还能限定只对某个程序生效。

![Keyboard Manager：按键重映射与按应用生效的快捷键替换](/GitBoy/images/powertoys-windows-utilities-review/05-keyboard-manager.jpg)

鼠标侧有 Mouse Without Borders（一套键鼠控制多台 Windows 机器，跨屏移动）、Find My Mouse（双击 Ctrl 高亮光标位置）、Mouse Highlighter（点击时显示高亮）、Mouse Pointer Crosshairs（十字准星）和 Mouse Jump（大屏幕上快速把指针弹到远端）。做演示或远程协助时，这几个是刚需。

### 5. 一按就用：Text Extractor、Color Picker、Always on Top、Awake

- **Text Extractor**：屏幕区域 OCR，框选后直接复制文字，图片里的报错、视频里的字幕都能抠出来。
- **Color Picker**：Win+Shift+C 取色，带一个简易调色编辑器，能看多种色值格式。
- **Always on Top**：Win+Ctrl+T 把当前窗口钉在最前，看文档抄代码时很实用。
- **Awake**：临时阻止系统休眠，可选择定时或无限期，避免下载、渲染被睡眠打断。
- **Peek**：Ctrl+Space 快速预览文件，不用打开对应程序。
- **Crop and Lock**：把某个窗口的一部分裁出来单独置顶，等于给任意程序做画中画。
- **ZoomIt**：屏幕放大、标注、计时，原本是 Sysinternals 的工具，现已并入。
- **Workspaces**：把一组窗口和位置存成「工作区」，一键拉起整套布局。

另外三个偏系统维护的模块容易被忽略：Hosts File Editor 用图形界面改 hosts，不用去记 `System32\drivers\etc` 的路径；Environment Variables 统一管理用户级与系统级环境变量；Registry Preview 在导入 `.reg` 文件之前，先把它会写哪些键值展开给你看。这三个都属于「一年用两次，但每次都能省半小时」的类型。

官方 README 里的模块表还有 Hosts File Editor、Registry Preview、Environment Variables、Screen Ruler、Shortcut Guide、Quick Accent、Command Not Found、New+、Light Switch、PowerDisplay、Grab And Move、Window Hopper 等，都是小而具体的功能，不需要时关掉即可。

## 二、适合哪些使用场景？

- **每天开十几个窗口的人：** 靠 FancyZones 固定布局，比反复拖窗口省时间。
- **键盘党：** 用 Alt+Space 启动程序、用 Keyboard Manager 把 CapsLock 类按键改成有用的功能。
- **需要批量处理文件：** 重命名、改图尺寸、查占用，右键一步到位。
- **做演示、录屏、远程支持：** ZoomIt、Mouse Highlighter、Find My Mouse 直接可用。
- **公司统一部署的 Windows 机：** 微软官方维护、MIT 许可、可从 Store 或 WinGet 安装，合规成本低。
- **不想装一堆国产小工具的人：** 一个安装包替掉五六个托盘程序。

反过来说，如果你只用浏览器和 Office，几乎不碰窗口管理和批量操作，装完大概率只会用到其中一个模块，收益有限。

还有一类人要注意：用 Windows 11 自带贴边布局（鼠标悬停最大化按钮弹出四种分法）已经够用的，FancyZones 的边际收益会下降；但对布局有更细要求、或者用着 Windows 10 的人，它就是明显升级。

## 三、优点与注意事项

**优点**

1. 微软官方开源维护，MIT 许可，2019 年开源至今仍在高频更新；仓库 141,582 星、8,746 次 fork（2026-11-30 数据）。
2. 模块化设计：31 个模块各自开关，不想要的功能完全可以不启用，不占常驻资源。
3. 快捷键集中管理：设置首页有一张快捷键总览表，冲突一眼能看出来。
4. 系统要求不高：Windows 11 或 Windows 10 版本 2004（build 19041）以上，x64 与 ARM64 都有安装包。
5. 安装渠道多：exe 安装包（按用户 / 全机）、Microsoft Store、WinGet，另有 Chocolatey、Scoop 等社区方式。
6. 更新节奏稳定：当前稳定版 v0.102.3101（2026-11-06），v0.103 已在预发布通道，路线图里写着新版 Awake 弹窗、Screen Ruler 改进和继续向 WinUI 3 迁移。

**需要留意**

1. 仅支持 Windows，没有 macOS 或 Linux 版本，这一点和多数跨平台工具不同。
2. 需要 WebView2 运行时。安装程序会用 bootstrapper 装，但在离线或受限环境里要提前准备。
3. 快捷键会撞车：PowerToys Run 和 Command Palette 默认都用 Alt+Space；和其他软件的快捷键也可能冲突，装完最好过一遍快捷键总览。
4. 部分模块需要管理员权限或改动系统设置（Hosts 文件、注册表预览、键位重映射），在受管设备上可能被策略拦。
5. 应用会记录基础诊断数据（遥测），官方有单独的数据与隐私文档说明收集范围；介意的话在设置里关掉。
6. 仓库未关闭的 issue 与 PR 有 7,000 多项，说明覆盖面广的同时也意味着边角场景仍有 bug，关键工作流别只依赖某一个模块。

## 四、安装方式

### WinGet（推荐）

```
winget install Microsoft.PowerToys -s winget
```

需要给整台机器安装时加 scope：

```
winget install --scope machine Microsoft.PowerToys -s winget
```

### Microsoft Store

在 Store 里搜索 PowerToys 安装即可，更新跟随 Store 走。官方 README 给出了商店入口链接。

### 安装包

到 [Releases 页面](https://github.com/microsoft/PowerToys/releases) 展开 Assets，按架构选 `PowerToysSetup-0.##.#-x64.exe` 或 `-arm64.exe`。两种安装范围：按用户安装落在 `%userprofile%\AppData\Local\Programs`，只对当前用户可用；全机安装落在 `%ProgramFiles%`，所有用户可用。

### 社区包管理器

Chocolatey 和 Scoop 都有社区维护的 PowerToys 包，具体包名与版本跟进情况以各自仓库为准——官方文档把它们列在 community-driven install tools 一节，不提供官方支持。

官方项目地址：[github.com/microsoft/PowerToys](https://github.com/microsoft/PowerToys)

## 五、综合评价

PowerToys 的价值不在某个模块多强，而在「不用挑」。窗口布局、启动器、批量重命名、取色、OCR、置顶、防休眠，这些东西单独找替代品都能找到，但要一个个筛、一个个防捆绑，时间成本比功能本身更高。微软把 31 个模块塞进一个 MIT 许可的安装包，还给了统一的开关和快捷键管理，这件事本身就解决了大半问题。

它的短板也很清楚：只在 Windows 上跑，模块质量不完全齐平——FancyZones、PowerRename、Keyboard Manager 这些老模块打磨得比较熟，新加的模块还在迭代；PowerToys Run 正在被 Command Palette 取代，过渡期两个都在，需要自己理一次快捷键。

另一个常见顾虑是「微软做的会不会偷偷收集数据」。官方在仓库里有一份单独的数据与隐私文档，说明应用会记录基础诊断数据、收集范围是什么；设置里有开关可以关掉遥测。对合规敏感的环境，先读这份文档再决定装不装，比听传言靠谱。

我的建议是：先装，然后只开你真正会用的五六个模块，其余的关掉。把它当成一个「按需取用」的工具箱，而不是装完就全开。

**一句话评价：** 微软官方维护、MIT 许可、31 个模块按需开关的 Windows 增强工具集，是这类小工具里最省心的默认答案。

---

*资料来源：*

- [Microsoft PowerToys 官方 GitHub 仓库](https://github.com/microsoft/PowerToys)
- [PowerToys 官方文档（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/powertoys/)
- [PowerToys 安装与系统要求](https://learn.microsoft.com/en-us/windows/powertoys/install)
- [PowerToys Releases](https://github.com/microsoft/PowerToys/releases)
- [PowerToys 数据与隐私说明](https://github.com/microsoft/PowerToys/blob/main/DATA_AND_PRIVACY.md)
