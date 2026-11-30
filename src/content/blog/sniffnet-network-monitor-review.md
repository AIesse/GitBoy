---
title: "Sniffnet：把电脑的网络流量摊开看，Rust 写的开源监控工具"
description: "Sniffnet 是一款用 Rust 写的跨平台网络流量监控工具，能按主机、服务、程序统计流量，支持 PCAP 导出、IPFIX 采集与连接告警。功能与安装说明。"
pubDate: 2026-11-30T13:00:59+08:00
tags: [开源软件, 效率工具, 工具]
---

![Sniffnet 总览页：适配器、流量速率曲线，以及按主机、服务、程序排列的三栏流量榜](/GitBoy/images/sniffnet-network-monitor-review/01-overview.jpg)

任务管理器能告诉你哪个程序在跑，但不会告诉你它在跟谁说话。浏览器后台偷偷上传、某个常驻进程半夜连着境外 IP、家里 NAS 的流量被谁吃掉——这些问题的答案都在网络层，可多数人不会为了看一眼就去装 Wireshark。

Wireshark 是专业工具：抓包、解析协议、逐条读报文，信息全但门槛高，日常「看一眼谁在连哪里」用它属于杀鸡用牛刀。命令行那套 tcpdump、nethogs 也一样，缺一个看得懂的界面。

**Sniffnet** 是一款用 Rust 写的跨平台网络流量监控应用，官网的定位很直接：「comfortably monitor your network traffic」——舒服地看你的网络流量。它不解析报文内容，只把流量按主机、服务、程序三类聚合成可读的列表和曲线，配上地理位置、域名、ASN 和告警，回答「谁在连谁、用了多少」这个最常见的问题。

> 本文依据 Sniffnet 官方 GitHub 仓库、官网 sniffnet.app 及其 Wiki 与 v1.6.0 发布说明整理，界面截图取自官方 Wiki。文中不含本机实机抓包测试，功能与依赖要求均以官方文档为准，属资料型评价。

## 一、核心功能

### 1. 总览：先看清总量和趋势

启动时选网卡、设过滤条件，进入主界面。总览页左侧是所选网卡和数据表示方式，中间是收发速率的实时曲线（黄色入站、蓝色出站），下方滚动显示累计流量与丢包数。

1.6 版新增了「当前数据速率」显示，不用再靠曲线斜率估算。同一版本还补了 IGMP 消息和 VLAN 标签连接的支持，家里有组播设备或划分了 VLAN 的网络，统计不会再漏。导出 PCAP 时，总览页会直接给出文件输出路径，不用再去翻临时目录找。

### 2. 三张榜：主机、服务、程序

右侧三栏是 Sniffnet 的核心视图：

- **Network host**：按远端 IP 聚合，显示归属地国旗、域名与公司名，比如 `cloudfront.net - Amazon.com, Inc.`。
- **Service**：按上层服务聚合，https、upnp、domain、xserveraid、iphone-sync 之类，官方称能识别 6000 多种服务、协议以及木马和蠕虫特征。
- **Program**：按本机进程聚合，直接看到 Zoom、Chrome、Telegram、Thunderbird 各用了多少带宽。

三栏都带收藏（星标）和过滤（漏斗）按钮。1.6 版把服务进一步分成 20 个类别，界面上可以按类别而不是按单个服务名去看——想知道「这台机器到底在跑哪些类型的流量」，这个分类比逐条读服务名有效。

### 3. 检查页：逐条连接与多维过滤

点进 Inspect 页是连接表格：源地址、源端口、目的地址、目的端口、协议、服务、字节数，支持按列排序。顶部一组下拉框能按国家、域名、ASN、程序、协议、服务、端口过滤，表格每一列还能单独筛。

![Sniffnet 检查页：按国家、域名、ASN、程序过滤后的连接明细表](/GitBoy/images/sniffnet-network-monitor-review/02-inspect.jpg)

![Sniffnet 通知页：收藏主机的流量提醒、阈值告警与黑名单 IP 命中记录](/GitBoy/images/sniffnet-network-monitor-review/03-notifications.jpg)

对排障场景，这个粒度刚好：怀疑某个程序在偷偷外连，就在程序下拉框里选中它，剩下的连接一目了然；想知道某个域名的所有连接，直接按域名过滤。

举个具体走法：先在 Program 栏选中可疑进程，再到 Inspect 里按字节数排序，排在最前的那几条就是它的主要去向；对不上的 IP 回到主机栏看域名和 ASN，基本能判断是云厂商、CDN 还是陌生主机。

