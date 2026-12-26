---
title: "Home Assistant：开源智能家居中枢，把 1600 多款设备、自动化、语音和能耗管在自己家里"
description: "Home Assistant 是开源的智能家居中枢：1600 多款集成、1000 多个品牌，自动化、仪表盘、语音助手和能源管理都跑在自己家里。本文梳理核心功能、适用场景、安装方式与 2026.12 新特性。"
pubDate: 2026-12-26T08:11:47+08:00
tags: [开源软件, 自托管, 效率工具, 工具]
---

![Home Assistant 仪表盘演示：灯光、能源分布、户型图与媒体控制都在同一屏](/GitBoy/images/home-assistant-local-smart-home-hub-review/01-dashboard.jpg)

家里的智能设备越买越多：灯和窗帘一个 App、空调一个 App、门锁和摄像头又一个 App；爸妈房间的灯要单独装一个插件，孩子房间的插座又是另一个账号。更麻烦的是规则——想让「日落开灯」「离家关空调」「电价便宜时再给车充电」同时生效，往往要在各家 App 之间来回切换；网络一断，或者厂商停掉云服务，整套联动就跟着停摆。

**Home Assistant** 是一套免费开源的智能家居中枢。它装在你家里一台常开机的设备上，把不同品牌的灯、开关、插座、窗帘、空调、门锁、摄像头、传感器和能源表统一接进来，再用自动化、仪表盘、语音助手和手机 App 统一控制。项目坚持本地控制与隐私优先：设备尽量走局域网直连，数据保存在自己家里，不强制上云。它由非营利基金会 Open Home Foundation 维护，GitHub 仓库 `home-assistant/core` 目前有 93,257 Star、39,585 Fork，采用 Apache-2.0 许可，创建于 2013 年 9 月；官网首页列出 1600 多款集成，称可接入 1000 多个品牌，并称全球已有 270 万户家庭在使用。最新稳定版为 2026.12.3（2026-12-19 发布）。

> 本文属于资料型评价，内容依据 Home Assistant 官方 GitHub 仓库、官网首页、安装文档、Assist 语音文档与 2026.12 发布说明整理，配图取自官网首页与官方博客的 2026.12 官方截图，未在本文中实际搭建运行。功能与硬件支持情况以官方文档和对应设备页面为准。

## 一、核心功能

### 1. 设备接入：1600 多款集成，同屋不同品牌一起管

官网写明 Home Assistant 集成了 1600 多款设备与服务、覆盖 1000 多个品牌；启动后会自动扫描局域网里认识的设备，再引导你逐个添加。接入范围按类别划分得很细，气候、家电与清洁、窗帘、按钮与遥控、AI 与语音等都有单独分组；协议层面支持 Matter、Zigbee、Z-Wave 等主流标准，配合官方 Connect ZBT-2、Connect ZWA-2 这类适配器，就能把对应的无线设备接进同一套系统。

2026.12 把添加流程收进了一个「添加设备或集成」弹窗：已发现的设备排在最前面，下面可以直接添加 Zigbee、Z-Wave、Matter 设备，也可以按类别或品牌浏览，还能筛选本地集成与云端集成。官方强调设备优先在本地通信，只有别无他法时才从云端取数据，且不把数据存到云端。

![官方集成图标墙：Alexa、Matter、MQTT、Philips Hue、Z-Wave、Zigbee 等常见生态都在支持之列](/GitBoy/images/home-assistant-local-smart-home-hub-review/02-integrations.jpg)

![2026.12 新的「添加设备或集成」弹窗：已发现设备、Zigbee/Z-Wave/Matter 入口和按类别浏览的集成清单](/GitBoy/images/home-assistant-local-smart-home-hub-review/03-add-device.jpg)

### 2. 自动化：触发器、条件、动作，不写代码也能搭

官方文档把一条自动化拆成三部分：触发器（日落下班、门被打开、按钮被按下）、条件（当时是否满足，比如门是否关着）、动作（开灯、发通知、启动场景）。这些都可以在自动化编辑器里从设备和实体中直接选取，不需要写代码；别人做好的规则还能通过「蓝图」直接套用，常用动作可以存成脚本，多设备状态可以存成场景。

