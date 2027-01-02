---
title: "重装系统不用求人：这个不到 2MB 的免费开源小工具，把 U 盘变成系统安装盘"
description: "Rufus 是免费开源的 Windows 启动盘制作工具：支持 Windows 与 Linux 镜像，提供 Win11 安装定制选项，单文件约 2MB、免安装。本文整理其功能、适用场景、使用前提与安装方法。"
pubDate: 2027-01-02T08:26:49+08:00
tags: [开源软件, 工具, 效率工具]
---

![Rufus 中文主界面：选择镜像、分区类型与目标系统](/GitBoy/images/rufus-bootable-usb-review/01-main-window.jpg)

电脑蓝屏开不了机，或者越用越卡想重装一次系统，很多人的第一反应是找人帮忙。真要自己动手，第一步就卡住：得先有一张能引导开机的 U 盘安装盘。可手头能用的电脑未必装了顺手的工具，网上找到的系统镜像来源又不明，做出来的盘还可能带着不想要的东西。

**Rufus** 是一款免费开源的 Windows 启动盘制作与格式化工具。它把一张 ISO 镜像或磁盘镜像写进 U 盘，做成可以用主板 BIOS 或 UEFI 引导的安装盘；同时内置磁盘格式化、镜像校验、坏块检查，以及针对 Windows 11 安装过程的一组定制选项。程序用 C 语言编写，只有一个约 2MB 的可执行文件，下载后即开即用，不需要安装。

> 本文依据 Rufus 官方网站（rufus.ie 中文页）、官方 GitHub 仓库 README、ChangeLog.txt 与 Releases 发布说明整理，版本信息截至 2027-01-02（最新版 v4.16，2026-11-17 发布）。文中功能描述均来自官方文档，未在 Windows 实机上逐项测试。官网截图拍摄于较早的 3.20 版，当前 4.16 版在界面和选项上已有更新（例如新增深色模式），实际界面请以软件为准。

## 一、核心功能

### 1. 把 ISO 镜像写成可引导的 U 盘

Rufus 最核心的用途，是把下载好的系统镜像变成启动盘。官方说明写明它支持从可引导的 ISO（Windows、Linux 等）和磁盘镜像（包括压缩镜像）创建启动盘，可生成 BIOS 或 UEFI 引导的驱动器，其中包括 UEFI 可引导的 NTFS（UEFI:NTFS）方案；也可以把 U 盘、闪存卡和虚拟驱动器格式化为 FAT、FAT32、NTFS、UDF、exFAT、ReFS、ext2、ext3 等文件系统，或用 FreeDOS、MS-DOS 制作 DOS 启动盘。

官网列出了一批已知支持的 ISO，既包括 Windows 各版本，也包括 Ubuntu、Debian、Fedora、Linux Mint、Manjaro、Kali Linux、GParted、Clonezilla、Hiren's Boot CD、TrueNAS CORE、UEFI Shell 等工具盘。界面上选择镜像后，软件会给出分区类型（GPT/MBR）、目标系统类型（UEFI（非 CSM）/BIOS）和文件系统的默认组合：官网第一张中文截图里，Windows 11 镜像对应的是 GPT、UEFI（非 CSM）、NTFS，下方还能勾选“检查设备坏块”。

### 2. Windows 11 安装定制：老电脑与本地账户

对普通用户来说，Rufus 最受关注的是 Windows 11 安装定制选项（官方称 Windows User Experience）。Rufus 3.16 在 2021 年 10 月加入 Windows 11“扩展”安装支持，可关闭 TPM 与 Secure Boot 要求；3.19 把这些选项集中到一个 Windows 11 定制对话框里：移除 4GB 以上内存、Secure Boot 与 TPM 2.0 的检查，移除联网微软账户要求（更新日志特别注明，创建本地账户时需要临时断开网络），跳过全部隐私收集问题。此后的版本继续补充：3.20 让 Windows 10 也能使用相关选项、记住上一次的选择；3.21 允许自定义本地账户名；3.22 增加禁用 BitLocker 设备加密的开关。

2026 年的 4.14 版又加了一批新选项：一个“Quality of Life”开关，用于关闭 Teams、Outlook、Copilot 等微软预装或推广项；一个静默安装选项，不弹提示，直接把 Windows 安装到检测到的第一块磁盘；以及把 SkuSiPolicy.p7b 复制到 ESP 分区的选项，并为所有对话框选项补上悬浮提示。4.15 和 4.16 又修补了静默安装的边界情况，例如 4.15 修复静默安装在多数情况下卡在 75% 的问题，4.16 修复依赖不满足时静默选项仍被应用的问题。

![Windows User Experience 对话框：移除硬件要求、跳过联网账户与隐私问题](/GitBoy/images/rufus-bootable-usb-review/02-windows-user-experience.jpg)

### 3. 校验与检测：镜像是真的，U 盘不是扩容的