### 4. 通知、黑名单与远程告警

Notifications 页把事件按时间倒序列出，三类最常用：

- **收藏对象有新流量**：给某个域名、服务或程序标星后，它一开始传输就记一条。
- **速率阈值**：设定「每秒超过多少字节」触发提醒，适合盯异常上传。
- **黑名单 IP 命中**：导入 IP 黑名单（一行一个 IP 或 CIDR），命中即告警。

黑名单文件可以自己写，也可以用公开威胁情报列表；导入后会显示成功读取的地址与网段数量，检查页也能一键只看黑名单命中。除了应用内通知，还支持填一个 webhook 地址做远程通知，事件以 JSON 格式发到该地址，能接到自己的消息通道或自动化上。

### 5. PCAP 导出、IPFIX 采集与个性化

自 1.3 版起可以边看边把流量导出成 PCAP 文件，事后用 Wireshark 深挖。1.6 版加了 IPFIX 采集：不只是抓本机网卡，还能接收路由器、防火墙、服务器导出的流数据，等于把监控范围从这台机器扩到整个网络设备。

界面层面有两处值得一提。一是主题：内置渐变与深浅配色，还支持通过自定义 style 文件换肤；二是语言，官网称已由母语者翻译成 28 种语言，1.6 版又补了阿尔巴尼亚语，中文（简体和繁体）也在更新列表里。

![Sniffnet 主题设置：渐变配色、Yeti 深色/浅色与自定义样式文件](/GitBoy/images/sniffnet-network-monitor-review/04-theme.jpg)

另外它提供命令行参数，可以用脚本指定网卡、过滤器、导出路径，适合做成开机自启或定时抓取的固定配置。

1.6 版还加了「扩展视图」：头部更窄、页脚收起，把纵向空间让给数据表格。设置页的 General 标签里可以指定自己的 IP→国家、IP→ASN 数据库文件，两个都指向同一个合并型 MMDB 文件也行。

## 二、适合哪些使用场景？

- **想知道哪个程序在偷偷联网：** 程序榜按进程列出流量，配合收藏与告警能长期盯住某个可疑对象。
- **排查异常上传或带宽占用：** 实时曲线加服务榜，能快速定位是哪类流量把上行占满。
- **核对连接的归属：** 看到陌生 IP 时，需要国家、域名、ASN 一起判断它是 CDN、云厂商还是可疑主机。
- **给家庭或小办公室网络留证据：** 导出 PCAP 存档，事后可以复盘。
- **监控路由器/防火墙的流数据：** 有设备支持 IPFIX 导出时，用它做统一查看端。
- **教学与演示：** 界面直观，讲「一个网页请求背后有多少条连接」比讲报文结构容易。

需要注意它不适合做什么：它不是防火墙，不能阻断连接；也不做深度包检测，看不到报文内容——那部分要导出 PCAP 交给 Wireshark。

## 三、优点与注意事项

**优点**

1. 免费开源，双许可 MIT 或 Apache-2.0；仓库 43,396 星、2,026 次 fork（2026-11-30 数据），2022 年至今持续维护。
2. 用 Rust 写，安装包只有 12–18 MB，比同类抓包工具轻得多。
3. 界面把「主机 / 服务 / 程序」三个维度拆得很清楚，不需要懂协议也能用。
4. 平台覆盖全：Windows（x64/ARM64/x86）、macOS（Apple Silicon/Intel）、Linux（AppImage/deb/rpm，含 arm64、armhf、i386），另有 Docker 镜像和 Homebrew、Scoop、Nix、Arch、FreeBSD 等包。
5. 功能边界清晰：抓包看流量、导出 PCAP、IPFIX 采集、Webhook 告警，各做一件事，不堆功能。
6. 官网列出 GitHub Accelerator、Next Generation Internet、GitHub Secure Open Source Fund 的支持，并公开了安全审计报告，这类透明度在同规模项目里不多见。

**需要留意**

