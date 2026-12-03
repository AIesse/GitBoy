---
title: "CrossDesk：用 9 位 ID 连过去的开源远程桌面"
description: "跨平台远程桌面 CrossDesk 的功能、适用场景、许可与自托管部署评价，基于官方文档与发布说明整理。"
pubDate: 2026-12-03T10:03:10+08:00
tags: [自托管, 效率工具, 开源软件]
---

![CrossDesk 主界面：本机 ID、密码与近期连接设备](/GitBoy/images/crossdesk-remote-desktop-review/01-desktop-main.jpg)

临时要连回家里的电脑取一个文件，手边只有公司的 Windows 机器；老人家的 Mac 出了点状况，电话里说不清，得自己看一眼屏幕；出差时想用 iPad 打开办公室那台主机的桌面改两行配置。这类需求不需要企业级的远程运维平台，但商业远控软件的订阅、设备数限制和"你的画面要过我的服务器"这几件事，总让人犹豫。

**CrossDesk 是一款免费开源的跨平台远程桌面软件，被控端装好客户端后会给出一串 9 位设备 ID 和 6 位连接密码，控制端凭这两样东西发起连接，两端之间优先走 P2P 直连，打不通时回退到 TURN 中继。** 它覆盖 Windows、macOS、Linux 三套桌面系统，也提供浏览器 Web 客户端、iOS / Android / 鸿蒙移动端、终端 CLI，以及一个让 AI 通过 MCP 操作远程电脑的实验性入口。

> 本文依据 CrossDesk 官方 GitHub 仓库的 README、`docs/` 下的用户指南与自托管文档、官网功能页，以及 v1.7.8 的发布说明整理，属于资料型评价。文中不声称做过实机压力测试；涉及具体能力时，均以官方文档写明的内容或发布说明为准，功能实现细节以项目当前版本为准。

## 一、核心功能

### 1. 设备 ID 连接：两端只需要一串数字

CrossDesk 的连接模型很轻。被控电脑运行客户端并连上服务器后，主窗口左侧会显示本机 ID（9 位）和密码（6 位数字或英文字母）；控制端在"远程桌面 → 对端 ID"里填入这串 ID，点连接，再输入被控端的密码即可。

按官方用户指南，密码可以由被控端手动修改或用刷新按钮重新生成，改动需要保持连接服务器、等客户端重新连上后才生效；已经保存过旧密码的控制端要重新输入。近期连接列表分"主控记录"和"被控记录"两组，前者用来重连常用设备，后者显示谁连过本机、最近一次是什么时候。

这条路径不要求两端在同一网络。跨网络时，ID 连接会自动尝试两端直接传输，直连不通时使用中继。

![CrossDesk 的连接链路：信令服务交换信息，P2P 直连优先，TURN 中继回退](/GitBoy/images/crossdesk-remote-desktop-review/06-connection-flow.jpg)

信令服务只负责分配 ID、交换连接信息和加密参数，真正的画面与键鼠走两端之间的通路：先试 P2P 直连，打不通再由 Coturn 中继转发。这套结构决定了自托管只需要部署一个有公网地址的信令与中继服务，不必让所有画面都绕经自己的服务器。

![连接成功的远程会话与画面设置菜单](/GitBoy/images/crossdesk-remote-desktop-review/04-session-settings.jpg)

### 2. Web 客户端与移动端：不装软件也能连

浏览器打开 `web.crossdesk.cn`，输入远程设备 ID 和密码就能进入远控页面，页面上提供显示器切换、鼠标模式和键盘控件。官方文档特别说明，被控电脑必须安装并运行 CrossDesk，而且移动端与浏览器端的功能范围可能和桌面客户端不同——这条限制值得记住，Web 端不是桌面端的等价替代。

![CrossDesk Web 客户端：浏览器输入设备 ID 与密码即可连接](/GitBoy/images/crossdesk-remote-desktop-review/03-web-client.jpg)

移动端有 iOS、Android 和鸿蒙的原生控制端。v1.7.8 给移动端加了触屏游戏模式：虚拟摇杆控制 WASD 移动，动作键可以绑定键盘或鼠标按键，摇杆与按键都能单独拖动、双指缩放到 50%–300%；连接支持相对鼠标输入的电脑时，滑动空白区域即可连续转动视角。同一个版本还支持移动端外接键盘和鼠标，可用组合键、拖动和滚轮。

