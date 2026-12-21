---
title: "UTM 评测：免费开源的 Mac 虚拟机，Windows 11、Linux、macOS 换着跑"
description: "UTM 是免费开源的 Apple 设备虚拟机管理器，基于 QEMU 并带图形界面：Apple 芯片 Mac 上装 Windows 11、Linux、macOS，iPhone 与 iPad 有 UTM SE，支持快照、DirectX 与 utmctl 命令行。"
pubDate: 2026-12-21T14:19:55+08:00
tags: [开源软件, 效率工具, macOS, 工具]
---

![UTM 主界面：左侧是虚拟机列表，右侧预览当前 macOS 客户机，下方为详情与快照标签页](/GitBoy/images/utm-apple-devices-virtual-machine-review/01-library.jpg)

想在 Mac 上用一次网银、跑一个只有 Windows 才有的小工具，或者装个 Linux 跟着教程敲命令，第一反应常常是「装个虚拟机」。可商业软件开始改订阅，命令行方案要自己写配置，文档里全是镜像、驱动、虚拟化框架。普通人需要的是一套点几下就能装好、点一下就能启动的图形界面，而不是一份 QEMU 参数手册。

**UTM 是一款面向 iPhone、iPad、Mac 和 Vision Pro 的免费开源虚拟机管理器**，以 QEMU 为内核，自己写了一套原生图形界面。它把 QEMU 的兼容性和 Apple 的虚拟化框架包进一个普通 App 里：新建虚拟机靠向导点选，装 Windows 11、Linux、macOS 都有对应的引导，还能调用 Apple 虚拟化框架在 Apple 芯片上以接近原生的速度运行 ARM64 系统。项目由 Turing Software 维护，仓库创建于 2019 年 4 月，许可证为 Apache-2.0。截至 2026-12-21，GitHub 仓库有 37,421 个 star、1,954 个 fork、128 位贡献者（含匿名账号），累计发布 136 个版本；最新正式版 v5.0.9 于 2026-11-16 发布，随后在 11 月 18 日更新了 v5.0.9-2 安装包。

> 本文依据 UTM 官方 GitHub 仓库的 README 与发布说明、官网 getutm.app、官方文档站 docs.getutm.app（2026-12-21 读取）以及 Mac App Store 与 App Store 的公开上架信息整理，属于资料型使用评价，未在本机安装实测；功能、价格与版本以官方仓库和官网页面为准。界面配图取自 UTM 官网，示意图据官方文档自绘。

## 一、核心功能

### 1. 一个窗口管所有虚拟机：图形界面加多系统库

打开 UTM，左边是虚拟机列表，右边是选中机器的预览画面和详情，底部可以直接切到快照标签页。官方首页展示的列表里同时放着 Windows 11、macOS、Ubuntu 24.04、Windows XP/98/95、Mac OS 9.1 和 Debian 13：新系统按 UEFI 引导，老系统按旧硬件模拟，每台虚拟机旁边都有独立的启动按钮。

这套界面覆盖的操作很完整：新建向导、启动/暂停/挂起、挂载虚拟光驱、选择共享文件夹、改内存与核心数、调整分辨率，全在窗口里完成。官方 README 写明它用 QEMU 实现完整系统模拟，支持 30 多种处理器，包括 x86_64、ARM64 与 RISC-V；显示部分是 SPICE 与 QXL 加速，也提供纯文本终端模式、USB 设备支持，以及基于 QEMU TCG 的 JIT 加速。底层该有的能力都在，只是不用再自己敲命令。

### 2. 两种后端：Apple 原生虚拟化跑得快，QEMU 模拟什么都能跑

新建虚拟机时，UTM 会让你先选后端，这一步决定了这台机器能装什么、跑多快。

**Apple 虚拟化后端**调用 Apple 自家的 Virtualization 框架，只做虚拟化、不做指令翻译。官方首页写明，在 Apple 芯片 Mac 上它运行 ARM64 系统时速度接近原生；官方文档也强调，这是目前在 Apple 芯片上虚拟化运行 macOS 的唯一方式。代价是覆盖面较窄：只支持 ARM64 的 Windows、Linux，以及 macOS 12 及以上客户机，不负责模拟老硬件。

**QEMU 后端**走完整模拟，速度慢一些，但兼容面广得多：x86 的 Windows 与 Linux 能在 Apple 芯片上跑，DOS、Windows 95/98/XP、经典 Mac OS 这类老系统也能跑；对 Windows 11 还提供 TPM 2.0 设备与 UEFI 引导。设置面板里的 QEMU 高级选项包括 UEFI Boot、RNG Device、Balloon Device、TPM 2.0、TSO 等，官方提示没有遇到问题就保持默认。

