---
title: "draw.io：免费开源的流程图与架构图工具，离线可用、中文界面，导出图片还能再编辑"
description: "draw.io 桌面版是 GPL-3.0 开源的跨平台流程图与架构图工具：离线运行、界面支持中文，内置 AWS、Azure、UML 等形状库，支持 Mermaid、SQL、CSV 转图表，导出 PNG、SVG、PDF 时还能把源文件嵌进去继续编辑，并提供命令行批量导出。"
pubDate: 2026-12-31T08:15:37+08:00
tags: [开源软件, 效率工具, 工具]
---

![draw.io 官方截图：Classic 主题下的编辑界面，左侧是 AWS 形状库，右侧是格式面板](/GitBoy/images/drawio-desktop-diagram-tool-review/01-classic-editor.jpg)

做方案、写汇报、给客户讲系统，几乎都绕不开一张流程图或架构图。麻烦往往不在画，而在工具：专业绘图软件要授权，换台电脑就找不到文件；网页工具画完要先登录、图纸传到别人的服务器，公司内网还打不开；好不容易导出图片，同事想改两个字，只能整张重画。

**draw.io Desktop（draw.io 桌面版）** 是 draw.io 官方桌面客户端：基于 Electron，把开源的 draw.io 核心编辑器打包成 Windows、macOS、Linux 上的独立程序。桌面版以 GPL-3.0 许可发布，README 写明可在 GPL v3 下免费用于任何用途；核心编辑器源码采用 Apache-2.0 许可。最大特点是离线可用：图纸存在本机，不登录、不上传，断网也能画。GitHub 仓库 `jgraph/drawio-desktop` 目前有 64,680 Star、5,824 Fork、205 个 Release，最新稳定版 v33.0.9 发布于 2026-12-24，最近一次推送是 2026-12-30。

> 本文属于资料型评价：内容依据 draw.io 官方 GitHub 仓库（README 与发布说明）和官网 drawio.com 的文档（功能总览、离线说明、导入导出、MCP、公司配置等）整理，没有在作者电脑上实际安装运行桌面版，功能、版本与界面细节以官方页面为准。配图 5 张取自官网，另 2 张为自绘示意图。

## 一、核心功能

### 1. 一个编辑器、多套界面：经典主题、Fusion 与深色模式

桌面版打包的就是 core 编辑器，Windows、macOS、Linux 与网页版共用同一套画布、形状和文件格式。编辑器有多套界面主题，官方文档和官网里出现过的有 Classic、Atlas、Simple、Minimal、Sketch 和 Fusion：Classic 是左侧形状面板加顶部菜单栏的经典布局，Simple 则是更简洁的界面。

变化最大的是 Fusion。v32.8.0（2026-12-03）起随包提供新的 Fusion 界面：新安装默认使用，老安装保留原界面并提示试用，在 `…` 菜单里可切回 Classic。按官方文档，Fusion 按移动设备的使用习惯设计：选中形状或连线时浮出工具条，常用格式工具收在右侧工具轨里，画布上方是居中的主工具栏。

![draw.io 官方截图：v32.8.0 起提供的 Fusion 编辑器界面，选中形状会浮出工具条，右侧是工具轨](/GitBoy/images/drawio-desktop-diagram-tool-review/02-fusion-theme.jpg)

深色模式分两层：界面面板可以切到深色；图表本身也会自动适配，官方功能页写明编辑器会按深色模式自动调整颜色和亮度，也可以自定义颜色覆盖，或让面板深色、图面固定浅色。Fusion 下在右上角三点打开的 Diagram 菜单里，或点工具轨底部的 Appearance，就能切换浅色与深色。

![draw.io 官方截图：Fusion 界面的深色模式，右上角菜单可切换浅色、深色与跟随系统](/GitBoy/images/drawio-desktop-diagram-tool-review/03-fusion-dark-mode.jpg)

界面语言默认跟随浏览器，在 Settings > Language 里可以改，刷新后生效。核心仓库带有 `dia_zh.txt` 中文语言包；在线版用 `https://app.diagrams.net/?lang=zh` 打开即为中文界面。

### 2. 画图工具箱：形状库、表格、图层与数学排版

