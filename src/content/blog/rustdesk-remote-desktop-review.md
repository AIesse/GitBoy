---
title: "RustDesk：开源远程桌面，连电脑、传文件，服务器还能自己搭"
description: "RustDesk 是 AGPL-3.0 开源的跨平台远程桌面，支持 Windows、macOS、Linux、Android 互控，文件传输、终端、TCP 隧道与 Web 客户端，还能用 Docker 自建 hbbs/hbbr 服务器。"
pubDate: 2026-12-19T11:43:24+08:00
tags: [效率工具, 开源软件, 自托管, 工具]
---

![RustDesk 开源远程桌面：主界面、会话窗口与自建服务器链路](/GitBoy/images/rustdesk-remote-desktop-review/01-hero.jpg)

远程帮爸妈关掉一个弹窗，出差时从笔记本上打开办公室台式机里的工程文件，或者在家连回公司电脑把没导完的报表做完——「远程桌面」要解决的都是这类很具体的麻烦。可真到动手时，常见的两条路都有门槛：自己折腾端口映射、公网 IP 和防火墙，对普通人并不现实；用商业远控软件，免费版常有会话时长、设备数量或商用授权限制，画面还得先经过别人的服务器。有没有一种工具，既能输入 ID 就连，又能把服务器搭在自己的云主机或 NAS 上？

**RustDesk** 就是这样一个开源远程桌面项目。它用 Rust 编写核心、桌面端基于 Flutter，采用 AGPL-3.0 许可证，支持 Windows、macOS、Linux、Android、iOS（只能作为控制端）和 Web 客户端。装上客户端会得到一个本机 ID 和密码，把这两样告诉对方，或反过来用对方的 ID 连过去，就能远程操作另一台电脑。它还把服务端开放出来：除了官方的公共 ID 与中继服务器，也可以自己部署 hbbs 与 hbbr，把连接数据握在自己手里。

> 本文依据 RustDesk 官方仓库 README、官方文档站（客户端、自托管、端口与定价页）、官网中文站、官方 1.5.0 博客、GitHub Wiki FAQ，以及 1.5.5、1.5.4、1.5.3、1.5.1 发布说明整理，数据核对日期为 2026-12-19。本文属资料型评价，未在本机安装测试；版本与体积以 1.5.5 正式版为准。配图取自官方仓库 README 与发布说明，链路示意图为据官方文档自绘。

## 一、核心功能

### 1. 输入对方 ID 就能连：先打洞直连，失败再走中继

RustDesk 的用法很直接：被控端运行客户端，主界面会显示「本机 ID」和「密码」；控制端在「控制远程桌面」里填对方 ID，再输密码或等对方同意，就能建立会话。全程不需要注册账号，也不需要知道对方的公网 IP。

连接在后台怎么走？官方自托管文档写得很清楚：服务端有两个可执行程序，**hbbs** 是 ID（会合/信令）服务器，**hbbr** 是中继服务器。每台运行 RustDesk 的机器都会不断向 hbbs 报到自己的 IP 和端口；发起连接时，控制端向 hbbs 请求与目标通信，hbbs 用打洞技术让两端直接连上；只有打洞失败，流量才转到 hbbr 中继。官方文档原话：「在大多数情况下，打洞是成功的，从不使用中继服务器」。

![RustDesk 连接链路：控制端经 hbbs 交换地址，优先打洞直连，失败再走 hbbr 中继](/GitBoy/images/rustdesk-remote-desktop-review/04-architecture.jpg)

1.5.0 又给这条链路加了一条路。官方博客介绍，该版本引入 WebRTC Data Channel，让 ICE 连接尝试与已有的 TCP、UDP 打洞和 IPv6 直连路径并行进行；即使中继已就绪，也会保留一个短暂的「直连优先窗口」，窗口结束或直连失败再回退中继。同一版本还改了 QoS 策略：常规降帧需连续三次异常回复确认，拥塞时在条件允许时优先调低码率，并加快启动与目标帧率恢复。博客给出的单次测试数据是：本地链路办公场景下，达到 60 FPS 目标值的启动时间从 7.99 秒缩短到 2.98 秒——这是单个 PR 的记录，不代表所有环境。

