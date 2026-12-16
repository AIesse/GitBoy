---
title: "Remote Control：免账号的开源远程桌面，手机也能控电脑，还能接 AI 智能体"
description: "免注册免登录的开源远程桌面 Remote Control：基于 Rust 与 QUIC，Windows、macOS、Linux 互控，手机平板当导播台，支持文件互传、终端命令、AI Agent 与自建中转，附功能、场景与安装方式。"
pubDate: 2026-12-16T13:14:17+08:00
tags: [开源软件, 效率工具, 工具]
---

![Remote Control 大厅界面：我的设备、信任设备、临时设备与自建中转状态](/GitBoy/images/remote-control-account-free-remote-desktop-review/01-remote-control-lobby.jpg)

家里的电脑、办公室的台式机、出差带的笔记本，想临时连一下，往往先要注册账号、登录、过验证，画质和文件传输又常被会员挡在门外。其实很多人需要的只是一件事：输入一串连接码，看到对方桌面，动几下鼠标，顺手把文件传过去。

**Remote Control 是一款免账号、开源（AGPL-3.0）的跨平台远程桌面、终端与 AI Agent 控制工具。** 它用 Rust 编写，基于 QUIC 做端到端加密连接：Windows、macOS、Linux 可以互相控制，Android 和 iOS 手机平板可以当主控端看电脑桌面、管窗口、传文件，甚至通过命令行让 Claude Code、Codex 这类智能体直接在另一台电脑上执行操作。

> 本文依据 Remote Control 官方 GitHub 仓库 README（2026-12-16 读取）、v1.3.4 等版本发布说明、CHANGELOG 与官方使用指南整理，属于资料型使用评价，未在实机上逐项测试；具体功能、平台支持与安装包以官方仓库和最新发布版本为准。

## 一、核心功能

### 1. 免账号连接：局域网自动发现，跨网靠连接码与打洞

在同一个 Wi-Fi 下，主控端会自动发现局域网里的电脑，点「控制」就能发起连接，被控端弹出确认即可；跨网络时，被控电脑生成一串 `rc1…` 开头的连接码，主控端粘贴或扫码就能连。官方 README 给出的局域网延迟区间是 1–5 ms，跨网则优先直连或 NAT 打洞，打洞失败时才需要自建中转。

连接码旁边还提供二维码与分享图，Android 端内置离线扫码（不依赖 Google 服务），iPhone 和 iPad 可以扫码或从相册选图。常用设备点「记住」后会进入「我的设备」，以后连它免确认；只临时连一次的放在「临时设备」，关掉窗口即移除。

![Remote Control 的三层能力：桌面控制、文件与文本互传、终端与 AI 智能体](/GitBoy/images/remote-control-account-free-remote-desktop-review/06-three-layers.jpg)

### 2. 桌面控制：最高 144 fps、4:4:4 清晰文字与隐私屏

官方 README 写明这套桌面会话最高支持 144 fps、4:4:4 色度采样的清晰文字与无损音质。Windows 作为被控端时，工具栏里还能一键新建虚拟屏（无物理显示器也能用）、按屏独立缩放、把某块屏单独拉到副窗口、跨屏拉窗，以及游戏鼠标与锁屏界面控制（锁屏控制仅对「我的设备」生效）；被控电脑锁屏或撤权时，会话会实时中断保护。

隐私屏是另一个实用功能：远控时一键把对方屏幕盖成黑色遮罩并锁住本地键鼠，防止旁边的人看到或误碰；支持连接时自动开启、断开后自动锁屏，目前支持 Windows 与 macOS 被控端。游戏外设方面，Windows 被控端支持 Xbox 360 手柄直通与震动（按需安装 ViGEmBus 驱动），最多 4 个手柄槽位。

需要区分的是，虚拟屏、逐屏缩放、独立副窗、截屏与手柄等能力只限 Windows 被控端；macOS 和 Linux 目前是测试版，暂不支持虚拟屏、手柄与自动更新。

### 3. 手机与平板当导播台：触控板、直触与悬浮键盘

