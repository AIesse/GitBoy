---
title: "TwinDesk：把 Mac、Windows、Linux 和手机连成一张桌子的开源工具"
description: "TwinDesk 是一款免费开源的跨设备协作工具：一套键鼠、共享剪贴板与文件、手机副屏和应用窗口，覆盖 Mac、Windows、Linux、Android、iPhone 与浏览器，无需账号。"
pubDate: 2026-12-29T08:15:03+08:00
tags: [效率工具, 开源软件, 工具]
---

![TwinDesk 顶部横幅：电脑、平板、安卓手机与 iPhone 连成一张桌面](/GitBoy/images/twindesk-one-desk-cross-device-review/01-hero-desks.jpg)

桌上一台 Mac、一台 Windows 主机、一台 Linux 小主机，口袋里还有部手机。每台单独都好用，凑在一起就乱：两套键鼠来回切，文件靠聊天软件发给自己，手机消息要不停拿起来看，同一个网页在三个屏幕各开一遍。能解决其中一段的工具有不少：共享键鼠的、手机互联的、传文件的，但各管一摊，跨平台组合起来经常缺一角——手机互联大多只认 Windows，键鼠共享工具通常不管文件和手机。想把它们装到一起，往往得装三四个程序，还要忍受彼此不认。

**TwinDesk** 是一款免费开源（GPL-3.0）的跨设备协作工具，把这些场景做进了同一个应用：鼠标推过屏幕边缘就能控制另一台电脑，剪贴板双向同步文字和图片，文件能拖过屏幕边缘「甩」到另一台设备，手机的通知、来电、短信和照片出现在电脑上，平板可以当第二块屏幕，Android 手机的应用能单独开成窗口。官方支持 macOS 13+、Windows 10/11、Linux（X11 与 Wayland）、Android 10+、iOS/iPadOS 16+，以及任何带浏览器的设备。

> 本文依据 TwinDesk 官方 GitHub 仓库 README、CHANGELOG、docs 文档与 v3.6.3 发布信息整理（2026-12-29），属资料型评价。作者使用的是 macOS 环境，未在实机上逐项测试各平台功能；功能、版本与性能数据均来自官方说明，以仓库和后续版本为准。

## 一、核心功能

### 1. 一套键鼠、一块剪贴板：电脑之间像一台机器

把鼠标推到 Mac 屏幕的右边缘，指针就接着出现在 Windows 主机的屏幕上，键盘输入也跟着过去——这是 TwinDesk 最基础也最直观的能力。Mac 与 Windows、两台 Mac、PC 与 PC 之间都能这样配对，最多可让 10 台设备同时加入（官方称 Multi-device 或 Mesh）；Mesh 模式下还能把任意屏幕拖到任意显示器上，或用快捷键把指针跳到指定设备。

剪贴板是双向的：在一台电脑上复制文字或图片，切到另一台直接粘贴；文件也可以直接拖过屏幕边缘，松手就落在另一台电脑的指针位置。官方功能页还列出把窗口拖到另一台电脑、把另一台电脑的应用开成独立窗口、把它当扩展屏或远程屏幕，以及跨电脑的共享文件夹、终端（`ssh twindesk`）、摄像头共享、声音与麦克风、通知同步和 Wake-on-LAN。所有功能默认关闭，按需打开，用不上的不加载。

![TwinDesk 在 Windows 上的剪贴板、文件共享与屏幕页面，已连接一台 MacBook Air](/GitBoy/images/twindesk-one-desk-cross-device-review/02-computers.jpg)

### 2. 文件、屏幕与 Flick：不只想做「键鼠共享」

文件互传有专门的 File Sharing 页面，支持把文件拖到指定区域发送、接收前确认；电脑与手机之间的照片、视频和整机文件也能双向取用。3.6 版本新增的 **Flick** 把这件小事做成了动画：在手机上把照片或文件从屏幕任意一侧往外甩，文件会带着光效离开手机、落到电脑上；也可以一次选中多个放进底部的「架子」，一起拖走或按 Send 发送。电脑端同样支持把文件拖过屏幕边缘送到下一块屏幕，手机与手机之间、TwinDesk Web 与电脑之间也能用。不喜欢动画可以在设置里关掉。

