---
title: "Tailscale 评测：不配端口转发，在外面也能直接连回家里电脑和 NAS"
description: "Tailscale 是基于 WireGuard 的私有组网工具：电脑、手机、NAS 装客户端登录同一账号就能直连，不用公网 IP 和端口转发；支持 MagicDNS、出口节点、子网路由、Taildrop 与设备共享，个人版免费，客户端核心代码 BSD-3-Clause 开源。"
pubDate: 2026-12-21T16:28:11+08:00
tags: [开源软件, 效率工具, NAS, 工具]
---

![Tailscale 官网展示的状态面板：连接状态、延迟、地址与运行时间集中显示](/GitBoy/images/tailscale-private-network-review/01-status.jpg)

家里 NAS 存着这些年的照片，台式机上放着没做完的文档，出门在外想拿一份，麻烦就来了：找运营商要公网 IP、配 DDNS、在路由器上做端口转发、给每个服务记端口号，折腾一下午，换成手机流量又连不上了。对大多数人来说，想要的其实很简单——在手机上点一下，就能像坐在家里一样打开那台电脑和 NAS，而不是先学一遍网络工程。

**Tailscale 是一款基于 WireGuard 的私有组网工具（mesh VPN）**，由 Tailscale Inc. 维护，客户端核心代码以 BSD-3-Clause 许可证开源。它的做法是：在每台设备上装一个客户端、登录同一个账号，这些设备就自动组成一张私有网（tailnet），彼此直接建立加密连接，不需要公网 IP，也不用改路由器；直连打不通时，再由 DERP 中继服务器转发兜底。截至 2026-12-21，GitHub 仓库 `tailscale/tailscale` 有 41,288 个 star、3,718 个 fork、486 位贡献者（含匿名账号），仓库创建于 2020 年 1 月 31 日，累计发布 173 个版本，最新稳定版 v1.106.7 于 2026-12-16 发布。

> 本文依据 Tailscale 官方 GitHub 仓库的 README、官网 tailscale.com、官方文档站、定价页与开源说明页（2026-12-21 读取）整理，属于资料型使用评价，未在本机安装实测；功能、价格与版本以官方仓库和官网页面为准。界面配图取自 Tailscale 官网与文档站，示意图据官方文档自绘。

## 一、核心功能

### 1. 装好、登录、组网：不用公网 IP，也不用改路由器

用起来只有三步：每台设备下载安装客户端，用同一个账号登录，设备就出现在管理后台的 Machines 列表里。登录支持 Google、Microsoft、GitHub、Apple 账号以及通行密钥（passkey）；官方快速上手文档写明，用 `@gmail.com` 这类公共邮箱注册会自动进入 Personal 套餐，包含 6 个免费用户。

官方文档强调，tailnet 内设备之间的连接可以跨过防火墙和 NAT 自动建立，不需要端口转发或复杂的防火墙规则。每台设备会拿到一个 `100.x.y.z` 的 Tailscale 地址；两台设备能直连时走点对点路径，网络环境不允许直连时自动改走中继。管理后台集中管理设备、用户、DNS、权限与预认证密钥（auth key），新设备也能在这里统一改名。

![Tailscale 的点对点网状网络示意：各设备之间直接连线，流量不必都绕回中心网关](/GitBoy/images/tailscale-private-network-review/02-mesh.jpg)

### 2. MagicDNS：用设备名代替 IP 地址

记 IP 地址是件反人类的事。MagicDNS 会自动给每台设备注册一个域名，2022 年 10 月 20 日之后创建的 tailnet 默认开启：家里那台 NAS 改名叫 `my-nas`，手机浏览器直接输入 `my-nas` 就能打开它的管理页，终端里 `ping my-nas`、`ssh 用户名@my-nas` 也都认。完整域名由机器名和 tailnet 名拼成，形如 `monitoring.yak-bebop.ts.net`。官方文档也提了一句细节：macOS 上的 `host`、`nslookup` 会绕过系统 DNS，不认 MagicDNS 名称，用 `ping` 测试即可。