Android（10 及以上、arm64，最新 APK 约 7.0 MB）与 iOS / iPadOS（16 及以上，测试版，需自己签名安装，免费 Apple ID 签出的包每 7 天要重签一次）都能控制 Windows、macOS 与 Linux 电脑。连上后先进入电脑主页：顶部是连接状态与多屏切换栏，中间是实时桌面预览，右侧是正在运行的窗口卡片，底部是类似 macOS Dock 的应用栏，点窗口卡片就能把该窗口切到前台。

手机上有「触控板」和「直触」两种模式：触控板模式把手机屏当笔记本触摸板用，单指移动光标、双击拖动、双指滚动；直触模式是手指点哪里就点到电脑屏幕的哪里，长按震动后松手出右键、按住拖走则划选文字。两种模式都配有右下角滚动轮盘与放大后的移动轮盘，还有可自由拖动的悬浮键盘与快捷键条，支持草稿框、`Aa` 直输和 PC 全键盘三种输入方式。

![Android 电脑导播台：桌面预览、窗口卡片与底部 Dock](/GitBoy/images/remote-control-account-free-remote-desktop-review/02-android-hub.jpg)

Android 还有原生多点触控、外接蓝牙/有线鼠标、最多 4 个 Xbox 360 手柄与屏幕虚拟手柄（支持震动与自定义布局）；v1.3.4 又给 Android 加了内置 FPS / MMO 预设的虚拟键鼠、双向剪贴板同步和 60–240 Hz 刷新率选择。iOS 侧则提供画中画与 Apple Pencil 支持。

### 4. 双向文件与文本传输：断点续传、离线队列与接收确认

从 v1.3.2 开始，Windows、macOS、Linux 桌面端与 Android、iOS 都支持双向传文件、文件夹和文本。官方 CHANGELOG 写明它支持断点续传、离线队列投递、接收确认 / 拒收以及自定义保存目录；被控端锁屏或撤权时，传输权限会被实时收回。手机和电脑之间互传相册图片、文档或一段文字，不用再绕聊天软件或网盘中转。

### 5. 终端、命令行与 AI Agent：把另一台电脑交给脚本或智能体

Remote Control 自带一套命令行，主控端可以 `shell` 进入交互式远程终端、`exec` 执行单条命令、`cp` 传文件或目录（加 `--exclude` 排除目录），还能 `windows` 查窗口、`shot` 截屏、`ui` 读取界面控件树并点击输入。截图、控件自动化与锁屏 / 无屏图形运行只限 Windows 被控端；Windows、macOS、Linux 被控都支持 `shell`、`exec`、`cp`。

面向 AI 工具，主控端在「设置 → AI 集成 → 配置 AI Skills → 安装」之后，Claude Code、Codex 就能通过这套能力跨设备执行命令、排查故障或操作桌面软件。官方特别说明：Windows 即使装了后台服务，AI 与命令行默认也按普通用户权限执行，只有显式加 `--admin` 才提权，且可用 `remote-control set ai-admin off` 彻底禁用；所有调用都会写入本地审计日志。

## 二、适合哪些使用场景？

- **人不在电脑前，想拿到家里或办公室电脑上的文件：** 手机或另一台电脑连过去，用双向文件传输或 `cp` 拉取文件，支持断点续传。
- **给家人、同事临时看一下桌面或代操作：** 发一串 `rc1…` 连接码或二维码，对方装好客户端就能连，不必注册账号。
- **多台 Windows 电脑的批量装机与远程运维：** 用批量码 `rcb1…` 生成统一安装包，被控机装完自动上线，后续远程改配置、统一换中转、批量升级。
- **带着笔电出差，用手机应个急：** Android / iOS 打开导播台，切窗口、点按钮、临时改一句文字，甚至用悬浮键盘发快捷键。
- **用 Claude Code / Codex 的时候需要另一台机器的环境：** 安装 AI Skills 后让智能体跨设备跑命令、截屏、操作 Windows 桌面软件。
- **打游戏或做演示时不想让人看到本地屏幕：** 被控端开隐私屏，本地遮罩锁键鼠，主控端仍看到真实画面。

## 三、优点与注意事项

**优点**