需要说明的是，官方博客写明 WebRTC 需要连接双方和服务端都支持；自建服务器默认关闭该选项，需要在配置中显式设置 `enable-webrtc=Y`，使用 Server Pro 时官方列出的支持版本为 1.8.7 起。

### 2. 远控之外：文件传输、终端、摄像头与 TCP 隧道

远程桌面是主菜，RustDesk 还在会话里放进了几样常用工具。官方文档与 Wiki FAQ 的命令行清单列出：`--connect` 远程桌面、`--file-transfer` 文件传输、`--view-camera` 查看远程摄像头、`--terminal` 远程终端、`--port-forward` TCP 隧道、`--rdp` 经 RDP 隧道连接。会话窗口顶部也有一排工具按钮；1.5.5 新增了在控制端隐藏摄像头、终端、TCP 隧道菜单项的选项，适合只开放部分能力的场景，同时加入了关闭远程桌面窗口时可选关闭其他连接的开关。

![RustDesk 官方截图：连接到一台 Windows 电脑后的会话窗口，顶部是工具栏](/GitBoy/images/rustdesk-remote-desktop-review/02-session.jpg)

文件传输是左右分栏布局：一侧本机目录，一侧远程目录，可选中文件发送或直接拖拽。官方 Android 文档写明，手机端从设备列表长按或点右侧菜单进入「文件传输」，长按多选文件，再切到「本地 / 远程」页面点粘贴即可互传。1.4.2 加入增量文件传输（两端都需 1.4.2 及以上），1.5.1 让 Android 支持通过 SAF 文件夹直接传文件。

![RustDesk 官方截图：文件传输窗口，左侧本机、右侧远程，右侧显示已完成任务](/GitBoy/images/rustdesk-remote-desktop-review/03-file-transfer.jpg)

终端首发于 1.4.1，之后陆续补上移动端键盘 Ctrl/Alt 键、重连缓冲、原生复制粘贴快捷键等细节；1.5.0 支持可选的 OSC 52 剪贴板写入，1.5.4 修复了 32 位 Windows 终端助手调用 ConPTY 的问题。摄像头查看首发于 1.3.9，1.5.4 在 macOS 上补齐。远程打印同样出现在 1.3.9，发布说明标注为仅 Windows 到 Windows，Windows 静默安装可用 `printer=1` 或 `printer=0` 选择是否安装远程打印机。

TCP 隧道适合把远程机器上的服务映射到本地：远端只有内网能访问的数据库或 SSH 端口，可按「本地端口 → 远程主机 → 远程端口」逐条添加映射。官方 FAQ 还给出 RDP 隧道用法：`--rdp` 连接远程 RDP，Windows 上自动启动 `mstsc`，之后按提示连 `localhost` 即可。

![RustDesk 官方截图：TCP 隧道配置窗口，按本地端口、远程主机、远程端口逐条添加映射](/GitBoy/images/rustdesk-remote-desktop-review/05-tcp-tunnel.jpg)

### 3. 自建服务器：hbbs + hbbr，一台低配机器就够

RustDesk 和很多远控软件最不一样的地方，是它把服务端也做成了开源软件。官方文档说明，自建只需要两个程序：**hbbs**（ID/会合/信令服务器）与 **hbbr**（中继服务器）。用官方安装脚本、Docker Compose 或 deb 包安装时，两个服务会一起装上。

官方文档对硬件的要求很宽松：「硬件要求非常低；基本云服务器的最低配置就足够了，CPU和内存要求极低。您也可以使用树莓派或类似设备。」带宽方面，打洞失败走中继时，1920×1080 屏幕的参考值是约 30 K/s 到 3 M/s（随分辨率设置和屏幕更新变化），仅办公需求约 100 K/s。

端口清单来自官方《自托管》文档：

- TCP 21115：NAT 类型测试
- TCP/UDP 21116：设备注册、心跳与 TCP 打洞，两个协议都要开
- TCP 21117：中继转发
- TCP 21118、21119：WebSocket，供网页客户端使用；不用网页客户端可以不开
- TCP 21114：仅 Pro 版的 HTTP API