速度方面官方给了具体数字：文件引擎 fx2 把传输放在独立进程里，大文件按字节分段并行拉取，边传边算哈希、结束时带回校验值，小文件最多 16 个同时在途；官方称 10,000 个小文件从 PC 传到 Mac 不到 48 秒。旧路径和 TCP 会话仍然保留，版本较旧或网络不支持时自动回退。

### 3. 手机端：Android 是完整对等的一环

Android 上安装 TwinDesk 后，手机不只是「通知镜像」：通知双向同步，可以在电脑上接听或拒接来电、收发短信（官方对比表还列了 WhatsApp、Instagram、Telegram），浏览手机照片、访问整机存储，把手机屏幕镜像到电脑并用键鼠操作，把单个手机应用开成独立窗口，还能把手机当触控板、键盘、遥控器、手柄、摄像头和麦克风，平板则可以充当第二块屏幕。

需要说明的是，屏幕镜像、应用窗口、触摸、摄像头和手机声音需要开启 Android 的「无线调试」（Android 11 及以上），文件、剪贴板、通知、通话、短信和照片则不需要；标准版 APK 不包含通知、短信与无障碍服务，这些要装完整版。

3.6 还加了「用电脑解锁 Android 手机」：在电脑上通过 Windows Hello 或 Touch ID 验证后手机锁屏即打开，也可以把鼠标移到手机窗口触发。官方文档写明 PIN、密码或图案加密保存在手机本地（Android Keystore），电脑端只存公钥和签名密钥，PIN 不会以任何形式发送；功能默认关闭，需要完整版 Android 应用与 Touch ID Mac 或 Windows Hello PC，Linux 上改为提示输入 PIN，手机重启后要先手动解锁一次。

![电脑上的手机窗口：先显示 Unlock 按钮，再弹出 Windows Hello 确认框](/GitBoy/images/twindesk-one-desk-cross-device-review/06-unlock.jpg)

### 4. iPhone、iPad 与浏览器：不装 App 也能接入

iPhone 和 iPad 有三种接入方式，可以单用也可以叠加。第一是**只走蓝牙配对**：不装任何 App，iPhone 的来电、信息、通知、音乐和电量就会出现在电脑上，3.6 起 Windows 与 Linux 还有专门的 Home、Calls、Messages 页面。第二是**装 App**：要求 iOS/iPadOS 16 及以上，通过 AltStore、SideStore 添加官方源，或由电脑用免费 Apple ID 签名安装；这条路径功能最全，包括把电脑屏幕镜像或扩展成第二屏、双向文件与照片、剪贴板、摄像头、遥控、快捷指令与轻点背面。第三是**任何浏览器**：在电脑上打开 TwinDesk Web，同一 Wi-Fi 下用浏览器输入 `twindesk.local`，输入一次配对码即可，iPhone、iPad、Chromebook 或别人的笔记本都适用，无需安装；添加到主屏幕后可以像 App 一样自动连接，并通过 Web Push 接收电脑通知。

同一套机制还带出一个附加能力：**AirPlay 接收端**。开启后 Windows 或 Linux 电脑会出现在 iPhone/iPad 控制中心的「屏幕镜像」列表里，可以整屏带声音投到电脑；同一页面还能开一个 SMB 共享文件夹，让 iPhone「文件」App 像连 iCloud Drive 一样连上电脑目录。

![TwinDesk 在 Windows 上的 iPhone 页面：Home、Calls 与 Messages](/GitBoy/images/twindesk-one-desk-cross-device-review/05-iphone.jpg)

iPhone 的边界官方也写得很直白：不上架 App Store，免费 Apple ID 签名 7 天需要续签（AltStore、SideStore 或电脑的 TwinDesk iPhone 页面会自动续）；App 本身拿不到手机的通话记录、短信和存储；电脑的鼠标不能跨到 iPhone 上；App 退到后台时连接会落到蓝牙，屏幕和大文件要等重新打开 App 才能继续。

### 5. 连接引擎与插件：自动选链路，界面可以改

