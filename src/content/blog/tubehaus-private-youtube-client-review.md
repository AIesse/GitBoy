---
title: "TubeHaus：电视和手机上都能用的免登录 YouTube 客户端"
description: "开源 YouTube 客户端 TubeHaus 怎么用：装 App 或用 Docker 自托管，免谷歌账号、不加载广告与追踪脚本，一套书库跨手机、电视和电脑。"
pubDate: 2026-12-12T08:08:54+08:00
tags: [开源软件, 自托管, 影音]
---

![TubeHaus 在 Android TV、iPad 和 Android 手机上](/GitBoy/images/tubehaus-private-youtube-client-review/01-devices.jpg)

在电视上看 YouTube，最别扭的从来不是找片，而是那套强加给你的东西：每几分钟插一段广告，首页推给你一堆没订阅过的内容，想看自己订阅的频道就得登录谷歌账号，观看历史顺着账号同步到广告系统里。手机、平板、电视各自登录一遍，进度还各走各的。

**TubeHaus 是一款开源的 YouTube 客户端。** 它不登录谷歌账号，不加载广告和追踪脚本，界面照着 YouTube 原样做，能装在 Android 手机与电视、Windows、macOS、Linux 和 iPad/iPhone 上；也可以装在一台自己的服务器上，全家用浏览器打开同一个地址。订阅、历史、稍后看这些数据存在你自己的设备或服务器上，能随时导出。

> 本文依据 TubeHaus 官方 GitHub 仓库整理（README、CHANGELOG、Releases、LICENSE，核对日期 2026-12-12），属于资料型评价：功能、平台与限制均转述官方说明，我没有在自己的电视和服务器上逐项实机跑过，实际表现请以你安装的版本为准。

## 一、核心功能

### 1. 两种形态：装一个 App，或自己跑一个服务端

官方把它拆成两条路线，界面和书库是一套东西，区别只在请求从哪儿发出去。

**路线一，只装 App。** Android 8 以上、Android TV / Google TV、Windows、macOS（Apple 芯片与 Intel 各一个包）、Linux（deb、rpm、AppImage、Flatpak、AUR），以及 iPad/iPhone 的 ipa（beta，iOS 16 起，需要侧载）。装完就能看，不用准备服务器，订阅和历史留在本机。

**路线二，跑服务端。** 一台常开的机器就行：家里的旧电脑、NAS、树莓派、云主机都可以，官方给的是 Docker 一套容器，x86-64 与 ARM64 都有镜像。设备端不用装任何东西，浏览器打开地址即可，电视浏览器会自动进入遥控器版界面。这条路的好处是书库全家人共用一份，iPhone 和 iPad 也不用侧载。

![TubeHaus 网页版首页：与 YouTube 相同的栅格与频道栏](/GitBoy/images/tubehaus-private-youtube-client-review/02-home.jpg)

两条路线还能合并：App 在设置里填上服务端地址，书库跟着服务端走，视频仍由设备自己播。官方文档对这一点的说法是「一套书库在每台设备上，而每个 App 仍然自己播视频」。

![TubeHaus 的两种跑法：设备装 App 直连，或经自托管服务端走 WARP](/GitBoy/images/tubehaus-private-youtube-client-review/05-arch.jpg)

### 2. 不用谷歌账号，没有广告和追踪脚本

官方 README 的原话是「没有谷歌账号、没有广告、没有追踪脚本」。打开播放页，浏览器里不会出现谷歌的 Cookie 和 YouTube 的脚本，缩略图、页面和视频流都从你自己的服务器过去，YouTube 那头看到的是 Cloudflare WARP 的地址，而不是你家的公网 IP（仅服务端形态适用，App 形态由设备直接访问）。

几个常见的第三方增强也内置了：SponsorBlock 跳过片头赞助段落，还带「跳到精彩处」；DeArrow 用观众投票的标题和封面替代标题党；Return YouTube Dislike 显示点踩数。这三个都是可选的对外查询，官方说明里写明了请求方式——SponsorBlock 和 DeArrow 由浏览器按哈希前缀查询，不暴露视频 ID。