1. 免账号、开源（AGPL-3.0），Windows、macOS、Linux、Android 与 iOS 都有客户端，同一套协议互通。
2. 画质与延迟指标写得明确：最高 144 fps、4:4:4 清晰文字、QUIC 端到端加密，弱网下有动态 FEC 与拥塞控制。
3. 手机端不是简单放大版桌面，而是专门做了导播台、触控板 / 直触、悬浮键盘、虚拟手柄等触屏交互。
4. 功能层次完整：桌面控制之外，还有双向文件传输、命令行终端、批量部署与 AI Agent 接入。
5. 部署自由：默认直连 / 打洞，无法直连时可自建 `rc-relay` 中转，支持多中转按延迟自动择优，不依赖官方公共中转。
6. 迭代速度快：仓库 2026-11-18 创建，v1.3.0 加入 macOS、v1.3.1 加入 Linux、v1.3.2 加入文件传输、v1.3.3 与 v1.3.4 连续补充快捷键、虚拟键鼠与稳定性修复，截至 2026-12-16 已有 396 颗星、50 次 fork。

![Remote Control 的连接路径：局域网直连、NAT 打洞直连与自建 rc-relay 中转](/GitBoy/images/remote-control-account-free-remote-desktop-review/05-link-paths.jpg)

**需要留意**

1. 平台版本差异：Windows 10/11 为正式支持；macOS 13 及以上、Linux、iOS 16 及以上目前标注为测试版；iOS 需自行签名安装，macOS 安装包未公证，首次打开需手动放行。
2. Linux 桌面版依赖系统 FFmpeg 与 PipeWire 或 X11 运行库，暂不支持隐私屏、虚拟屏、手柄与自动更新；Rust 代码编译需要对应平台的构建工具链。
3. 没有免费公共中转：默认只通过公共节点协助交换地址做打洞，画面与键鼠不经过公共节点；双方都在严格公司 / 校园网时，官方建议先试 EasyTier 等虚拟局域网，再自建 `rc-relay`，自建需要放行 `7843/TCP`、`7843/UDP` 与 `7842/UDP`。
4. 能力边界以官方「目前的局限」为准：不支持 Windows ARM64 与网页版，手机只能作主控不能被控，不支持 HDR、AV1、USB / 打印机转发与麦克风传声（只能听对方电脑的声音），同一时间只允许一台设备控制。
5. 版本兼容性：官方在 README 顶部提示，大版本迭代不保证向后兼容，升级时要把电脑端、手机端与自建中转同步更新，新旧混用可能连不上或中途断连。
6. Windows 客户端默认不加入 PATH，带空格路径要用完整路径调用；批量生成克隆母盘时不要打包 `%APPDATA%\remote-control\device.key`，否则设备 ID 会冲突。
7. 仓库创建时间短、维护者人数少（4 位贡献者），功能更新频繁，使用前建议先看对应版本的发布说明。

## 四、安装方式

### Windows

从 GitHub Releases 或 CNB 国内镜像下载 `remote-control.exe`（v1.3.4 约 23.5 MB），双击即可运行。需要开机自启、锁屏控制或 AI 远程执行时，在「设置 → 后台服务 → 安装」安装服务（需要管理员权限），配置保存在 `%APPDATA%\remote-control`。

### macOS（测试版，macOS 13+）

下载 `remote-control-macos-arm64.zip` 或 `remote-control-macos-x86_64.zip`（约 8–9 MB），解压后拖入「应用程序」。首次打开按提示到「系统设置 → 隐私与安全性」手动放行，并按向导授予录屏与辅助功能权限。开启「登录后自动上线」会写入用户级 LaunchAgent，在菜单栏常驻。

### Linux（测试版）

Releases 提供桌面版 `.deb` / `.tar.gz` 与无头服务版 `.tar.gz`（amd64 / arm64）。桌面版包含 X11 / Wayland Portal 图形桌面与查看器；只需要终端、`exec`、`cp` 的服务器可以下载 `remote-control-headless_1.3.4_amd64.tar.gz`（约 4.5 MB）解压使用。桌面版用包管理器安装：

```bash
sudo dpkg -i remote-control-desktop_1.3.4_amd64.deb
```

### Android 与 iOS

Android 从 Releases 下载 `remote-control.apk`（约 7.0 MB，Android 10+、arm64）安装即可；iOS 从 GitHub Actions 获取未签名 IPA，自行签名安装。

### 自建中转 rc-relay

