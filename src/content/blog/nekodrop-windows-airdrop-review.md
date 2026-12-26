---
title: "nekodrop：在 Windows 上原生收发 AirDrop，一个软件打通六种互传协议"
description: "Windows 开源 AirDrop 工具 nekodrop：用自带无线网卡原生收发 iPhone 隔空投送并保持 Wi-Fi 在线，还支持 OPPO、小米、Quick Share、华为分享与 LocalSend。"
pubDate: 2026-12-26T08:06:50+08:00
tags: [效率工具, 开源软件, 工具]
---

![nekodrop 主面板：雷达视图里显示附近的 iPhone，下方是拖放区与最近收到的文件](/GitBoy/images/nekodrop-windows-airdrop-review/01-main-panel.jpg)

用 Windows 电脑的人，几乎都遇到过同一幕：同事或家人用 iPhone 拍了照片、传了文件，隔空投送列表里却找不到这台电脑；为了把几张大图挪过来，只好先发到微信压一遍画质，或者绕道网盘。另一头，用安卓手机的人也有各自的互传协议，小米、OPPO、华为、Pixel 各认各的，电脑夹在中间，往往要装三四个工具。

**nekodrop** 是一款面向 Windows 10/11 的免费开源互传工具，用 Rust 写桌面前端与协议引擎，核心思路是接管笔记本内置的无线网卡，让 Windows 电脑像一台苹果设备一样出现在 iPhone、iPad 和 Mac 的隔空投送列表里；同时把 OPPO 互传、小米互传、Google Quick Share、华为分享与 LocalSend 做成按需开启的模块，还能在 AirDrop、OPPO 互传和 LocalSend 之间按规则自动中继。

> 本文依据 nekodrop 官方 GitHub 仓库的中文 README、使用指南、隐私说明、网卡兼容性文档以及 Releases 页整理，配图取自仓库 `docs/screenshots` 目录与自绘示意图，属于资料型评价，未在 Windows 机器上实机安装验证。功能状态与速度数据均引用官方文档口径，以官方仓库为准（核对时间：2026-12-26）。

## 一、核心功能

### 1. 原生 AirDrop：让 PC 出现在 iPhone 的隔空投送列表里

装好并开启接收后，iPhone 上点「分享 → 隔空投送」，就能在列表里看到这台 Windows 电脑，对端不需要安装任何 App。文件默认保存到「下载\nekodrop」，可以在设置里改路径并按文件类型自动归类；每次传输都能在系统通知里接受或拒绝，接收图片、视频或 B 站的 `b23.tv`、YouTube 链接时，通知会带预览、封面或标题。

官方文档写明，v3 原生 Rust AirDrop 引擎在 846 MB 文件上记录到 74.6 MB/s 的传输速度；仓库公布的社区测试记录包括 Intel AX201 双向约 53 MB/s、MediaTek MT7922 约 48 MB/s、Intel BE200 发送约 32 MB/s，属于各网卡在不同环境下的成绩，实际速度取决于网卡、路由器和苹果设备的配合。

### 2. 同一张网卡同时上网与收发 AirDrop

nekodrop 最有意思的设计是「联网方式」：它不要求关掉安全启动、不需要外接 USB 网卡，也不用开虚拟机，而是用纯用户态的无线电后端接管内置网卡，提供三种模式。

![nekodrop 的三种联网方式：并发接管、按需接管与关闭 AirDrop](/GitBoy/images/nekodrop-windows-airdrop-review/03-connection-modes.jpg)

- **同时联网和 AirDrop（并发模式）：** 一个虚拟 Wi-Fi 接口连路由器，另一个跑 AWDL 隔空投送，两张「卡」其实是同一块硬件。Windows 自带的 Wi-Fi 图标会消失，改在 nekodrop 的 Wi-Fi 面板里选网络、连隐藏网络，或打开校园网、酒店的网页认证页。
- **传文件时才开 AirDrop（按需模式）：** 平时由 Windows 原厂驱动满速上网，附近有 iPhone 打开隔空投送或你发送文件时才临时接管网卡，传完自动归还；传输期间该网卡会断网。
- **关闭 AirDrop：** 网卡交回 Windows 管理，只保留小米互传、LocalSend 等局域网协议。