另外官方明确写了没有遥测：除了 YouTube 本身、DeArrow 的缩略图服务，以及浏览器端那三个可选查询，不发别的请求。

### 3. 一套书库跨设备，数据能进能出

订阅（带 RSS 式更新流）、观看历史、续播位置、稍后看、点赞、播放列表都在书库里。多设备共用时，电视上看一半，手机上接着看，是这套设计的核心卖点。

迁移也做得比较实在：可以从 Google Takeout（订阅 CSV 和 watch-history.json）、Invidious、NewPipe、FreeTube、OPML 导入，也能导出成 TubeHaus 备份、Invidious 格式、Takeout 风格 CSV 或 OPML。换句话说，订阅不会因为换工具而丢。

服务端形态还有账号体系：首次启动可以选「只有我」「一家人（每人一个账号）」「任何人（公开实例）」「不登录（仅局域网或 VPN）」，支持邀请码注册和 OpenID Connect 单点登录；电视上登录可以用「用验证码登录」，手机扫码或输入一串短码即可，不用在遥控器上敲密码。

### 4. 电视遥控器友好，直播能自动生成字幕

![TubeHaus 的 Android TV 界面：方向键选片，字号按三米外观看设定](/GitBoy/images/tubehaus-private-youtube-client-review/03-tv-home.jpg)

Android TV / Google TV 上有专门的电视版布局，方向键、确认键、返回键就能完成全部操作，这也是它和 FreeTube、NewPipe 最明显的差别——后两者没有电视版。

配套的还有两个功能：**Send to TV**，在手机上选好视频，直接让电视开始播，不需要 Chromecast；**Watch together**，同一个房间里的设备同步到同一秒。

直播字幕是另一个不常见的能力。YouTube 自己不给直播提供字幕，TubeHaus 用 whisper.cpp 在服务端实时转写，比画面提前几秒；官方特别注明这活儿只占一个 CPU 核心，而且直播流本身不会因此卡顿——切片是按精确时间提前取的。

### 5. 不转码、按设备挑格式，下载能到 4K

服务端从不转码，只把 YouTube 的流透传给播放器，所以一台小 NAS 甚至树莓派都能扛住。解码发生在你看的那台设备上，播放器会挑设备能硬件解码的格式（AV1、VP9 或 H.264，YouTube 三种都提供），老手机没有 AV1 就自动拿 VP9 或 H.264。

唯一的例外是下载：1080p 和 4K 在 YouTube 那边画面和声音是分开的，服务端把两路都取下来，用 ffmpeg 合并，这一步不重新编码。这也意味着下载 4K 对服务器的 CPU 压力主要来自封装而不是转码。

官方还给了一组自测数据：同一台服务器、同一个 WARP 出口，视频起播中位数 0.16 秒，整页（标题、简介、相关视频）0.59 秒，重复打开的页面 0.002 秒；对照组是同一环境下的 Invidious，起播 1.29 秒。这组数字是作者自己测的（2026-11-17），只能当参考，但至少说明它没有把 Invidious 那套三层后端继续背在身上——从 1.6 版起，它自己直接跟 YouTube 说话，少了 Invidious、companion 和 PostgreSQL 三个容器。

## 二、适合哪些使用场景？

- **在电视上看 YouTube，又受不了广告和推荐流：** 装个 APK 就能用遥控器操作，这是它最顺手的位置。
- **不想把观看历史交给谷歌账号：** 免账号，历史、订阅都留在本机或自己的服务器上，还能随时导出。
- **一家人共用一份订阅和进度：** 服务端形态下，手机、平板、电视、电脑共用一套书库，每人一个账号也支持。
- **已经有 NAS、小主机或云服务器：** 一条 `docker compose up -d` 就能起，不用另买设备，不转码所以对硬件要求不高。
- **iPad / iPhone 用户不想侧载：** 服务端形态在 Safari 里打开即可，还能「添加到主屏幕」当 App 用。
- **想从 NewPipe、FreeTube 或 Google Takeout 搬过来：** 导入导出都支持，搬家的成本很低。

