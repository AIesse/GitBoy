---
title: "CleanYourTV：用一台电脑关掉电视的广告与预装软件"
description: "开源电视清理工具 CleanYourTV：通过局域网 ADB 停用 Android TV 与 Google TV 上的广告、遥测和预装应用，再装一个 609 KB 的干净桌面。功能、场景、注意事项与安装方式。"
pubDate: 2026-12-11T08:23:32+08:00
tags: [开源软件, 效率工具, 教程]
---

![清理前后的电视首页对比：左边是带赞助广告的原厂首页，右边是清理后只剩四个常用应用的干净桌面](/GitBoy/images/cleanyourtv-android-tv-debloat-review/01-before-after.jpg)

电视开机要先等一段广告，进首页又是一整块「为你推荐」，往下翻还夹着购物、游戏中心和自家应用市场的入口。预装的应用删不掉，最多只能停用，停用以后首页那排图标照样在，点进去还是跳广告。想找自己装的那几个视频 App，得在别人的推荐位里翻。这套体验不是某一家的毛病，而是 Android TV 和 Google TV 生态的默认状态。

**CleanYourTV 是一套跑在电脑上的开源工具加一个很小的原生桌面**：它利用电视自己提供的调试通道连上去，把厂商的广告服务、遥测和用不着的预装应用「停用」，再装一个仿 Apple TV 风格的干净桌面并设为默认首页。全程不需要 root、不需要刷机、不需要拆机接串口，也没有卸载任何系统应用，一条恢复命令就能回到原样。

> 本文依据 CleanYourTV 官方仓库的 README（含仓库内的简体中文版）、`docs/` 目录下的官方文档、Releases 发布说明与仓库内的机型清单整理。作者没有在真实电视上执行完整清理流程，因此这是一篇资料型评价，文中功能、限制和数字均以官方材料为准，不对实际清理效果做实测结论。

## 一、核心功能

### 1. 停用，而不是卸载

这是整个项目最值得说的一点。它用的是 Android 自带的 `pm disable-user`，效果等同于在电视「设置 → 应用」里点「停用」，而不是删除。所以恢复脚本才有可能把电视还原——被停用的包还在系统里，重新启用即可。

流程是三步：先备份当前的包列表与相关设置，再按机型清单批量停用，最后安装新桌面并接管 Home。仓库为每个贡献过清单的机型建了一个目录，`examples/` 下目前有 548 个机型文件夹，README 首页标称覆盖 548 款机型、149 个品牌；分区统计里 TCL 95 款、索尼 54 款、小米 47 款、飞利浦 27 款、海信 21 款、创维 20 款，另有 Redmi、雷鸟、Vidda、CHiQ 等国行常见品牌。清单是纯文本，一行一个包名，带注释说明这个包是什么、为什么要停，想保留哪一项注释掉即可。

官方文档对「停用」的边界写得很实在：它承认无法判断某个包的真实意图。`tools/privacy.py` 会把电视实际声明的语音、内容识别和遥测候选连同证据一起列出来，但文档同时写明，权限扫描会列出几十个声明了录音权限却什么都不录的系统包，而内容识别客户端甚至不需要录音权限就能看屏幕——所以这个工具能给的是证据，不是结论。

![原厂 Google TV 首页：顶部一整块 Sponsored 赞助内容，下面则是平台与厂商塞进来的推荐行](/GitBoy/images/cleanyourtv-android-tv-debloat-review/02-stock-home.jpg)

### 2. 一个 609 KB 的桌面

新首页是仓库里用纯 Java 写的原生启动器，构建出来的安装包约 609 KB，目标是最低 1 GB 内存的电视：没有模糊效果、没有视频壁纸、不申请网络权限、没有后台服务。界面照着 Apple TV 的思路做：纯黑背景，底部一条圆角色带放四个常用应用，顶部用大字显示当前聚焦应用的名称，背后一层取色自该应用横幅的环境光；按向下键，其余应用从网格里滑上来；输入源、网络和设置是三个毛玻璃按钮。问候语、细线时钟和日期用 Outfit 字体，配套一个缓慢漂移的时钟屏保，避免长时间静止烧屏。