文档还特别提示，启用 WebSocket 后，hbbs/hbbr 会用 `X-Real-IP` / `X-Forwarded-For` 判断客户端真实 IP，而这些头不会被校验；因此只应经反向代理暴露 WebSocket 端口并用防火墙限制来源，不用网页客户端时直接保持 21118、21119 关闭。网页客户端可从 rustdesk.com/web 打开；1.5.0 之后在支持 WebRTC 的环境下也有机会走直连（经 TURN 转发仍属中继）。

客户端配置也简单：按官方安装文档，在「设置 → 网络」填上 ID 服务器地址和服务器公钥 Key，中继服务器与 API 服务器留空即可。官方 FAQ 还说明，会话窗口顶部有图标提示当前连接是否加密，鼠标移上去能看到具体信息。

### 4. 平台覆盖：桌面三系统、手机、网页都照顾到了

官方客户端文档列出的支持范围很广：

- **桌面**：Windows、macOS、Linux（Debian/Ubuntu 衍生版、Red Hat 衍生版、Arch/Manjaro、openSUSE、Nix/NixOS，也可用 AppImage、Flatpak）
- **移动**：Android、iOS（官方文档特别注明「不支持被控制」）
- **网页**：Web 客户端

以 2026-12-08 发布的 1.5.5 为例，Releases 上的安装包覆盖 x86-64、AArch64、ARMv7、RISC-V 和 32 位 x86：Windows x86-64 的 EXE 25.2 MB、MSI 25.6 MB（ARM64 EXE 23.2 MB）；macOS 的 Apple Silicon DMG 30.0 MB、Intel DMG 36.4 MB；Linux x86-64 的 deb 24.5 MB、AppImage 85.0 MB、Flatpak 24.3 MB；Android 通用签名 APK 75.5 MB、aarch64 签名 APK 28.0 MB。据核对时的下载计数，1.5.5 的 Windows x86-64 EXE 单个文件已被下载超过 103 万次。

权限方面也有前置项。macOS 官方文档写明，光装好不够，通常需要把应用放进「应用程序」、允许运行，并授予「辅助功能（Accessibility）」和「屏幕录制（Screen Recording）」；较新系统中键鼠仍无反应时还需要「输入监控（Input Monitoring）」，权限重置后仍无效则重启。Linux 的 Wayland 支持从 1.2.0 起为实验性；在 Wayland 上做无人值守访问和登录界面访问，需要原生软件包安装且服务在运行、版本 1.5.4 或更高，并在「设置 → 常规」开启「使用 DRM 捕获屏幕」。

版本节奏也密：1.5.0 于 2026-09-30 发布后，11 月 1 日、9 日、12 月 5 日、8 日又先后发布 1.5.1、1.5.3、1.5.4、1.5.5，nightly 12 月 13 日仍有新构建，日常选正式版更稳。

### 5. 免费版与 Pro：自己搭足够用，管理功能按需买

RustDesk 的商业模式也值得普通用户先了解清楚。官方定价页抬头就写明：这是**自托管**方案的定价，不是 SaaS 订阅。

- **Free（$0/月）**：开源自托管方案，包含在线状态与社区支持。
- **Individual（$11.88/月，按年计费）**：1 个登录用户、20 台设备、不限并发连接，带 2FA、网页控制台、地址簿、审计日志、修改 ID、访问控制、集中设置、分布式中继等。
- **Basic（$23.88/月，按年计费）**：扩到 10 个登录用户、100 台设备，并增加 OIDC（SSO）、LDAP、跨组访问、自定义客户端生成器。
- **定制版**：每个额外用户 $1.20、每台额外设备 $0.12；带并发连接限制的定制 V2，每增加一个并发连接 $24。

定价页常见问题写明：只提供年付、不自动续费，到期前 14 天邮件提醒；Pro 内置的网页客户端需要满足「（用户数 × 10）+ 设备数 ≥ 400」的方案。官网首页另称 3000 万+ 客户端下载量、1000 万+ 在线设备、50+ 语言，属官方宣传口径。

## 二、适合哪些使用场景？

