---
title: "Aerial：给国产电视换一块没有广告的桌面，开机直接进自己的 App"
description: "给国产 Android 电视换一块干净桌面的开源项目 Aerial：核心功能、适用场景、机型限制、安装方式与注意事项。"
pubDate: 2026-12-15T08:24:01+08:00
tags: [开源软件, 效率工具, 影音]
---

![Aerial 首页：时钟、天气、壁纸，常用 App 排在屏幕下方的玻璃底板上](/GitBoy/images/aerial-tv-android-tv-launcher-review/01-home.jpg)

国产电视的开机流程，很多人已经习惯了：先看一段开机广告，进到主屏，迎面是一整屏剧集推荐、会员角标和限免入口，想打开自己装的那几个 App，得先往下翻、再找入口。家里电视一年到头其实只用来看几个固定的 App，桌面却被推荐流占满了。想换个清爽的桌面也不容易：国产电视大多只认自家桌面，第三方桌面装上了也当不了默认桌面，待机后还常被系统清掉。

**Aerial 是一款面向国产 Android 电视的开源桌面。** 它参照 Apple TV 的界面思路重做电视主屏：没有广告位、没有推荐流，只有常用 App、壁纸和航拍屏保；不用 root，也不停用系统应用，靠系统的默认桌面设置加一个「桌面守护」来接管主页键和开机入口。项目用 Kotlin 编写，MIT 许可，仓库 14,768 星、1,285 个 fork（2026-12-15 数据），最新版本 v2.29（2026-12-13）。

> 本文依据 Aerial 官方 GitHub 仓库的 README、官网 aerial.qust.me 与 GitHub Releases 发行说明整理，属于资料型使用评价，没有在真实电视上逐项跑过功能；涉及实际效果的地方以官方文档表述为准。文中截图全部取自官方仓库，截图内控制中心显示的是较早的版本号（1.32 / 1.33），与当前最新版 v2.29 有差距，界面细节以实际安装为准。

## 一、核心功能

### 1. 首页：常用 App 成一排，往下才是全部应用

首页最上面是时间、日期和天气，背景是壁纸；第一排常用 App 放在一块玻璃底板上，选中时浮起并带白边，往下是全部 App 的网格。README 写明，小米「应用中心」「米家」这类平时被藏起来的系统 App 也能在列表里找到。

![README 的对比图：左为电视自带的桌面，右为换成 Aerial 之后的首页](/GitBoy/images/aerial-tv-android-tv-launcher-review/02-stock-desktop.jpg)

官方仓库给的这张对比图很直白：电视自带桌面是满屏的剧集海报与会员角标，Aerial 的首页只有壁纸、时钟和一排 App。对只想安静看几个固定 App 的人来说，差别就在这一屏。

### 2. 整理与「开机时打开」

长按 OK 键（或按菜单键）可以移动 App、放进文件夹、隐藏、查看信息、卸载，或者设成「开机时打开」——之后电视开机或待机醒来会直接进入指定的 App 或信号源。隐藏的 App 可以在「个性化」里找回。HDMI 信号源也能固定到首页，并且可以指定它接的是 Apple TV、PlayStation、Switch、Xbox 还是电脑，换成对应图标，名字还能在手机上改。

![往下滚动后的应用网格，中间有一个「系统应用」文件夹](/GitBoy/images/aerial-tv-android-tv-launcher-review/03-app-grid.jpg)

![打开的文件夹：系统自带的 App 可以收进一个文件夹，和 Apple TV 一样按一下打开](/GitBoy/images/aerial-tv-android-tv-launcher-review/04-folder.jpg)

### 3. 控制中心、壁纸与 114 段航拍屏保

在第一排按上键到右上角，打开控制中心：信号源、网络、设置、音量、亮度、个性化都在里面，截图里还显示了「桌面守护已开启」。

![控制中心：信号源、网络、设置、音量、亮度与个性化，底部显示桌面守护状态](/GitBoy/images/aerial-tv-android-tv-launcher-review/05-control-center.jpg)

屏保是 Aerial 的另一处卖点：用 Apple TV 的 114 段航拍影片，电视支持时播放 4K 或 4K 杜比视界，并会标出拍摄地名；也可以换成照片、时钟，或从手机添加的本地视频。据官网常见问题说明，航拍影片直接从 Apple 的服务器播放，1080p、码率约 15–20 Mbps，连不上时会自动改用照片屏保，影片版权归 Apple 所有。

