---
title: "一加平板 2 Pro 装上原生 macOS：触控、手写笔、键盘触控板全打通，还能三系统共存"
description: "开源项目 onepluspad-2pro-macos 让一加平板 2 Pro（骁龙 8 至尊版）原生运行 macOS 27.3：XNU 内核直接驱动硬件，触控、压感手写笔、磁吸键盘与触控板全部可用，可与 Android、Ubuntu 共存，v0.14.0 起在平板上就能完成安装。"
pubDate: 2026-12-21T22:47:46+08:00
tags: [开源软件, 效率工具, macOS, 工具]
---

![一加平板 2 Pro 原生运行 macOS 27.3：系统「关于本机」识别为 OnePlus Pad 2 Pro，备忘录与桌面同屏](/GitBoy/images/onepluspad-2pro-native-macos-review/01-about.jpg)

想在平板上干桌面级的活，过去只有两条路：买一台带键盘的 iPad，但 iPadOS 装不了 macOS 应用；或者背一台轻薄本，又少了触控和手写笔。最近有人把安卓平板直接装进了 macOS——不是虚拟机，也不是远程桌面，而是让苹果的 XNU 内核直接驱动这台平板的硬件，触控、笔、键盘盖和触控板都换成了系统原生的交互方式。

**一加平板 2 Pro 原生 macOS** 是开发者 yzddmr6 开源的硬件移植项目（沿用平板代号 erhai），目标是在一加平板 2 Pro（骁龙 8 至尊版）上原生运行 macOS 27.3，并支持 Android、Ubuntu 与 macOS 装在同一台设备上。截至 2026-12-21，GitHub 仓库 `yzddmr6/onepluspad-2pro-macos` 有 1,620 个 star、197 个 fork、24 位贡献者（含匿名账号），仓库创建于 2026-11-29，从首版 v0.1.0（11-30）到 v0.14.0（12-20）的 20 天里发布了 35 个版本，最新版为 v0.14.0 预览版。

> 本文依据项目仓库的 README、安装文档、常见问题、架构说明、CHANGELOG、v0.14.0 发布说明以及作者公众号文章（2026-12-21 读取）整理，属于资料型使用评价，未在实机安装测试；功能、版本与容量以官方文档为准。实拍图取自作者公众号文章，示意图据官方文档自绘。

## 一、核心功能

### 1. 原生运行：XNU 内核直接驱动硬件

这个项目没有走虚拟化路线，而是让 XNU 内核直接跑在平板的 EL1 上。原厂引导程序 XBL、ABL 不做修改，原厂的 Gunyah 虚拟化层继续留在 EL2；因为 Gunyah 下的 CPU 在 EL1 不提供 16 KiB 页，项目从 Apple 公开的 XNU 源码自行编译了 4 KiB 页的 arm64e 内核，补丁放在 `kernel/patches/` 目录。APFS、AMFI、沙盒、输入与 USB 等闭源 Apple 内核扩展保留原样，项目再把自己的驱动链接进去，由板级 UEFI、UniXNU 启动菜单和 DarwinLoader 补齐 iBoot 原本负责的设备树、内存表与信任缓存。

这套做法换来的是完整可用的系统：八核 CPU 全部启用，16 GB 内存机型可用约 14.8 GiB；系统装在内部存储的 `macos` 分区，重启后数据保留。系统版本为 macOS 27.3（26C62），可以运行 arm64 应用，包括只有 ad-hoc 签名的应用；Apple 账户、App Store 和基础 iCloud 服务（推送、日历、查找、iCloud 云盘）都能用。官方 README 对性能的描述是「与同机 Linux 相当」，并把骁龙 8 至尊版的 CPU 性能放在「Apple M2 与 M3 之间」——这是项目方的口径，这里如实引用。

### 2. 触控、手写笔、磁吸键盘与触控板

这块 13.2 英寸 3.4K 触控屏点亮之后，操作方式接近一台带触控的 Mac：原生多点触控支持手指直接操作、惯性滚动、双指缩放与多指手势；取下键盘盖且没有外接键盘时，系统会自动弹出屏幕键盘，锁屏和登录窗口也能用；亮度调节、原生自动亮度和四个方向的自动旋转都已接通。主动笔支持书写、压感与倾斜，吸附在平板上就能充电。