做启动盘最怕两件事：镜像下坏了，或者 U 盘是虚标容量的劣质盘。Rufus 内置 MD5、SHA-1、SHA-256 校验和计算（SHA-512 为 3.12 版加入的可选项），做完盘可以直接对照官网给出的校验值；它还提供设备坏块检查，并在检查过程中识别“假 U 盘”（fake flash drive）；写入完成后可以做运行时 UEFI 介质校验，4.16 修复了 CA 2023 更新文件未纳入校验、规避 AMI 主板 NTFS 驱动问题等。

此外，官网写明 Rufus 程序带有数字签名，签名者应为“Akeo Consulting”（v1.3.0 或更高版本），下载后可以先确认签名再运行。

![校验和窗口：一次列出镜像的 MD5、SHA-1、SHA-256](/GitBoy/images/rufus-bootable-usb-review/03-checksum.jpg)

### 4. 镜像下载、Windows To Go 与持久分区

除了写盘，Rufus 还覆盖了启动盘周边的几件事：

- **下载官方镜像：** 可在软件内下载微软官方 Windows 8、Windows 10、Windows 11 零售 ISO，以及 UEFI Shell 的 ISO。官网截图展示了按版本、发行批次、版本类型、语言和架构选择的下载对话框（截图拍摄时列出的是 Windows 11 22H2，当前可选列表以软件内为准）。
- **保存现有驱动器：** 可以把一块现有驱动器保存为 VHD、VHDX、FFU 镜像（README 写明），4.10 起还支持保存为 ISO（仅 UDF）。
- **Windows To Go：** 把 Windows 装进移动硬盘或 U 盘随身携带；3.12 起支持直接提供 install.wim/install.esd。
- **Linux 持久分区：** 用 Ubuntu、Debian 等 Live 镜像做启动盘时，可以划出一块持久分区保存修改和文件，官网截图里就是一张 Ubuntu 22.04 启动盘分配 4GB 持久分区的界面。

![下载官方 ISO 的对话框：可选版本、发行批次、版本类型、语言与架构](/GitBoy/images/rufus-bootable-usb-review/04-iso-download.jpg)

![Linux 启动盘的持久分区滑杆：给 Live U 盘留出可保存数据的空间](/GitBoy/images/rufus-bootable-usb-review/05-persistent-partition.jpg)

### 5. 小体积、多语言与长期更新

Rufus 的第一个公开版本 1.0.3 发布于 2011 年 12 月，仓库建得更早（2011-11-19）。截至 2027-01-02 核对，GitHub 仓库有 38,922 星、3,253 个分支，11 个未关闭 issue 与 5 个未合并 PR；GitHub Releases 共 91 个版本，各版本资产累计下载约 2.81 亿次，其中标准版 exe 约 1.75 亿次。2026 年内发布了 4.12 至 4.16 共 5 个版本。近两年的更新包括：4.8（2025 年 6 月）改用 wimlib 处理 WIM 镜像以加快分析，4.10（2025 年 9 月）加入深色模式与 CA 2023 介质支持（需 Windows 11 25H2 镜像），4.11（2025 年 10 月）增加明暗模式切换，4.15 为 UEFI:NTFS 增加 RISC-V 64 支持，4.16 则集中修复与安全更新（更新内嵌 GRUB 到 2.16、正确报告 USB 3.2/4.0 设备等）。

界面语言方面，官方说明原生支持 38 种语言，官网下载页列出的列表里包含简体中文、正體中文、日语、韩语等。最新 4.16 版的四个文件分别是：标准版 x64 约 1.9MB、便携版 x64 约 1.9MB、标准版 x86 约 1.8MB、标准版 ARM64 约 5.2MB，系统要求为 Windows 8 或更高版本。

## 二、适合哪些使用场景？

- **电脑开不了机、蓝屏或想重装系统：** 用另一台 Windows 电脑做一张安装盘，插上就能进安装界面。
- **老电脑想装 Windows 11：** 被提示 TPM 2.0、Secure Boot 不满足时，可在定制对话框里去除这些安装检查。
- **新装机或给新硬盘装系统：** 用微软官方零售 ISO 直接制作 U 盘启动盘。
- **想体验 Linux：** 制作 Ubuntu、Debian、Fedora 等发行版的启动盘，并划出持久分区保留设置与文件。
- **排查来路不明的 U 盘：** 用坏块检查和假 U 盘识别确认设备真实容量。
- **备份或迁移现有系统盘：** 把驱动器保存为 VHD、VHDX、FFU 或 ISO 镜像，或制作 Windows To Go 移动系统。
- **帮亲友维护电脑：** 单文件免安装，放进自己的工具 U 盘里随取随用。

## 三、优点与注意事项

**优点**

1. 免费开源，采用 GNU 通用公共许可证第三版或更高版本（GPLv3+），源代码、更新日志与发行记录都公开在 GitHub 上。
2. 体积小、免安装：x64 标准版不到 2MB，单文件即可运行；官方提供标准版、便携版、x86 与 ARM64 四种构建。
3. 功能链条完整：从写 ISO、格式化、校验和、坏块检查，到 Windows 11 安装定制、Windows To Go、Linux 持久分区，常见需求一站覆盖。
4. 更新节奏稳定：2011 年至今持续维护，91 个 GitHub 发行版；2025 年加入深色模式，2026 年连续更新到 4.16。
5. 对中文用户友好：原生支持简体中文界面，官网也有完整的中文页面与中文下载表。
6. 程序带数字签名（Akeo Consulting），并提供校验工具，下载与使用都有可核对的安全信息。