- **远程协助家人和朋友：** 爸妈电脑弹窗关不掉、软件不会装，让对方打开 RustDesk 念出 ID 和密码，你看着屏幕操作，比电话里指挥省事。
- **出门在外连回自己的电脑：** 家里台式机跑着专业软件或存着资料，笔记本、平板甚至手机装个客户端就能连回去；把被控端设成固定密码，就是随时可用的无人值守入口。
- **只取一份文件或开个终端：** 不必开整块桌面：文件传输拷合同、截图、日志；终端看目录、重启服务；摄像头查看确认现场。
- **内网服务临时访问：** 用 TCP 隧道把远程机器上的数据库、SSH、内部网页映射到本地端口，不用改路由器。
- **小团队或自建派：** 已有云主机或 NAS，希望自己部署 hbbs/hbbr、不依赖第三方公共服务器；地址簿、审计日志等管理功能可按需上 Pro。
- **手机控电脑：** Android 客户端既能控制远程设备，也能上传下载文件；iOS 客户端按官方说明只能控制，不能被远程控制。

## 三、优点与注意事项

**优点**

1. 开源清晰：AGPL-3.0 许可证，核心用 Rust、桌面 GUI 用 Flutter；截至 2026-12-19 核对，GitHub 仓库有 136,262 星、22,498 个 fork，创建于 2020 年 9 月。
2. 维护活跃：1.5.0 之后两个月连发四个版本，主分支最近推送在 2026-12-18（UTC），1.5.5 的修复 PR 编号已到 #17483。
3. 开箱即用与自托管兼顾：README 写着「开箱即用，无需任何配置」，既可用官方服务器，也可自己部署；不注册也能连。
4. 功能密度高：文件传输、远程终端、摄像头查看、远程打印、TCP 隧道、RDP 隧道、剪贴板同步（1.5.0 可选项）都在客户端里，不用再额外装小工具。
5. 自建门槛低：只有 hbbs 与 hbbr 两个程序，官方提供 Docker Compose、群晖、宝塔等安装文档，称低配云服务器、树莓派即可运行。
6. 平台覆盖广：Windows、macOS、Linux 多种包格式、Android、iOS、Web 都有发布渠道，1.5.5 一次提供 30 个发布资产，官方文档、端口说明与每次发布说明也都公开可查。

**需要留意**

1. 公共服务器由官方免费提供，速度与稳定性取决于网络与负载；长期或团队使用，更稳妥的做法是按官方文档自建。
2. 自建要放行端口：最小集合是 TCP 21115–21117 与 UDP 21116；启用网页客户端时另开 21118、21119，并按官方提醒只经反向代理暴露、用防火墙限制来源。
3. macOS 需在系统设置授予「辅助功能」「屏幕录制」，必要时还有「输入监控」；Wayland 无人值守访问要求 1.5.4+ 原生包安装并开启 DRM 捕获；iOS 只能控别人，不能被控。
4. 部分能力有平台或版本前提：远程打印按 1.3.9 说明仅 Windows 到 Windows；macOS 摄像头查看从 1.5.4 才有；增量传输需两端都到 1.4.2；WebRTC 在自建服务器默认关闭，需显式开启。
5. 地址簿、网页控制台、审计日志、集中设置等管理功能需购买 Pro 自托管方案，且只支持年付；只有一两台设备的话，免费版加自建开源服务端已覆盖核心远控。
6. 官网首页提示：「rustdesk.com 是我们唯一的官方域名。请不要从其他域名下载 RustDesk。」安装包请认准官网与 GitHub Releases。
7. 本文是资料型评价，未实机实测；官方博客中的 QoS 启动提速（7.99 秒 → 2.98 秒）是单个 PR 的本地测试数据，实际体验取决于网络与两端设备。

## 四、安装方式

### Windows

1. 打开官网或 GitHub Releases，下载 `rustdesk-1.5.5-x86_64.exe`（25.2 MB）或 MSI 安装包（25.6 MB）；ARM64 设备选 `rustdesk-1.5.5-aarch64.exe`（23.2 MB）。
2. 需要静默安装或脚本分发时，官方文档给出的参数是：

```sh
rustdesk-1.5.5-x86_64.exe --silent-install
```

### macOS