反过来说，如果只是偶尔在电脑上看几个视频，浏览器里开 YouTube 就够了，没必要为此装一套服务端。

## 三、优点与注意事项

**优点**

- **免账号、无广告、无追踪脚本**，这三点是官方 README 明确写下的，也是它跟官方客户端最直接的差别。
- **平台覆盖罕见地全**：Android 手机、Android TV、Windows、macOS、Linux、iPad/iPhone，再加一个浏览器版，同一套界面。
- **电视体验是重点**：遥控器布局、Send to TV、Watch together，这些是 FreeTube 和 NewPipe 没有的。
- **自带 SponsorBlock、DeArrow、Return YouTube Dislike**，不用再装插件。
- **不转码**，服务端只做透传，硬件门槛低；4K 下载才用 ffmpeg 合流。
- **数据能进能出**，支持 Takeout、NewPipe、FreeTube、OPML 多种格式互转。
- **18 种界面语言**，含简体中文，连阿拉伯语的从右到左排版都做了。

![TubeHaus 的 iPad 版播放页：播放器、相关视频、评论区与下载入口](/GitBoy/images/tubehaus-private-youtube-client-review/04-ipad-video.jpg)

**注意事项**

- **项目很新，也比较小。** 仓库 2026 年 10 月才创建，官方自己在对比表里写的是「年轻（2026）、beta、单一维护者」，累计三千多 star、两百多个 fork；成熟度和 FreeTube（2018 年起）、NewPipe（2015 年起）不在一个量级。日常够用，但遇到问题可依赖的社区经验少。
- **它不提供网络通道。** TubeHaus 解决的是「怎么看」，能否打开 YouTube 取决于你所在网络环境，官方也没有为这件事做任何承诺。
- **年龄限制视频通常播不了**，官方 FAQ 的说法是：没有登录的账号，过不了年龄验证。
- **服务端需要一台常开的机器**：官方建议 2 核以上、约 4 GB 内存、10–20 GB 磁盘（主要是镜像，视频是流式传输不落盘），还要一个域名或 sslip.io 这类免费通配域名来拿 HTTPS 证书。云主机还要注意流量计费，视频是从你服务器上过一遍的。
- **云主机的 IP 容易被判成机器人。** 官方靠 Cloudflare WARP 轮换地址绕开「Sign in to confirm you're not a bot」，但 README 也承认，公开实例上人多时被标记得更快，WARP 轮换有极限。
- **自己开公开实例要先想清楚**：视频流经过你的服务器，带宽和信任都是成本。官方给了 Anubis 反爬、注册、限流的一整套 `deploy/docker-compose.public.yml`，但仍建议先加登录再暴露到公网。
- **iOS 版是 beta**，ipa 要用 Sideloadly 加自己的 Apple ID 签名，免费账号每 7 天要重签一次。
- **许可是 AGPL-3.0**：自己用没问题，但如果改造成对外提供的网络服务，需要按这个许可公开源码。

## 四、安装方式

### 1. 装 App（手机、电视、电脑、iPad）

到 Releases 页面下载对应安装包，版本号以最新一次 release 为准（本文核对时为 2.8.0，2026-12-10 发布）：

```sh
# macOS（Homebrew）
brew tap biolend83/tubehaus https://github.com/biolend83/tubehaus
brew trust biolend83/tubehaus
brew install --cask tubehaus

# Windows（Scoop）
scoop bucket add tubehaus https://github.com/biolend83/tubehaus
scoop install tubehaus
```

Android 直接装 APK（Android 8 以上），Android TV 可以用 Downloader 输入代码 `3155410`；Windows 也有 MSI 和便携版，Linux 发行版包与 AppImage、Flatpak 都在 Release 附件里。macOS 版把 mpv 打在 App 内部，不用另外装播放器。