v5.0 把图形能力往前推了一大步：Windows 11 客户机首次获得现代加速图形支持，DirectX 11 由 DXMT 实现，DirectX 12 由 D3DMetal 实现（需要 Rosetta，不可用时回退到只支持 DirectX 11 的 DXMT）；Linux 客户机支持 Vulkan 1.3（Mesa 的 VirtIO Venus 驱动），OpenGL 4.1 通过新的 Apple Core OpenGL 渲染后端提供。官方同时说明驱动仍是实验性质，游戏兼容性目前有限，建议全新安装 Windows 后再启用。

![UTM 设置面板：QEMU 标签页里列出 UEFI Boot、TPM 2.0 Device 等高级选项](/GitBoy/images/utm-apple-devices-virtual-machine-review/05-settings.jpg)

### 3. 从向导到 Windows 11：装系统不用背 QEMU 参数

普通用户最关心的是「怎么把系统装进去」。官方 Windows 11 指南把流程写得非常直白：用 CrystalFetch（macOS 上的免费小工具，可从 App Store 或 GitHub 获取）下载官方 Windows 安装 ISO，也可以在微软官网手动下载，但必须自备有效的 Windows 授权；打开 UTM 点「+」，选 Virtualize，再选 Windows；分配内存和处理器核心数；勾选「Install Windows 10 or higher」和「Install drivers and SPICE tools」，选中 ISO；设置虚拟硬盘容量；可选共享目录；点 Save 保存后，UTM 会自动下载 Windows 客户机工具并挂载成第二张光盘，开机按任意键就能进入安装程序。

官方指南也标出了几个坑：ISO 要选对架构，arm64 给 Apple 芯片、amd64 给 Intel；Windows 至少需要 2 个核心，在 Apple 芯片上模拟 x86_64 Windows 时默认只给 1 个核心，可以改核心数并勾选 Force multicore，但官方提醒可能偶发崩溃；网络方面受 libslirp 限制，ping 不通，Windows 可能因此误判为没联网；客户机工具提供 x86_64、i386 与 arm64 版本，装好之后鼠标、剪贴板、目录共享和网络驱动才会正常工作。

![在 UTM 里运行的 Windows 11 虚拟机：窗口顶部是启动、暂停、显示与共享等工具栏按钮](/GitBoy/images/utm-apple-devices-virtual-machine-review/02-windows11.jpg)

Linux 客户机同样有现成路径。向导里选 Ubuntu、Debian、Fedora 等发行版即可；官方文档提示大多数主流发行版已内置 virtio 驱动，装好系统后按发行版补上 `spice-vdagent`（负责剪贴板共享与动态分辨率）和 `qemu-guest-agent`（负责时间同步与脚本支持），图形加速走 Mesa 的 VirGL 或 VirtIO Venus。macOS 客户机则在向导里选 Virtualization → macOS 12+，UTM 会自动下载兼容的 IPSW 安装镜像，不用自己去第三方站点找文件。

![在 Apple 芯片 Mac 上虚拟化运行的 macOS 客户机：窗口顶部为运行控制与显示工具栏](/GitBoy/images/utm-apple-devices-virtual-machine-review/04-macos.jpg)

![Ubuntu 24.04 虚拟机窗口：左侧是 Ubuntu 桌面启动器，顶部工具栏可随时暂停、调整显示与共享](/GitBoy/images/utm-apple-devices-virtual-machine-review/03-ubuntu.jpg)

### 4. 快照、共享、USB 与自动化：日常使用要的细节

**快照。** v5.0 新增了独立快照标签页，可以对虚拟机保存、覆盖、恢复、重命名和删除快照，每个快照包含可写磁盘内容，运行中的 QEMU 虚拟机还会把运行状态一并存下来。支持范围写得清清楚楚：QEMU 后端在 macOS 与 iOS 26+ 可用，Apple 后端需要 macOS 27+ 且虚拟机必须处于停止或挂起状态；一次性模式和可移动盘、只读盘不参与快照。装新软件前先存一份，搞砸了点恢复就行。

**一次性模式。** 动作菜单里的「Run without saving changes」会让虚拟机在关闭后丢掉所有写入，窗口标题显示 Disposable Mode，适合临时试一个来路不明的软件。QEMU 后端一直支持，Apple 后端从 macOS 27 开始支持。