并发模式支持 Intel 与 MediaTek 的多款网卡（如 MT7902、MT7925、MT7922、MT7920），并支持 WPA/WPA2 个人版、WPA2/WPA3 混合与隐藏网络；Realtek 系列、USB 网卡、MT7921 / MT7927 等则走按需模式。纯 WPA3 个人版（SAE）目前标注为实验性，企业级 802.1X 认证网络暂不支持，会自动改用按需模式。

### 3. 不止 AirDrop：六种互传协议与跨生态中继

AirDrop 之外的协议默认关闭，在「设置 → 互传与中继」或插件页里开启即可；关闭后对应引擎进程会停止并释放内存。

![nekodrop 支持的六种互传协议与跨生态中继示意](/GitBoy/images/nekodrop-windows-airdrop-review/05-protocols-relay.jpg)

- **OPPO 互传（实验性）：** 与同一 Wi-Fi 下的 OPPO、一加、真我手机通过蓝牙发现、双向收发。
- **小米互传（实验性）：** 支持扫码登录小米账号或「所有人（免登录）」模式，走原生 Lyra / mDNS 双向传输，官方称已用 Xiaomi 12S Ultra 与 17 Pro Max 实机验证。
- **Google Quick Share（实验性）：** 与 Pixel、三星等内置快速分享的安卓设备在同一局域网双向互传，手机端需设为「所有人」。
- **华为分享（实验性）：** 与华为、鸿蒙设备局域网互传，官方注明尚未在 Windows 上用华为设备实机验证。
- **LocalSend v2（实验性）：** 全平台兜底，对端需安装 LocalSend，走 mTLS 与 53317 端口。
- **跨生态规则中继：** 把电脑当本地桥接站，按设备配置单向或双向规则，只自动接收并转发规则内来源，目标离线时文件先留在电脑上；目前覆盖 AirDrop、OPPO 互传与 LocalSend，Quick Share 和华为分享暂不参与。

### 4. 顺手到像系统自带：右键、拖拽、粘贴与悬浮窗

日常发送文件的方式都尽量贴近 Windows 习惯：资源管理器一级右键「用 nekodrop 发送」，在 Windows「共享」面板里选 nekodrop，把文件、网页链接或浏览器里的图片拖进主面板、设备气泡或屏幕边缘的悬浮拖放窗，在主面板按 `Ctrl+V` 直接粘贴剪贴板里的文件、截图、网址或文字，或用默认 `Win+Shift+D` 的全局快捷键发送。设备列表提供雷达、列表、网格和仿访达视图，可以右键把同一设备的多个入口合并成「关联设备」卡片，每次发送时再选走哪条协议。

![nekodrop 设置页：接收文件夹、按文件类型分类、主题色、卡片圆角与字体](/GitBoy/images/nekodrop-windows-airdrop-review/02-settings.jpg)

### 5. 原生客户端、仅限联系人与插件体系

从 v3.3 起桌面前端换成 Rust + GPUI 原生界面，不再依赖 .NET 与 WebView2，支持 Mica、Mica Alt、Acrylic 等 Fluent 材质、深色与浅色即时切换、自定义主题与多语言；安装包从约 78 MB 缩到 20 MB 左右，首次安装时按本机网卡型号联网下载对应固件并校验 SHA-256。

iPhone 隔空投送默认只能发给「所有人（10 分钟）」，想长期免确认或启用「仅限联系人」，需要在「设置 → 账号」里登录 Apple ID（像 Mac 一样向 Apple 申请 AirDrop 证书，首次会下载约 160 MB 的 iCloud for Windows 组件但不安装 iCloud），或用开源工具从 Mac 导出证书再导入；面向使用 FIDO 实体安全密钥账户的用户，另有可选的 Apple ID Plus 模块。此外，新版本默认开启只读 MCP 助手，用于在客户端里排查「为什么手机看不到电脑」之类的问题；第三方插件运行在 Windows AppContainer 沙箱中，官方插件商店的目录带 ECDSA P-256 验签。