官方提到的连接路径有这些：同一 Wi-Fi、USB 数据线、蓝牙 LE、Wi-Fi Direct、手机热点，以及 Tailscale 组网，不需要用户自己选。官方说明的策略是同网优先，手机插上线自动切到数据线，Wi-Fi 不可用时退到蓝牙；需要传屏幕或大文件时会临时拉起 Wi-Fi Direct 链路。连接页面可以分别开关「与手机蓝牙」和「与电脑蓝牙」。跨出家门不走中继服务器：要么在同一 Tailscale 网络里，要么靠蓝牙、Wi-Fi Direct 或数据线。

![官方示意：同 Wi-Fi、蓝牙 LE、Wi-Fi Direct、手机热点、USB 数据线五种连接方式](/GitBoy/images/twindesk-one-desk-cross-device-review/03-connections.jpg)

输入延迟这块有个值得说的设计：2.5 版本引入的 tdv2 给鼠标移动单独开了一条加密 UDP 通道，用 Rust 原生 helper 实现，每次移动带累计坐标，丢包不影响下一次定位；点击和按键带序号按顺序生效，加密用 AES-256-GCM。条件不满足时（旧版本、蓝牙、UDP 被封）自动回落到原来的 TCP 会话。官方还强调空闲时停止每秒心跳，让笔记本和手机能正常休眠。

![官方示意：左为旧版单条 TCP 流，右为 tdv2 的 UDP 输入通道、TLS 会话与 fx2 文件引擎](/GitBoy/images/twindesk-one-desk-cross-device-review/04-engine.jpg)

插件商店（General › Plugins & Modules）从 3.4 起加入，后续版本不断扩充。官方列出的有：紧贴屏幕边缘的 Notchie（音乐歌词、窗口与桌面、手机控制、电量、文件架、日程、笔记、Gemini）；AI agents，让 Claude、Cursor、Codex 等代理查询消息、找联系人、保存照片或发文件，权限分 Off / Ask / Allow，执行前预览、随时可停；一个快捷键搜遍动作与设备的命令面板；8 种指针跨屏动画；把键盘映射到手机游戏的键位映射；12 条预设的自动化规则（离开锁屏、通话静音、复制验证码等）；以及和 LocalSend 互传的兼容插件。插件页面也能出现在手机与 TwinDesk Web 上，例如共享记事本和共享画布。

![手机上的插件页面：共享记事本与共享画布](/GitBoy/images/twindesk-one-desk-cross-device-review/07-plugins.jpg)

界面本身也可改：3.5 起有 Aether 主题的深色与浅色版和自定义强调色，Home 卡片、侧边栏和页面可以重排、分组甚至新建。官方称有 18 种界面语言，含简体中文，3.6 新增阿拉伯语与波斯语，3.6.2 起简体中文会按系统区域自动选中。

## 二、适合哪些使用场景？

- **一台 Mac 加一台 Windows 主机（或 Linux 小主机）**：一套键鼠和一块剪贴板管两台机器，不用换键盘，也不用靠聊天软件给自己发文件。
- **手机和电脑高频来回**：来电、短信、通知、照片都在电脑上处理，手机放在一边充电就行。
- **想把平板当副屏，或把 Android 应用放到大屏上**：iPad 装 App 或用 TwinDesk Web，Android 平板可直接当第二块屏幕，手机应用能开成独立窗口。
- **不想折腾账号与云服务**：设备之间直连，没有账号、没有遥测、没有云中转；跨网用 Tailscale、蓝牙或直连。
- **需要把 iPhone 画面投到 Windows 或 Linux**：开启 AirPlay 接收端即可。
- **喜欢改外观、写自动化规则**：插件商店、命令面板、自动化与主题都有得玩。

如果只用一台设备，或一周才传一两次文件，用 LocalSend 或网盘更省事；很不愿意处理首次打开时的系统提示，也要先权衡。

## 三、优点与注意事项

**优点**

