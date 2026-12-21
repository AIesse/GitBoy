---
title: "BatteryHub：在 Windows 任务栏直接看无线鼠标、键盘、耳机和手柄还剩多少电"
description: "开源免费的 Windows 小工具 BatteryHub：在任务栏显示无线鼠标、键盘、耳机、手柄电量，支持电量历史、低电提醒、应用音量混音与多品牌只读驱动，附功能、场景、注意事项与安装方式。"
pubDate: 2026-12-21T08:10:41+08:00
tags: [效率工具, 开源软件, 工具]
---

![BatteryHub 电量历史窗口：近 7 天曲线、最新/最低/最高与变化值（官方演示数据截图）](/GitBoy/images/batteryhub-wireless-battery-review/01-battery-history.jpg)

无线鼠标用到一半突然不动、拿起耳机发现只剩一格电、手柄在关键局掉线——这些事在桌面上一堆无线外设的人身上很常见。Windows 自己只在设置里给蓝牙设备显示一个粗略电量，2.4 GHz 接收器连接的键鼠往往要装厂商驱动才能看；为了一个百分比，装一整套常驻的驱动中心并不划算。

**BatteryHub 是一个面向 Windows 的开源无线设备电量监控工具**，前身叫 Wireless Battery，v1.1.0 起改名。它把鼠标、键盘、耳机、手柄和手机的剩余电量直接画在任务栏通知区域旁边，并附带电量历史、低电量提醒、设备耗电面板和一批桌面小工具。项目由 krisgfx9 维护，采用 GPL-3.0-or-later 许可证；截至 2026-12-21 核对，GitHub 仓库有 8,043 星、659 个 fork，共发布 12 个版本，最新稳定版为 v1.1.4（2026-12-11），仓库创建于 2026-11-16。程序本体约 350 KB、占用约 2 MB 内存，用 C++/Win32 编写，不需要额外运行时，也没有常驻后台服务。

> 本文依据 BatteryHub 官方 GitHub 仓库 README、docs 目录文档、Releases 发布说明与仓库截图整理，属于资料型使用评价。作者未在 Windows 上逐项实机测试，功能细节、设备支持与版本状态以官方仓库为准；界面截图来自官方仓库与 Release 附件，其中历史窗口截图为 `--demo` 演示数据。

## 一、核心功能

### 1. 任务栏电量条：鼠标、键盘、耳机一排在通知区域旁

默认样式是在任务栏通知区域旁画出一条电量条，例如「耳机图标 30%、鼠标图标 93%」。电量低于或等于 20% 时数字变红；正在充电时数字旁出现蓝色闪电，充满且仍接着电时变成绿色对勾；设备休眠时文字变暗并保留最后一次读数。同一类设备有两台（比如两只鼠标）时，每个图标角落会加一个最多 3 个字母的角标用于区分；设备也可以重命名（最多 64 个字符），名字会出现在提示、通知和设备菜单里。

![BatteryHub 设备菜单与显示设置：上方列出每个设备的电量和状态，右侧可以切换电池样式、位置、悬停卡片等选项（官方截图）](/GitBoy/images/batteryhub-wireless-battery-review/02-display-settings.jpg)

位置比较自由：电量条默认贴在通知区域旁，可以拖到任意任务栏的任意空位；多显示器时，可以选每块显示器的任务栏、只显示在主显示器，或指定某一块屏幕。开着透明任务栏（例如用 Windhawk 的 Taskbar Styler）时可以打开「任务栏文字背景」保证可读；使用 MyDockFinder 或 DisplayFusion 也有对应选项，其中 DisplayFusion 官方标注为未测试。电量默认每 60 秒刷新一次，间隔可在菜单里改，设备插线或电脑唤醒时会立刻刷新。

![BatteryHub 读取电量的路径示意：按 USB 厂商/产品编号匹配只读驱动，把结果画到任务栏、托盘、历史和命令行（按官方 README 整理）](/GitBoy/images/batteryhub-wireless-battery-review/04-how-it-works.jpg)

![BatteryHub 官方任务栏截图：头戴耳机 30%、鼠标 93%（图片已放大）](/GitBoy/images/batteryhub-wireless-battery-review/03-taskbar-strip.jpg)

### 2. 显示样式、品牌配色与多语言

不同人的任务栏空间不一样，BatteryHub 把「电池样式」做成了可切换的选项：默认的「图标 + 百分比」、把数字叠在图标上的「紧凑百分比」、图标下加细条的「紧凑电量条」、图标外圈填充的「环形」、以及放进通知区域的「托盘图标（设备图标）」和「托盘图标（电量百分比）」。当任务栏竖排或程序找不到任务栏时，会自动切换到托盘图标模式。开启品牌配色后，雷蛇、罗技、赛睿、海盗船、HyperX、ROG、PlayStation、Xbox、三星、苹果、Jabra、JBL 等品牌的设备会用厂商代表色显示，并针对浅色和深色任务栏各准备一套颜色。