基本操作和常见办公绘图工具一致：形状拖进画布，从形状边缘拖出箭头就连出连线，双击写字；连线自动绕路，也能手动拖出折点；对齐、分布、旋转都有面板按钮和快捷键。一个文件可包含多个页面，底部用标签切换。

形状库和图表类型覆盖得很广：官网「图表类型」文档列出了流程图、组织架构图、网络拓扑、UML、BPMN 2.0、ER 图、泳道图、时间线、看板、鱼骨图、平面图、机架图、AWS 与 Azure 等云架构图，以及思维导图、Sankey 图、Venn 图等。形状面板带搜索框，官方功能页写明搜索范围还包括开源图标库。

![draw.io 官方截图：Simple 主题下的 BPMN 泳道流程图界面，一个文件可以包含多个页面](/GitBoy/images/drawio-desktop-diagram-tool-review/04-simple-bpmn.jpg)

几项容易被低估的能力也在编辑器里：可以直接插入表格，也有「容器表格」把形状装进单元格；图层可以显示、隐藏、锁定；标签给形状分类；能画自定义形状、维护自己的形状库；文本标签支持 HTML 和数学公式排版；常用操作都有快捷键。

### 3. 让文字和数据变成图：Mermaid、SQL、CSV 与 AI

draw.io 把「先写文字、再变图」做成了内置入口，都在 Arrange > Insert（Fusion 界面里的 `+` 菜单）里：

- **Mermaid**：粘贴 Mermaid 代码即可生成 draw.io 原生形状，之后像普通形状一样改样式；也可以选 Image 以 SVG 图片插入，双击图片就能回去改代码重新渲染。
- **PlantUML**：写法与 Mermaid 类似，在 PlantUML 容器里预览、插入，之后还能在容器里改代码重新生成。官方文档注明它是 PlantUML 语法的部分实现，新版实现改为在客户端本地运行。
- **SQL**：粘贴 SQL 或 MySQL 建表语句，直接生成带字段行的实体形状，再手动连关系；配合 Entity Relation 形状库里的鱼叉（crow's foot）连线。
- **CSV**：用 `#` 开头的规则行描述标签、连线、样式，后面接普通 CSV 数据，就能批量生成组织架构图、流程图等。

官方导入文档还注明，这些文本生成方式里有一部分仅在在线编辑器提供，桌面版用户以实际菜单为准。

![draw.io 官方截图：Fusion 主题的插入菜单把模板、文本、Mermaid/PlantUML/SQL、CSV 与 AI 生成收在同一个 + 里（画面为在线编辑器界面，其中模板与 Generate 在桌面版不可用）](/GitBoy/images/drawio-desktop-diagram-tool-review/05-fusion-insert-menu.jpg)

在线版 `app.diagrams.net` 默认开启 AI 图表生成（Generate）：用文字描述想要的图，模型返回结构化的 mxGraph XML，draw.io 直接渲染成可编辑的图。官方文档写明它会按图表类型在 OpenAI、Claude、Gemini 之间选择模型，也可在 Extras > Configuration 里填入自己的 `gptApiKey`、`geminiApiKey`、`claudeApiKey` 来指定。默认只把文字提示发给模型，只有你在 `+` 菜单里主动附上当前文件、页面或选中内容时，图数据才会一起发送；不想要可把 `enableAi` 设为 `false`。

如果习惯在 AI 助手里画图，官方还准备了 draw.io MCP 系列工具：托管版 MCP App Server（`https://mcp.draw.io/mcp`）支持在 Claude、ChatGPT、VS Code 里的 GitHub Copilot、Cursor 对话中直接出图；Claude Code、Codex CLI、GitHub Copilot CLI 等终端助手可以安装带 draw.io skill 的插件，直接在项目里生成 `.drawio` 文件或导出 PNG、SVG、PDF；还有 npm 包 `@drawio/mcp` 和可自托管的 Docker 镜像 `jgraph/drawio-mcp`。官方文档写明，只有导出图片文件或自动排版时才需要另装 draw.io 桌面版。注意：桌面版本体完全离线，AI 生成只在在线版或 AI 助手那一侧完成。

### 4. 导入导出与命令行：图片里还能藏一份可编辑文件

