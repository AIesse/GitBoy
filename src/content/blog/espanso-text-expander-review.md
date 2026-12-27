---
title: "Espanso：开源跨平台文字扩展器，敲一串触发词展开常用回复、签名和日期"
description: "Espanso 是 GPL-3.0 开源的跨平台文字扩展器：触发词替换、表单、日期、剪贴板与脚本变量，支持 Windows、macOS、Linux。本文整理核心功能、适用场景、安装方式与 v2.4.1 版本要点。"
pubDate: 2026-12-27T08:20:18+08:00
tags: [开源软件, 效率工具, 工具]
---

![Espanso 官方表单示例：填好称呼、从下拉里选一句，提交后整段客服回复直接落到光标处](/GitBoy/images/espanso-text-expander-review/01-form.jpg)

每天在聊天窗口、邮件和工单系统里重复敲同样的内容：问候语、公司地址、退款说明、今天的日期、刚复制过来的订单号。系统自带的短语输入往往只在某一个软件里生效，换到浏览器或另一个聊天工具就失灵；复制粘贴能顶一阵，但每次都要回去翻记录。如果有一个工具能在任何输入框里，把你敲下的一串短字符替换成整段文字、当前日期，或者一段刚算出来的结果，重复劳动就能省掉一大截。

**Espanso** 就是这样的开源文字扩展器（Text Expander）。它用 Rust 编写，采用 GPL-3.0 许可，在 Windows、macOS、Linux 上提供同一套体验：你在任何程序里敲下预设的「触发词」，它就按规则把内容替换成别的文本、图片、日期、剪贴板内容或脚本输出。项目由 Federico Terzi 创建于 2019 年，目前由一个小团队维护，GitHub 仓库 `espanso/espanso` 有 15,021 Star、524 Fork，最新正式版为 v2.4.1（2026-09-02 发布），上一版 v2.4.0 发布于 2026-07-21。官方反复强调的定位是隐私优先：配置和展开都在本机完成，不依赖云端账号。

> 本文属于资料型评价，内容依据 Espanso 官方 GitHub 仓库、官网文档（espanso.org/docs）、安装说明与 v2.4.0 / v2.4.1 发布说明整理，配图前三张与脚本表单图取自官方文档与官网素材，流程图和用法图为自绘示意。本文没有在作者电脑上实际安装运行，具体行为与平台差异请以官方文档为准。

## 一、核心功能

### 1. 触发词替换：静态文本、整词触发与大小写传播

这是 Espanso 最基础的用法：在「匹配（Match）」里把触发词和替换内容成对写进 YAML 配置文件，保存后它自动重载。官方文档给出的最小示例是 `:espanso` 展开为 `Hi there!`，自己加一条签名也很直接：

```yaml
matches:
  - trigger: ":br"
    replace: "Best Regards,\nJon Snow"
  - triggers: [":test1", ":test2"]
    replace: "These both expand to the same thing"
```

除了静态替换，匹配还带几项实用开关。`word: true` 让触发词只在作为独立单词时生效——把 `ther` 纠正成 `there` 不会误伤 `other`；官方还给出 `left_word` / `right_word` 用于只匹配词首或词尾，`word_separators` 可自定义哪些字符算分隔符。`propagate_case: true` 会按你输入的写法保留大小写（`Alh` → `Although`，`ALH` → `ALTHOUGH`），多词内容还能用 `uppercase_style: capitalize_words` 让每个词首字母大写。替换文本里写 `$|$` 可以指定展开后光标停在哪里，例如 `<div>$|$</div>` 直接把光标放进标签中间；同一个触发词写了多条匹配时，Espanso 会弹出选择框让你挑一条，而不是随机覆盖。

### 2. 表单：把整段回复做成可填空的模板

只会替换固定文本还不够用，Espanso 的「表单（Form）」可以让一条匹配先弹出小窗口收几个参数，再拼出结果。写法是声明 `form` 而不是 `replace`，用双方括号标出字段：

```yaml
  - trigger: ":greet"
    form: |
      Hey [[name]],
      Happy Birthday!
```

默认是单行输入框，在 `form_fields` 里可以给字段加 `multiline: true` 变成多行文本框，官方文档列出的控件还包括下拉选择框（choice box）和列表框（list box）。填完点 Submit 或按 Ctrl+Enter，内容就会插入当前光标处；表单的最大宽高还能用 `max_form_width`（默认 700 像素）和 `max_form_height`（默认 500 像素）限制。对经常写客服回复、邮件模板的人来说，这相当于把常用话术做成填空题，而不是在文档里翻来覆去地改称呼。