![MagicDNS 让设备名直接出现在浏览器地址栏：输入 my-server:8185 就能访问对应设备上的服务](/GitBoy/images/tailscale-private-network-review/06-magicdns.jpg)

### 3. 远程访问、出口节点与子网路由：把家里的网络搬到身边

**远程访问**是最直接的用法：家里的台式机、NAS 装上客户端，出门用笔记本或手机连上同一个账号，就能用 `100.x` 地址或设备名访问。NAS 方面，官方为 Synology（SPK）、QNAP（QPKG）、TrueNAS SCALE 和 Unraid 都提供安装包，群晖和威联通还带图形配置界面；FreeBSD 由社区维护。

**出口节点（Exit Node）**解决的是「用家里网络上网」。在常开的设备上执行 `sudo tailscale set --advertise-exit-node` 并重新 `tailscale up`，再到管理后台 Machines 页面批准，这台设备就能为其他设备转发公网流量。在外地的手机或笔记本选中它之后，上网流量全部从家里宽带出去，对方网站看到的是家里的公网 IP，在公共 Wi-Fi 下也多了一层加密。官方定价页写明出口节点对所有套餐开放；Windows 客户端托盘菜单里就能直接切换（见下图）。要注意的是，默认情况下连上出口节点的设备访问不了自己所在的局域网，需要在客户端里开启 Allow Local Network Access，或在命令行加上 `--exit-node-allow-lan-access=true`。

![Windows 客户端托盘菜单：显示本机 Tailscale 地址，并可直接选择出口节点](/GitBoy/images/tailscale-private-network-review/03-win-menu.jpg)

**子网路由（Subnet Router）**用来照顾装不了客户端的设备。打印机、摄像头、老式录像机、软路由下的整排设备，只要在网关那台机器上执行 `sudo tailscale set --advertise-routes=192.168.1.0/24` 并在管理后台批准，整个网段就接进了 tailnet，在外地用原来的局域网 IP 就能访问它们。官方文档还写明，挂在子网路由后面的设备不计入套餐的设备数量。

![三种常见用法：远程访问家里电脑与 NAS、用出口节点从家里上网、用子网路由访问打印机等设备](/GitBoy/images/tailscale-private-network-review/08-three-uses.jpg)

### 4. Taildrop 与 Taildrive：设备之间传文件、共享文件夹

**Taildrop** 是点对点的文件互传，官方标注为 alpha 阶段、所有套餐可用，使用前需要在管理后台 General 设置里打开 Send Files。它只允许在自己的个人设备之间互传，不能发给其他用户的设备，也不能发给带标签（tagged）的节点，两端都要保持 Tailscale 在线。macOS 上的用法是右键文件选「共享 → Tailscale」，首次使用要先在系统设置里允许 Tailscale 的「共享」扩展，收到的文件放在 `~/Downloads`。传输中断后，除接收端为 macOS 或 iOS 外，多数情况下可以在 1 小时内断点续传。命令行同样能传：`tailscale file cp 照片.jpg my-phone:`，在接收端执行 `tailscale file get .`。

**Taildrive** 把共享做得更像文件服务器，同样是 alpha 阶段，要求客户端 1.64.0 或更新版本。开启后客户端会在 `100.100.100.100:8080` 跑一个 WebDAV 服务，每个共享目录对应 `/<tailnet>/<machine>/<share>` 这样的路径；管理员在策略文件里通过 `nodeAttrs` 的 `drive:share`、`drive:access` 以及 `grants` 决定谁可以分享、谁可以读写。官方举的例子包括：在手机上访问家里台式机或 NAS 的文件夹，或者让 Duplicati、rclone 这类备份工具直接连到 NAS 上的共享目录。服务端只在 Linux、macOS、Windows 上提供，iOS 和 Android 只能访问别人分享的目录。

