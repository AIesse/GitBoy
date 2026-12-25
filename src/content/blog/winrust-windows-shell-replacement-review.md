---
title: "WinRust：用 Rust 重写 Windows 任务栏、资源管理器和全盘搜索"
description: "WinRust 是用 Rust 重写的 Windows 外壳替代品：任务栏、文件管理器、NTFS 搜索、任务管理器、磁盘清理和设置工具，一个安装程序按需选择，附功能、场景、注意事项与安装方式。"
pubDate: 2026-12-25T08:11:16+08:00
tags: [开源软件, 效率工具, 工具]
---

![WinRust 正常主题下的桌面：顶部深色任务栏、应用图标，以及 CPU 与内存小组件（官方截图）](/GitBoy/images/winrust-windows-shell-replacement-review/01-taskbar.webp)

Windows 用久了，最常见的抱怨往往不是缺什么功能，而是整套壳层越来越重：双击一个文件夹要等一会儿才弹出来，全盘找文件时进度条慢慢爬，任务栏在更新后多出不想看的内容，后台还挂着一串用不上的进程。想换掉其中某一环，过去只能东拼西凑好几个第三方工具。

**WinRust** 是一款用 Rust 重写的 Windows 外壳替代品：它把任务栏、文件管理器、NTFS 全盘搜索、任务管理器、磁盘分析清理和一批系统设置工具做成可单独勾选的组件，全部打包在同一个安装程序里。它主要面向 Windows 10/11 x64，源码采用 MIT 或 Apache-2.0 双许可，界面提供 13 种语言，包括简体中文。

> 本文依据 WinRust 官方 GitHub 仓库说明（含简体中文 README）、文档与 Releases 发布说明整理，属于资料型使用评价，并未在 Windows 上逐项实机测试；文中性能数字均来自项目作者的单机测量，功能与版本状态截至 2026-12-25，以官方仓库为准。

## 一、核心功能

### 1. 任务栏 topbar：开始菜单、通知、快捷设置与截图录屏

topbar 是 WinRust 的核心组件，安装后会隐藏系统任务栏，换成一条 Windows 11 风格的新栏：应用按钮、窗口预览、开始菜单、时钟（可显示农历、周数，可导入自己的节假日文件）、通知、音量与声音菜单、网络、蓝牙、电池、输入法与托盘图标，还内置剪贴板面板（Win+V）和灵动岛式提醒。

常用的窗口操作也一并接管：Win+1 到 Win+9 切换栏上应用、Win+Alt+T 平铺窗口、右键菜单可把文件拖到应用按钮上直接打开；Win+Shift+S 打开截图工具条，支持区域、窗口、全屏截图和滚动长截图，以及贴图与取色；Win+Shift+R 开始和结束录屏，带电脑声音的 MP4 保存在 `Videos\Screen Recordings`。

外观有 9 种样式：正常、终端、悬浮停靠、平铺、白色道路、红宝石，以及标为 BETA 的 Windows 98、Windows 7 和 Oxid（Liquid Glass 停靠栏，在 GPU 上渲染）。栏可以放在屏幕底部、顶部、左侧或右侧，支持多显示器、自动隐藏、图标大小和跟随 Windows 浅色/深色模式切换；栏左端的齿轮打开任务栏设置，改动即时生效。

### 2. Rust Explorer：带标签页的文件管理器

Rust Explorer 是 WinRust 自带的文件管理器，也可以接管系统桌面：左侧窗格列出快速访问、回收站、WSL、OneDrive、磁盘和固定文件夹，窗口顶部是标签页和地址栏，支持 F11 全屏、在终端或 VS Code 中打开当前目录、后台删除到回收站、保存与恢复桌面图标布局。