![官方文档里的表单调用脚本示例：表单中列出文件供选择，提交后作为脚本参数继续处理](/GitBoy/images/espanso-text-expander-review/04-script-form.jpg)

### 3. 变量与扩展：日期、选项、随机、剪贴板、Shell 和脚本

动态内容的来源是「变量（vars）」加「扩展（extensions）」。官方文档列出的扩展类型包括日期（date）、选项（choice）、随机（random）、剪贴板（clipboard）、回显（echo）、Shell、脚本（script）和表单（form）。比如一条自动填当前时间的匹配：

```yaml
  - trigger: :now
    replace: It's {{mytime}}
    vars:
      - name: mytime
        type: date
        params:
          format: "%H:%M"
```

日期扩展支持格式串和 `offset` 偏移，官方示例里 `86400` 就是明天、`-86400` 是昨天；v2.3.0 加入 `tz` 参数后还能按 IANA 时区生成时间，v2.4.0 又补上了动态 offset 变量。`clipboard` 把当前剪贴板内容带进替换文本，典型例子是复制链接后敲 `:a` 直接拼出 `<a href="...">`；`random` 从一组候选里随机挑一句，避免天天发同一句问候；`shell` 执行命令并取回输出（官方举例是 `:ip` 调 curl 取公网 IP），`script` 则用任意语言写脚本文件，通过 `args` 把解释器和脚本路径传进去。较长的重复内容还可以在 `global_vars` 里定义一次，被多条匹配共用。官方文档同时注明，改写、大小写和变量这些能力都按匹配独立配置，展开出来的文本不会再次触发新的展开。

![自绘示意图：一次展开的四个步骤——敲触发词、匹配并计算变量、写回光标、可即时撤回（依据官方文档整理）](/GitBoy/images/espanso-text-expander-review/05-flow.jpg)

### 4. 搜索栏、托盘开关与撤回

记不住触发词也能用：按 `Alt+Space`（macOS 上是 `Option+Space`）呼出搜索栏，按内容或触发词筛选，选中即插入；Windows 和 macOS 的托盘图标菜单里也有「Open Search bar」，Linux 上该入口不可用。搜索栏本身可配置：`search_shortcut` 换快捷键或设为 `off`，`search_trigger` 设成某个字符串（如 `.search`）后敲它就能唤起，匹配里写 `label` 和 `search_terms` 可以让条目更好找。在搜索栏里输入 `>` 开头还能看到控制与报告类命令。

![官方搜索栏截图：按关键词筛出匹配，右侧标出触发词与 Alt+数字 快捷序号](/GitBoy/images/espanso-text-expander-review/02-searchbar.jpg)

后悔药也准备好了：刚展开完立刻按 Backspace，Espanso 会把触发词恢复出来（`undo_backspace` 默认开启，官方注明部分平台或配置下不可用）；托盘菜单或 `toggle_key` 双击热键可以临时停用展开，避免在密码框之类的地方误触。默认 `backend: auto` 会在模拟按键和剪贴板粘贴之间自动选择，官方文档写明超过 100 个字符（`clipboard_threshold`）默认改用剪贴板，且 `preserve_clipboard` 默认会尝试还原你原来的剪贴板内容。

### 5. 包管理器、Hub 商店与应用专属配置