1. 下载 `rustdesk-1.5.5-aarch64.dmg`（Apple Silicon，30.0 MB）或 `rustdesk-1.5.5-x86_64.dmg`（Intel，36.4 MB）。
2. 打开 DMG，把 RustDesk 拖进「应用程序」；按左侧栏的 Configure 提示，在「系统设置」中授予「辅助功能」「屏幕录制」，必要时授予「输入监控」。
3. 如果系统安全策略阻止运行，按官方 macOS 文档在安全设置里允许该应用后再打开。

### Debian / Ubuntu、Fedora、Arch

官方文档给出的命令行安装方式：

```sh
# Debian / Ubuntu 衍生版
sudo apt install -fy ./rustdesk-1.5.5-x86_64.deb

# Fedora / CentOS / Rocky 等
sudo yum localinstall ./rustdesk-1.5.5-0.x86_64.rpm

# Arch Linux / Manjaro
sudo pacman -U ./rustdesk-1.5.5-0-x86_64.pkg.tar.zst
```

openSUSE 对应的官方命令是 `sudo zypper install --allow-unsigned-rpm ./rustdesk-1.5.5-0.x86_64-suse.rpm`；也可选 AppImage、Flatpak 或 Nix（`nix shell nixpkgs#rustdesk`）。

### Android、iOS 与 Web

- **Android：** 在 GitHub Releases 下载 `rustdesk-1.5.5-universal-signed.apk`（75.5 MB），或按机型下载 `aarch64-signed.apk`（28.0 MB）；README 同时给出 F-Droid（包名 `com.carriez.flutter_hbb`）入口。
- **iOS：** 通过 App Store 安装；按官方文档，iOS 端只能控制其他设备，不能作为被控端。
- **Web：** 直接用浏览器打开 rustdesk.com/web；自建服务器如需网页客户端，要按官方文档开放 WebSocket 端口。

### 自建服务器（Docker，官方推荐方式）

官方《自托管 · 安装》文档给出的 Docker Compose 流程：

```sh
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

安装了 UFW 防火墙时，同一份文档给出：

```sh
ufw allow 21114:21119/tcp
ufw allow 21116/udp
sudo ufw enable
```

启动后在客户端「设置 → 网络」填入 ID 服务器（IP 或域名）与密钥（服务器公钥），中继与 API 服务器留空即可。官方文档还提供 Techahold 脚本、deb 包、群晖 DSM、宝塔面板等方式。

## 五、综合评价

RustDesk 把远程桌面这件「要么复杂、要么交钱」的事，做成了一个装上就能用、还把服务端交给你自己部署的开源软件。输入 ID 和密码就能连，打洞优先、失败中继；连上之后不止看屏幕，还能传文件、开终端、看摄像头、建 TCP 隧道；想把数据握在自己手里，就照官方文档用 Docker 起一套 hbbs + hbbr，低配云主机甚至树莓派都能跑。

它的底气来自项目状态：136,262 星、22,498 个 fork、AGPL-3.0 许可；1.5.0 引入 WebRTC 直连并行尝试和 QoS 改进后，1.5.1 到 1.5.5 又密集补全了终端、快捷键、macOS 摄像头等细节。门槛也提前知道：macOS 要授权限，Wayland 无人值守要 1.5.4+ 原生包，iOS 只能控不能被控，Pro 的地址簿与网页控制台需年付。

如果一年到头碰不到「需要连另一台电脑」的场景，无需专门装它；但只要有帮家人修电脑、异地取文件、远程用家里电脑的刚需，尤其希望连接不经过陌生服务器，RustDesk 值得放进工具清单，也值得顺手把自己的服务器搭起来。

**一句话评价：** 一个免费开源、功能齐全、更新积极的跨平台远程桌面，既能开箱直连，也能靠自建 hbbs/hbbr 把服务器握在自己手里——愿意花几分钟处理权限和端口，它就值得常备。

---

*资料来源：*

- [RustDesk 官方 GitHub 仓库](https://github.com/rustdesk/rustdesk)
- [RustDesk 官网（中文）](https://rustdesk.com/zh-cn/)
- [RustDesk 官方文档（中文）：自托管与所需端口](https://rustdesk.com/docs/zh-cn/self-host/)
- [RustDesk 官方 Releases 发布页](https://github.com/rustdesk/rustdesk/releases)
- [RustDesk 许可证（AGPL-3.0）](https://github.com/rustdesk/rustdesk/blob/master/LICENCE)