**共享与外设。** 在虚拟机详情页底部就能选择要共享的主机目录。目录共享有三种方式：SPICE WebDAV 用于 QEMU 后端的 Windows 与 Linux；VirtFS 只用于 QEMU 后端的 Linux、速度更快；VirtioFS 用于 Apple 后端的 Linux，macOS 客户机要求宿主机与客户机都在 macOS 13 以上。剪贴板共享在 QEMU 后端通用，Apple 后端的 Linux 要求 macOS 13+，macOS 客户机要求双方都在 macOS 15+ 并装好客户机工具。USB 直通支持 QEMU 后端与 macOS 27+ 的 Apple 后端，iOS 上只有越狱或漏洞安装方式可用，UTM SE 不支持。

**命令行与远程。** 安装包里自带 `utmctl`（设置见安装方式一节），还有 AppleScript 接口和「快捷指令」动作，可以按关键词找虚拟机、启动停止、发送键鼠操作。v5.0 又给 `utmctl` 加了 `snapshot` 与 `discard-state` 命令，快照、USB 设备、VLAN 都能写进脚本。

### 5. iPhone、iPad 与远程：同一套虚拟机换个屏幕接着用

UTM 不只面向 Mac。官方 README 写明它面向 iOS、macOS 和 visionOS，iPhone 和 iPad 上也能创建、管理、运行虚拟机。不过移动端分两条路线：

**UTM SE** 是精简版，上架 App Store，免费下载，不需要越狱或任何 JIT 变通手段，用多线程解释器代替 JIT，速度比完整版慢，只包含 ARM、PPC、RISC-V 和 x86 架构。官方定位：跑 DOS 或 Alpine Linux 这类精简系统。

**完整版 UTM for iOS** 不在 App Store，需要侧载：官方推荐 AltStore 或 SideStore，TrollStore 设备可以用 `UTM.HV.ipa` 获得 USB 共享与虚拟化等额外能力（虚拟化目前限于 M1 iPad 及更新机型）。官方文档注明，UTM 在所有 iOS 15 及以上设备上越狱后可用，非越狱设备可以半绑定方式配合 JIT。用错签名证书会出现闪退或黑屏，UTM SE 则兼容所有签名服务。

**UTM Remote** 是另一款免费 App，装在 iPhone 或 iPad 上，用来远程连接 Mac 上运行的 UTM 虚拟机。官方文档把它当作自建的虚拟桌面（VDI）：局域网内用 Bonjour 自动发现 UTM 服务器，也能手动填地址和端口；跨网使用需服务端允许外部客户端并配置端口转发。它要搭配 macOS 版 UTM，本身不单独跑虚拟机。

![UTM SE 在 iPad 上的界面：左侧列出 FreeDOS、Mac OS 9.2.1、Windows XP 等虚拟机，右侧显示画面与硬件参数](/GitBoy/images/utm-apple-devices-virtual-machine-review/06-utm-se-ipad.jpg)

## 二、适合哪些使用场景？

- **偶尔要用 Windows 软件的人：** 网银、报税、单位内部系统，在 Mac 上单独开一台 Windows 11，用完关机，不影响主系统。
- **想体验 Linux 又不想分区的人：** 用向导装 Ubuntu、Debian、Fedora，跟着教程学命令、跑脚本；主机目录共享进去，文件两边都能用。
- **需要干净环境试软件的人：** 用一次性模式启动虚拟机，可疑软件、来路不明的安装包都扔进去，关机后写入全部丢弃。
- **想同时用多个 macOS 版本的人：** Apple 芯片 Mac 上通过 Apple 虚拟化后端装 macOS 12 及以上客户机，测试新系统或保留旧系统环境。
- **怀旧玩家和折腾老系统的人：** QEMU 后端能跑 DOS、Windows 95/98/XP、经典 Mac OS，配合 UTM SE 在 iPad 上也能玩。
- **想用手机或平板远程用电脑的人：** 在 Mac 上保持虚拟机运行，用 UTM Remote 从 iPhone、iPad 连进去操作。

## 三、优点与注意事项

**优点**