**需要留意的使用前提**

1. 仅支持 Windows：官方要求 Windows 8 或更高版本；3.22 是最后支持 Windows 7 的版本，4.0 起新版本只要求 Windows 8+ 并默认提供 64 位程序。macOS 与 Linux 没有原生版本，4.8 更新日志也写明在 Mac 的 Parallels 虚拟机里运行 Rufus 不受支持。
2. 写入操作会格式化所选设备：开始前要备份 U 盘里的数据，并仔细核对设备名和盘符。
3. 制作 Windows 11 安装盘需要容量足够的 U 盘：镜像本身有数 GB，具体以镜像大小为准。
4. 去除 TPM、Secure Boot 检查等选项改变的是安装阶段的检查条件，不代表电脑硬件本身满足微软对 Windows 11 的要求。
5. 程序内下载官方 ISO 依赖网络和微软下载通道；下载界面里的可选版本、语言会随时间变化，以软件内实际列表为准。
6. 深色模式的明暗切换等少量功能属于快捷键附带的附加项，界面说明以实际版本为准。

## 四、安装方式

### 1. 下载即用（推荐）

打开 Rufus 官方网站 rufus.ie 的中文页面，在下载表里按系统选择：

- Windows x64 标准版：`rufus-4.16.exe`，约 1.9MB
- Windows x64 便携版：`rufus-4.16p.exe`，约 1.9MB
- Windows x86 标准版：`rufus-4.16_x86.exe`，约 1.8MB
- Windows ARM64 标准版：`rufus-4.16_arm64.exe`，约 5.2MB

软件无需安装，下载后双击运行即可。想在运行前核对文件，可以在 PowerShell 里查看数字签名：

```powershell
Get-AuthenticodeSignature .\rufus-4.16.exe | Format-List Status, SignerCertificate
```

也可以先算一遍哈希，再与可信渠道核对：

```powershell
certutil -hashfile rufus-4.16.exe SHA256
```

### 2. 制作一张 Windows 安装盘

1. 备份 U 盘数据后插入电脑，在“设备”下拉框确认选中的是这块 U 盘。
2. 点击“选择”，载入下载好的 ISO 镜像；确认分区类型为 GPT、目标系统为 UEFI（非 CSM），文件系统为 NTFS。
3. 如果装的是 Windows 11 且需要定制，在随后弹出的 Windows User Experience 对话框里勾选需要的选项。
4. 点击“开始”，按提示确认格式化，等待进度条走完即可。

### 3. 给 Linux 启动盘加持久分区

选择 Ubuntu、Debian 等支持持久分区的 Linux 镜像后，界面会出现“持久分区大小”滑块与数值框，按需分配容量（官网截图示例为 4GB），其余步骤与制作普通启动盘一致。

### 4. 从源代码构建

需要 Visual Studio 2026 或 MinGW 环境。按官方说明克隆仓库后，用 Visual Studio 打开 `rufus.sln`，或在 MinGW 环境下执行 `configure` 与 `make`：

```bash
git clone https://github.com/pbatard/rufus
```

官网同时提供 v4.16 的源码压缩包（约 7.5MB）。

## 五、综合评价

Rufus 解决的是一个非常具体的问题：手头只有一台还能用的电脑和一块 U 盘，怎么把系统装回去。它把这个过程压缩成“选镜像、点开始”两步，又把校验和、坏块检查、假盘检测这些容易被忽略的环节做进同一个窗口里，对不熟悉命令行的普通人来说门槛很低。

更实用的是 Windows 11 安装定制：老电脑的 TPM 与 Secure Boot 检查、强制联网账户、预装的推广项，都能在制作启动盘时一次性处理，省掉装完系统后再翻教程改注册表的麻烦。不到 2MB 的体积、免安装和 38 种语言，也让它很适合放进维护工具盘里长期常备。

如果你用的是 Windows 电脑，迟早会碰到重装系统、帮人装系统或者装 Linux 双系统的场景，Rufus 是值得提前准备的一个小工具。

**一句话评价：** 一款免费开源、不到 2MB 的 Windows 启动盘工具，把做系统盘和 Windows 11 安装定制合进一个窗口，省事、可核对，适合每个 Windows 用户常备。

---

*资料来源：*

- [Rufus 官方网站（中文）](https://rufus.ie/zh/)
- [Rufus 官方 GitHub 仓库](https://github.com/pbatard/rufus)
- [Rufus 官方 Releases 发行版页面](https://github.com/pbatard/rufus/releases)
- [Rufus 官方更新日志 ChangeLog.txt](https://github.com/pbatard/rufus/blob/master/ChangeLog.txt)
- [Rufus 许可证文件 LICENSE.txt（GPLv3）](https://github.com/pbatard/rufus/blob/master/LICENSE.txt)