![航拍屏保：画面左下角标注「俯瞰中国广西省龙脊梯田」](/GitBoy/images/aerial-tv-android-tv-launcher-review/06-screensaver.jpg)

壁纸方面，可选必应每日精选、14 张内置壁纸、用手机扫码传上去的照片和视频，或者「航拍壁纸」——停在主屏幕 10 秒后在磁贴背后慢慢播放，按任意键就停在当前画面。个性化里能改每排 4、5 或 6 个 App、单排或双排、时钟大小与位置、App 名称、焦点样式和按键声音；老电视或内存小的电视会自动用「流畅」效果，也可以手动切换。

### 4. 扫二维码，用手机整理主屏

遥控器打字是电视上的老难题，Aerial 的做法是：扫电视上的二维码，手机上出现和电视一样的图标网格，按住拖动排序，点一下就能改名、换图标、放进文件夹或隐藏，也能把 HDMI 等信号源加到主屏，还能传照片和视频、选壁纸、换屏保。手机页最下面有「反馈问题 → 显示诊断信息 → 去 GitHub 反馈」，型号和版本会自动填进机型适配模板。

图标库用的是做好的 16:9 磁贴图，一个 App 可以有好几张，手机页上每张都标了来源：有社区作者画的一套，有 App 自己的 tvOS 版图标，也有 Aerial 自绘的系统 App 图标和当贝桌面的图。

### 5. 桌面守护：不 root 也能接管主页键

国产电视大多只认自家桌面，待机时还会清理第三方 App。Aerial 的办法是用一个无障碍服务：原来的桌面一出现就切回 Aerial，只看哪个窗口在前台，不读屏幕内容；被系统清理后，再靠通知监听让系统把它拉起来，同样不读通知内容。老小米（Android 6）的桌面不报告窗口变化，守护改看系统的用量统计；有些酷开、创维固件不按标准方式启动桌面，守护也认得它们。原生 Android TV 上不需要这些，直接设成默认桌面即可。

官方列出的权限只有四项用途：`WRITE_SECURE_SETTINGS` 用于桌面守护被关掉后重新打开，通知监听用于被杀后拉起，无障碍只看前台窗口，定位只用来显示 Wi-Fi 名称。

## 二、适合哪些使用场景？

- **家里是小米 / Redmi、TCL、创维 / 酷开、索尼、康佳等 Android 电视：** 开机先看广告、主屏全是推荐流，只想留几个常用 App 的，换一个干净桌面就能解决。
- **给长辈用：** 用「开机时打开」把电视设成开机直接进入直播或某个点播 App，少翻几层菜单。
- **不想刷机、不想 root：** Aerial 不动系统应用，只授予几项权限、改桌面与屏保设置，随时可以还原。
- **电视接了游戏机或机顶盒：** HDMI 信号源固定在首页，一键切换到 PlayStation、Switch 或 Apple TV。
- **想让电视当相框或屏保：** 照片壁纸加航拍屏保，省掉再装一个屏保 App。

不适合的情况也写清楚：LG webOS、三星 Tizen、华为鸿蒙智慧屏的系统不同，装不了；Android 4.0 以下的老电视不支持；只肯用 U 盘装 APK、又不愿意用电脑或 Agent 补一次设置的，Aerial 只能当普通 App 用，按主页键还会回到原桌面。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可；仓库 14,768 星、1,285 个 fork（2026-12-15），Kotlin 编写，官网与说明全中文。
2. 更新极勤：GitHub Releases 累计已有 113 个版本，从 v1.20（2026-10-21）一路发到 v2.29（2026-12-13），单是最近一页 100 个版本就覆盖了不到两个月。
3. 不改系统、不用 root、随时可还原；还原只需一条命令，加 `--uninstall` 会连同 Aerial 一起卸载。
4. 安装方式照顾不同条件：可以交给电脑上的 Agent、用 macOS / Linux 一行命令，也可以手动 adb、U 盘安装，或试手机上的 ADB 工具。
5. 兼容性记录透明：README 的机型表按品牌列了 117 条记录（官方说明大多来自用户反馈），其中 80 条标 ✅ 可用、27 条标 ⚠️ 可用但有限制、10 条标 ❌ 暂时接管不了，覆盖小米、TCL、创维、索尼、康佳、海尔、海信、长虹、雷鸟、极米等三十多个品牌与类别；`docs/devices` 下另有 43 份机型笔记和 1 份分品牌 ADB 说明。
6. 社区反馈量大：目前有 360 个未关闭 issue（另有 69 个待合并 PR），已关闭 issue 1,359 个，安装包只有 3.3 MB 左右。