2026.12 给自动化补了两块很实用的拼图：一是按键开始统一支持单击、双击、三击和长按，不管遥控器是什么品牌都用同一套触发方式（官方说明这还只是打底，并非所有集成都已支持）；二是窗帘、遮阳帘、车库门这类「盖板」设备换了新弹窗，界面会按设备类型画出实物样子，直接拖住示意图就能调整开合比例。此外，能源面板里也能把电价时段、太阳能和电池状态编进自动化，让大功率电器自动错峰运行。

![2026.12 重新设计的窗帘弹窗：按设备类型画出实物，直接拖动示意图调到 25%](/GitBoy/images/home-assistant-local-smart-home-hub-review/04-cover-dialog.jpg)

### 3. 仪表盘：开箱自动生成，也能拖拽定制

装好设备后，Home Assistant 会自带一个根据已有设备自动生成的仪表盘。官方文档说明，用户可以在此基础上用拖拽方式搭建自己的看板，全程不需要写代码：给厨房的平板做一个专注控制的看板，给客人留一个只有几个按钮的简单看板，给自己做一个信息最全的详细看板，不同卡片负责展示数据或控制设备。手机、平板、电脑打开的是同一套界面，也可以为不同屏幕单独调整布局。2026.12 还统一了摄像头播放器，在 Chrome、Safari、Firefox 和官方 App 里的播放体验保持一致。

### 4. Assist 语音助手：本机处理，也能接大模型

Assist 是内置在 Home Assistant 里的语音助手，可以在官方手机 App、专用语音硬件 Home Assistant Voice Preview Edition，以及用 ESPHome 自制的设备上使用，许多语音设备支持「Okay Nabu」这样的唤醒词。它有两种对话方式：内置对话代理在本机运行，理解内置句子和自定义句子，例如「打开厨房灯」；也可以接入 OpenAI、Ollama 等 AI 集成来处理更自由的口语请求，并调用 AI 工具读取家中状态或控制设备。打开「优先本地处理」后，系统会先让内置代理尝试，听不懂的部分再交给 AI。

2026.12 把语音计时器变成了 Home Assistant 里的计时器列表实体：在语音音箱上说的「定时 10 分钟」，可以在界面里直接查看、加时、暂停或取消，也能由自动化触发（比如水壶断电后启动一个三分钟泡茶计时）。同版本还在 Labs 里放出了下一代语音功能的试用入口，并让 AI 助手可以帮忙添加新发现的集成、给设备改名、分配房间和打标签。

![2026.12 语音计时器：语音音箱上的计时器现在是 Home Assistant 里的实体，可在界面里加时、暂停或取消](/GitBoy/images/home-assistant-local-smart-home-hub-review/06-voice-timers.jpg)

### 5. 能源管理、手机 App 与扩展生态

能源面板覆盖电、气、水三类数据，每一类都按「消耗、生产、储存」来归类；任何能与 Home Assistant 集成的电表、智能插座、太阳能逆变器、储能电池或电力公司账单数据，都可以接进来。2026.12 让家用电池的充放电按电网、太阳能、家庭、电网四个方向分别实测，而不是靠估算，并会列出「还有 31 个电表没有加入能源面板」这样的待办清单，让你一键归类或忽略。同版本还新增了 15 个集成，并在启动时展示各集成耗时、集成健康状态和数据库占用。

官方 Companion App 覆盖 iOS、Android 与 Mac，除了看仪表盘，还能把手机的传感器、位置和通知能力带回家里：离家自动关灯、到家自动开空调、门口有人按门铃时推送到手表，Android Auto、Android Automotive OS 与 Apple CarPlay 也有对应入口。在 Home Assistant OS 上还可以安装各类 app（加载项），例如 AdGuard 广告过滤、Node-RED 自动化工具、Music Assistant 音乐助手；2026 年，原来的第三方应用商店 HACS 正式升级为内置的 Marketplace。

![2026.12 能源面板：电池充放电按电网、太阳能、家庭、电网四个方向实测，电网平衡与自用比例一屏可见](/GitBoy/images/home-assistant-local-smart-home-hub-review/05-energy.jpg)