它自带复制引擎（SSD 上同时复制多个文件、大文件无缓冲复制，进度显示在状态行），右键菜单里用自研引擎提供「压缩为 ZIP」（吃满所有核心）和「解压到这里」，支持 ZIP 与 7z，`.zip` 文件可以像文件夹一样直接打开浏览。v0.8.9 起，超过 260 字符的长路径也能正常复制、撤销和进回收站；每个文件夹会记住自己的视图和排序方式，还提供与剪贴板比对的 SHA-256 校验值。

![Rust Explorer 的深色界面：标签页、左侧快速访问与磁盘、右侧 WinRustDemo 文件夹（官方截图）](/GitBoy/images/winrust-windows-shell-replacement-review/02-explorer.webp)

如果只想换文件管理器、不替换系统外壳，可以单独安装 `rust-explorer-app` 组件，配普通 Windows 任务栏使用；它除了文件和快捷方式外不改动任何系统内容。

### 3. 全盘搜索 rust-search：Alt+Space 直接找文件

rust-search 针对 NTFS 驱动器做文件名搜索，默认快捷键 Alt+Space；配合 topbar 时，Win+R 会打开它的「运行」模式，带历史记录、文件夹补全和 Ctrl+Shift+Enter 以管理员身份运行，Win+S 和 Win+Q 也能唤起搜索。

结果列表上方提供即时结果：输入 `2+2*2` 直接算出结果并按 Enter 复制，按名称打开 Windows 工具和设置，输入 `kill <名称>` 结束进程，以及社区模组带来的命令与快捷键。它还能搜文件内容，例如 `text:phrase *.rs C:\folder`，读取纯文本、PDF 和 Office 文档并优先显示最近修改的文件。

需要注意，文件名搜索依赖现成的 MFT 索引，而内容搜索没有常驻后台索引：首次搜索需要实际读取文件，文件多或杀毒软件逐个扫描时可能耗时几分钟，之后只需几秒。不想被搜到的文件夹可以写进 `%APPDATA%\WinRust\search-exclude.txt`。

### 4. 任务管理器、磁盘分析与清理

`rtaskmgr-win32` 是 WinRust 的任务管理器，按 Ctrl+Shift+Esc 打开（安装后 `taskmgr.exe` 会被重定向到它）。性能页显示 CPU、内存、磁盘、以太网、GPU，v0.8.9 新增了 NPU；启动项页会列出登录项和自启动服务，并根据 Windows 启动日志算出各自拖慢了最近几次启动多少；「什么在变慢」页展示驱动耗时、无响应窗口、慢磁盘和启动耗时。

它的「加速」页是一批默认关闭、可自愿开启且可逆的开关：游戏/工作配置文件（暂停后台服务、占满核心的后台程序进入效率模式、结束后恢复）、清理内存备用缓存、拦截开始菜单和小组件等进程、用每周一次 `winget upgrade` 代替第三方更新器、给构建缓存和游戏库加 Defender 排除项、更快的 NTFS 设置、广告拦截 hosts，以及关闭基于虚拟化的安全和内存完整性（会先提示内核防护变弱）。

磁盘侧有 `rs-du` 磁盘清理和 `wiztree` 磁盘占用图（开始菜单里的「WinRust Disk」）。v0.8.9 起支持 ReFS 等非 NTFS 卷，并新增两个需手动勾选的清理项：旧的 Windows 组件和更小的休眠文件。

![WinRust 任务管理器性能页：CPU 曲线、内存、磁盘、以太网与 GPU（官方截图）](/GitBoy/images/winrust-windows-shell-replacement-review/03-task-manager.webp)

### 5. 设置、小工具与可逆优化

`rust-settings` 是用 Rust 重写的设置面板：显示（分辨率、刷新率）、声音与按应用调音量、电源计划、夜间模式、显示器排列、网络适配器、每个网卡的 Wi-Fi、VPN 与代理、移动热点、蓝牙、应用列表、Windows 更新、磁盘清理、主题和快捷键总览都集中在这里。它还能管理右键菜单项目、显示防病毒和防火墙状态并运行扫描，以及把 Wallpaper Engine 订阅的视频壁纸放到桌面图标后面播放（场景和网页壁纸不支持，也可以添加自己的视频）。

