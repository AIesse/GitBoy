---
title: "Spotube 6.0 评测：把音乐源做成插件的跨平台播放器"
description: "Spotube 6.0 用 Compose Multiplatform 重写，音乐源与元数据改为插件制。功能、使用场景、优缺点与安装方式评价。"
pubDate: 2026-11-30T12:07:38+08:00
tags: [影音, 开源软件, 自部署]
---

![Spotube 桌面端首页：侧栏导航、推荐栏与底部播放条](/GitBoy/images/spotube-v6-music-streaming/01-home-desktop.jpg)

音乐这件事现在被切成了两半：歌单在某个平台上，本地文件在硬盘里，想听全就得装两三个客户端，还得为其中至少一个按月付费。开源播放器解决的是「播放」这一段，但大多卡在同一个地方——歌从哪来。写死一个源，源变了就废；什么都不写，装上就是个空壳。

**Spotube** 选择了第三条路：播放器只负责界面、播放、本地曲库和多人同步，音乐从哪来交给可安装的插件。v6.0.0 于 2026-11-10 发布，用 Compose Multiplatform 整体重写，采用 AGPL-3.0-or-later 许可，GitHub 上 51,040 星。

> 本文依据 Spotube 官方 GitHub 仓库、docs.spotube.org 官方文档与 v6.0.0 发布说明整理，界面描述取自仓库内官方商店截图。作者未在本机安装运行该软件，因此播放质量、稳定性、插件实际可用性均未实测，属资料型评价。功能与版本状态以官方仓库为准。

## 一、核心功能

### 1. 插件制：音乐源与元数据都不写死在程序里

这是 v6 最大的结构变化。官方文档把插件定义为跑在 Cash App 的 Zipline 运行时上的 Kotlin/JS 库，插件实现 `MetadataSearchAPI`、`AudioAPI`、`CoreAPI` 等接口，在 `main()` 里注册，由 Spotube Gradle 插件打包成 `.smplug` 文件。开发要求写得很具体：Kotlin 2.0+、Gradle 8+、JDK 17+，`plugin_interfaces` 已发布到 Maven Central。

程序自带两个内置插件。仓库里的 `BuiltInPlugins.kt` 写得很清楚：一个是 **NewPipe YouTube**（能力为音频，版本 0.1.0），负责取音频流；另一个是 **LRCLib Lyrics**（能力为歌词，版本 0.1.0），负责取歌词。两者作者都标为 Spotube Team，且内置插件不安装到磁盘，所以没有独立图标文件。

元数据插件不在内置之列，要自己装。文档给出的路径是「设置 → Metadata provider plugins」，列表来自 GitHub 与 Codeberg 上的公开仓库；源码里对应的检索条件是 topic `spotube-zipline-plugin`，按星数降序。安装方式有三种：从列表装、从 `.smplug` 本地文件装、粘贴直链装。

值得提前说清的现状是：截至 2026-11-30，这个 topic 在 GitHub 上一共只有 9 个仓库，星数最高的是第三方做的 Spotify 元数据插件（335 星，标注为 Unofficial），其次是一个无损音频源插件（16 星），官方自己的 LastFM scrobble 插件只有 2 星。生态刚起步，能选的东西不多。

### 2. 从 Flutter 换成 Compose Multiplatform

v6.0.0 的发布说明第一条就是迁移：从 Flutter 换成 Compose Multiplatform，并配了官方博客解释原因。界面换成了名为 Millennium 的设计系统，官方描述是「2000 年代的外观 + 2026 年的现代感」，这套设计系统单独开了仓库。

换技术栈带来的直接影响是分发形态。桌面端用 GraalVM native image 出原生二进制，Android 走原生 APK，官网强调「不是用 Electron 做的」，体积和内存占用是它主打的差异点；iOS 版这次改成用 VLC 播音频，因此支持更多流媒体格式，也能后台播放。

桌面端的系统集成分得比较细：发布说明里能看到系统托盘（含托盘内的播放控制）、系统媒体控制服务、Discord Rich Presence 这几项，另有一批与设备发现、远程控制相关的提交，后者具体表现本文未验证。移动端这次补齐了 Android Auto 的支持，浏览、资料库、搜索都能在车机上用，不再只有一个播放队列。

代价写在 README 里：桌面端做一次 native 构建大约 10 分钟，吃满所有 CPU 核心，峰值内存约 15 GB。这只是构建者的负担，普通用户装发行包不受影响。

![手机端：歌单、心情分类与底部导航，插件仍是内容入口](/GitBoy/images/spotube-v6-music-streaming/05-mobile-player.jpg)