磁吸键盘盖按 Mac 的键位排列：空格两侧是 Command，外侧是 Option，放大镜键当 fn，支持媒体键和 Caps Lock 指示灯。因为 Option 在外侧，常用的复制粘贴是左 Alt+C 和左 Alt+V，常见问题里专门写了怎么互换两侧的 Command 与 Option。键盘盖上的触控板被识别为原生触控板，轻点、拖移、辅助点按、惯性滚动、缩放、三指或四指切换桌面、打开调度中心都能用，也能在「系统设置 → 触控板」里调整。

![装上磁吸键盘盖后的原生 macOS 锁屏界面](/GitBoy/images/onepluspad-2pro-native-macos-review/02-lock.jpg)

![键盘盖加桌面多窗口：Finder、日历与活动监视器同屏运行](/GitBoy/images/onepluspad-2pro-native-macos-review/03-multiwindow.jpg)

### 3. 图形、影音与外设

图形走 Mesa 的 Turnip 驱动，经 Metal 转译层落到 Adreno 830 上，提供硬件加速、120 Hz 刷新率、硬件光标和五档 HiDPI 缩放；视频方面，H.264、HEVC（8 位与 10 位）、VP9、AV1 支持最高 4K 硬件解码，H.264 与 HEVC 支持硬件编码，都通过 VideoToolbox 提供给系统与应用。音频是六扬声器播放、双麦克风 48 kHz 双声道录音；Wi‑Fi 支持 5 GHz 下的开放、WPA2、WPA3 与企业（802.1X）网络，蓝牙支持经典蓝牙与低功耗蓝牙，可配对键盘、鼠标和耳机。

外围设备也照顾到了：USB‑C 支持外接键盘、鼠标、U 盘与带独立供电的扩展坞；AirDrop 可以和附近的 Mac、iPhone 双向收发文件，使用时需要在平板上退出 Apple 账户，以「所有人」模式经 6 位配对码连接。电源部分，80 W 及以上的原装 SUPERVOOC 充电器最高可达 80 W，支持 PPS 的 USB PD 充电器经两颗电荷泵直充，系统设置里的低电量模式会把 CPU 两簇限到约 2.4 GHz、GPU 限到 342 MHz，过热时也会自动降频。

![在平板上用 Safari 运行图形动画测试，画面由 Adreno 830 硬件加速渲染](/GitBoy/images/onepluspad-2pro-native-macos-review/04-safari.jpg)

### 4. 三系统共存与触控启动菜单

同一块存储上可以只装 macOS，也可以保留原厂 Android、为 Ubuntu 预留分区：安装器提供仅 macOS、Android + macOS、Ubuntu + macOS、Android + Ubuntu + macOS 四种布局。开机时，UniXNU 中英双语启动菜单支持触控和按键（音量键移动、电源键确认），倒计时 5 秒后进入默认系统；在 macOS 或 Ubuntu 里执行 `sudo boot-switch next linux`（换成 `macos`、`android` 或 `menu`），就会在 PMIC 里记下一次性的启动请求并重启，不需要改写 `boot_a`。

macOS 里的状态栏也被做成了图标化的顶栏：展开面板能看到 CPU、内存、充电协议与功率以及硬件参数，还能一键重启到 Ubuntu、Android 或 Fastboot，并检查更新。含 Ubuntu 的布局只负责建好分区，Ubuntu 本身由作者的另一个项目 onepluspad-2pro-mainline 安装。

### 5. 安装与安全设计：电脑一条命令，剩下平板自己做

v0.14.0 最大的变化是把安装搬到了平板上。电脑不再需要是 Linux，也不用装 KVM、Docker 或本地构建：Windows、macOS、Linux 上装好 Google 的 platform-tools，用数据线连上平板，运行一条 `fastboot boot installer.img`，安装环境就临时载入平板内存。之后在平板的触控界面上选布局、语言与地区，连接 Wi‑Fi，按住确认 2 秒，平板自己从 Apple 服务器下载约 13 GiB 的系统文件、核对本版预构建包、在 `macos` 分区上就地组装系统盘并写盘。