`wintools` 包含标签页记事本、计算器、注册表编辑器、事件查看器、设备管理器、磁盘管理和媒体播放器；`photoview` 是一个轻量图片查看器；`rust-shortcuts` 统一管理 6 个 WinRust 工具的热键。另外还有两个命令行组件：`debloat` 可逆地关闭遥测、诊断、Copilot、Recall、开始菜单广告和后台 Edge；`purge` 则像 Tiny11 那样移除 Clipchamp、新闻、天气、Teams、Cortana、小组件等捆绑应用，**不可逆，且只能通过命令行 `install purge --yes` 启用**。

![WinRust 设置首页：显示、声音、电源与存储、网络、蓝牙、应用、Windows 更新等卡片（官方截图）](/GitBoy/images/winrust-windows-shell-replacement-review/04-settings.webp)

官方还给出了一组单机基准测试：项目作者在一台 Windows 11 IoT Enterprise（build 26300，RTX 4060 Laptop，NTFS）上测得，全盘搜索 C: 为 45 ms（`dir /s` 为 8,340 ms），打开文件夹窗口 60 ms（系统 420 ms），5,000 个文件打包 ZIP 0.75 s（`Compress-Archive` 48.4 s），外壳内存 46 MB（explorer.exe 366 MB）。README 自己也注明：这是数量级参考，内存对比时资源管理器还开着窗口，搜索对比的是从磁盘遍历的命令，且没有和 Windows 搜索、系统自带的任务管理器对比。

![WinRust 官方基准测试图：全盘搜索快 185×、打开窗口快 7×、ZIP 压缩快 64×、外壳内存少 8×](/GitBoy/images/winrust-windows-shell-replacement-review/05-benchmark.webp)

## 二、适合哪些使用场景？

- **受够了系统搜索慢、找不到文件：** 想用 Alt+Space 直接按文件名或内容搜全盘，并顺手算个数、结束进程。
- **想换掉资源管理器：** 需要标签页、更快的批量复制、右键直接压缩/解压 ZIP 和 7z，又希望保留撤销与回收站。
- **想调整任务栏：** 喜欢 Win11 风格但想换主题、把栏放到侧面或顶部、加农历和系统监控小组件，或者想找回更接近 Win7/98 的观感。
- **老电脑或内存紧张：** 官方自测整套外壳内存约 46 MB，且不依赖 .NET 和 Electron。
- **想看清系统在忙什么：** 用任务管理器看启动项影响、GPU 和 NPU，用磁盘占用图找大文件，顺手清理临时文件。
- **希望中文界面：** 13 种语言包含简体中文，设置可在 1 秒内切换，无需重启。

如果你不愿在主力工作机上改动系统外壳、不能接受未签名的安装包，或者正在用 Wallpaper Engine、Mod Organizer 2 这类与外壳深度相关的软件，建议先看完下面的注意事项再决定。

## 三、优点与注意事项

**优点**

1. 免费开源，采用 MIT 或 Apache-2.0 双许可；截至 2026-12-25 仓库有 13,219 星、777 个 fork。
2. 组件化且可逆：每项改动前会保存 Windows 原值，卸载时还原；磁盘分析、图片查看器和设置这类组件不替换任何系统内容，可以单独先试。
3. 迭代非常快：仓库 2026-11-17 创建，12 月 3 日的 v0.8.0 到 12 月 24 日的 v0.8.9 连发 10 个版本，最新 v0.8.9 一次包含 550 多个提交。
4. 原生 Win32 + Rust，不依赖 .NET 或 Electron；发布页的 `WinRust.exe` 约 38.6 MB，官方称由约 1,800 项自动化测试覆盖，CI 每次推送都会构建和测试。
5. 功能覆盖完整：任务栏、文件管理器、搜索、任务管理器、磁盘清理、设置、记事本/计算器等小工具和主题系统都在同一个安装程序里。
6. 文档齐全：有简体中文 README、已知问题与解决办法、原生桌面兼容模式说明、代码签名与隐私说明；官方声明无遥测、无账号、无分析，联网只用于更新检查等明确列出的场景。