1. 覆盖面完整：键鼠共享、剪贴板、文件、屏幕、手机互联、AirPlay 接收、自动化都在一个 GPL-3.0 应用里；Standard、Professional、Portable 三个版本全部免费，无账号、无付费墙。
2. 跨平台组合自由：macOS、Windows、Linux、Android、iOS/iPadOS 与浏览器可以互为两端，不用按「Windows 只配 Windows」这类限制凑设备。
3. 隐私口径清楚：官方写明无账号、无遥测、无云中继，唯一自动联网是向 GitHub 检查更新且可以关闭；手机解锁功能的 PIN 加密存在手机本地、不上传。
4. 工程上舍得下功夫：tdv2 把指针输入搬到 Rust 原生 UDP 通道，fx2 把文件放在独立进程并行分段并边传边校验，官方给出了 10,000 个小文件不到 48 秒的数据，还做了空闲休眠。
5. 迭代速度快：仓库 2026-10-14 创建，到 12-28 的 v3.6.3 已有 8,297 星、703 个 fork，最新发布带 24 个文件，覆盖 Windows、macOS、Linux、Android、iOS 与 Android TV。

**需要留意**

1. **安装包未签名**：README 的「首次启动」一节与已知限制页都写明没有 Apple Developer ID 和 Windows 代码签名证书，macOS 要在「系统设置 › 隐私与安全性」点「仍要打开」，提示「已损坏」时执行 `xattr -dr com.apple.quarantine /Applications/TwinDesk.app`；Windows 的 SmartScreen 要点「更多信息 › 仍要运行」，开了 Smart App Control 的 Windows 11 则会直接拦截且没有绕过按钮。已知限制页还提到部分杀毒软件会误报未签名安装包。同时 README 另有一节「代码签名政策」，称 Windows 安装包由 SignPath 签名——两处口径不一致，以安装时的实际提示为准。
2. **更新节奏很快**：12-24 到 12-28 五天内发布了 v3.4.1、v3.4.2、v3.5.1、v3.6.3，其中 3.4.0 在 Linux 上启动即退出，由 3.4.1 紧急修复，3.5.1 直接取代 3.5.0。配对设备建议一起升级，新功能要两端同版本才生效。仓库当前有 88 个未关闭的 issue 与 PR。
3. **平台边界写在官方文档里**：Windows 的 UAC 弹窗与锁屏属于安全桌面，标准版跨不过去（免费的 Professional 版用系统服务解决）；Windows on ARM 不能用扩展屏幕；Wayland 下从 Linux 拖出文件需要 Xorg 会话；已知限制页仍写 Linux「仅 x86_64」，但 v3.6.3 已有 arm64 包，文档更新滞后。
4. **Android 的额外门槛**：屏幕、应用窗口、触摸、摄像头和手机声音需要无线调试（Android 11+）；完整版 APK 的通知与无障碍权限在 Android 13 及以上属于受限设置；单设备模式下手机一次只能连一台电脑，要连多台需开启 Multi-device。
5. **iPhone 的限制**：没有 App Store 版本，需 AltStore、SideStore 或电脑签名安装，免费 Apple ID 每 7 天续签；App 本身拿不到 iPhone 的通话记录、短信和存储；鼠标不能跨到 iPhone 上；App 在后台时连接退到蓝牙。
6. **跨网能力有限**：没有中继服务器，离开局域网要么用 Tailscale，要么走蓝牙、Wi-Fi Direct 或数据线。
7. **配对令牌以文件形式保存**，靠账户文件权限保护，不在系统钥匙串里（官方 SECURITY.md 的已知限制）。
8. 本文是资料整理，没有实机逐项验证，Windows Hello / Touch ID 解锁、AirPlay 接收等功能建议先在一台备用设备上试。

## 四、安装方式

### macOS

通用包从 Release 下载 `TwinDesk-3.6.3-arm64.dmg`（Apple 芯片）或 `TwinDesk-3.6.3-x64_Intel.dmg`，要求 macOS 13 Ventura 及以上。更省事的是 Homebrew：

```sh
brew install --cask inukaasith/twindesk/twindesk
brew upgrade --cask twindesk
```

从 DMG 安装首次会被 Gatekeeper 拦一次，按 README 的步骤到「系统设置 › 隐私与安全性」点「仍要打开」；如果系统提示「已损坏」，在终端执行：

```sh
xattr -dr com.apple.quarantine /Applications/TwinDesk.app
```

### Windows