### 2. 用 Docker 跑服务端

需要一台 Linux 机器，装好 Docker 与 docker compose，x86-64 或 ARM64 都行：

```sh
git clone https://github.com/biolend83/tubehaus && cd tubehaus
cp .env.example .env        # 填上你的域名
docker compose pull         # 预构建镜像，amd64 与 arm64
docker compose up -d
```

起来的不止一个容器：Caddy 负责 HTTPS 证书，TubeHaus 服务端带自己的 YouTube 引擎和 Cloudflare WARP，加上直播用的 token 服务与 whisper.cpp 字幕。WARP 首次启动会自己注册，注册信息存在卷里。

如果只在局域网用，可以不给域名，直接跑明文 HTTP：

```sh
TUBEHAUS_SITE=:80
TUBEHAUS_HTTP_BIND=8080
TUBEHAUS_URL=http://192.168.1.10:8080
```

官方还说明了两个替代方式：TrueNAS 用户可以在应用目录里搜 TubeHaus（community train）直接装；也可以用 Flisk 起同一套容器（`npm install -g @flisk-sh/flisk` 后 `flisk up`），二选一，别同时跑。

### 3. 首次启动要做的两件事

一是**取设置码**。新服务端会让你选用途（只有我 / 一家人 / 任何人 / 不登录），选之前要先输入 6 位设置码，防止别人抢先接管你的地址：

```sh
docker compose logs tubehaus
```

二是**决定要不要登录**。选「不登录」时，所有打开这个地址的人共用一份书库，只适合局域网或 VPN；要放到公网，选「只有我」或「一家人」，或者在设置里打开账号。改设置都在 Settings → Server settings 里，写完立刻生效；`.env` 里写的值仍然有效，且优先级更高。

需要备份时，书库在 `tubehaus-data` 这个卷里，官方给了完整的备份与迁移步骤。

## 五、综合评价

TubeHaus 打的是一块很具体的缺口：官方 YouTube 客户端在电视上体验差，第三方客户端里 FreeTube 只做桌面、NewPipe 只做安卓手机，没有一个能同时覆盖电视、手机、电脑和平板，还让全家人共用一套订阅和进度。它把这个缺口补上了，顺手把免账号、去广告、SponsorBlock、DeArrow 这些原本要装插件才有的东西做进了默认体验。

它的短板同样清楚：2026 年 10 月才开的仓库，单一维护者，官方自己标 beta，遇到冷门问题能查到的经验远不如老项目；年龄限制视频播不了，iOS 要侧载，云主机还要跟 YouTube 的反机器人机制周旋。这些都不是隐藏问题，README 里基本都写了。

如果你家电视上 YouTube 的广告已经忍到极限，或者不想为了看订阅频道再登一个谷歌账号，它值得试：一台 Android TV 装个 APK 就能验证值不值得留；要全家共用，再花二十分钟起一套 Docker。真正要先确认的是两件事——你能不能用 YouTube，以及你愿不愿意为它维护一台常开的机器。

**一句话评价：** 一个把「电视上看 YouTube」这件事重新做了一遍的开源客户端，免账号、无广告、电视端体验是同类里最完整的，代价是它还很年轻，且需要你自己解决网络与服务端。

---

*资料来源：*

- [TubeHaus 官方 GitHub 仓库](https://github.com/biolend83/tubehaus)
- [TubeHaus Releases（含各平台安装包）](https://github.com/biolend83/tubehaus/releases)
- [TubeHaus CHANGELOG](https://github.com/biolend83/tubehaus/blob/main/CHANGELOG.md)
- [TubeHaus LICENSE（AGPL-3.0）](https://github.com/biolend83/tubehaus/blob/main/LICENSE)
- [TubeHaus 官方项目页](https://github.com/biolend83/tubehaus/tree/main/docs)