![nekodrop 的 Apple ID 与仅限联系人设置页（官方仓库截图，旧版界面样式）](/GitBoy/images/nekodrop-windows-airdrop-review/04-appleid-contacts.jpg)

## 二、适合哪些使用场景？

- **Windows 笔记本 + iPhone / iPad 双持：** 每天要把手机照片、视频、文档传到电脑，又不想经过微信压缩或网盘转存。
- **安卓与苹果设备混用的家庭或小团队：** 家里有小米、OPPO 或华为手机，也有人在用 iPhone、Mac，一台 Windows 电脑当公共中转站。
- **路由器 5 GHz 环境下想边上网边收文件：** 网卡在官方兼容列表内时，用并发模式不必为收一张图断开 Wi-Fi。
- **不想为了互传专门买个 Mac 或装安卓模拟器：** 只是需要一个能进隔空投送列表的 Windows 设备。
- **经常在手机和电脑之间倒素材的内容创作者：** 大文件直接走局域网，几条右键、拖拽或粘贴的入口就完成发送。

如果电脑的无线网卡不在兼容列表里，也不需要 AirDrop，只是想偶尔传个小文件，那么微信文件传输助手或 LocalSend 本身可能已经够用，不必折腾驱动接管。

## 三、优点与注意事项

**优点**

1. 免费开源（GPL-2.0），更新非常勤快：仓库 2026-11-17 创建，截至 2026-12-26 已有 5,362 星、69 位贡献者、23 个发行版，稳定版 v3.6.5 发布于 2026-12-24，预览版紧跟着迭代。
2. 思路务实：直接利用笔记本内置网卡，不关安全启动、不装虚拟机、不用另买 USB 网卡，并提供并发与按需两种联网模式。
3. 协议覆盖广：AirDrop 之外还有 OPPO、小米、Quick Share、华为分享、LocalSend 与跨生态中继，对安卓和苹果混用的家庭很实用。
4. 桌面体验贴近系统：资源管理器右键、共享面板、拖放悬浮窗、剪贴板粘贴、全局快捷键和富媒体通知都齐了，界面是 Rust + GPUI 原生渲染。
5. 文档与透明度扎实：中英等多语言 README，使用指南、网卡兼容性、隐私说明、架构与代码签名政策分文件写清楚；隐私说明列出所有联网行为，诊断数据不会自动上传。

**注意事项**