### 3. 桌面墙：把多台设备摊在一个窗口里

主窗口左上角的"桌面墙"（DeskHub）是 CrossDesk 比较有辨识度的部分：它把多台被控设备的画面排成网格，支持分组、分页、拖动交换位置、拖动分隔线统一调整画面大小，还能批量连接、断开和分发文件。

点开某台设备进入只读放大视图，点"接管操控"之后键鼠才会真正发往远端，切换设备或窗口失焦会自动释放。群控开关会把当前设备的键鼠操作同步到**所有已连接设备**，包括其他分组和分页里没显示在墙上的连接；官方文档也说明，各设备收到的坐标和按键完全相同，屏幕尺寸不一致时不会做比例适配，所以群控更适合同型号机器。

![桌面墙：6 台设备同屏，底部显示连接与网络状态](/GitBoy/images/crossdesk-remote-desktop-review/02-deskhub.jpg)

需要说明的是，关闭桌面墙会断开全部远程设备连接，最小化则不会。这个行为和普通窗口的直觉不太一样。

### 4. 画面与传输：硬编、高帧率与两种编码

CrossDesk 的音视频能力来自同作者的 MiniRTC 库。README 写明它具备网络透传（RFC 5245）、H.264 / AV1 视频软硬编解码、Opus 音频、信令交互、拥塞控制和 SRTP 传输加密。

v1.7.8 之后，会话里的"画面设置"可以在 30 / 60 / 120 / 144 FPS 之间切换，"网络状态"分别显示被控端确认的目标帧率、控制端解码交付的帧率和窗口实际呈现的帧率——这三者分开显示，排查"为什么看着不流畅"时比一个笼统的帧率数字有用。编码上，桌面端在两端都支持时优先使用 H.265：Windows 走 Media Foundation 或启用 CUDA 的 NVIDIA 编解码器，macOS 走 VideoToolbox，Linux x86-64 在启用 CUDA 时用 NVIDIA 编解码器；Linux arm64 构建只有 H.264 和 AV1 的软件编解码。

硬件加速不是无条件的。官方明确写着，NVIDIA、VideoToolbox 等加速能力取决于设备、系统和构建配置，README 的编译选项里 `--USE_CUDA` 默认就是关闭的。

### 5. 文件、剪贴板与麦克风

会话工具栏里有一个双栏文件窗口，同时列出本机和远端目录，可以输入路径、多选文件或文件夹、双向传输，也能在两栏之间拖放。桌面端还支持双向复制粘贴文件：在系统文件管理器里复制，切回远控窗口只同步文件清单，到另一端粘贴时才开始传输，每次最多 128 个普通文件，文件夹要走双栏窗口。

麦克风透传是把控制端的默认麦克风送进被控端的会议或录音应用。三端准备方式不同：被控 Mac 用安装包自带的 `CrossDesk Microphone` 虚拟设备；Windows 需要自己装 VB-CABLE，然后在应用里选 `CABLE Output`；Linux 在开启共享时自动创建 `CrossDesk-Microphone`，前提是被控端跑着 PulseAudio 或 PipeWire-Pulse。

![双栏文件传输窗口](/GitBoy/images/crossdesk-remote-desktop-review/05-file-transfer.jpg)

### 6. 终端 CLI 与 MCP

CLI 走 npm 分发：`npm install -g @chunkdash/crossdesk-cli@latest`，需要 Node.js 22 以上，安装时按系统与 CPU 架构选择原生程序。它的默认状态是只读且静音，普通终端用 ANSI 字符画桌面，支持 Kitty 图形协议的终端能显示像素画面；只读模式下按 `c` 才开启键鼠控制。官方说明 CLI 目前只作为控制端，不提供音频、文件传输和剪贴板同步。

MCP 是把远程电脑接进 AI 工具的入口，让 Agent 在授权范围内看屏幕、操作键鼠、使用文本剪贴板和文件工具，执行过程可以实时监看、随时暂停或接管。官网把这部分标注为开发版（development preview），能力取决于所用的 AI 工具、远端版本与系统权限。

## 二、适合哪些使用场景？