1. **免费且开源，许可清楚：** 主体采用 Apache-2.0 许可证；官方 FAQ 明确承诺「UTM 过去、现在和将来都完全免费开源」，Mac App Store 版本与 GitHub 版本功能完全相同。
2. **图形界面省心：** 新建虚拟机靠向导点选，Windows 11、Linux、macOS 都有专门引导；Windows 客户机工具自动下载并挂载，装完网络、剪贴板、共享目录等驱动一并就位，不用手写 QEMU 参数。
3. **两种后端互补：** Apple 芯片上要速度就用 Apple 虚拟化跑 ARM64 系统；要兼容老系统、跑 x86 软件就用 QEMU 模拟，30 多种处理器覆盖从 DOS 到 Windows 11。
4. **持续更新：** 累计发布 136 个版本，v5.0 一次性带来 DirectX 11/12 加速、Vulkan 1.3、快照标签页、iOS 26 磁盘工具与脚本增强；2026-11-18 还更新了 v5.0.9-2 安装包。
5. **Apple 平台覆盖完整：** Mac、iPhone、iPad、Vision Pro 都有对应产品线，移动端提供免越狱的 UTM SE 和免费的 UTM Remote。
6. **文档扎实：** Windows 11 安装指南连 ISO 获取、核心数、ping 不通、Secure Boot 报错都逐条写了排查步骤；Linux 部分直接给出各发行版安装客户机代理的命令。

![两种后端的取舍：Apple 虚拟化跑得快、支持 macOS 客户机；QEMU 兼容面广、能跑老系统](/GitBoy/images/utm-apple-devices-virtual-machine-review/07-two-backends.jpg)

**注意事项**

1. **系统版本门槛：** v5.0 起最低要求 macOS 12 与 iOS 15，官方建议更老的系统继续使用 v4.7.x（macOS 11 与 iOS 14 最后支持到 v4.7.5，iOS 11–13 最后支持到 v3.2.4）。
2. **部分功能有系统版本前置条件：** 快照需要 QEMU 后端配 macOS 或 iOS 26+，或 Apple 后端配 macOS 27+；Apple 后端的 USB 直通、一次性模式同样要 macOS 27+；macOS 客户机的剪贴板共享要求双方都在 macOS 15+；安装 macOS 客户机需要 Apple 芯片 Mac 且宿主机为 macOS 12+。
3. **Windows 需要自己的授权：** 官方指南写明，无论通过 CrystalFetch 还是微软官网获取 ISO，运行 Windows 都必须持有有效的微软许可证；UTM 本身不附带 Windows 授权。
4. **性能取决于架构与后端：** ARM64 系统在 Apple 虚拟化后端上接近原生速度；x86 系统在 Apple 芯片上属于指令模拟，官方默认只给 1 个核心，强制多核可能不稳定；Windows 11 的 DirectX 驱动仍标为实验性，官方说明游戏兼容性有限、可能引起客户机不稳定，建议全新安装后再启用。
5. **Mac App Store 版为付费，但可免费获取：** GitHub Releases 提供免费安装包（v5.0.9-2 的 UTM.dmg 约 305 MB）；Mac App Store 版截至 2026-12-21 显示中国区 ￥68、美国区 $9.99，官方说明其功能与免费版完全一致，优势只是自动更新并支持开发。
6. **移动端两条路线差异大：** UTM SE 免费但只能解释执行、速度慢，且不支持 USB 共享；完整版 UTM for iOS 需要侧载并依赖 JIT，不同 iOS 版本与设备支持程度不同，升级系统前先看官方兼容说明。
7. **升级前先关虚拟机：** v5.0 发布说明提醒，挂起状态的虚拟机升级后可能无法正确恢复，建议更新前先关闭所有虚拟机。
8. **许可证与再分发：** 主体为 Apache-2.0，但项目包含多种 (L)GPL 组件，gstreamer 插件为静态链接，部分代码来自 QEMU；个人使用没问题，二次分发或商用集成前需按 README 提示评估这些组件的许可义务。

![三种获取方式：GitHub 免费下载、Mac App Store 付费支持开发、iPhone 与 iPad 上的免费 UTM SE](/GitBoy/images/utm-apple-devices-virtual-machine-review/08-pricing.jpg)

## 四、安装方式

### macOS：GitHub 免费版或 Mac App Store

最直接的方式是从 GitHub Releases 下载最新稳定版 `UTM.dmg`：打开 DMG，把 UTM 图标拖进 Applications 文件夹即可；更新时直接替换旧版本，已有虚拟机会保留。官方也提供 TestFlight 测试通道。也可以在 Mac App Store 搜索 UTM 购买安装，功能与免费版相同，额外得到自动更新。

安装好后如果要使用命令行工具，官方文档建议给 `utmctl` 建软链接：

```bash
sudo ln -sf /Applications/UTM.app/Contents/MacOS/utmctl /usr/local/bin/utmctl
utmctl list
```

常用命令示例（取自官网与文档，官方完整参考见 docs.getutm.app/scripting/reference/）：

