---
title: "Zen Browser：把标签挪到左侧侧栏、按工作区分组的 Firefox 分支"
description: "基于 Firefox 的开源浏览器 Zen Browser，用竖排侧栏、工作区、分屏与 Glance 重做标签管理；本文整理其功能、明确限制与安装方式。"
pubDate: 2026-11-30T09:28:31+08:00
tags: [开源软件, 效率工具, macOS]
---

![Zen Browser 分屏视图：两个页面并排显示](/GitBoy/images/zen-browser-vertical-tabs-review/01-zen-browser-split-view.jpg)

标签开到二十个以上，横向标签栏就只能靠 favicon 认人，标题全部省略号；想把「工作」和「私人」分开，要么再开一个浏览器窗口，要么再建一个 profile，两边书签和登录状态互不相通。浏览器是每天用得最久的软件，标签管理这件事却十几年没什么结构性变化。

**Zen Browser 是一个基于 Firefox 的开源浏览器，重做了标签的组织方式：标签不再横排在顶部，而是固定在左侧竖排侧栏里，再按「工作区」分组、按「要点」常驻、按「分屏」并排。** 它在 GitHub 上有 46,061 个 star，采用 MPL-2.0 许可证，支持 macOS、Windows 和 Linux，最新版本是 1.25b（2026-11-29 发布，基于 Firefox 161.0）。

> 本文依据 Zen Browser 官方文档、官方 GitHub 仓库与 1.25b 发布说明整理，核对时间为 2026-11-30。文中所述功能均能在官方文档或发布说明中对应到原文，属于资料型使用评价；笔者未在自己的机器上长期日常使用，因此不写「实测体验」类结论，界面截图取自官方文档与官网素材。

## 一、核心功能

### 1. 标签竖排：侧栏是主界面，不是附加面板

这是 Zen 与 Firefox 最大的形态差别。所有标签在左侧竖排，能显示完整标题，滚轮一次能扫过十几个；侧栏可以换到右侧（设置里的「Tabs on the right」）。官方 FAQ 里说得很直接：**Zen 在可预见的将来不会支持横向标签**，围绕竖排标签做设计是它的核心选择，不是可选项。

在这套侧栏里，标签被分成几类：普通标签、固定在侧栏的固定标签，以及常驻的「要点」（Essentials）——官网与文档里的 Essentials，相当于一组不会随工作区切换而消失的入口，适合邮箱、日历、IM 这类随时要点的页面。官方文档提到，在要点和固定标签里点击站外链接时，会自动以 Glance 预览打开，而不是直接跳走。

1.25b 的发布说明里还有两处变化值得提：一是新增「Little Zen」，一个更小的窗口形态，可以用快捷键从任何应用里唤起，即使 Zen 没在前台，适合临时查一个东西或者打开别处送来的链接；二是设置界面换成了 Zen 自己的设置窗口，不再借用 Firefox 的偏好设置页。这两项都是刚发布一天的改动，行为细节以官方发布说明为准。

![Zen 的层级示意：窗口、工作区与竖排标签](/GitBoy/images/zen-browser-vertical-tabs-review/05-zen-browser-tab-layout.jpg)

多窗口这块，1.18 之后 Zen 改成了「窗口同步」：同一台设备上开多个窗口，标签状态互相镜像，新建窗口直接继承当前工作区，每个标签仍然只有一个进程，不会因为开了四个窗口就把内存翻四倍；正在别的窗口被选中的标签会显示为暗淡预览。退出时用主菜单的退出项或 `Ctrl`+`Q`，Zen 会记住所有窗口的状态并在下次恢复；1.18 起还加了定期会话备份，文件放在 profile 目录的 `zen-sessions-backup` 里，标签丢了可以手动捞回来。**注意官方明确写了：窗口同步目前只在同一台设备上生效，跨设备同步还在计划中**，现阶段跨设备传标签用 Mozilla 账户的「发送到设备」。

### 2. 工作区：一套标签一个场景，还能绑容器

工作区（Workspaces）解决的是「同一个窗口里塞了三件事」的问题。新建方式：在侧栏点「Default」，再点 `+` 图标；建好之后，各工作区的图标排在侧栏底部，一点即切。

更实用的是和工作区绑定的容器标签（Container Tabs）。容器是 Firefox 已有的机制，同一份 profile 里给出彼此隔离的 cookie 会话，默认有 Personal、Work、Banking、Shopping 四个，可自建，官方文档写明提供 9 种颜色和 13 个图标。给某个工作区指定默认容器后，这个工作区里的登录状态与其他工作区互不干扰——同一个站点，工作和私人账号可以同时在线，不用反复登出。设置里还有一个开关：在工作区之外打开某个容器标签时，自动跳到把该容器设为默认的那个工作区。