别人发来的图，大多可以直接拖进 draw.io 继续编辑。官方导入文档列出的格式包括：`.drawio` 与 draw.io 保存的 `.xml`、Gliffy 文件、Visio 的 `.vsdx`，以及 `.vsd`、`.vst`（在浏览器里转换）；`.vssx`、`.vss` 模具会作为自定义形状库导入；Lucidchart 文件也能导入；PNG、SVG、JPEG 图片可以当底图或图形导入。官方注明暂不支持 LibreOffice Draw 的 `.odg`、`.otg`、`.fodg`，也不支持 Visio 2003–2010 的 `.vdx`、`.vsx`，需先用 Visio 2013 及以上另存为 `.vsdx` 或 `.vssx`。

导出侧支持 PNG、JPEG、WebP、SVG、PDF、HTML、XML、JSON，以及把整张图编码进链接的 URL；有动画连线的页面还能导出成 GIF。最实用的设计是把图表数据一起存进文件：导出 PNG、SVG、PDF 时勾选「包含图表副本（Include a copy of my diagram）」，之后把文件拖回 draw.io 就能恢复成可编辑的图。官方建议很直接：给别人改就用 XML 或带源文件的 PNG、SVG，放网页用 SVG，打印用 PDF，聊天发图用 PNG。HTML 导出依赖 draw.io 服务器上的在线查看器脚本，需要联网才正常显示。

桌面版还带命令行模式：`drawio -x` 不打开窗口就能导出单个文件或整个文件夹，`drawio --help` 列出全部参数。README 给的例子是 `drawio -x -f svg --optimize-svg -o diagram.svg diagram.drawio`。近几个版本补的命令行能力不少：v32.8.0 加入 `-f json` 输出和体积更小的 `--optimize-svg`；v32.6.10 加入 `--all-pages -f svg`，把多页合成一个 SVG；v32.8.8 让 `--layout` 运行 ELK 布局时不再限时；v33.0.9 修正了命令行导出 PDF 的标题，改用输出文件名而不是 `export3.html`。

![自绘示意图：draw.io 从四个起点到导出的完整链路——空白画布、模板（在线版）、文本数据、AI 生成，导出 PNG/SVG/PDF 时还能把图表数据一起存进文件](/GitBoy/images/drawio-desktop-diagram-tool-review/06-workflow.jpg)

### 5. 离线与可控：桌面版的设计取向

官网把桌面版称为「security-first」的离线应用。README 写得更细：除了每天一次向 github.com 检查更新、并从 GitHub 自有的 S3 下载安装包，draw.io Desktop 不保持任何联网；所有 JavaScript 文件自带，内容安全策略（CSP）禁止加载远程脚本，不上传图表数据，也不发送使用统计。更新检查可用环境变量 `DRAWIO_DISABLE_UPDATE=true` 或启动参数 `--disable-update` 关掉，不想静默下载可加 `--no-silent-update`。官方也提示一个例外：如果图里引用了网络图片、背景或字体，打开文件时会去请求那个地址，可能暴露 IP 等信息，但图表内容不会被上传。