安装器的设计围绕「任何一步都可能中断」展开：确认之前磁盘只读，不写任何数据；开始后分区表和 A 槽的启动分区会先备份到 ESP，用于一键恢复 Android；`boot_a` 在最后一步才写入并读回核对；中途断电或复位，再运行一次同一条命令就能从断点续跑，已下载并校验过的文件直接沿用。系统还带启动守卫：连续两次起不来会先换回上一版的启动文件，仍然失败就停在启动菜单，默认选中「安装与更新」，空闲 15 秒后自动进入安装环境。

![从一条 fastboot 命令到 macOS 桌面的完整链路：电脑只运行一次安装环境，之后由平板上的启动链接管](/GitBoy/images/onepluspad-2pro-native-macos-review/05-boot-chain.jpg)

## 二、适合哪些使用场景？

- **手头有一加平板 2 Pro 的极客和开发者：** 用一条命令把闲置平板变成能跑桌面应用的设备，还能保留 Android 或 Ubuntu 随时切回去。
- **想要触屏 macOS 加手写笔的人：** 写笔记、批注文档、画画用触控和压感笔，回到键盘盖就是带触控板的桌面模式。
- **移动办公与写作：** 键盘盖、原生触控板手势、简体中文界面与简体拼音输入都已就绪，安装常用的 arm64 应用即可处理文档、邮件和网页。
- **开发者：** arm64 命令行工具与图形应用可直接运行，配合 ssh 之类的终端工作流；内核补丁、驱动、构建工具链全部开源，可以自己从源码构建。
- **想一台设备兼顾三套系统的人：** Android 看视频、用原生 App，Ubuntu 做 Linux 开发，macOS 跑桌面生态，开机菜单或 `boot-switch` 切换。
- **关注 ARM 移植的爱好者：** 从 Stage 0、板级 UEFI、设备树到驱动和系统盘组装，仓库文档把每一步都写清楚了，是少见的学习样本。

## 三、优点与注意事项

**优点**

1. **真正的原生运行：** 没有虚拟化层，八核全开、Adreno 830 硬件加速，官方文档写明性能与同机 Linux 相当，还保留了 120 Hz 与五档 HiDPI。
2. **交互做得完整：** 触控、压感手写笔、手写笔吸附充电、磁吸键盘、原生触控板多指手势、屏幕键盘自动弹出，都是按系统原生方式接入的，而不是外挂一层映射。
3. **三系统共存：** Android、Ubuntu、macOS 可以装在同一台设备上，触控启动菜单和状态栏都能切换，兼顾了娱乐、开发与桌面生态。
4. **安装门槛大幅下降：** v0.14.0 起电脑只要一条 `fastboot boot`，其余在平板上点按完成；`installer.img` 约 96 MB，预构建包逐项校验 SHA-256，支持断点续跑和启动失败回退，还能一键恢复原厂 Android。
5. **开源彻底、可复现：** 内核补丁、驱动与工具链全部开放，外部依赖锁定版本与校验值，可在本地从源码完整构建；预构建包带源码版本标识，电脑路线会重新计算比对。20 天 35 个版本、1,154 次提交、24 位贡献者，文档覆盖安装、构建、架构、贡献指南，还提供了给 AI 编程助手用的安装契约文档。
6. **许可分层清楚：** 原创代码 BSD-2-Clause-Patent，XNU 补丁 APSL-2.0，取自 Linux 的代码 GPL-2.0-only，Mesa/Turnip 补丁 MIT，项目图片 CC-BY-4.0，以每个文件的 SPDX 标识为准。

![v0.14.0 支持状态总览：已支持、部分支持与暂未支持的功能清单](/GitBoy/images/onepluspad-2pro-native-macos-review/07-status.jpg)

**需要留意的使用前提**