![四种显示样式示意：图标加百分比、紧凑百分比、环形电量、托盘图标（按官方 README 描述绘制，非实际截图）](/GitBoy/images/batteryhub-wireless-battery-review/05-battery-styles.jpg)

界面语言方面，仓库的 `lang/` 目录里有 25 份语言文件，包含简体中文和繁体中文；菜单里也可以直接添加自己的语言文件，不用等版本更新。

### 3. 电量历史与设备面板：30 天曲线、耗电速度和充电记录

点击任务栏上的设备，或右键选择「Battery history...」，会打开一个跟随系统明暗主题的电量历史窗口。窗口提供最近 24 小时、7 天、30 天三档范围，显示当前读数、最低值、最高值、变化百分点和采样次数；曲线里缺失的数据会留成空白，不做插值。

历史数据只在本地记录：连接中、唤醒且上报数字电量的设备，每台最多每 30 分钟采样一次，数据最多保留 30 天，本地文件控制在约 2 MB，路径是 `%LOCALAPPDATA%\WirelessBattery\battery_history.tsv`。菜单里的「Record battery history」可以随时关闭记录。窗口里的「预计耗尽时间」做了不少限制：至少要有 4 个数据点、跨越 2 小时、电量下降不少于 3 个百分点，并且处于稳定放电段才会给出估算；充电中或数据不足时直接显示无法估算，官方也注明这只是近似值。

「Device dashboard...」把全部设备放进一个面板：总览页列出每台设备的电量和耗电速度；详情页给出充电间隔、充满后续航、硬件上报设计容量时显示的电池健康度、左右耳机与充电盒各自的电量、7 天趋势和最近充电记录，另有耗电速度对比和充电历史。

### 4. 低电量提醒与几个顺手的桌面小工具

低电量提醒默认阈值是 20%，可以给每台设备单独设成 5% 到 40%（以 5% 为步进），也可以统一改成其他默认值或直接关闭。一次放电过程中通常只提醒一次，电量回升超过阈值 10 个百分点或重新开始充电后才会重新生效；阈值高于 10% 时，还会在同一轮放电里追加 10% 和 5% 两次提醒，另有「充满时通知」。休眠中的设备和被隐藏的设备不会触发提醒。

此外还有几项默认关闭或可选的桌面功能：

- **正在播放条**：在任务栏显示当前媒体封面、标题、歌手和上一首/播放/下一首按钮，数据来自 Windows 媒体控制，可在浏览器或桌面端播放时显示；能固定在任务栏、居中，或单独悬浮在桌面。
- **应用音量混音器**：菜单里打开一个小窗口，上方是主音量，下面按应用列出滑块和静音按钮，支持滚轮与键盘调节；可用快捷键（建议 `Ctrl+Alt+Shift+V`）呼出，也能单独放托盘图标。「Remember app volumes」默认关闭。
- **麦克风与耳机静音快捷键**：默认提供 `Ctrl+Alt+Shift+M` 麦克风静音、`Ctrl+Alt+Shift+D` 扬声器静音；快捷键窗口里还能配置切换默认输出/输入设备的组合键，并提示是否与系统或其他软件冲突。
- **空闲蓝牙手柄自动断连**：默认关闭，可选 10、15、30、60 分钟无操作后断开蓝牙手柄链路省电，不解除配对，按手柄主页键即可重连。
- **HeadsetControl 耳机设置**：需手动开启，只对内置 HeadsetControl 识别的耳机显示，可调灯效、侧音、自动关机时间、语音提示和均衡器预设；这是全程序唯一向设备写入的地方，且只在点击菜单时发送。

### 5. 命令行、状态栏接入与设备申请

除了图形界面，BatteryHub 提供了一组命令行开关，方便脚本或状态栏工具读取数据：

```
BatteryHub.exe --list     # 列出所有设备及其电量后退出
BatteryHub.exe --json     # 输出设备与电量的 JSON 数组
BatteryHub.exe --text     # 输出与任务栏一致的一行文字，供 YASB 等状态栏使用
BatteryHub.exe --dump     # 导出 HID、USB 与蓝牙设备信息，便于排查或反馈
BatteryHub.exe --demo     # 用各品牌的示例设备代替真实设备（截图、配色演示）
BatteryHub.exe --quit     # 关闭正在运行的实例
```