![在侧栏里新建与切换工作区](/GitBoy/images/zen-browser-vertical-tabs-review/02-zen-browser-workspaces.jpg)

官方文档也写明了容器的边界：**容器隔离的是 cookie 与浏览会话，不隔离浏览历史和扩展**。指望靠容器做完全隔离的人，得知道这一条。

### 3. 分屏：并排最多四个窗格

分屏（Split View）把两个及以上的标签摆成并排窗格，官方文档写的是最多 4 个。操作方式有三种：把一个标签从侧栏拖到另一个标签的左/右侧，出现分屏占位后松手；右键链接选「Split link in new tab」；1.25b 起还可以按住 `Alt`（macOS 上是 `Option`）点击链接，直接以分屏打开。

分屏生效后，活动标签顶部会出现一条浮层，带拖动手柄 `:::` 和拆出按钮 `‒`，可以把窗格挪到上、下、左、右。键盘党有四个组合：`Alt`+`Ctrl`+`H` 横向、`Alt`+`Ctrl`+`V` 纵向、`Alt`+`Ctrl`+`G` 网格、`Alt`+`Ctrl`+`U` 拆开全部。这些都能在设置的键盘快捷键里改。

### 4. Glance 与紧凑模式：减少「切走再切回」

Glance 是浮在当前页面之上的预览层：**按住 `Alt` 点击链接**就能打开，不占用标签位。浮层左上角三个按钮分别是关闭、升级为新标签、加入分屏；点浮层以外区域即关。触发键可以改成 `Ctrl`+点击或 `Shift`+点击，位置在「设置 > 外观与手感 > Glance」。

紧凑模式（Compact Mode）按 `Ctrl`+`S` 切换，把所有工具栏藏起来，只留网页。右键工具栏的「Compact mode」子菜单里能分别选择隐藏侧栏、隐藏顶栏或两者都隐藏；隐藏后把鼠标移到屏幕边缘就能唤出。习惯键盘的人可以用 `Alt`+`Ctrl`+`S` 常驻式唤出侧栏、`Alt`+`Ctrl`+`W` 唤出顶栏。

![紧凑模式的开关位置与三种隐藏方式](/GitBoy/images/zen-browser-vertical-tabs-review/03-zen-browser-compact-mode.jpg)

### 5. 扩展照旧，主题换成 Mods

Zen 基于 Firefox，所以扩展直接来自 addons.mozilla.org，Firefox 的扩展生态基本能用；但官方文档写明**不支持 Firefox 主题**，因为 Zen 的主题机制与 Firefox 不同。替代品是「Zen Mods」：只改浏览器界面的 CSS 补丁，从 zen-browser.app/mods 挑一个点安装即可，不用改配置文件、不用重启。列表里能看到具体的补丁在解决什么，比如「Sidebar Expand on Hover」让侧栏悬停展开、「No Sidebar Scrollbar」去掉侧栏的滚动条——都是官方没做成开关、社区先做出来的细节。

## 二、适合哪些使用场景？

- **标签长期开二三十个：** 需要看清标题而不是猜图标，需要按场景分组而不是靠记忆找。
- **一台电脑上同时处理工作与私人事务：** 用工作区加容器把两套登录状态隔开，不必开两个浏览器。
- **经常要对照两份资料：** 文档与后台、原文与译文、两个表格，分屏比来回切标签省事。
- **Mac 用户想换掉 Safari 或 Chrome：** 又不想放弃 Firefox 的扩展与隐私设置，Zen 是同一个内核的另一种界面。
- **喜欢折腾界面的人：** Mods 加官方文档里的实时编辑 CSS，比大多数浏览器留的改造空间都大。

如果你只用三五个标签、从不并排看页面，Zen 的竖排侧栏反而会占掉一块横向空间，用原生 Firefox 更省事。

## 三、优点与注意事项

**优点**

1. 免费开源，MPL-2.0 许可证，代码在 GitHub 公开，可自行编译。
2. 竖排标签、工作区、分屏、Glance 都是浏览器原生功能，不是靠扩展拼出来的，稳定性和联动性好于插件方案。
3. 内核跟 Firefox 走：1.25b 已更新到 Firefox 161.0，并同步了 Mozilla 的安全公告。
4. 更新节奏稳定：11 月的版本是 1.24.2b（11 日）、1.24.3b（18 日）、1.25b（29 日），基本一周多一个版本。
5. 文档中英双语、结构清楚，快捷键和功能边界都写明了，不靠视频教程猜。

**需要留意**