1. **机型限定：** 仅支持一加平板 2 Pro（OPD2413，256 GB 或 512 GB，12 GB 或 16 GB 内存）；8 GB 内存版本不支持。刷了海外版 OxygenOS 的同一台平板（项目号 24976）也能装。OPPO Pad 4 Pro（OPD2409）与 OnePlus Pad 3（OPD2415）属社区适配，维护者没有实机验证，其他骁龙 8 至尊版设备不能直接装。
2. **解锁与数据：** Bootloader 必须已解锁，全新安装会清空平板上的 Android、Linux 和 macOS 全部用户数据，安装器只备份分区表和启动分区，需要自行提前备份；活动槽须为 A；开发与测试基于 ColorOS 16（在 ColorOS 15 上也装成过），装好后不要升级到 ColorOS 17，也不要接收 Android 系统更新。
3. **安装条件：** 需要一台任意系统的电脑、USB‑C 数据线、Google platform-tools，以及一个能上网的 Wi‑Fi（安装下载约 13 GiB）；电量不低于 30% 或接着充电器才会开始写盘；需要含 Ubuntu 的布局时，还要另外用作者的 Linux 项目装入 Ubuntu。
4. **固定系统版本的边界：** 系统是安装时按固定版本组装的，不支持系统在线更新、FileVault 磁盘加密、x86 应用，也不支持外接显示器画面输出；依赖 Apple 安全芯片的 iCloud 高级数据保护与 Apple 智能不可用，Safari 的 WebGPU 与 XProtect 暂不可用。
5. **Apple 文件与分发：** 仓库不包含也不分发 Apple 的系统文件，系统文件由平板在安装时从 Apple 服务器下载，使用时须遵守 Apple 的软件许可协议；组装出的系统盘含 Apple 文件与 GPL 代码，不可分发。仓库也随附了部分原厂固件，标注为 LicenseRef-OnePlus-C34-Stock，只记录来源、不授予额外权利，权利人可要求移除。
6. **预览版状态：** README 明确标注为预览版，部分功能仍在开发中：睡眠只能用电源键唤醒，定时唤醒与外接显示器列在后续计划里；相机方面前摄已是系统摄像头，后摄目前只能固定焦点拍照。默认账户 `erhai`、密码 `yzddmr6`，首次登录后应尽快在终端运行 `passwd` 修改。

## 四、安装方式

### 准备清单

- **平板：** 一加平板 2 Pro（OPD2413）256 GB 或 512 GB、12 GB 或 16 GB 内存，已解锁 Bootloader，活动槽为 A。
- **电脑：** Windows、macOS 或 Linux 均可，安装 Google Platform-Tools（提供 `fastboot`），配一根 USB‑C 数据线。
- **网络与供电：** 一个能上网的 Wi‑Fi（开放、WPA2 或 WPA3 个人网络，安装要下载约 13 GiB）；充电器全程接着，电量低于 30% 且没接充电器时安装器不会开始。
- **安装文件：** 从仓库最新 Release 下载 `installer.img`。

连接平板并进入 bootloader fastboot 后，先核对三项状态（`fastboot` 的输出打印在标准错误上）：

```sh
fastboot devices
fastboot -s SERIAL getvar is-userspace 2>&1
fastboot -s SERIAL getvar current-slot 2>&1
fastboot -s SERIAL getvar unlocked 2>&1
```

三项应分别为 `is-userspace: no`、`current-slot: a`、`unlocked: yes`。若显示 `is-userspace: yes`，说明平板在 fastbootd，先执行 `fastboot -s SERIAL reboot bootloader`。

### 第一步：启动安装环境

```sh
fastboot -s SERIAL boot installer.img
```

这条命令只把安装环境临时启动到内存里，不写入平板。几秒后平板显示触控安装界面，此时可以拔掉数据线，接上充电器。

### 第二步：在平板上完成安装

按屏幕提示依次操作：欢迎屏确认型号、内存、存储、电量和 Bootloader 状态；选择四种布局之一；选择语言与地区（简体中文 · 中国大陆、繁體中文 · 台灣、English · US、English · UK、日本語 · 日本、한국어 · 대한민국）；连接 Wi‑Fi；核对「将清空」与「保留」的内容后，按住「按住 2 秒开始」。安装过程中屏幕会显示下载速度、各步骤进度与剩余时间，完成后点「重启进入 macOS」即可。