**需要留意**

1. 开机广告是电视固件播的，Aerial 去不掉。它只换桌面：会员、小爱同学、小米账号、有线电视都照常，原来的桌面也能从 App 列表里进（小米影视、PatchWall 从「桌面」磁贴进）。
2. 安装前必须打开电视的 ADB 调试，而各品牌入口差别很大：小米 / Redmi 要在「关于」里连按产品型号进入开发者模式，再到「账号与安全」打开 ADB 调试；TCL / 雷鸟 在「本机信息」里按遥控器上下左右；海信 / Vidda 要进工厂菜单改 To Fac 设置，官方特别提醒反复改可能让 USB 失灵、需要重置电视。OPPO、海尔、原生 Android TV 也各有一套步骤。
3. 部分电视只有无线调试、没有旧式 ADB 端口（例如索尼 BRAVIA 的 Android 14），首次要先用配对码配对；部分 TCL 固件（Q10M、Q10L、鹤 6 Ultra 等）没有配对码入口，只能用数据线连电脑授权一次。小米待机会关掉 ADB，安装脚本加 `KEEP_ADB=1` 会重新打开。
4. 兼容性仍有边界：华为 Vision 智慧屏（HarmonyOS 4.3 的安卓层）控制中心的设置、网络、声音打不开，亮度条调不动，也没有信号源列表；海信 / Vidda 和部分酷开开机会先进原桌面；雷鸟 MT9655 机型暂时接管不了；小米电视 2（Android 4.3）和华为 M330 盒子装了 Lite 版也当不了桌面。
5. Android 4.0–4.4 的老电视要用 Aerial Lite，目前是 1.0 测试版，只在虚拟机和部分新电视上测过，官方写明还没在真实的 4.x 电视上用过；而且没有桌面守护、航拍壁纸、信号源磁贴和应用内升级。
6. 只用 U 盘装完整版 APK，从 1.32 起能在「我的应用」里找到 Aerial 并看到「设为主屏幕」提示，但能不能接管主页键要看电视设置里有没有桌面守护和通知使用权入口，官方给的建议仍是「用电脑装最稳」。
7. 电脑上的代理或 VPN 开着 TUN 模式时可能接管局域网连接，导致 ADB 连不上电视，官方建议先关掉 TUN 再试。
8. 航拍屏保需要联网，走的是 Apple 的服务器（1080p、约 15–20 Mbps）；每日精选图片来自必应。用不了航拍时会退回照片屏保。
9. 许可要分开看：代码是 MIT；界面用的 Inter 字体走 SIL Open Font License；系统 App 图标用 Material Symbols（Apache 2.0）；社区作者画的磁贴图和 tvOS 图标归各自作者；航拍影片版权归 Apple。Aerial 是独立项目，与 Apple、小米、TCL 等公司无关。
10. 没有电脑的用户可以用手机上的甲壳虫 ADB 助手、超级小爱之类工具试装，但官方写明这些工具属用户反馈、仓库未逐一实测；一行命令只覆盖 macOS 与 Linux，Windows 要交给 Agent 或照官方安装说明手动操作。

## 四、安装方式

### 1. 打开电视的 ADB 调试

电脑和电视连同一个网络，在「设置 → 网络 → 已连接的网络」里找到电视 IP。按品牌打开 ADB：小米 / Redmi 走「设置 → 关于 → 连按产品型号 → 设置 → 账号与安全 → ADB 调试」；TCL / 雷鸟 在「设置 → 关于 → 本机信息」快速按遥控器上下左右；原生 Android TV 连按内部版本号 7 次后在开发者选项里开 USB 调试。其余品牌（海尔、海信、OPPO 等）的步骤在 README 与分品牌说明里都有。