### 3. Group Jam：一个房间码就能一起听

Jam 的做法是建房 / 加入，靠房间码连接，同一个房间里的人同步播放。发布说明强调房间控制权只属于房主，并且支持封禁设备，这是多人场景里必须有的两个约束。

房间不是点对点，而是跑在专门的 room server 上，底层用 MQTT broker 通信。官方界面截图里能看到 broker 地址可以自己填，默认显示的是公共测试 broker；官方另有一个 jam-server 仓库，可以自建。对在意流量走向的人来说，这条路径是通的。

![Group Jam 页面：创建或加入房间，底部可配置 broker 地址](/GitBoy/images/spotube-v6-music-streaming/03-jam-session.jpg)

### 4. 时间轴歌词、本地曲库与下载

歌词走内置的 LRCLib 插件，界面提供 Synced 与 Plain 两种显示，逐行跟随播放进度。官方说法是歌词不依赖音乐源插件的能力，无论用哪个源插件都能出歌词——因为歌词本身就是另一个独立插件。

本地文件不经过插件：Local Tracks 直接列出本机文件夹里的音频，截图里是按 Downloads、music_cache 这样的目录分组的，和在线源的内容并列在同一个侧栏里。发布说明还提到接入 Uniffi 与 Lofty 库来读写音频标签，README 也把「下载的曲目带完整标签」列为特性。

![歌词页：逐行同步，可切换 Synced 与 Plain](/GitBoy/images/spotube-v6-music-streaming/02-lyrics.jpg)

### 5. 主题与插件权限

主题是一份 `.zip`，里面是 `theme.json` 加上可选的字体、图标包、logo 和 LICENSE。关键设计在文档里写明了：Spotube 只在内存里读这个 zip，不执行里面的任何东西，所以主题是纯数据；它能改字体、图标、控件形状、背景，并暴露少量可调参数（强调色、圆角风格等）。发现渠道是 GitHub 上同时打了 `spotube` 和 `spotube-theme` 两个 topic 的仓库，按星数排序。

插件就不是纯数据了，能跑代码、能发网络请求，所以权限模型做得比较实：

- 插件如果在内置浏览器里登录，必须声明它能读 cookie 的域名，Spotube 只在这些域名下放行 cookie 与脚本，别的站点一律拦截；
- 更新版本若新增域名，会先标记出来，等用户再次确认才升级；
- 文档同时坦白了一件不太舒服的事：插件列表**不做审核**，恶意插件可以轻易窃取凭据，建议优先用官方标记的插件。

![本地曲库：按目录分组列出本机音频，无需插件即可播放](/GitBoy/images/spotube-v6-music-streaming/04-local-library.jpg)

## 二、适合哪些使用场景？

- **已经有歌单，但不想被客户端绑住：** 手里有 Spotify 或 YouTube Music 的歌单，想要一个自己能改的客户端，而不是被广告和会员权益推着走。
- **本地文件和在线源混着听：** 硬盘里存了一批音乐，又不想为了听它们再开一个播放器，Local Tracks 和插件源在同一个库里。
- **多设备、多人共享：** 想在手机、电脑、车机上用同一套界面，或者和朋友同步听同一首歌。
- **在意数据流向、愿意自建：** Jam 房间服务器可以自己跑，官方也把「播放控制在本机、不上服务器」当作卖点。
- **Android 车机用户：** v6 补齐了 Android Auto 的浏览、资料库、搜索，不再只有播放队列。
- **开发者：** 想给某个小众音乐服务写客户端，插件接口和模板仓库都在，门槛是 Kotlin 而不是逆向 API。

反过来，只想装完就能听歌、不愿意折腾插件的人不适合。v6 的元数据要靠插件接入，这一步绕不过去。

## 三、优点与注意事项

**优点**

- **许可干净：** v6 从 BSD-4-Clause 换成 AGPL-3.0-or-later，发布说明写明目的是防止闭源分发和被恶意修改的版本流出。
- **平台覆盖全：** Windows、macOS、Linux、Android、iOS 五端都有产物，Linux 侧 deb / rpm / AppImage / tar.xz / Flatpak 齐全，Android 还有 F-Droid 渠道。
- **开箱有底：** NewPipe 音频源和 LRCLib 歌词内置，装一个元数据插件就能跑起来，不用先把整套东西配齐。
- **权限设计具体：** 域名白名单、更新二次确认，比「信任所有插件」的做法靠谱。
- **主题是纯数据：** 只读不执行，装第三方主题的风险面比装插件小得多。
- **多人场景可自建：** 房间服务器独立成仓库，愿意自己跑 MQTT broker 就能不经过官方。

**注意事项**