可调的东西不少：`config.xml` 里配 dock 顺序、隐藏的应用、每行 4 到 7 个图标、Live TV 用哪个应用、是否减弱动效；长按 OK 能唤出「加入 dock / 移动 / 应用信息」的菜单；可选的应用库能浏览所有已安装应用，一键放回首页。桌面自带 36 种语言，`launcher/app/src/main/res` 里有 `values-zh-rCN`，简体中文界面是齐的。电视端要求 Android 8.0（API 26）以上。

细节上能看出作者是拿真遥控器在调：原厂桌面被停用后，遥控器上的 Input、YouTube 和齿轮键仍然可用；HDMI 口的名字直接沿用电视系统里的命名，所以「HDMI 2」会显示成你给机顶盒起的名字；其他应用可以提供自己的桌面卡片，但每一张都要你点同意才会出现。

![安装后的首页：深色背景、四个常用应用组成的 dock，右上角只有输入源、网络和设置](/GitBoy/images/cleanyourtv-android-tv-debloat-review/03-new-home.jpg)

### 3. 可回退

`tools/disable.sh` 动手之前，会先把电视当时的包状态写进用户目录下的 `~/.cleanyourtv/`。`tools/restore.sh` 读这份记录，把停用过的包重新启用，Home 交还给原来那个组件；你自己早就停用的包不会被它顺手打开。桌面包本身不会被自动卸载，要删就去电视的设置里删。

Google TV 上恢复时得指定原来的桌面包名（`com.google.android.apps.tv.launcherx`），这一点 README 单独写了。就算电脑和脚本都不在了，电视自己的「设置 → 应用」页面也能把包一个个重新启用，这是最后一道保险。

### 4. 固件更新之后能对回来

电视推送系统更新后，更新会装在被清理过的系统之上：清单里的包会重新出现，Home 会回到原厂桌面，还会多出一批新预装、任何清单里都没有。这时候不用重来一遍：重新打开调试，用 `tools/check.py` 拿已应用的清单和电视当前状态比对，加 `--fix` 把差异补回去。官方文档里还提到可以配一个每周检查。多数清单保留了系统更新服务，所以更新照常推送；少数清单把更新服务也停用了，那就需要手动重新启用才会收到新固件。

### 5. 主题、模块和工具链

仓库自带 35 个主题，从 `default` 到 `aurora`、`glass`、`retro`、`six-columns`，靠 `tools/theme.sh` 推一个 `config.json` 过去就能换配色、壁纸、dock 和列数，不用重新编译。想用自己的照片当背景，`tools/wallpaper_prep.py` 会裁成 16:9、压到 1280×720、把画面本身调暗，改好的文件塞进主题目录即可，原图不动。

工具链也比一般「一键脚本」透明：`tools/tv.py` 是一个纯 Python 的 ADB 客户端，能执行 shell 命令、批量推送、拉文件、重启、截图，在系统 `adb` 被拦的环境里也能用；`tools/bench.py` 量按键延迟、掉帧、冷启动和返回首页的耗时，以及桌面的空闲 CPU 与内存占用；`tools/docker-build.sh` 用 Docker 构建桌面，本机只需要装 Docker；每个脚本旁边都有 PowerShell 版本，Windows 用户不必先进 WSL。

![输入源面板：HDMI 口下面直接写着接的是什么设备](/GitBoy/images/cleanyourtv-android-tv-debloat-review/04-inputs-menu.jpg)

## 二、适合哪些使用场景？

- **家里的 Android TV 或 Google TV 广告太多**：开机广告、首页推荐位、预装的购物和游戏中心，想一次性收拾干净。
- **电视内存小、越用越卡**：1 GB 或 1.5 GB 内存的老电视，原厂桌面本身就吃资源，换一个 609 KB 的桌面能立刻轻一截。
- **想给电视做一个干净的客厅入口**：家里老人小孩用，首页只留四个常用应用，不用在一堆推荐里找。
- **不想删东西，只想让它闭嘴**：停用是可逆的，适合「先试试看，不行再还原」的心态。
- **帮亲戚朋友家的电视做一次清理**：官方文档给了 Tailscale 的方案，不用跑到对方家里，也不用在路由器上开 ADB 端口。
- **想给自己电视型号贡献一份清单**：仓库最缺的就是新机型的测试清单，投一份能让下一个同型号的人少走弯路。