```bash
# 列出所有虚拟机
utmctl list

# 启动 / 挂起 / 停止
utmctl start "Windows 11"
utmctl suspend "Windows 11"
utmctl stop "Debian 12"

# 以一次性模式启动
utmctl start "Debian 12" --disposable

# 查看虚拟机 IP
utmctl ip-address "Debian 12"

# 快照管理
utmctl snapshot create "Debian 12" --name "Before update"
utmctl snapshot list "Debian 12" --json
utmctl snapshot restore "Debian 12" --snapshot "Before update"
```

### 准备 Windows 11 安装镜像

在 Mac App Store 或 GitHub 获取 CrystalFetch，用它下载最新的 Windows 11 安装 ISO；也可以在微软官网手动下载对应架构的 ISO（Apple 芯片选 arm64，Intel 芯片选 amd64）。虚拟机创建步骤按上文向导操作即可；安装中如果鼠标没被虚拟机捕获，点工具栏的鼠标捕获按钮，按 Control+Option 退出捕获。

### Linux 与 macOS 客户机

- **Linux：** 新建向导里直接选对应发行版，按默认配置分配内存、核心与磁盘；启动后在客户机内安装 `spice-vdagent` 与 `qemu-guest-agent`（Debian/Ubuntu 用 `sudo apt install`，Fedora 用 `sudo yum install`，Arch 用 `sudo pacman -S`）。
- **macOS：** 仅限 Apple 芯片 Mac，宿主机需 macOS 12 及以上。向导里选 Virtualization → macOS 12+，UTM 会自动下载兼容的 IPSW；共享目录需双方均为 macOS 13+，剪贴板共享需双方均为 macOS 15+ 并安装客户机工具。

### iPhone 与 iPad

- **UTM SE：** 直接在 App Store 搜索「UTM SE: Retro PC emulator」免费安装，适合 DOS、Alpine Linux 等老系统与精简系统。
- **完整版 UTM：** 在 iPhone 或 iPad 上安装 AltStore（添加源 `https://alt.getutm.app`）或 SideStore 后侧载安装；支持 TrollStore 的设备可下载 `UTM.HV.ipa`。具体签名与 JIT 配置见官方文档 docs.getutm.app/installation/ios/。
- **UTM Remote：** 在 App Store 免费下载，用于从 iPhone、iPad 连接 Mac 上的 UTM 虚拟机，需先在 Mac 端完成 UTM Server 配置。

### 越狱 iOS 安装包与安装包校验

v5.0.9-2 的发布资产里还有 `UTM.deb`（约 149 MB）。按发布说明的安装包对照表，它是给越狱 iOS 设备用的版本，通过 Cydia、dpkg 或 Sileo 安装；Mac 用户不需要下载，别把它当成 Linux 安装包。

发布说明同时写明，macOS 的 `UTM.dmg` 经过 Apple 公证，可以用两条命令验证：

```bash
xcrun stapler validate UTM.dmg
spctl -a -vv /Applications/UTM.app
```

第二条命令输出里的签名方应为 `Turing Software, LLC (WDNLXAD4W8)`。

## 五、综合评价

UTM 把 QEMU 这套强大的模拟与虚拟化引擎包装成了真正能日常使用的 Mac 应用：新建虚拟机是点选向导，装 Windows 11 有完整引导，客户机工具自动挂载，界面里能管快照、共享目录、USB 和分辨率；底层又保留 QEMU 的全部灵活性，Apple 芯片上想要接近原生速度就切 Apple 虚拟化后端，想跑 x86 软件或老系统就切 QEMU 后端。免费、开源、Apache-2.0 许可，Mac App Store 版只是换一种支持开发的方式，不锁功能。

对于需要偶尔用 Windows、想学 Linux、或者想给测试软件准备干净环境的普通用户，UTM 是当前 Apple 平台上最值得先装一个试试的开源虚拟机方案；iPhone 与 iPad 上免费免越狱的 UTM SE 和 UTM Remote，把虚拟机延伸到了手机和平板。

**一句话评价：** 一款免费开源、图形界面友好、后端选择灵活的 Apple 平台虚拟机管理器，普通人装 Windows 11 或 Linux 虚拟机不用再跟命令行搏斗。

---

*资料来源：*

- [UTM GitHub 仓库](https://github.com/utmapp/UTM)
- [UTM 官方网站](https://getutm.app/)
- [UTM 官方文档](https://docs.getutm.app/)
- [UTM v5.0 更新说明](https://docs.getutm.app/updates/v5.0/)
- [GitHub Releases 发布记录](https://github.com/utmapp/UTM/releases)
- [UTM LICENSE（Apache-2.0）](https://github.com/utmapp/UTM/blob/main/LICENSE)