- **插件生态还很薄：** 前述 9 个仓库里，多数是 2026 年 11 月才建的，星数个位数；作者早年发布的 YouTube 音频、DAB Music 等插件大多停在 2025 年底，是否适配 v6 需要自己确认，本文没有逐个验证。
- **列表不审核：** 官方文档自己承认这一点，装插件等于把账号凭据交给对方，非官方插件务必先看源码。
- **「开箱即用」要打折：** 内置只有音频源和歌词，元数据得装插件，第一次启动的体验和传统播放器不一样。
- **音源依赖上游：** 音频走 NewPipe 那套 YouTube 取流逻辑，上游一变就得跟着修；这类用法本身处在平台条款的灰色地带，风险需自担。
- **版本很新：** v6.0.0 发布不到三周，仓库里 434 个开放 issue，稳定性还要观察。
- **桌面 native 构建门槛高：** 约 15 GB 内存、10 分钟的构建，只影响自己编译的人。
- **本文没有实机验证：** 播放质量、插件能否正常取流、Jam 同步延迟，这些问题只能等实际使用后再判断。

## 四、安装方式

### 1. 直接下安装包

v6.0.0 的 Release 挂了 12 个产物，按体积看：Windows 安装包 56.9 MB，macOS 通用 DMG 79.5 MB，Android 全架构 APK 73.1 MB，iOS 的 ipa 42.9 MB，Linux 侧 x86_64 与 aarch64 各有 deb / rpm / AppImage / tar.xz。官网下载页还会给 Windows 的 EXE、WinGet、Scoop、Chocolatey 渠道，macOS 的 Homebrew 渠道，以及 Linux 的 Flatpak 与各发行版仓库。

### 2. 用包管理器

官网按平台列出了渠道名称，官方另有一个 homebrew-apps 仓库托管 Cask 与 formula、一个 winget-pkgs 仓库放 Windows 清单。具体命令以官网下载页当时给出的为准，本文不复述未逐条核对的安装命令。

### 3. 从源码构建

README 给出的开发路径是 Kotlin Multiplatform 工程，需要 JDK 21 跑 Gradle、Rust 工具链，Android 构建还要 Android SDK：

```bash
# 桌面端直接运行（JVM，热重载）
./gradlew :composeApp:run

# Android 调试包
./gradlew :composeApp:assembleStableDebug

# 桌面端安装包（各平台只出自己的格式）
./gradlew :composeApp:packageGraalvmDmg      # macOS
./gradlew :composeApp:packageGraalvmExe      # Windows
```

Linux 侧还要装 VLC 运行时与 WebKitGTK，README 给了 Debian/Ubuntu、Fedora、Arch、openSUSE 四套命令，其中 Fedora 的 `vlc-libs` 需要先启用 RPM Fusion。

## 五、综合评价

Spotube 面对的问题很真实：音乐播放器的功能早就够用了，难的是内容来源既不能写死、也不能默认合法。它给出的答案是解耦——程序内置一个 YouTube 音频源和一套歌词，剩下的元数据、听歌记录、音源全部做成可替换的插件，谁想接什么就自己接。这个方向在架构上是对的，v6 用 Compose Multiplatform 重写、把插件运行时换成 Zipline，也是在为这条路铺更稳的地基。

但它现在还没到「推荐给普通人」的阶段。插件生态只有个位数仓库，元数据必须自己装，官方文档明说列表不审核，这些加在一起意味着用户得先具备判断力，才谈得上使用。真正受益的是两类人：愿意自己挑插件、甚至自己写插件的技术用户，以及想给冷门音乐服务做个客户端却不想从零写播放器的开发者。

还有一个容易被忽略的加分项：许可。从 BSD-4-Clause 主动收紧到 AGPL-3.0-or-later，理由写在发布说明里——防止闭源分发和恶意改版。对一个需要用户交出账号凭据的客户端来说，这种态度比功能列表更值得看。

**一句话评价：** 架构方向正确、许可干净、平台覆盖完整，但插件生态刚起步，适合愿意自己挑源、能判断风险的用户，不适合想装完就听歌的人。

---

*资料来源：*

- [Spotube 官方 GitHub 仓库](https://github.com/team-spotube/spotube)
- [Spotube 官网](https://spotube.org/)
- [Spotube 官方文档](https://docs.spotube.org/)
- [v6.0.0 发布说明](https://github.com/team-spotube/spotube/releases/tag/v6.0.0)
- [插件安装文档](https://docs.spotube.org/installing-plugins/)
- [AGPL-3.0-or-later 许可文件](https://github.com/team-spotube/spotube/blob/master/LICENSE)