程序运行期间还会把当前显示的设备列表写入 `%LOCALAPPDATA%\WirelessBattery\status.json`，退出时删除。遇到不认识的设备，可在菜单里选「Request support for a device...」，勾选要发送的内容（设备名称、类型、USB/HID 编号和备注）后提交，会同步到公开列表并打开或更新 GitHub issue。

## 二、适合哪些使用场景？

- **桌面有一堆无线外设的人：** 鼠标、键盘、耳机、手柄各看各的驱动太麻烦，想在任务栏一抬眼就知道谁快没电了。
- **不想装厂商驱动中心的人：** 罗技 G HUB、雷蛇雷云之类的软件体积大、常驻多，BatteryHub 用只读查询拿电量，不依赖它们。
- **用多块显示器或透明任务栏的人：** 每块任务栏都能显示电量，还能调背景、品牌色和位置。
- **经常戴无线耳机开会、听课的人：** 低电量提醒能在断电前给出缓冲，也能回看 7 天、30 天的掉电曲线。
- **任务栏空间紧张或使用竖排任务栏的人：** 切到紧凑百分比或托盘图标模式即可。
- **喜欢折腾状态栏或用脚本采集数据的人：** `--json`、`--text` 和 `status.json` 可以直接接到 YASB 或其他状态栏、脚本里。
- **还想顺便解决音量、静音和手柄休眠的人：** 应用音量混音器、静音快捷键、空闲手柄断连都做在同一个程序里。


## 三、优点与注意事项

**优点**

1. 免费开源，GPL-3.0-or-later 许可证；核对时 8,043 星、659 个 fork，44 天内发布 12 个版本。
2. 体积小、负担轻：约 350 KB、约 2 MB 内存，纯 C++/Win32，没有运行时依赖和后台服务，按用户安装不需要管理员权限。
3. 设备覆盖广：支持表覆盖罗技、雷蛇、赛睿、海盗船、HyperX、Glorious、JBL、Jabra、索尼、8BitDo、AirPods/Beats、PlayStation 与 Xbox 手柄、三星 Galaxy Buds 等品牌的大量型号；Windows 能报电量的蓝牙设备和 Phone Link 连接的安卓手机也能显示，还内置 HeadsetControl 处理一批耳机。
4. 权限设计克制：驱动只发送只读的电量查询帧，唯一会写入的是用户手动点击的 HeadsetControl 设置；电量历史只存本地，更新检查不发送设备或电量信息。
5. 自定义程度高：电池样式、品牌配色、多显示器位置、设备重命名、低电阈值、二十多种界面语言都能调，还给了命令行输出和状态栏文件。
6. 更新链路完整：v1.1.4 起安装包使用自有代码签名证书，应用内更新会校验 `SHA256SUMS.txt` 及其签名后才安装；自动检查更新可在菜单里关闭。
7. 文档写得很细：支持设备表逐型号标注了连接方式、协议来源和硬件测试状态，限制与未支持型号也单独列出，方便排查前先对照。

**需要留意的使用前提**

1. 系统要求：Windows 10 或 Windows 11；另有一个 Linux 版本（README 说明为 GTK4 托盘图标，暂不包含 AirPods、Phone Link、部分蓝牙音箱/耳机和 Xbox XInput 兜底），目前没有 macOS 版本。
2. 设备支持按型号、接收器和连接方式区分，同一品牌并非所有型号都能读；很多设备通过 2.4 GHz 接收器通信，休眠时可能不回应，只显示变暗的旧读数；只做音频或灯效的接收器可能没有电量查询，需对照支持表或运行 `--dump` 确认。
3. 部分设备有额外前提：例如部分 Keychron 键盘走 2.4 GHz 需要刷带电量补丁的固件，GameSir Cyclone Pro 需要先和 Windows 蓝牙配对，雷蛇、罗技的一些接收器或耳机在 `docs/` 里有单独的协议笔记。
4. 电量历史从安装并运行后才开始积累，每台设备最多每 30 分钟采样一次，最多保留 30 天；预计耗尽时间需要至少 4 个点、2 小时和 3 个百分点的下降，只作参考。
5. Linux 版需要自行编译，安装 GTK4 与 Cairo 开发包、配置 udev 规则，GNOME 还需要 AppIndicator 扩展；Windows 版从源码构建则需要 MinGW-w64 或 Visual C++ 2019 以上，以及 Inno Setup 来打包安装程序。
6. 安装包虽已签名，Windows 在安装时仍可能弹出 UAC 提示；使用 Scoop 安装的副本不会自动更新，需要用 `scoop update batteryhub`；便携版也需要手动替换。
7. 项目迭代快，README 与发布说明之间偶尔有细节出入（例如品牌配色数量、安装备注里的签名说明），以 GitHub Releases 的发布说明和实际界面为准更稳妥。