- **跨系统临时远控：** Windows 控制 macOS、Mac 控制 Linux，不想为一次连接买整套商业订阅。
- **家人或同事的电脑需要搭把手：** 让对方把 9 位 ID 和密码发过来即可，不必解释端口映射和公网 IP。
- **手边只有浏览器或平板：** 在别人的电脑上打开 Web 客户端，或者在 iPad 上装移动端，不落地安装桌面程序。
- **多台机器集中查看：** 机房、门店、测试机这类同型号设备，用桌面墙同屏预览、按需接管。
- **在意数据路径：** 用自建信令与中继服务，让连接信息不经过第三方；或者干脆只用局域网 IP 直连。
- **想把远控接进自动化流程：** 用 CLI 在终端里查看远端桌面，或用 MCP 让 Agent 代跑一段重复操作（属于开发版能力）。

如果只是偶尔在两台同局域网的电脑之间传个文件，系统自带的屏幕共享或文件共享更省事；需要审计、权限分级、录屏留证的团队场景，也不是这类轻量工具的定位。

## 三、优点与注意事项

**优点**

- **免费开源，许可清楚：** 仓库 `LICENSE` 文件标注 `SPDX-License-Identifier: GPL-3.0-only`，完整 GPL-3.0 文本随仓库提供。
- **连接门槛低：** 9 位 ID 加 6 位密码就是全部凭据，官方文档的连接流程里没有账号注册这一步。
- **端覆盖广：** Windows、macOS、Linux 桌面，Android、iOS、鸿蒙移动端，外加 Web、CLI、MCP，同一套 ID 体系。
- **可自托管：** 信令服务与 Coturn 中继由独立的 crossdesk-server 项目维护，Docker Compose 部署，数据与证书都留在自己机器上。
- **更新节奏快：** 2026 年 12 月 1 日同一天发了 v1.7.8 和修 AMD 黑屏的 v1.7.8-1，此前 11 月内还有 1.7.5、1.7.6、1.7.7 多个版本。
- **诊断信息给得细：** 网络状态里能看到直连 / 中继、加密状态、收发速率、视频延时、丢包率，以及两端实际使用的编码器和解码器。

**注意事项**

- **ID 连接的加密状态不是默认保证。** 官方文档明确写道：IP 直连要求加密传输；原生 ID 连接为兼容旧客户端，可能使用未加密或仅部分加密的传输，"不要仅凭已连接服务器判断远控会话的加密状态"。两端都升级到近期版本再确认网络状态里的加密标识，是必要的操作。
- **许可标注有出入。** 仓库 `LICENSE` 是 GPL-3.0-only，但 README 顶部的徽章写的是 LGPL v3。以 LICENSE 文件为准，二次分发或商用集成前建议向作者确认。
- **macOS 要手动授权。** 首次运行需要在"隐私与安全性"里给屏幕录制与辅助功能权限，缺一个就是黑屏或键鼠无响应；官方为此单独写了排查章节。
- **可信设备认证有盲区。** "仅允许可信设备控制"默认关闭，开启后控制端必须在名单里且仍要输密码；但官方说明当前终端 CLI 及基于 CLI 的 MCP 不支持这套认证，连不上开了限制的电脑。
- **桌面墙关闭即断开。** 关闭窗口会断开全部连接，只有最小化才保持。
- **中继带宽是公共资源。** 官方在 FAQ 里直说公共中继服务器带宽较小，走中继时清晰度和流畅度可能下降，建议自建。
- **系统版本门槛不低。** macOS Intel 需要 15.0 以上，Apple Silicon 需要 14.0 以上，Linux 需要 Ubuntu 22.04 以上；更老的系统要自行编译。

## 四、安装方式

### 桌面端（Windows / macOS / Linux）