直连或打洞不稳定时，用官方镜像启动中转，放行 `7843/TCP`、`7843/UDP`（中转与 UDP 快速通道）和 `7842/UDP`（NAT 打洞）：

```yaml
services:
  rc-relay:
    image: ghcr.io/peteroooooooo/rc-relay:latest
    container_name: rc-relay
    restart: unless-stopped
    network_mode: host
    volumes:
      - rc-relay:/var/lib/rc-relay

volumes:
  rc-relay:
```

启动后从 `docker logs rc-relay` 或 `docker exec -it rc-relay ui` 复制 `rcr1…` 中转码，粘贴到各端「设置 → 自建中转」。

### 常用命令行

装好 Windows 客户端后（命令需写 exe 完整路径）：

```powershell
remote-control devices                         # 查看在线设备（支持 --json）
remote-control shell laptop                    # 进入远程交互式终端
remote-control exec laptop "git status"        # 远程执行命令
remote-control cp .\src laptop:Desktop --exclude target   # 传文件或目录
remote-control doctor                          # 检查 IPv6、防火墙与中转连通性
remote-control code --batch                    # 生成批量部署码（默认 24 小时 / 50 台）
```

批量装机时，被控端执行 `remote-control set relay rcr1… public off host-only on allow <批量码>` 后再 `install-service`；主控端用 `remote-control set fleet on` 可打开设置页的「远程运维与批量部署」面板，导出 `deploy.toml` 或复制 PowerShell 命令发给目标电脑。

![远程运维与批量部署设置面板（官方指南截图，界面版本较早）](/GitBoy/images/remote-control-account-free-remote-desktop-review/04-fleet-deploy.jpg)

自建中转启动后可以用终端界面查看在线节点与中转码：

![自建中转 rc-relay 的终端管理界面](/GitBoy/images/remote-control-account-free-remote-desktop-review/03-relay-tui.jpg)

官方项目地址：[github.com/Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control)

## 五、综合评价

远程桌面这个品类已经被商业软件教育得很成熟，但免费版通常卡账号、卡画质、卡文件传输，或者跨网络必须走厂商的付费中转。Remote Control 选择了一条更彻底的开源路线：不设账号体系，连接靠连接码与扫码，传输靠 QUIC 端到端加密，打洞不通就把中转也开放给用户自己部署。对在意隐私、又愿意动手的人来说，这种「全部摊开」的设计比省事更有吸引力。

它的差异化还在手机端与自动化：Android 和 iOS 不是简陋的看屏工具，而是带窗口卡片、触控板 / 直触、悬浮键盘和虚拟手柄的导播台；命令行把远程终端、文件传输、截屏、控件操作串成一套接口，再通过 AI Skills 交给 Claude Code、Codex，这对已经在用 AI 编程工具的人很有价值。与此同时，批量部署码与 `deploy.toml` 又把多台 Windows 电脑的装机、换中转和升级纳入了同一套流程。

需要冷思考的是，项目 2026-11-18 才创建，不到一个月已经迭代到 v1.3.4，星标数 396，macOS、Linux 与 iOS 仍是测试版，平台边界和版本兼容要求都写得比较直白。它更适合愿意接受「测试版 + 自建中转」、并且确实需要手机控电脑或 AI 远程执行的人，而不是只想装完不管的纯小白。

**一句话评价：** Remote Control 用免账号、端到端加密和可自建中转，把远程桌面、双向文件、命令行与 AI Agent 收进同一个开源客户端，是愿意动手的人值得放进工具箱的新选择。

---

*资料来源：*

- [Remote Control 官方 GitHub 仓库](https://github.com/Peteroooooooo/remote-control)
- [Remote Control 中文 README](https://github.com/Peteroooooooo/remote-control/blob/main/README.md)
- [Remote Control Releases 与版本发布说明](https://github.com/Peteroooooooo/remote-control/releases)
- [Remote Control 许可证（AGPL-3.0）](https://github.com/Peteroooooooo/remote-control/blob/main/LICENSE)
- [Remote Control 在线预览（官方交互演示）](https://peteroooooooo.github.io/remote-control/?lang=zh)
- [Remote Control Android 使用指南](https://github.com/Peteroooooooo/remote-control/blob/main/docs/guides/android.md)