## 四、安装方式

### Windows 安装包、便携版与 Scoop

从 GitHub Releases 下载最新版 `BatteryHub-Setup-1.1.4.exe`，双击运行即可。默认的按用户安装不需要管理员权限；选择「Install for all users」才需要管理员授权。安装程序会添加开始菜单入口和卸载项（设置 → 应用），可以选择登录时启动。不想安装的话，下载 `BatteryHub-1.1.4-portable.zip` 解压后直接运行 `BatteryHub.exe`。

用 Scoop 也可以安装，这个仓库同时是一个 Scoop bucket：

```powershell
scoop bucket add batteryhub https://git.krisgfx.com/krisgfx/Wireless-Device-Battery-Monitor
scoop install batteryhub
```

安装完成后打开程序，右键任务栏或托盘中的电量条就能进入菜单：在「Display settings」里改电池样式、位置和显示哪些设备，在「Check battery every」里改刷新间隔，在「Warn when...」里调提醒阈值。官方稳定版会在启动 30 秒后检查一次更新，之后每 24 小时检查一次，发现新版本只在菜单里提示，点「Download and install」并校验签名后才安装。

### 命令行用法

不想开界面或要给其他工具喂数据时，可以直接调用可执行文件（Linux 版把程序名换成 `wireless-battery`）：

```powershell
BatteryHub.exe --list
BatteryHub.exe --json
BatteryHub.exe --text
BatteryHub.exe --dump
```

`--json` 输出的是固定字段的数组，包含设备键、名称、连接方式、类型、电量、是否充电、是否休眠、是否连接和毫伏读数等；新增字段会保持向后兼容。

### 从源码构建（Windows / Linux）

Windows 下用 MinGW-w64（例如 MSYS2 安装 `mingw-w64-x86_64-gcc make`）或 Visual C++ 2019 以上版本构建，安装 Inno Setup 后可以打包安装程序和便携版：

```
make
build.bat
build-msvc.bat
make test VERSION=1.1.4 CHANNEL=test
```

Linux 版放在仓库的 `linux/` 和 `src/linux/` 目录，用 `build-linux.sh` 或 CMake（3.16+、C++17）构建。以 Ubuntu / Debian 为例：

```bash
sudo apt install g++ make libgtk-4-dev libcairo2-dev
./build-linux.sh
sudo cp linux/70-wireless-battery.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
./wireless-battery --list
```

Linux 版也可用 CMake 构建，并支持用 CPack 打出 DEB、RPM 和 TGZ 包；配置保存在 `~/.config/wireless-battery/config.ini`，历史保存在 `~/.local/share/wireless-battery/`。

## 五、综合评价

BatteryHub 解决的是一个很小但天天会碰到的麻烦：无线外设到底还剩多少电。它没有做成大而全的驱动中心，而是把只读驱动、任务栏显示和本地历史拼成一个约 350 KB 的小程序——不用装厂商软件，不用管理员权限，也没有后台服务。支持表覆盖了从罗技、雷蛇、赛睿到国产键鼠、AirPods、游戏手柄和 Phone Link 手机的广泛型号，并把每个型号的协议来源和测试状态写进文档。

更难得的是迭代速度：从 11 月中旬建仓到 12 月中旬已发 12 个版本，v1.1.3 一次加入 59 个以上新设备与接收器，v1.1.4 又补上安装包签名和应用内更新校验。电量历史、低电提醒、音量混音、静音快捷键和空闲手柄断连也都围绕同一类桌面场景，不需要时可以关掉。

使用前只需要接受两个前提：它是 Windows 优先的项目（Linux 为移植版，暂无 macOS 版），以及具体设备能否读取取决于型号、接收器和固件。对照官方支持表确认自己的设备，剩下的交给任务栏上那一条小小的电量读数就够了。

**一句话评价：BatteryHub 把「无线外设还有没有电」这件事做成了任务栏上一眼可见的读数，轻量、开源、设备覆盖广，适合不想为看电量而常驻一整套厂商驱动的 Windows 用户。**

---

*资料来源：*

- [BatteryHub 官方 GitHub 仓库](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)
- [BatteryHub GitHub Releases（v1.1.4 等全部版本与更新日志）](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases)
- [官方 README（功能说明、支持设备表与安装方式）](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md)
- [官方 docs 目录（各设备协议笔记与限制说明）](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/docs)
- [官方许可证文件（GPL-3.0-or-later）](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/LICENSE)