1. **没有 DRM 支持。** 官方 FAQ 明确说明 Zen 尚未取得 Widevine 许可，Netflix、Spotify、Disney+、Prime Video、Apple Music、HBO Max 等流媒体在 Windows 与 macOS 上放不了，官方建议换 Firefox 或对应桌面客户端。这一条对很多人是硬门槛。
2. **仍是 Beta 通道。** 版本号带 `b`（1.25b），官网首屏也写着 Beta，功能与界面还会变。
3. **没有移动端，且官方明确短期没有计划。** 手机与电脑之间只能靠 Mozilla 账户同步书签、历史、密码和扩展，不能同步标签与工作区。
4. **横向标签不会回来。** 官方 FAQ 的态度很明确，不接受竖排侧栏的人不必等。
5. **容器不隔离历史与扩展**，只隔离 cookie 会话，别当沙箱用。
6. **Homebrew 的 cask 名是 `zen`，不是 `zen-browser`。** 旧名已改，直接敲 `brew install --cask zen-browser` 会找不到。

## 四、安装方式

### macOS

官方发布的是通用二进制包 `zen.macos-universal.dmg`（230.4 MB，Apple 芯片与 Intel 共用），从 Releases 页面下载安装即可。用 Homebrew 的话：

```
brew install --cask zen
```

### Windows

Releases 里提供 `zen.installer.exe`（x64，114.4 MB）与 `zen.installer-arm64.exe`（109.4 MB，Windows on ARM 用）。

### Linux

Flatpak 最省事，包名是 `app.zen_browser.zen`，在 Flathub 页面点安装，或：

```
flatpak install flathub app.zen_browser.zen
```

也可以走官方 tarball 安装脚本，装到用户目录，不需要 root：

```
curl -fsSL https://github.com/zen-browser/updates-server/raw/refs/heads/main/install.sh | $SHELL
```

装完在 `~/.tarball-installations/zen`。想要每日构建的 Twilight 版，把脚本换成 `install-twilight.sh`，装在 `~/.tarball-installations/zen-twilight`。另有 AppImage 与 tar.xz 可直接从 Releases 下载。

两处路径差异要注意：Flatpak 版的 profile 在 `~/.var/app/app.zen_browser.zen/zen/`，tarball 版在 `~/.zen/`。排查问题、备份会话时找错目录会白忙一场。

![首次启动时的搜索引擎选择页](/GitBoy/images/zen-browser-vertical-tabs-review/04-zen-browser-first-run.jpg)

### 把数据搬过来

Zen 用 Mozilla 账户的 Firefox Sync 同步附加组件、书签、历史、密码等数据：设置里的「Sync」标签页登录 Mozilla 账户，勾选要同步的项目即可。首次启动会让你选默认搜索引擎（Google、DuckDuckGo、Ecosia），之后可以在设置里换。

## 五、综合评价

Zen 做的事说穿了不复杂：把标签从顶部横排搬到左侧竖排，再在工作区、要点、分屏这几层上加组织手段。但浏览器这个品类十几年没人动过基本布局，一旦动对了地方，日常手感的变化比功能列表看起来大得多——标签有标题可读、场景有归属、对照有分屏、外部链接有 Glance 兜一层，这些都是每天要重复上百次的动作。

它的短板也很明确，而且都在官方文档里写着，不是猜测：**没有 DRM，流媒体放不了**；仍是 Beta，界面与功能会变；没有移动端，跨设备只能同步数据不能同步标签。所以它更适合「桌面为主、看得懂 Beta 意味着什么、对流媒体没刚需」的人；如果你每天要在浏览器里看 Netflix，那 Zen 现在不适合当主力。

值得肯定的是它的坦诚：不支持的横向标签、做不了的移动端、拿不到的 Widevine，官方都写在 FAQ 里而不是含糊过去。对一个 4.6 万 star 的社区项目来说，这种把边界摆在明面上的做法，比宣传语更能说明它靠不靠谱。

**一句话评价：** 一个把标签竖排、工作区和分屏做成原生能力的 Firefox 分支，界面思路清晰、更新勤快，代价是暂时没有 DRM、没有移动端，仍处于 Beta。

---

*资料来源：*

- [Zen Browser 官方 GitHub 仓库](https://github.com/zen-browser/desktop)
- [Zen Browser 官网](https://zen-browser.app/)
- [Zen Browser 官方文档](https://docs.zen-browser.app/)
- [Zen 1.25b 发布说明](https://github.com/zen-browser/desktop/releases/tag/1.25b)
- [MPL-2.0 许可证原文](https://github.com/zen-browser/desktop/blob/dev/LICENSE)