**注意事项**

1. **尚未代码签名。** 官方文档写明发布版还没做代码签名，Windows SmartScreen 会拦截，部分杀毒软件（如卡巴斯基、ESET）会按启发式规则报毒；首次运行需点「更多信息 → 仍要运行」。请只从 GitHub Releases 下载，README 声明 `winrust.com` 与本项目无关。下载后可用 `Get-FileHash WinRust.exe` 与同版本 `manifest.txt` 中的哈希核对，该清单由项目密钥签名。
2. **会改动系统外壳。** 官方警告：WinRust 会关闭 Windows 搜索、隐藏任务栏，还可以把资源管理器作为外壳关掉。安装程序会先尝试创建系统还原点，但仅在开启「系统保护」时有效，且 24 小时内最多一个，建议先在虚拟机或备用机上试。
3. **仍处于 0.x 开发阶段。** v0.8.9 发布说明写明它「由约 1,800 个自动化测试构建和覆盖，但没有在真实系统上完整手测」；仓库有 205 个未关闭 issue 与 PR。已知问题包括：Windows 10 替换 Explorer 后微软拼音候选窗不显示（可切回旧版拼音引擎或开启原生桌面兼容模式）、Wallpaper Engine 闪屏、Mod Organizer 2 无法启动游戏、部分 Win11 26H2 版本开始菜单搜索框无法输入（Win+S 可用）、部分电脑以管理员权限安装失败。
4. **系统要求是 Windows 10/11 x64。** 发布说明提到已为 Windows on ARM64 提供原生构建，但 GitHub Releases 里的 `WinRust.exe` 仍是 x64 版。
5. **自动更新常驻。** 安装后计划任务 `WinRust-update` 会以 SYSTEM 权限运行、不弹 UAC，检查并安装新版本，更新文件用项目密钥签名的清单校验；可在任务计划程序里禁用，卸载全部组件时也会删除。
6. **部分组件有不可逆或安全代价。** `purge` 移除捆绑应用后无法撤销；关闭内存完整性/VBS 会削弱内核防护（官方会先询问）；`debloat` 等其余开关可逆。
7. **中文覆盖不完整。** 界面支持简体中文，但某些条目没有译文时会回退显示英文。
8. **性能数据来自作者自测。** 185×、64× 这类数字是项目作者单机一次性测量，不是第三方独立评测，实际体验受硬件和系统状态影响。

## 四、安装方式

### 下载与安装（推荐）