![四种安装布局下 macOS 系统盘能分到的空间：512 GB 与 256 GB 机型对比](/GitBoy/images/onepluspad-2pro-native-macos-review/06-layouts.jpg)

安装器默认把 Android 的 `userdata` 缩到 16 GiB；含 Ubuntu 的布局把剩余空间在 Linux 与 macOS 之间对半分。此外还有 1 GiB 的 `macos_esp` 与 8 MiB 的 `macos_nvram` 两个分区。

### 第三步：首次启动、升级与恢复

首次启动会跳过设置助理，自动登录管理员账户 `erhai`（密码 `yzddmr6`），界面语言按安装时所选地区设置。可以在终端里运行 `sw_vers` 核对系统为 27.3（26C62），运行 `passwd` 修改默认密码。

启动菜单里多了一项「安装与更新」，不用电脑就能：

- **更新到新版本：** 保留 macOS 上的文件与设置，只换启动文件、内核和项目组件；新版本连续启动失败会自动换回上一版。
- **重装 macOS：** 保留 Android 与 Ubuntu 及其数据，清空 macOS 上的数据。
- **全新安装：** 重新选择布局，按布局清空。
- **恢复 Android：** 用 ESP 上的备份刷回原厂启动分区、还原分区表，回到原厂 Android 并抹掉 Android 数据，Bootloader 保持解锁。

从 0.13.x 升级的用户，因为当时从电脑安装、ESP 上没有系统扫描结果，需要用电脑上的 `tools/install update` 升级并保留数据，或在启动菜单选「重装 macOS」。需要换 macOS 版本且保留数据、或想自定义账户与分区大小时，走电脑路线：在 x86_64 Linux 上取本仓源码，用 `tools/build bundle --prebuilt auto` 构建，再运行 `tools/install update`；社区适配的机型构建时加 `--model opd2409` 或 `--model opd2415`。

## 五、综合评价

把 macOS 装进一台安卓平板，听起来像一次性的演示，但这个项目把它推进到了可以日常操作的程度：原生内核直接驱动硬件，触控、压感笔、磁吸键盘和触控板手势全部打通，还能与 Android、Ubuntu 三系统共存。v0.14.0 又把安装从「需要一台 x86_64 Linux 主机」简化成电脑上的一条 `fastboot boot` 命令，加上断点续跑、启动失败回退和一键恢复原厂 Android，愿意动手的人已经有了比较完整的尝试路径。

![项目 20 天 35 个版本的迭代节奏：从 v0.1.0 到 v0.14.0 的关键节点](/GitBoy/images/onepluspad-2pro-native-macos-review/08-timeline.jpg)

它的定位也很清楚：这是面向一加平板 2 Pro（及两块同主板社区适配机型）的预览版项目，不是开箱即用的消费级产品，安装前需要解锁 Bootloader、备份数据，还要接受固定 macOS 版本带来的一系列边界。但如果你手上正好有这台平板，又对「触屏 macOS」感兴趣，它已经把这条路线做出了完整可用的形态，安装、架构与常见问题文档也足以支撑一次动手尝试；即便没有设备，仓库里从 Stage 0 到 XNU 的启动链实现也值得翻一翻。

**一句话评价：** 让一加平板 2 Pro 原生跑起 macOS 的开源移植工程，触控、手写笔、键盘盖与三系统共存都已就位，v0.14.0 起安装只需一条命令加平板端点按，适合愿意动手的极客尝鲜。

---

*资料来源：*

- [项目官方 GitHub 仓库](https://github.com/yzddmr6/onepluspad-2pro-macos)
- [安装、升级与恢复文档](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/docs/INSTALL.md)
- [常见问题 FAQ](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/docs/FAQ.md)
- [架构说明](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/docs/ARCHITECTURE.md)
- [v0.14.0 发布说明](https://github.com/yzddmr6/onepluspad-2pro-macos/releases/tag/v0.14.0)
- [作者公众号文章《安卓平板移植 macOS：你的下一台 Mac，何必是 Mac？》](https://mp.weixin.qq.com/s/4pZE2k48yLtNTpnrZCMwJA)