1. 打开 [官方 Releases 页面](https://github.com/kunkundi/crossdesk/releases)，选最新版本。
2. 按平台下载对应安装包。以 v1.7.8-20261201 为例，发布资产包括：

- Windows：`crossdesk-win-x64-v1.7.8-20261201.exe` 与免安装的 `-portable` zip
- macOS：`crossdesk-macos-arm64-…pkg` 与 `crossdesk-macos-x64-…pkg`
- Linux：`crossdesk-linux-amd64-…deb`、`crossdesk-linux-arm64-…deb`
- 移动端：`crossdesk-android-arm64-…apk`、iOS 的未签名 zip（需自行签名）

3. 安装后授予系统权限：macOS 需要屏幕录制与辅助功能；Linux 普通桌面版不会额外装 Xfce。

Linux 还有另一种包：`crossdesk-virtual-desktop-xfce-linux-<arch>-<version>.deb`，面向没有图形界面的服务器，APT 会额外安装 Xfce、Xvfb 和 D-Bus 会话工具。两个包内容相同，可互相替换并保留用户配置。

```bash
sudo apt install "./crossdesk-linux-amd64-1.7.8-20261201.deb"
```

### 局域网 IP 直连

如果两台机器就在同一个网段，可以不经过任何服务器：在被控端"设置 → 常规 → 网络连接"里确认 IP 直连已开启，切到 IP 直连模式，复制界面显示的 `IP:端口`，控制端粘贴后连接，输入这台被控机独立的 6 位直连密码。默认端口是 52888，可以填域名，IPv6 要加方括号。

```text
192.168.1.20:52888
[2001:db8::20]:52888
```

防火墙需要放行 TCP 协商端口和实际使用的 UDP 媒体端口；官方也说明 IP 直连不会自动穿透公网路由器。

### 自托管服务器

要让设备接入自己的信令服务，就从 [crossdesk-server](https://github.com/kunkundi/crossdesk-server) 的 Releases 下载 `compose.yaml` 和 `env.example`，在同一目录里准备 `.env`：

```bash
cp env.example .env
# 编辑 .env：EXTERNAL_IP / INTERNAL_IP / CROSSDESK_SERVER_PORT / COTURN_PORT
#           MIN_PORT / MAX_PORT / COTURN_AUTH_SECRET / COTURN_STATELESS_NONCE_SECRET
sudo docker compose config -q
sudo docker compose pull
sudo docker compose up -d
```

两个密钥用 `openssl rand -hex 32` 生成。安全组要放开信令端口 TCP、中继端口 TCP/UDP，以及所选媒体端口范围的 UDP。默认证书是自签的，客户端需要导入服务端的根证书——macOS 用：

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain /path/to/api.crossdesk.cn_root.crt
```

升到要求设备身份认证的新版客户端时，官方给出的顺序是先升级服务端、再升客户端，两端要指向同一服务器地址和端口。

### 终端 CLI

```bash
npm install -g @chunkdash/crossdesk-cli@latest
crossdesk-cli doctor --json
crossdesk-cli 123456789
```

`doctor` 只检查本机环境，不发起连接。被控电脑需要正在运行 CrossDesk 并有可捕获的图形会话；两端接入的信令服务要支持 CLI 的临时身份注册。

## 五、综合评价

CrossDesk 走的是"把远控做薄"这条路：不建账号体系，不要求两端同网，不需要先配 VPN，一串 9 位数字加 6 位密码就能把两台机器接上；在这个基础上，再把 Web 端、移动端、CLI 和桌面墙铺开，覆盖从临时救急到多机管理的不同场景。对一个 1.1 万 star、单作者主导、还在按周迭代的项目来说，功能密度已经相当高。

它最值得肯定的地方不是功能列表，而是可自托管这条退路。信令和 Coturn 中继都能部署在自己的服务器上，证书、数据库、日志都落在本机目录里，等于把"连接信息经过谁的服务器"这个问题交回给使用者。而局域网 IP 直连更进一步，连信令都不用了。

同时也要看清它的阶段：ID 连接为了兼容旧客户端可能不是全程加密，官方自己写在文档里；可信设备认证覆盖不到 CLI 和 MCP；MCP 还是开发预览；README 的许可证徽章和 LICENSE 文件对不上。这些不是致命问题，但决定了它现在更适合"自己用、给朋友搭把手、内部几台机器之间互连"，而不是替代需要审计留痕的企业远控方案。

**一句话评价：** 一款门槛极低、更新很勤的开源远程桌面，9 位 ID 就能连、能自建服务端，代价是加密状态要自己盯、许可标注要自己核。

---

*资料来源：*

- [CrossDesk 官方 GitHub 仓库](https://github.com/kunkundi/crossdesk)
- [CrossDesk 官网](https://www.crossdesk.cn/)
- [官方使用指南 USER_GUIDE.md](https://github.com/kunkundi/crossdesk/blob/mcp/docs/USER_GUIDE.md)
- [官方自托管文档 SELF_HOSTING.md](https://github.com/kunkundi/crossdesk/blob/mcp/docs/SELF_HOSTING.md)
- [官方 Releases 页面](https://github.com/kunkundi/crossdesk/releases)
- [CrossDesk Server 服务端仓库](https://github.com/kunkundi/crossdesk-server)