数据都保存在本机：README 写明本地存储（Local Storage 与 Session Storage）的位置，macOS 是 `~/Library/Application Support/draw.io`，Windows 是 `C:\Users\<用户名>\AppData\Roaming\draw.io\`。

面向组织管理员，v32.8.8 起加入「公司配置」：管理员可用配置文件、环境变量、macOS 托管偏好设置或 Windows 策略，为整台机器的所有用户统一形状库、模板、字体、颜色和桌面设置，分默认值与强制值（enforced 会在菜单里锁定）。v33.0.6 让公司配置支持 33.0 新增的编辑器选项，并要求配置文件使用绝对路径。

官方离线文档也写清了边界：桌面版是独立应用，不接云存储，不能用在线剪贴画与 Google Fonts 等在线字体，不支持 AI 生成，没有在线帮助，也不能从模板新建或插入模板。需要这些功能时用网页版 `app.diagrams.net`，两边文件格式相同。

![自绘示意图：桌面版与在线版共用同一套编辑器，桌面版离线优先，在线版多出 AI 生成、模板库、云存储与在线资源](/GitBoy/images/drawio-desktop-diagram-tool-review/07-desktop-vs-online.jpg)

## 二、适合哪些使用场景？

- **上班族做汇报**：流程图、组织架构图、项目排期时间线、跨部门泳道图，导出 PNG 直接贴进幻灯片或文档。
- **写方案、写论文的人**：架构图、ER 图、UML 类图与时序图、数据流图，结构用表格、公式用数学排版。
- **开发与运维**：AWS、Azure 等云架构图，网络拓扑、机架图、C4 模型、GitFlow、依赖图；SQL 建表语句还能直接变成实体图。
- **老师和学生**：思维导图、概念图、Venn 图、鱼骨图、故事地图，讲义和复习资料改成图更直观。
- **内网或注重保密的岗位**：桌面版离线运行，图纸只存本机，不依赖账号和云端；需要时还能用公司配置统一团队成员的形状库与模板。
- **爱用 AI 的人**：在线版一句话生成初稿再手工修；习惯在对话框里干活的人，可以让 Claude、ChatGPT 或 AI 编程助手通过 MCP 直接产出 `.drawio` 文件。

## 三、优点与注意事项

**优点**

1. **免费开源，许可清晰**：桌面版用 GPL-3.0，README 明确可在 GPL v3 下免费用于任何用途；核心编辑器是 Apache-2.0，没有按功能付费的档位。
2. **维护持续，版本密集**：仓库累计 205 个 Release，2026 年 12 月就发了 32.8.0、32.8.8、33.0.6、33.0.9 四个版本。
3. **功能面很宽**：常见图表类型与云厂商形状库、Mermaid/SQL/CSV 转图、表格、图层、数学排版、深色模式都在同一个编辑器里。
4. **离线与隐私是设计目标**：不联网也能画，默认零上传、零统计，CSP 禁止远程脚本，更新检查可关。
5. **文件能接续**：PNG、SVG、PDF 可以嵌入图表数据，拖回软件就能继续改；`.drawio` 本质是 XML，方便备份和版本管理。
6. **界面有中文，风格可选**：含中文语言包；32.8.0 起的 Fusion 界面更轻快，同时保留 Classic 等主题随时切回。
7. **命令行和集中管理**：`drawio -x` 可以批量导出，公司配置可以统一团队环境。

**需要留意的使用前提**

1. **两套许可要分清**：桌面壳（`jgraph/drawio-desktop`）是 GPL-3.0，核心编辑器（`jgraph/drawio`）是 Apache-2.0，二次分发或修改请按各自许可执行。
2. **桌面版没有 AI 生成和模板库**：官方离线文档明确列出桌面版不含 AI 生成、模板库、云存储、在线字体、在线帮助和在线剪贴画。这些能力要用在线版 `app.diagrams.net`，或者让 AI 助手通过 MCP 生成 `.drawio` 再拖进桌面版。
3. **联网前提**：桌面版只在检查更新时访问 github.com，可用 `--disable-update` 关闭；图中引用 URL 图片或在线字体时，打开文件会去请求对应地址。
4. **安装包按平台区分**：Windows 的 exe 安装器是整机安装、需管理员权限，MSI 装到当前用户、无需管理员；ARM64 有原生安装器和便携版，但 MSI 与 Microsoft Store 版只有 x64；macOS 提供 universal、arm64、x64 三种 DMG，应用经签名公证；Linux 提供 deb、rpm、AppImage，另有 Snap、Flatpak 商店包。
5. **更新方式随安装方式不同**：exe、macOS 与 AppImage 后台下载更新，退出时或点提示安装；MSI、zip、deb、rpm 只提示新版本并给出下载页；Store、Snap、Flatpak 由商店更新。
6. **文本生成入口以实际菜单为准**：官方导入文档提示部分文本生成方式仅在在线编辑器提供。

## 四、安装方式

### 1. Windows

到 Releases 页按需下载。v33.0.9 提供 `draw.io-33.0.9-windows-installer.exe`（NSIS 安装器，整机安装，139.7 MB，需要管理员权限）、`draw.io-33.0.9.msi`（当前用户安装，145.6 MB，无需管理员）、`draw.io-33.0.9-windows.zip`（便携版，175.2 MB，解压即用，不注册文件类型）；ARM64 另有原生安装器（134.0 MB）与便携版（123.0 MB），面向 Windows 11 ARM64。批量部署可以静默安装：

```powershell
# 整机安装（管理员）
draw.io-33.0.9-windows-installer.exe /S