不想从零写规则，可以用内置包管理器从官方 [Espanso Hub](https://hub.espanso.org/) 装别人做好的包，常用命令如下：

```bash
espanso install basic-emojis
espanso install <package_name> --version <package_version>
espanso package list
espanso package update all
espanso uninstall lorem
```

官方文档说 Hub 里的包由团队人工审核，装完的包和你的 YAML 匹配放在同一个 `packages` 目录下，可用 `espanso path packages` 查看路径。另一个贴近日常的机制是「应用专属配置」：在 `config` 目录新建一份带筛选规则的配置，比如只在 Telegram 里禁用 Espanso，或只在某个编辑器里启用某组代码片段。

```yaml
filter_exec: Telegram
enable: false
```

筛选规则有 `filter_exec`（按可执行文件路径）、`filter_title` 等，还能用 `extra_includes` 把一组匹配只引入指定应用；未写到的选项自动继承 `default.yml`，官方用一张继承图讲清了这件事。Espanso 还为 Linux 和 Windows 上的一些终端内置了补丁（patches），自动调整粘贴快捷键和延迟；如果补丁与你的习惯冲突，可以在应用专属配置里用 `apply_patch: false` 关掉。需要留意的是，官方文档在应用专属配置页明确标注 Wayland 下暂不支持该功能（v2.4.0 的发布说明提到为 wlroots 系合成器增加了应用信息提供器，但文档口径尚未同步）。

![官方配置继承示意图：specific.yml 只覆盖它改动的选项，其余选项沿用 default.yml](/GitBoy/images/espanso-text-expander-review/03-config-inheritance.jpg)

## 二、适合哪些使用场景？

- **客服、销售和行政人员**：把退款说明、报价抬头、会议纪要模板做成表单加触发词，填两个空就生成整段回复，不必反复复制改名字。
- **每天处理大量邮件的人**：签名、地址、免责声明、跟进话术写成独立匹配，用 `Alt+Space` 搜索栏按名称挑选，比记十几条触发词更现实。
- **需要频繁插入日期时间的人**：`:now`、`:today`、`:tomorrow` 直接用日期扩展生成，支持自定义格式、偏移和指定时区，不会再把「今天」写成上周的日期。
- **经常在多个系统间切换的人**：Windows、macOS、Linux 都有对应安装包，配置文件都是 YAML，官方文档给了用符号链接或 `--unmanaged` 指向云盘目录来同步配置的方法。
- **常做重复文本整理的人**：把刚复制的内容用 `clipboard` 包进固定格式，或者用 Shell / 脚本把处理结果直接贴到光标处，省掉开终端再复制一次的步骤。
- **想给自己做自动纠错的人**：`word: true` 加上个人常打错的词表，只在独立单词出现时替换，不会干扰正常输入。

![自绘示意图：普通人最常用的六类展开场景——表单、签名、日期、剪贴板与脚本、整词纠错、多选项](/GitBoy/images/espanso-text-expander-review/06-uses.jpg)

## 三、优点与注意事项

**优点**

- **开源且许可清晰**：GPL-3.0 许可，源码完整公开，GitHub 上 1.5 万 Star，创建于 2019 年并持续维护，2026 年 7 月和 9 月分别发布了 v2.4.0 与 v2.4.1。
- **跨平台一份思路**：Windows、macOS、Linux 都用同一套 YAML 匹配与配置结构，官方为三端各自提供安装说明，Linux 还区分 X11 与 Wayland 给出对应包。
- **隐私优先、纯本地**：README 写明 100% 本地运行、无追踪，配置和展开不需要注册账号或联网；v2.4.0 加入的用量统计是可选（opt-in）功能。
- **能力不限于文本替换**：静态替换、整词触发、大小写传播、光标定位、表单控件、日期与随机、剪贴板、Shell 和任意语言脚本，常见重复输入场景基本都覆盖到了。
- **有包商店和社区工具**：hub.espanso.org 的包可直接用 `espanso install` 安装；官方文档还收录了第三方免费编辑器 EspansoEdit 和 AutoHotkey 转换器等社区工具，并注明这些不是官方支持的项目。

**注意事项**

- **规则要自己写 YAML**：匹配和配置都是文本文件，官方没有内置图形编辑器，第一次用需要按文档编辑 `match/base.yml` 或 `config/default.yml`（`espanso edit` 只是调用系统默认文本编辑器）；不想手写的话可以装官方 Hub 的包，或使用第三方工具。
- **系统要求与权限**：Windows 需 10 或更高版本、目前仅 x64（官方称 ARM 支持在计划中）；macOS 支持 10.13 及以上、Intel 与 Apple Silicon 通用包，首次运行需在系统设置里授予辅助功能权限，官方提醒从旧版升级到 v2.4.1 后若权限项看起来还开着但展开失效，需要用 `tccutil reset` 重置权限再重新授权；Windows 安装包由 SignPath 签名，官方仍提示可能遇到 SmartScreen 提示。
- **Linux 两套环境体验不同**：X11 下提供 DEB、AppImage 与 Terra 的 RPM 包，Wayland 安装说明直接写明支持仍属实验性——非美式键盘布局需手动指定、GNOME 下用剪贴板方式可能有闪烁、换键盘后要手动 `espanso restart`，且应用专属配置在 Wayland 下暂不支持。
- **需要剪贴板或按键模拟**：默认自动在模拟按键与剪贴板之间切换，个别应用可能需要手动调整 `backend`、`inject_delay` 等选项；官方也说明撤回（Backspace 撤销）在某些平台或配置下不可用。
- **第三方内容按其自身条款**：GitHub 仓库本体是 GPL-3.0，Hub 上的包、社区编辑器与脚本由各自作者维护，使用前以对应项目页面为准。

## 四、安装方式

官方文档为三个平台提供了现成安装包和包管理器命令，具体选项如下。

### 1. Windows

兼容 Windows 10 及以上、目前仅 x64，提供安装版和便携 ZIP 两种形式；也可以走命令行包管理器：

```powershell
winget install --id=Espanso.Espanso -e
```

```cmd
choco install espanso
```

```powershell
scoop bucket add main
scoop install main/espanso
```

安装后托盘区会出现 Espanso 图标，官方入门教程建议打开记事本输入 `:espanso`，看到 `Hi there!` 就说明已正常工作。

### 2. macOS

支持 macOS 10.13 及以上，Intel 和 Apple Silicon 共用一个 Universal 镜像，下载 DMG 后拖进「应用程序」即可；用 Homebrew 安装则执行：

```bash
brew install espanso
```

启动后会出现在菜单栏，第一次需要按提示在「系统设置 → 隐私与安全性 → 辅助功能」里授权。

### 3. Linux

安装前先用 `echo $XDG_SESSION_TYPE` 确认会话是 X11 还是 Wayland。Ubuntu / Debian 推荐对应会话的 `.deb` 包（v2.4.1 的发布资产里同时提供 `espanso-debian-x11-amd64.deb` 与 `espanso-debian-wayland-amd64.deb`），Fedora 可用 Terra 仓库的 RPM，其他发行版 X11 下推荐 AppImage，或按源码编译；仓库里也提供 snapcraft.yaml 打包配置。装好后可在终端用 `espanso status` 确认守护进程状态。

### 4. 第一次上手

安装完成后，配置目录位于：Windows `%APPDATA%\espanso`、macOS `$HOME/Library/Application Support/espanso`、Linux `$XDG_CONFIG_HOME/espanso`，用 `espanso path` 可以直接查到；里面 `config/default.yml` 管行为，`match/base.yml` 放匹配。改完保存会自动重载，也可以用命令控制：

```bash
espanso edit
espanso restart
espanso cmd toggle
espanso match list
espanso match exec -t :br
```

官方仓库地址：[github.com/espanso/espanso](https://github.com/espanso/espanso)

## 五、综合评价

Espanso 解决的问题很朴素：把你在任何输入框里都要重复敲的内容，压缩成一串短触发词，而且这份规则由你自己写、存在自己电脑上。它的能力边界也很清楚——不是只做文本替换，表单、日期、剪贴板、Shell 和任意语言脚本都能挂进来；同时它保持了文件式配置和包管理器，既能自己从零写几行 YAML，也能从 Hub 装现成的包。对每天要发大量重复回复、处理邮件和填模板的普通办公用户来说，它是少数值得花半小时学会的开源效率工具。

需要接受的现实是前期要动手：没有内置图形编辑器，规则要按文档写 YAML；macOS 要处理辅助功能权限，Linux Wayland 还在实验阶段。但如果你的工作里确实存在「每天敲同样的话」这块痛点，Espanso 给出的方案成熟、跨平台、免费且开源，装一次就能长期省事。

**一句话评价：** 用一份本地 YAML 把常用回复、签名、日期和脚本输出都变成触发词，Espanso 是跨平台文字扩展里功能最全、资料也最完整的开源选择。

---

*资料来源：*

- [Espanso 官方 GitHub 仓库](https://github.com/espanso/espanso)
- [Espanso 官网与文档](https://espanso.org/docs/)
- [Espanso 入门教程（Getting Started）](https://espanso.org/docs/get-started/)
- [Espanso Matches 与表单文档](https://espanso.org/docs/matches/forms/)
- [Espanso v2.4.1 发布说明](https://github.com/espanso/espanso/releases/tag/v2.4.1)
- [Espanso GPL-3.0 许可证](https://github.com/espanso/espanso/blob/dev/LICENSE)
- [Espanso Hub 包商店](https://hub.espanso.org/)