如果不想自己折腾外网访问，官方提供可选的订阅服务 Home Assistant Link（原 Home Assistant Cloud，2026.12 起更名）：每月 6.50 美元或 7.50 欧元、每年 65 美元或 75 欧元，含 31 天免费试用；包含端到端加密的远程访问、最高 5 GB 的加密异地备份、接入 Alexa 与 Google Home 语音控制、摄像头与音乐流畅串流、覆盖 50 多种语言的语音处理、专属人工支持、Webhook 与自定义域名。官方明确说明它只是可选项，不订阅也能正常使用本地功能。

## 二、适合哪些使用场景？

- **多品牌智能家居混用**：客厅是米家、卧室是飞利浦、门锁是另一个牌子，用一个 App、一张看板统一控制，不必为了联动买同一家的全家桶。
- **要求断网也能跑的本地自动化**：人在传感器、门磁、温湿度计全部走局域网，灯光、窗帘、空调的联动规则存在家里的设备上，外网断了照常执行。
- **装了光伏、储能或家用充电桩**：把发电、用电、电池充放、电网买卖电放到一张能源面板里，再按电价时段自动安排洗碗机、热水器、充电桩的运行时间。
- **想用语音控制又在意隐私**：可以用本地语音硬件和本地对话代理，也可以按需接入大模型处理复杂请求，录音与文本不必默认交给云厂商。
- **经常不在家、需要随手看家**：手机 App、手表和车机都能看摄像头、收门铃通知、远程关灯关空调。
- **家里已经有 NAS、小主机或常开电脑**：用虚拟机或 Docker 容器把 Home Assistant 加上去，不用另买一台设备。

## 三、优点与注意事项

**优点**

- **开源且归属清晰**：Apache-2.0 许可，由非营利的 Open Home Foundation 维护，官网首页明确写着「我们不能被出售或收购」，商业伙伴 Nabu Casa 的利润也回到基金会支持开源开发。
- **设备覆盖范围广**：官网首页列出 1600 多款集成、1000 多个品牌，从主流协议 Matter、Zigbee、Z-Wave 到上千种品牌设备都有对应集成，启动后还能自动发现局域网设备。
- **本地优先、隐私友好**：设备优先走本地通信，数据保存在自己家里；可选的 Link 订阅也采用端到端加密，官方称自己也看不到用户数据。
- **功能成体系**：自动化、仪表盘、语音助手、能源管理、手机 App 不是零散插件，而是同一套系统里的模块，互相之间可以直接联动。
- **迭代节奏快**：2026 年全年合并了近 50,000 个 Pull Request；2026.12 一次带来 15 个新集成，12 月还连续发布了 2026.12.1、2026.12.2、2026.12.3 三个补丁版本，其中 2026.12.2 是安全更新。

**注意事项**

- **需要一台常开机的设备**：可以是官方整机 Home Assistant Green（官方建议零售价 199 美元或 179 欧元）、树莓派 5 或树莓派 4（至少 2 GB 内存、至少 32 GB 的 A2 级别 microSD 卡）、迷你主机，也可以是已有的 NAS 或服务器；首次初始化需要联网。
- **安装类型会影响可用功能**：官方推荐大多数用户使用 Home Assistant OS；它包含 Supervisor 并支持安装 app。Docker 容器方式运行的是独立版 Home Assistant Core，官方文档明确说明容器安装不支持 app（加载项）。
- **远程访问与云端语音有两种路线**：自己配置 HTTPS 或内网穿透，或者订阅 Home Assistant Link（31 天免费试用，按月 6.50 美元起）；两者都可以，按自己的网络条件选择。
- **设备需落在集成支持范围内**：Matter、Zigbee、Z-Wave 设备需要对应的适配器或协调器（如官方 Connect ZBT-2、Connect ZWA-2）；具体某款型号是否支持，以官方集成页面的设备列表为准。
- **许可与第三方内容**：Home Assistant 本体为 Apache-2.0；通过 Marketplace 或手动安装的第三方应用、以及可选云服务，各自遵循其自身许可与服务条款。

## 四、安装方式

官方安装页面把入手方式分成三类：买一台装好的整机、给一台专用设备装 Home Assistant OS、或者把它加到已经在用的服务器里。

### 1. Home Assistant Green：插电即用

如果你不想碰硬件，这是最短的路径。Green 出厂已装好 Home Assistant，插上电源和网线，首次初始化联网后，用手机 App 或网页按向导完成设置，系统会自动开始发现家里的智能设备。官网给出的建议零售价为 199 美元或 179 欧元（美元不含税，欧元含税，各地区零售价可能不同）。