# 单用户安装（MSI）
msiexec /i draw.io-33.0.9.msi /qn
```

README 还提到 Microsoft Store 有按用户安装的版本，同样不需要管理员权限。

### 2. macOS

官方提供三种 DMG：universal 247.5 MB、arm64 147.9 MB、x64 154.9 MB，把 `draw.io.app` 拖进「应用程序」即可；部署文档写明 macOS 应用已签名并公证。用 Homebrew 也可以，当前 cask 版本同样是 33.0.9：

```bash
brew install --cask drawio
```

### 3. Linux

Releases 里提供 deb、rpm 与 AppImage：`drawio-amd64-33.0.9.deb` 122.0 MB、`drawio-arm64-33.0.9.deb` 117.1 MB、`drawio-x86_64-33.0.9.rpm` 108.7 MB、`drawio-aarch64-33.0.9.rpm` 103.9 MB、`drawio-x86_64-33.0.9.AppImage` 149.6 MB、`drawio-arm64-33.0.9.AppImage` 150.8 MB。官方文档给的命令是：

```bash
sudo apt install ./drawio-amd64-33.0.9.deb
sudo dnf install ./drawio-x86_64-33.0.9.rpm
```

AppImage 自 31.4.2 起改用静态运行时，不再依赖停止维护的 libfuse2；若装了 AppImageLauncher，README 提醒需要 3.0 版（目前标为 beta）。另有 Snap 与 Flatpak 商店包，由商店负责更新。

### 4. 首次使用与更新

桌面版默认完全离线运行，新建、保存、导出都在本机完成。更新检查可以在 Extras > Automatic Updates（macOS 在 draw.io > Check for Updates Automatically）关掉；也可以启动时关掉全部更新检查：

```bash
DRAWIO_DISABLE_UPDATE=true drawio
# 或
drawio --disable-update
```

### 5. 命令行批量导出

README 以 `drawio` 指代可执行文件（Windows 上就是安装目录或解压目录里的 `draw.io.exe`）。常用示例：

```bash
# 导出优化过的 SVG
drawio -x -f svg --optimize-svg -o diagram.svg diagram.drawio

# 导出 PNG / PDF / JSON
drawio -x -f png -o diagram.png diagram.drawio
drawio -x -f pdf -o diagram.pdf diagram.drawio
drawio -x -f json -o diagram.json diagram.drawio

# 多页合并为一个 SVG（每页一个视图）
drawio -x -f svg --all-pages -o all.svg diagram.drawio

# 查看全部参数
drawio --help
```

项目地址：[github.com/jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop)　官网：[drawio.com](https://www.drawio.com/)

## 五、综合评价

draw.io 桌面版的价值，用一个词概括是「可控」：图纸留在自己电脑上，不登录、不上传，断网也能画；从形状库、表格、图层，到 Mermaid、SQL、CSV 转图，再到十种导出与分享格式和命令行批处理，日常会遇到的画图需求基本都能在一个窗口里解决。

2026 年 12 月的更新也值得关注：32.8.0 的 Fusion 界面让操作更轻快，32.8.8 起的公司配置把统一部署做成了正式功能；它既没放弃老界面，也把离线边界如实写进文档——AI 生成、模板库放在在线版，桌面版专注离线与隔离。想用 AI，就让在线版或 MCP 助手来画，再回到桌面版继续编辑。

**一句话评价：** draw.io 桌面版是一款 GPL-3.0 开源、完全离线可用的跨平台图表编辑器，形状与图表类型齐全，支持 Mermaid、SQL、CSV 转图，导出的图片还能嵌回源图继续编辑，适合想把流程图和架构图留在自己电脑上的普通用户。

---

*资料来源：*

- [draw.io Desktop 官方 GitHub 仓库](https://github.com/jgraph/drawio-desktop)
- [draw.io 官网](https://www.drawio.com/)
- [draw.io 功能总览（Features overview）](https://www.drawio.com/docs/features/)
- [draw.io 离线与在线图表说明（Offline vs online diagramming）](https://www.drawio.com/docs/security/diagrams-offline/)
- [draw.io MCP server 文档](https://www.drawio.com/docs/manual/generate/drawio-mcp-server/)
- [draw.io Desktop v33.0.9 发布说明](https://github.com/jgraph/drawio-desktop/releases/tag/v33.0.9)
- [draw.io Desktop GPL-3.0 许可证](https://github.com/jgraph/drawio-desktop/blob/dev/LICENSE)