下载 `TwinDesk-Setup-3.6.3.exe`（x64）或 `TwinDesk-Setup-3.6.3-arm64.exe`；不想安装可以用便携版 `TwinDesk-Portable-3.6.3.exe`。免费的 Pro 版文件名是 `TwinDesk-FullKVM-Setup-3.6.3.exe`，安装后在「Login & UAC」页面开启。首次运行遇到 SmartScreen 时点「更多信息 › 仍要运行」。

### Linux

Debian、Ubuntu、Mint、Pop!_OS 可以加官方 APT 源，之后用 `apt upgrade` 跟随更新：

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://inukaasith.github.io/twindesk-apt/twindesk.gpg | sudo tee /etc/apt/keyrings/twindesk.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/twindesk.gpg] https://inukaasith.github.io/twindesk-apt stable main" | sudo tee /etc/apt/sources.list.d/twindesk.list
sudo apt update && sudo apt install twindesk
```

其他发行版用 AppImage 或 Arch 的 pkg.tar.zst 包；NixOS 用户可以直接：

```sh
nix run github:InukaAsith/TwinDesk
```

### Android 与 iPhone

Android 10 及以上：从 Release 下载 `TwinDesk-3.6.3.apk`（标准版）或 `TwinDesk-3.6.3-full.apk`（完整版，含通知、短信与无障碍），电视版是 `TwinDesk-TV-3.6.3.apk`。首次安装需要允许浏览器或文件管理器「安装未知应用」，Play Protect 提示时选「仍要安装」。

iPhone 和 iPad（iOS/iPadOS 16 及以上）：在 AltStore 或 SideStore 中添加源

```
https://raw.githubusercontent.com/InukaAsith/TwinDesk/main/altstore.json
```

或下载 `TwinDesk.ipa` 自行签名；也可以完全不装 App，在电脑上开启 TwinDesk Web 后用 Safari 访问 `twindesk.local`。

### 首次配对

两台设备都打开 TwinDesk，在同一网络、蓝牙或数据线下会自动互相发现；比对一次配对码或扫描二维码，USB 连接时点 Allow，之后就会自动重连。TwinDesk Web 的配对码和二维码显示在电脑的 TwinDesk Web 页面里。

## 五、综合评价

TwinDesk 的思路是把「多台设备」拆成一堆可以单独开关的能力，再放进同一个应用：键鼠共享、剪贴板、文件、屏幕、手机互联都是老需求，但它把跨平台的组合补齐了——Mac 能连 Windows，Windows 能连 Android，iPhone 不装 App 也能通过浏览器或蓝牙加入，Windows 与 Linux 还能当 AirPlay 接收端。3.4 起的插件商店和 3.6 的 Flick 又让它从「键鼠共享工具」往本地的设备协作平台走了一步。

它最值得看的有两点：一是隐私架构，坚持无账号、无云中转，连手机解锁的 PIN 都只留在手机本地；二是实现上的认真，为指针移动单独做加密 UDP 通道、为文件传输单独开进程并行分段，还把已知限制逐条列出来。需要接受的是早期项目的毛边：五天一版、安装包未签名、部分功能受平台限制、文档口径偶有滞后。对愿意先在一台设备上试用的普通用户来说，它是目前覆盖面最全的免费选择之一；如果只需要传文件，LocalSend 这类单点工具更轻，没必要上完整的 TwinDesk。

**一句话评价：** TwinDesk 用一个 GPL-3.0 免费应用，把键鼠共享、剪贴板、文件、屏幕、手机互联和 AirPlay 接收做成跨平台直连，覆盖面在同类中很完整，代价是未签名、迭代快、要能接受早期版本的毛边。

---

*资料来源：*

- [TwinDesk 官方 GitHub 仓库](https://github.com/InukaAsith/TwinDesk)
- [TwinDesk 官网](https://twindesk.org)
- [TwinDesk Releases：v3.6.3 发布页](https://github.com/InukaAsith/TwinDesk/releases/tag/v3.6.3)
- [TwinDesk 已知限制文档 docs/guide/known-limitations.md](https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/known-limitations.md)
- [TwinDesk 用户指南 docs/guide/README.md](https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/README.md)