不适合的情况也很明确：如果电视是三星 Tizen、LG webOS、Roku、Vizio 或者海信 VIDAA，这些系统根本没有 ADB，工具跑不起来，官方只给了用遥控器逐项关追踪的指南。如果只是想「装一个第三方桌面」，那直接用 `aerial-tv` 这类启动器安装包更省事——CleanYourTV 的价值在于清理那一半。

![Aurora 主题：同一套桌面换配色和壁纸，靠一个 config.json 推送，不需要重新编译](/GitBoy/images/cleanyourtv-android-tv-debloat-review/05-aurora-theme.jpg)

## 三、优点与注意事项

**优点**

1. 免费开源，仓库 `LICENSE` 原文是 MIT，没有账号体系，不依赖任何云服务，脚本全在本地跑。
2. 处理方式是「停用」而非删除，动手前留状态记录，一行命令还原，这条设计比功能多少更重要。
3. 机型清单厚且真实：548 款机型、149 个品牌，清单里连「这个固件上默认输入法指向了没安装的百度输入法」这种坑都写在注释里。
4. 桌面足够小：609 KB、纯 Java、不申请网络权限、没有后台服务，明确对着 1 GB 内存的电视优化，还带简体中文界面。
5. 维护非常勤：v3.5.0（11-14）、v3.6.0（11-20）、v3.7.0（12-08）一个月三个版本，最新一版加到了 36 种语言，仓库 12-10 仍有提交。
6. 文档密度高：安装、恢复、固件更新、常见故障、隐私审计、远程协助各有独立文档，中文版 README 单独维护。

**需要留意**

1. 核心流程要求一台和电视同一局域网的电脑，还要开终端敲命令，官方推荐配一个编程助手来跑。不碰命令行的话，得用社区做的桌面 App，而那些是独立项目，不由官方维护。
2. 构建桌面需要 Python 3、JDK 17 到 22（含 `jlink`）和 Android SDK platform 34 与 build-tools 34.x。官方明确说 JDK 23 及以上会让 Gradle 8.9 报错，这一步最容易卡住新手。
3. 平台支持有硬边界：只覆盖 Android TV 与 Google TV；Fire TV 只能做清理那一半，因为 Fire OS 不让第三方桌面接管 Home（部分机型可以用 `stock_home_redirect` 让桌面浮在上面）；少数国行 TCL 机型直接拒绝安装任何第三方桌面，清单开头就写明了。
4. 停用有风险，官方也不回避：停错组件可能让某项功能不可用，所以要求小批量应用、随时准备恢复脚本；万一电视连设置都进不去，最后手段是恢复出厂。
5. 机型清单是社区贡献的，同型号不同固件的包名并不一致。小米电视 4A 的清单里就写了两版固件的差异，还有「Netflix 和 Prime Video 停用后每次重启会自己回来」这种只能靠隐藏图标绕过的怪问题——用之前最好先核对自己电视的固件版本。
6. 改电视软件可能影响保修，官方在 Legal 一段里写清楚了：只在你自己拥有的电视上、自担风险地运行。
7. 项目与任何电视厂商无关，不包含任何厂商固件或 APK，这一点容易被各种同名站点混淆，README 专门点名了几个非官方域名。

## 四、安装方式

### 1. 准备

一台和电视连同一个 Wi-Fi 的电脑，加上 Python 3。要装桌面的话还需要 JDK 17 到 22，以及 Android SDK platform 34 和 build-tools 34.x。macOS 上可以一次装齐：

```bash
brew install openjdk@17 android-commandlinetools
sdkmanager "platforms;android-34" "build-tools;34.0.0"
```

然后在电视上打开调试：设置 → 设备偏好设置 → 关于 → 在「版本号 / Build」上连按七次 → 返回进开发者选项 → 打开 USB 调试；如果另有「网络调试」或「ADB 调试」开关，也一并打开。菜单名字各机型不同，索尼部分机型在「设置 → 系统 → 关于 → Android TV OS 版本」里。

### 2. 用编程助手跑（官方推荐路径）

先克隆仓库，用编程助手打开这个目录，再把仓库里的 `PROMPT.md` 交给它，填上电视型号。助手会直接调用仓库自带的 `tools/disable.sh` 和 `launcher/build-and-install.sh`，备份、默认桌面保护和恢复记录都在里面，不会另写一套。按官方说法，以这个仓库为上下文，整个过程大约十五分钟。