1. 打开 [WinRust Releases 页面](https://github.com/HuhDept/WinRust/releases/latest)，下载最新 v0.8.9 的 `WinRust.exe`（约 38.6 MB，Windows 10/11 x64）。
2. 可选：以管理员身份打开 PowerShell，运行 `Get-FileHash .\WinRust.exe`，与同版本发布页的 `manifest.txt` 核对哈希。
3. 以管理员身份运行 `WinRust.exe`。SmartScreen 提示时选择「更多信息 → 仍要运行」。
4. 安装窗口本身是一个小桌面：上面的每个窗口和任务栏都是一个组件，点选想要的组件后按「安装」。在替换或删除 Windows 任何东西之前，安装程序会说明将改动什么并询问；全新安装默认已勾选磁盘分析、图片查看器和设置，它们不替换系统内容。
5. 尚未安装任何组件时，可以用窗口里的「免安装试用 15 分钟」：任务栏、开始菜单和快速设置从临时文件夹运行，时间到自动关闭并恢复 Windows 任务栏。

### 命令行（管理员终端）

官方 README 的命令行一节以安装程序本体 `plugin-launcher` 为程序名列出以下用法（签名说明文档中同一操作写作 `WinRust.exe uninstall <name>`）：

```
plugin-launcher list
plugin-launcher install <plugin>... --yes
plugin-launcher update <plugin>|all
plugin-launcher uninstall <plugin>
plugin-launcher rollback --yes
plugin-launcher try 15
plugin-launcher autoupdate
```

不带 `--yes` 时只打印警告；想先看会改什么，可用 `plugin-launcher install all --dry-run --json`；退出码 0 表示成功，1 表示至少一个插件失败，2 表示参数不对或缺少 `--yes`。安装日志在 `%ProgramData%\plugin-launcher\install.log`。

### 从源码构建

需要 Windows x64、Rust stable 1.88+ 和 MSVC 工具链，官方构建脚本与测试命令如下：

```
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
cargo test --workspace
```

### 卸载与恢复

- 打开安装程序窗口，点击「全部移除」，Windows 搜索、任务栏、资源管理器和相关服务都会回来；也可以在「设置 → 应用 → 已安装的应用」里卸载 WinRust。
- 只卸某个组件：`plugin-launcher uninstall <plugin>`（文档写法 `WinRust.exe uninstall <name>`）。
- 如果屏幕上的任务栏或桌面消失：按 Ctrl+Alt+Del 打开任务管理器 → 运行新任务 → 输入 `explorer.exe`，再运行安装程序按「全部移除」。
- 使用 Wallpaper Engine 或桌面整理工具的人，可以开启官方提供的原生桌面兼容模式：在 `HKCU\Software\rs-shell` 写入 DWORD 值 `NativeDesktop=1` 后重新登录，WinRust 任务栏和工具保留，桌面图标与菜单交还 Windows。

官方项目地址：[github.com/HuhDept/WinRust](https://github.com/HuhDept/WinRust)

## 五、综合评价

WinRust 切中的是一个很实在的痛点：Windows 的外壳组件多年没有大改，搜索慢、资源管理器重、任务栏塞进越来越多东西，而想换掉任何一块都缺少一个整体方案。WinRust 的思路是把这些部件全部用 Rust 重写、放进同一个安装程序，让用户按需勾选、随时撤回，这一点比单点替代工具更省心。

它的吸引力在于「快」和「可控」：官方自测数据足够直观，组件逐个可逆、卸载能还原原值，界面有简体中文，主题和布局选项也多。不过它毕竟只发布了六周多，还是 0.x 版本、安装包没有签名、会接管系统外壳，并且作者自己承认发布前没有在真机上完整手测。把它当成值得尝鲜的效率方案，而不是马上铺到所有办公电脑上的唯一选择，更符合它目前的状态。

综合来看，如果你的 Windows 10/11 电脑一直让你觉得搜索慢、管理文件累，或者你就是喜欢折腾任务栏和主题，WinRust 值得先花 15 分钟免安装试用一下，再决定是否替换现有外壳。安装前请确认已开启系统保护或准备好还原手段，并只从 GitHub Releases 获取安装包。

**一句话评价：** 一款方向明确、迭代极快的开源 Windows 外壳替代品，任务栏、文件管理器、搜索和任务管理器一站配齐，适合愿意先试用、能接受早期版本与未签名安装包的 Windows 用户。

---

*资料来源：*

- [WinRust 官方 GitHub 仓库（含简体中文 README）](https://github.com/HuhDept/WinRust)
- [WinRust Releases 发布页](https://github.com/HuhDept/WinRust/releases/latest)
- [WinRust 已知问题与解决办法](https://github.com/HuhDept/WinRust/blob/main/docs/known-issues.md)
- [WinRust 代码签名与隐私说明](https://github.com/HuhDept/WinRust/blob/main/CODE_SIGNING.md)
- [WinRust 原生桌面兼容模式说明](https://github.com/HuhDept/WinRust/blob/main/docs/native-desktop.md)
- [WinRust Apache-2.0 许可证原文](https://github.com/HuhDept/WinRust/blob/main/LICENSE-APACHE)