![macOS 的 Taildrop 入口：在访达里右键文件，选择「共享 → Tailscale」即可发给自己的其他设备](/GitBoy/images/tailscale-private-network-review/04-taildrop.jpg)

### 5. 共享设备、Serve 与 Funnel：精确控制谁能访问哪一台

**设备共享（Sharing）**面向 tailnet 之外的人。所有套餐都可用：管理员在 Machines 页面选中一台机器，用邮件或链接邀请对方；对方接受后，只能看到被共享的这一台设备，看不到你网络里的其他机器。官方默认把共享设备「隔离」起来：它可以接收对方发起的连接，但不能主动向对方发起连接。

**Serve 与 Funnel** 则是把本机上的服务分享出去。`tailscale serve 3000` 让同一 tailnet 内的设备通过 `https://<机器名>.<tailnet>.ts.net` 访问本机的 3000 端口，适合自建网盘、下载器、笔记服务这类只给自己人用的页面；`tailscale funnel 3000` 则把同一个服务开放给公网，别人不需要装 Tailscale，打开 `*.ts.net` 链接就能访问。Funnel 目前标注为 beta、所有套餐可用，要求 v1.38.3 以上、开启 MagicDNS 与 HTTPS 证书、并在策略文件里配置 funnel 节点属性；它只能使用 tailnet 域名、只能监听 443、8443、10000 端口、只走 TLS，且带宽有不可调整的上限。macOS 上要使用 Funnel，需要安装开源变体而不是 App Store 版本。

![Funnel 的工作方式：公网用户解析 *.ts.net 域名后连到 Funnel 中继服务器，再经加密的 TCP 代理访问本机上的本地服务](/GitBoy/images/tailscale-private-network-review/07-funnel.jpg)

另外，仓库里还内置了 Tailscale SSH：所有套餐可用，Personal 档包含最多 5 台主机的基础 SSH，更高级的功能在 Premium 档。它用节点密钥认证 tailnet 内的 SSH 连接，不会改动系统原有的 `/etc/ssh/sshd_config` 和 `~/.ssh/authorized_keys`，普通 SSH 照常能用。

![设备共享示意：把网络 A 里的一台机器共享给网络 B 的某位用户，对方只拿到这一台设备的访问权](/GitBoy/images/tailscale-private-network-review/05-sharing.jpg)

## 二、适合哪些使用场景？

- **家里有 NAS 或常开台式机的人：** 出门用手机、平板或笔记本取文件、看照片、做远程桌面，不必把 NAS 暴露到公网。
- **宽带没有公网 IP 的人：** 运营商 NAT 后面也能用，省掉申请公网 IP、配置 DDNS 和端口转发这几步。
- **经常出差或用公共 Wi-Fi 的人：** 把家里的电脑设为出口节点，在外面上网流量从家里走，公共网络下多一层加密。
- **想给家人或朋友临时开一台机器的人：** 设备共享只给出指定那一台，不用把整个网络交出去。
- **多台设备之间倒文件的人：** Taildrop 点对点传，不经过第三方网盘；Taildrive 还能把 NAS 文件夹挂成 WebDAV。
- **小团队或远程办公：** 用访问控制策略按用户、分组授权，配合 Serve 共享内部页面、Tailscale SSH 登录服务器。
- **家里有打印机、摄像头、软路由的人：** 子网路由把整个网段接进来，装不了客户端的设备也能远程访问。

## 三、优点与注意事项

**优点**