### 2. 交给 Agent 或跑一行命令

官方推荐把一段提示词发给能在电脑上运行命令的 Agent（如 WorkBuddy、豆包电脑版、千问电脑版、Trae、Claude Code、Codex），由它读取安装说明并执行；手机上或网页版聊天只会告诉你步骤，不会动手。

macOS 或 Linux 终端可以直接跑一行命令，没有 adb 时脚本会自动下载：

```bash
curl -fsSL https://aerial.qust.me/install.sh | KEEP_ADB=1 TV=192.168.1.20 bash
```

### 3. 手动用 adb 安装

先下载 `aerial-standard.apk`，再逐条执行：

```bash
adb connect 192.168.1.20:5555
adb install -r aerial-standard.apk
adb shell pm grant app.orchard.tv android.permission.WRITE_SECURE_SETTINGS
adb shell cmd notification allow_listener app.orchard.tv/app.orchard.tv.guard.RevivalListener
adb shell appops set app.orchard.tv SYSTEM_ALERT_WINDOW allow
adb shell am start -n app.orchard.tv/.MainActivity
adb shell cmd package compile -m speed -f app.orchard.tv
```

最后一条让 Aerial 在电视上更流畅，要等它显示出来 5 秒后再运行，过程要几十秒。

### 4. 三个 APK 怎么选

- `aerial-standard.apk`（约 3.3 MB）：Android 5.0 及以上先装这个。
- `aerial-guard.apk`（约 3.3 MB）：`standard` 装不上、或电视提示不允许安装桌面类 App 时换它。
- `aerial-lite.apk`（约 1.0 MB）：Android 4.0–4.4 的老电视、老盒子用的 Aerial Lite 测试版，包名 `app.orchard.tv.lite`，没有桌面守护。

也可以只把 APK 拷进 U 盘，用电视自带文件管理器打开安装，适合不折腾电脑的情况。

### 5. 还原

```bash
curl -fsSL https://aerial.qust.me/install.sh | TV=192.168.1.20 bash -s restore
```

在最后加 `--uninstall` 会顺便卸载 Aerial。不能跑 bash 的 Windows，可以按官方安装说明里的逐条 adb 命令还原。

官方项目地址：[github.com/pengchujin/aerial-tv](https://github.com/pengchujin/aerial-tv)

## 五、综合评价

Aerial 解决的是一个很具体的家庭问题：电视买回家只看几个 App，主屏却被推荐流和会员入口占满，想换桌面又受限于国产固件。它的做法并不激进——不用 root、不停用系统应用、不改固件，只是把桌面换掉，再用一个无障碍服务把主页键看住；原来的桌面、会员和小爱同学都留在原地。这种克制的路线，决定了它安装代价不高、还原也容易。

它最值得关注的有两点。一是界面取舍够狠：没有信息流、没有推荐位，首页只留壁纸、时钟和一排常用 App，屏保直接搬来 Apple TV 的 114 段航拍影片。二是适配做得扎实：分品牌的 ADB 步骤、117 条机型兼容记录、43 份机型笔记，还提供交给 Agent 的提示词和还原脚本，把「装电视桌面」这件事的门槛压到了普通用户能接受的程度。

需要清醒看待的是，这是一款两个月前才建仓、版本号几乎天天在跳的新项目，117 条机型记录里仍有 27 条带限制、10 条接管不了；它也不能帮你去掉固件播的开机广告。所以更合适的预期是：把它当成一次低风险的尝试——家里电视在兼容列表里、愿意花几分钟开 ADB，装上用几天，不合适就用一条命令还原。

**一句话评价：** Aerial 是一个免费开源、更新极勤的国产 Android 电视桌面，用不 root 的方式换掉广告和推荐流，代价只是首次安装要按官方步骤打开 ADB 调试。

---

*资料来源：*

- [Aerial 官方 GitHub 仓库](https://github.com/pengchujin/aerial-tv)
- [Aerial 官网](https://aerial.qust.me)
- [官方 Releases 与发行说明](https://github.com/pengchujin/aerial-tv/releases)
- [官方安装说明 site/agent.md](https://aerial.qust.me/agent.md)
- [分品牌 ADB 调试说明](https://github.com/pengchujin/aerial-tv/blob/main/docs/devices/adb-by-brand.md)