```bash
git clone https://github.com/Gathin23/cleanyourtv
```

### 3. 自己敲命令

不想用助手就直接跑，和助手做的是同一件事：

```bash
python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt
export TV_HOST=192.168.1.50

tools/venv/bin/python -I tools/tv.py --probe                 # 看型号、Android 版本、固件
tools/disable.sh examples/xiaomi-mi-tv-4a/debloat.txt        # 应用一份机型清单
tools/venv/bin/python -I tools/check.py examples/xiaomi-mi-tv-4a/debloat.txt   # 更新后比对
tools/restore.sh examples/xiaomi-mi-tv-4a/debloat.txt        # 一行还原
launcher/build-and-install.sh                                # 构建桌面并接管 Home
```

Windows 用户每个脚本都有 PowerShell 版：

```powershell
python -m venv tools\venv; tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost 192.168.1.50
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost 192.168.1.50 examples\xiaomi-mi-tv-4a\debloat.txt
```

顺序上有一条硬规矩：**先装好新桌面、确认它已经接管 Home，再去停用原厂桌面**。装桌面的脚本会自动排这个顺序，手动操作时就得自己守住，否则 Home 可能落到一个工厂测试应用上。

![一次清理经过的三步：电视打开调试、电脑或手机连上、停用并换桌面](/GitBoy/images/cleanyourtv-android-tv-debloat-review/06-flow.jpg)

### 4. 不想碰命令行

官方 README 列了四个社区 App，都是第三方开发者基于这份清单做的桌面程序，跑在电脑或安卓手机上，先给你看计划再动手：

- **CleanMyTV**：Mac、Windows、Linux
- **Tellyscope**：安卓手机
- **Clean Your TV app**：安卓手机
- **TidyTV**：安卓手机，上了 Google Play

这四个是独立项目，各有各的许可证，出问题要在各自的仓库里报。官方也明确说了不隶属、不背书。

### 5. 清理之后

保留好你应用的那份清单文件，它是恢复的依据。电视推送固件更新后重新打开调试，跑一次 `check.py`，加 `--fix` 把差异补回去。真要退出，`restore.sh` 还原停用项，再去电视设置里卸载桌面包。

## 五、综合评价

电视上的广告和预装，本质上是一个「你没有管理权限」的问题：应用能停用，但停用之后首页仍然是厂商的首页，推荐位照旧，图标照旧。CleanYourTV 的做法是把这件事拆成两半——用 Android 自己就有的停用权限把噪音关掉，再把这个空缺用一个 609 KB 的原生桌面填上。前者靠的是几百份真实机型的清单，后者靠的是对电视这种 1 GB 内存、只有方向键的设备的取舍：不要模糊、不要视频、不要联网。

它最大的说服力不在功能列表，而在可逆性：动手前写记录、停用而非删除、一行命令还原、更新后能比对补回。这个设计让「改电视」从一件需要胆量的事，变成一件可以先试再决定的事。加上 MIT 许可、无账号、无云依赖，对有洁癖的客厅来说是个很合适的方案。

代价也很清楚：它不是一个双击安装的消费级软件，核心路径要一台电脑加终端，构建桌面还要凑齐 JDK 和 SDK。国行用户尤其要先确认自己的电视在清单里、固件版本对得上，再动手。

**一句话评价：** 把「电视广告关不掉」这个死结拆成了停用加换桌面两步，清单厚、可回退、桌面小，代价是需要一点动手能力。

---

*资料来源：*

- [CleanYourTV 官方 GitHub 仓库](https://github.com/Gathin23/cleanyourtv)
- [CleanYourTV 官网](https://cleanyour.tv)
- [官方简体中文使用指南（README.zh-CN.md）](https://github.com/Gathin23/cleanyourtv/blob/main/README.zh-CN.md)
- [官方 Releases 与版本说明](https://github.com/Gathin23/cleanyourtv/releases)
- [官方常见问题（docs/faq.md）](https://github.com/Gathin23/cleanyourtv/blob/main/docs/faq.md)
- [官方机型清单查询页](https://cleanyour.tv/tvs)
- [MIT 许可证原文（LICENSE）](https://github.com/Gathin23/cleanyourtv/blob/main/LICENSE)