1. **开源透明，许可清楚：** 客户端核心代码采用 BSD-3-Clause 许可证，仓库 41,288 星；官方开源说明逐项列出哪些开源、哪些不开源，也明确支持独立的 Headscale 项目，对想搞清楚「数据怎么走」的人很友好。
2. **上手成本低：** 装客户端、登录同一账号就完成组网，不需要公网 IP、端口转发或防火墙规则；直连不通时自动走中继，普通用户不用理解打洞原理。
3. **平台覆盖完整：** Windows、macOS、Linux、iOS、Android 都有客户端，NAS 有 Synology、QNAP、TrueNAS SCALE、Unraid 官方包，还支持 Apple TV、Chromebook 和容器镜像，同一个账号统一管理。
4. **功能覆盖日常需求：** MagicDNS、出口节点、子网路由、Taildrop、Taildrive、设备共享、Serve、Funnel、Tailscale SSH 和访问控制策略都在同一套体系里，不用再拼凑多个工具。
5. **个人免费档够用：** Personal 档免费永久，包含 6 个用户、不限数量的个人设备、3 个 ACL 组、50 个 tagged 资源、每月 1,000 分钟临时资源；团队需要更多时再选 Standard（每用户每月 8 美元）或 Premium（每用户每月 18 美元）。
6. **迭代节奏快：** 仓库累计 173 个版本、486 位贡献者，12 月连续发布 v1.106.3 到 v1.106.7；v1.106 起 Windows 客户端换用 WinUI 3 与 Windows App SDK，更新日志逐条公开。

![免费与付费档位：个人版 $0 免费永久，团队版 $8 每用户每月，进阶版 $18 每用户每月](/GitBoy/images/tailscale-private-network-review/09-pricing.jpg)

**注意事项**

1. **开源范围：** 客户端核心、命令行工具和 DERP 中继服务器开源；托管协调服务器为闭源服务，Windows、macOS、iOS 的图形界面壳也不在开源仓库里。希望把控制面握在自己手里的用户，可以了解社区维护的独立项目 Headscale（BSD-3-Clause，47,114 星，最新 v0.29.8，2026-11-26 发布），官方说明它面向单个 tailnet 的自托管场景，与官方托管服务定位不同。
2. **账号与服务依赖：** 需要 Google、Microsoft、GitHub、Apple 账号或通行密钥登录 Tailscale 托管服务，设备、DNS、权限都在管理后台配置；登录与协调环节依赖网络连通。
3. **系统要求：** Windows 10 或 Windows Server 2016 及以上；macOS 13（Ventura）及以上；iOS 16.0 及以上；Android 8.0 及以上；Linux 支持主流发行版。NAS 官方包覆盖 Synology、QNAP、TrueNAS SCALE、Unraid，FreeBSD 由社区维护。macOS 上使用 Funnel 需要开源变体。
4. **免费档的适用范围：** Personal 档面向非商业用途，限制为最多 6 个用户、3 个 ACL 组、50 个 tagged 资源、每月 1,000 分钟临时资源，基础 Tailscale SSH 最多 5 台主机。用自有域名邮箱注册会先进入 14 天 Enterprise 试用，到期后按需选择套餐；Mullvad 出口节点属于加购项，每 5 台设备每月 5 美元。
5. **alpha 与 beta 功能：** Taildrop、Taildrive 目前标注为 alpha，Funnel 标注为 beta，使用前需要按文档在管理后台开启或配置（Taildrop 打开 Send Files，Taildrive 要求 1.64.0 以上并编辑策略文件，Funnel 要求 HTTPS 证书与策略中的 funnel 属性）。
6. **出口节点的本地网络访问默认关闭：** 连接出口节点后如需继续访问本机所在局域网（例如酒店打印机），要在客户端开启 Allow Local Network Access，或使用 `--exit-node-allow-lan-access=true`。
7. **商标与价格：** WireGuard 是 Jason A. Donenfeld 的注册商标；文中价格与额度为 2026-12-21 读取的官网页面，实际以下单时官网结算页为准。

## 四、安装方式

### 电脑（Windows / macOS / Linux）