1. 系统前提是 Windows 10 2004+ / Windows 11 x64，且无线网卡在[官方兼容列表](https://github.com/zheznanohana/nekodrop/blob/main/docs/COMPATIBILITY.zh-CN.md)内；不同网卡的并发支持与速度差异较大。
2. 安装会接管无线网卡并安装 UMDF 寄存器代理驱动、TAP 虚拟网卡与后台服务，官方明确建议安装前先创建 Windows 系统还原点；出问题可从开始菜单运行「nekodrop - restore Windows Wi-Fi」立即交还原厂驱动。
3. 安装包目前使用 SignPath 测试证书签名，首次运行 SmartScreen 可能提示，需要手动选择「仍要运行」。
4. 部分搭载 Apple C 系列基带的设备被官方标注为兼容性不稳定，原因尚不明确；华为分享尚未在 Windows 上用华为设备实机验证，OPPO、小米、Quick Share 也仍属实验性模块。
5. 并发模式下 Windows 自带 Wi-Fi 图标会消失，需要改用 nekodrop 的 Wi-Fi 面板管理网络；企业级 802.1X 认证网络不支持并发，会自动回退按需模式。
6. 官方警告：只从 GitHub Releases 或官网 nekodrop.studiozhe.com 下载，搜索引擎里的 `neko-drop.com` 是分发木马包的仿冒站；Issue 区陌生人贴出的「排障命令」也不要复制运行。

## 四、安装方式

### 1. 确认系统与网卡

需要 Windows 10 2004 及以上或 Windows 11 x64、受支持的无线网卡，并把蓝牙打开。以管理员身份打开 PowerShell，可以先用下面的命令查看本机无线网卡型号，再对照官方兼容性文档：

```PowerShell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
Get-PnpDevice -Class Net | Select-Object FriendlyName, InstanceId
```

### 2. 下载安装包

从 [GitHub Releases](https://github.com/zheznanohana/nekodrop/releases) 或官网 nekodrop.studiozhe.com 下载 `nekodrop-<版本>-setup.exe`。稳定版 v3.6.5 的安装包约 22.9 MB。也可以用 PowerShell 直接取最新稳定版的下载地址：

```PowerShell
$r = Invoke-RestMethod "https://api.github.com/repos/zheznanohana/nekodrop/releases/latest"
$asset = $r.assets | Where-Object { $_.name -like "*-setup.exe" } | Select-Object -First 1
Invoke-WebRequest $asset.browser_download_url -OutFile $asset.name
```

### 3. 安装与首次配置

1. 创建 Windows 系统还原点后运行安装包。安装程序会把程序复制到 `C:\Program Files\nekodrop`，按网卡型号联网下载固件并校验 SHA-256，生成并信任本地驱动的签名证书后立刻删除私钥，创建名为 nekodrop 的虚拟网卡并启动后台服务。
2. 安装完成后托盘出现小猫图标，打开面板，确认左上角接收状态为「所有人」或「仅限联系人」。
3. 在 iPhone 上打开隔空投送（所有人 10 分钟，或登录 Apple ID 后仅限联系人），点分享 → 隔空投送，选择这台电脑即可。
4. 需要 OPPO 互传、小米互传、Quick Share、华为分享、LocalSend 或跨生态中继时，到「设置 → 互传与中继」按需开启。

### 4. 回退与卸载

出问题时优先从开始菜单运行「nekodrop - restore Windows Wi-Fi」，网卡会立即交还 Windows 原厂驱动。彻底卸载可在 Windows「设置 → 应用」里卸载 nekodrop，或以管理员身份运行安装目录下的卸载脚本：

```PowerShell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\nekodrop\uninstall.ps1"
```

官方项目地址：[github.com/zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop)

## 五、综合评价

在 Windows 上收 AirDrop，长期以来是「Mac 用户才有的便利」。nekodrop 把这件事拆成了一个工程问题，并且给出了相当完整的答案：用用户态驱动接管内置网卡，让同一块硬件在 Wi-Fi 与 AWDL 之间分配时间，再配上一套原生的 Rust 桌面客户端。它并没有停留在「能出现一下」的演示阶段，而是把右键发送、拖拽悬浮窗、剪贴板粘贴、通知预览、自动更新和服务看门狗这些日常细节都做齐了。

更实用的是，它顺带解决了安卓用户的另一端：小米、OPPO、华为、Quick Share 与 LocalSend 都按需开启，还能把电脑当作跨生态中继。对一台既连着 iPhone 又连着安卓手机的 Windows 电脑来说，这相当于用一个工具替代了以前的三四个。

当然，它并非开箱即用的普通软件：需要核对网卡兼容性，安装时会接管无线网卡，部分协议仍是实验性。只要无线网卡在官方支持列表内、愿意在装前建一个还原点，它值得放进你的必装清单。

**一句话评价：** 一款把 Windows 变成 AirDrop 节点的免费开源工具，网卡兼容时体验接近系统原生，还能一并打通安卓互传。

---

*资料来源：*

- [nekodrop 官方 GitHub 仓库](https://github.com/zheznanohana/nekodrop)
- [nekodrop 官网](https://nekodrop.studiozhe.com/)
- [nekodrop 中文使用指南](https://github.com/zheznanohana/nekodrop/blob/main/docs/USAGE.zh-CN.md)
- [nekodrop 网卡兼容性文档](https://github.com/zheznanohana/nekodrop/blob/main/docs/COMPATIBILITY.zh-CN.md)
- [nekodrop Releases 页面](https://github.com/zheznanohana/nekodrop/releases)
- [nekodrop 许可证（GPL-2.0）](https://github.com/zheznanohana/nekodrop/blob/main/LICENSE)