### 2. 装到自己的设备：Home Assistant OS 与安装器

有一台只给 Home Assistant 用的设备时，官方推荐安装 Home Assistant OS。它是精简的嵌入式系统，包含 Home Assistant Core、Supervisor，并支持安装 app，Supervisor 会负责后续更新，不需要自己管理操作系统。树莓派方案要求 Raspberry Pi 5 或 Raspberry Pi 4、至少 2 GB 内存、至少 32 GB 的 A2 级 microSD 卡，以及读卡器和电源。官方在 2026-12-21 发布了 Home Assistant Installer，在 Windows 10/11 64 位电脑上运行安装器，就能把 Home Assistant OS 写入树莓派或迷你主机；迷你主机也可以直接装 Home Assistant OS。

### 3. 虚拟机或 Docker 容器：加到已有系统里

虚拟机方式适合已经有 Linux 主机或 NAS 的用户。官方文档给出的最低配置是 2 GB 内存和 2 个 vCPU，虚拟机必须使用 UEFI 启动，提供 VirtualBox 用的 `.vdi` 和 KVM 用的 `.qcow2` 两种镜像。

容器方式适合熟悉 Docker 的用户，官方文档给出的启动命令如下，把宿主机目录挂载到容器的 `/config`，按实际时区修改 `TZ`：

```bash
docker run -d \
  --name homeassistant \
  --privileged \
  --restart=unless-stopped \
  --stop-timeout 60 \
  -e TZ=MY_TIME_ZONE \
  -v /PATH_TO_YOUR_CONFIG:/config \
  -v /run/dbus:/run/dbus:ro \
  --network=host \
  ghcr.io/home-assistant/home-assistant:stable
```

对应的最小 Docker Compose 配置如下，保存后执行 `docker compose up -d`：

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - /PATH_TO_YOUR_CONFIG:/config
      - /etc/localtime:/etc/localtime:ro
      - /run/dbus:/run/dbus:ro
    restart: unless-stopped
    stop_grace_period: 60s
    privileged: true
    network_mode: host
    environment:
      TZ: Europe/Amsterdam
```

容器启动后，用浏览器打开 `http://<主机名或IP>:8123` 即可进入初始化向导；如果其他设备打不开，先检查宿主机的防火墙是否放行 8123 端口。需要再次提醒的是，容器方式不支持 app（加载项），需要 Supervisor 和加载项生态时请选 Home Assistant OS。

官方仓库地址：[github.com/home-assistant/core](https://github.com/home-assistant/core)

## 五、综合评价

Home Assistant 的价值不在于某一个惊艳的单点功能，而在于它把「智能家居」做成了一件可以自己掌握的事：设备接入有 1600 多款集成兜底，自动化、仪表盘、语音、能源、手机 App 共用同一套实体和设备模型，换品牌不用重装系统，断网也不影响本地规则运行。2026.12 的更新也延续了这个方向：窗帘弹窗、语音计时器、按键多手势、按方向实测的电池数据、能帮忙整理设备的 AI 助手，都是普通住户每天会碰到的小事。

它同样需要一点前期投入：一台常开的设备、一次初始化设置、按需选择合适的适配器。但官方已经把门槛压得很低——不想折腾可以买 Green 插电即用，有树莓派或小主机可以用安装器装 Home Assistant OS，已经有服务器的人用虚拟机或 Docker 容器就能加进去。对想把家里设备真正统一起来、又不想把数据交给第三方云服务的家庭来说，这是目前最完整、也最经得起长期更新的一套开源方案。

**一句话评价：** 把全屋不同品牌的设备接进一个本地中枢，自动化、语音、能耗和手机控制都在自己家里跑，Home Assistant 是开源智能家居里功能最全、走起来也最踏实的那条主线。

---

*资料来源：*

- [Home Assistant 官方 GitHub 仓库](https://github.com/home-assistant/core)
- [Home Assistant 官网](https://www.home-assistant.io/)
- [Home Assistant 安装文档](https://www.home-assistant.io/installation/)
- [Home Assistant 2026.12 发布说明](https://www.home-assistant.io/blog/2026/12/02/release-202612/)
- [Assist 语音助手官方文档](https://www.home-assistant.io/voice_control/)