1. 要装依赖才能抓包。Windows 必须装 Npcap，并在安装时勾选「Install Npcap in WinPcap API-compatible Mode」；macOS 需要以管理员权限运行。
2. Linux 上非 root 用户需要给可执行文件授权：`sudo setcap cap_net_raw,cap_net_admin=eip <路径>`，否则看不到网卡；用 AppImage 时官方建议直接 `sudo -E sniffnet`。
3. 抓包本身涉及隐私与合规。它只统计元数据，但 IP、域名、程序名同样敏感，在公司或他人设备上使用前先确认授权。
4. 地理位置、域名和 ASN 依赖 MaxMind GeoLite2 免费库，精度有限；要更准可以在设置里换成自己的 MMDB 文件（官方推荐 IPinfo 的每日更新库）。
5. 服务识别靠特征库，遇到加密或私有协议会归到未识别，别把「没识别出来」当成「没问题」。
6. IPFIX 需要上游设备支持并配置导出，普通家用路由器通常没有这个能力。

## 四、安装方式

### Windows

从官网或 Releases 下载 `Sniffnet_Windows_x64.msi`（也有 arm64、x86 版本）安装。安装向导最后一页有个「Open Npcap website」勾选项，没装过 Npcap 就勾上，装完跳转去下载。

Npcap 安装时必须勾选 **Install Npcap in WinPcap API-compatible Mode**，否则 Sniffnet 找不到网卡。

### macOS

下载 `Sniffnet_macOS_AppleSilicon.dmg` 或 `Sniffnet_macOS_Intel.dmg`，拖进 Applications。运行时需要管理员权限，系统会弹窗要求授权。装了 Homebrew 也可以：

```
brew install sniffnet
```

### Linux

用发行版包最省事：

```
# Debian / Ubuntu
sudo dpkg -i Sniffnet_LinuxDEB_amd64.deb

# Fedora / openSUSE
sudo rpm -i Sniffnet_LinuxRPM_x86_64.rpm

# Arch
sudo pacman -S sniffnet
```

AppImage 版本需要手动授权或直接用 sudo 启动：

```
chmod +x Sniffnet_LinuxAppImage_amd64.AppImage
sudo -E ./Sniffnet_LinuxAppImage_amd64.AppImage
```

也可以用 Docker（仅 Linux）：

```
docker pull ghcr.io/gyulyvgc/sniffnet:latest
```

容器要拿到网络权限并接入显示服务，运行参数必须包含 `--net=host`、`--cap-add NET_ADMIN`、`--cap-add NET_RAW`，再按 Wayland 或 X11 传对应的显示变量。Wiki 给了两组完整命令，直接抄比手拼可靠。

### 其他方式

```
cargo install sniffnet --locked     # 有 Rust 工具链时
scoop bucket add extras && scoop install extras/sniffnet   # Windows
```

Nix、FreeBSD、NetBSD、Tiny Core 也都有对应包，官方 Wiki 的 alternative installation methods 一节列出了完整清单。

官方项目地址：[github.com/GyulyVGC/sniffnet](https://github.com/GyulyVGC/sniffnet)

## 五、综合评价

Sniffnet 聪明的地方在于「少做」：不解析报文、不做入侵检测、不当防火墙，只把网络流量的元数据整理成三张看得懂的榜和一条曲线。结果是安装包十几 MB、界面几分钟能上手，回答的却是一个几乎所有人都问过的问题——这台机器在跟谁通信。

和 Wireshark 的关系不是替代，而是前后两道：日常用 Sniffnet 扫一眼，发现可疑再导出 PCAP 交给 Wireshark 逐包看。这个分工比自己写过滤规则、或者装一堆命令行工具要顺手。

它的门槛主要在两个地方：抓包需要系统权限（Windows 还要额外装 Npcap），以及地理位置和 ASN 的准确性取决于内置的免费库。前一个问题按官方文档做一次就好，后一个问题可以换 MMDB 解决。

装上之后建议先放一晚上，第二天回来翻一遍 Program 栏和 Notifications 页：常驻进程各自连了哪些域名、有没有你不认识的程序在持续上传，这两张表比任何安全软件的报告都直观。

**一句话评价：** 一个把网络流量做成可读界面的 Rust 小工具，适合日常监视和初步排障，真正深挖还得靠 PCAP 加 Wireshark。

---

*资料来源：*

- [Sniffnet 官方 GitHub 仓库](https://github.com/GyulyVGC/sniffnet)
- [Sniffnet 官网](https://sniffnet.app/)
- [Sniffnet 官方 Wiki](https://sniffnet.app/wiki/)
- [Sniffnet Releases（v1.6.0）](https://github.com/GyulyVGC/sniffnet/releases)
- [Sniffnet 依赖要求说明](https://sniffnet.app/wiki/required-dependencies/)