- **Windows：** 下载官方 `.exe` 安装包，同一个安装包会自动适配 32 位与 64 位系统；安装后系统托盘出现 Tailscale 图标，右键选择 Log in 用浏览器完成登录。v1.106 起客户端使用 WinUI 3，如果设备较老不支持 Windows App SDK，可以在安装命令行加上 `TS_WINUI=0`。
- **macOS：** 官方推荐从 Tailscale 包服务器下载独立版（standalone），也可以从 Mac App Store 安装，或者从 GitHub 仓库取开源变体自行构建；首次启动会引导安装 VPN 配置。
- **Linux：** 在主流发行版上执行官方安装脚本，然后启动并登录：

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`tailscale up` 会输出一个登录链接，在浏览器里打开并认证即可。Arch Linux、NixOS 和静态二进制包也有对应说明；官方同时提供容器镜像，可从 Docker Hub 或 GitHub Packages 获取。

### 手机与平板（iOS / Android）

- **iPhone / iPad：** 需要 iOS 16.0 或更高版本，在 App Store 下载后按引导安装 VPN 配置、允许通知，再登录账号。
- **Android：** 需要 Android 8.0 或更高版本，从 Google Play 或官网下载；支持手机、平板和 Android TV，也可以扫码或输入验证码添加设备。

### NAS

群晖在套件中心手动安装官方 SPK，威联通安装官方 QPKG，TrueNAS SCALE 与 Unraid 直接在应用列表里安装 Tailscale 应用，装好后登录同一账号并授权即可。

### 常用命令

```bash
# 查看设备列表、本机 Tailscale IP、测试到某台设备的连通性
tailscale status
tailscale ip -4
tailscale ping my-nas

# 把本机设为出口节点（随后在管理后台 Machines 页面批准）
sudo tailscale set --advertise-exit-node
sudo tailscale up

# 使用出口节点，并保留本地局域网访问
sudo tailscale set --exit-node=<出口节点IP> --exit-node-allow-lan-access=true

# 子网路由（在管理后台批准后生效）
sudo tailscale set --advertise-routes=192.168.1.0/24

# Taildrop 传文件
tailscale file cp photo.jpg my-phone:
tailscale file get .

# 在 tailnet 内共享本机 3000 端口；要对公网开放就换成 funnel
tailscale serve 3000
tailscale funnel 3000
```

### 可选：自托管控制面 Headscale

官方开源说明页专门提到 Headscale：这是一个由社区维护的独立开源项目（`juanfont/headscale`，BSD-3-Clause，47,114 星，最新版 v0.29.8 于 2026-11-26 发布），为 Tailscale 客户端提供开源、可自托管的协调服务器，面向单个 tailnet 的使用场景。想把控制面部署在自己服务器上的用户，可以按该项目文档搭建。

## 五、综合评价

Tailscale 把「把几台设备连起来」这件事做得几乎没有存在感：装好、登录、给设备起个名字，剩下的打洞、加密、中继、域名解析都由客户端自己处理。普通用户得到的是手机和笔记本随时连回家里电脑、NAS 的便利；愿意多看一眼的用户，还能用出口节点、子网路由、Taildrop、Taildrive 和设备共享把远程访问、文件互传、家人共享这些需求一次覆盖。

它的开源方式也说得明白：客户端核心、命令行和 DERP 中继在 GitHub 上以 BSD-3-Clause 开源，托管协调服务器闭源；个人版免费档给到 6 个用户、不限个人设备数，足以覆盖绝大多数家庭和小圈子使用。对没有公网 IP、又不想折腾端口转发的普通用户，Tailscale 是当前最值得先装一个试试的私有组网方案。

**一句话评价：** 一款把「远程连回家」变成点几下就完成的开源组网工具，个人版免费，电脑、手机和 NAS 都能用。

---

*资料来源：*

- [Tailscale GitHub 仓库](https://github.com/tailscale/tailscale)
- [Tailscale 官方网站](https://tailscale.com/)
- [Tailscale 官方文档](https://tailscale.com/docs)
- [Tailscale 定价页](https://tailscale.com/pricing)
- [Tailscale 开源说明](https://tailscale.com/opensource/)
- [GitHub Releases 发布记录](https://github.com/tailscale/tailscale/releases)
