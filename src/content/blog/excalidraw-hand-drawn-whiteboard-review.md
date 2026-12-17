---
title: "Excalidraw 评测：打开浏览器就能画流程图，免费开源的手绘白板还能拉人一起改"
description: "Excalidraw 是免费开源的在线手绘白板：手绘风无限画布、键盘画流程图、Mermaid 与表格转图形、多人实时协作和端到端加密，导出 PNG/SVG，附网页版、Docker 自托管与嵌入方式。"
pubDate: 2026-12-17T09:34:58+08:00
tags: [效率工具, 开源软件, 工具]
---

![打开 excalidraw.com 的初始界面：顶部工具栏、左上角菜单与右上角分享按钮，界面语言为简体中文](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/01-start-screen.jpg)

临时要画一张流程图，很多人第一反应是打开 PPT 或 Word：插入矩形、拉箭头、双击打字，对齐还要反复挪鼠标；换成专业绘图软件，又要下载安装、注册登录，甚至先过一道授权。开会讨论时想让所有人同时往一张图上补想法，只能一个人投屏、其他人动嘴；画完发给同事修改，又变成一叠附件来回传，改到第三版已经分不清谁手里的是最新版。

**Excalidraw 是一个免费开源的在线手绘白板。** 打开 excalidraw.com 就能在浏览器里画流程图、架构图、线框图和随手草图，线条和文字默认是手绘风格，不用装软件也不用注册账号。项目采用 MIT 许可证，GitHub 仓库 excalidraw/excalidraw 目前有 137,554 星、16,630 个 fork、364 位贡献者，创建于 2020-01-02，最近一次提交在 2026-12-16；用于嵌入的 npm 包 `@excalidraw/excalidraw` 最新版为 0.18.1（2026-04-20 发布），最近一个月下载量 8,200,544 次。

> 本文依据 Excalidraw 官方 GitHub 仓库 README、CHANGELOG、Docker 配置与开发文档、官网 excalidraw.com、官方文档站 plus.excalidraw.com/docs 及定价页资料整理，属于资料型使用评价。作者未逐一实机测试实时协作、生成式 AI 与 Excalidraw+ 付费功能，具体操作与计费以官方说明为准；配图取自官方仓库素材、官网页面、官网首页实截与自绘示意图。

## 一、核心功能

### 1. 手绘风无限画布，常用图形和箭头都齐

![Excalidraw 官方 README 横幅：手绘风格的流程图、便签和协作者光标](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/02-hand-drawn-flowchart.jpg)

官方 README 列出的编辑能力包括：无限画布，可自由缩放、平移，并带小地图；矩形、菱形、椭圆、箭头、直线、自由绘制、文字、便签、框架（frames）、网页嵌入、激光笔、橡皮等工具；支持箭头绑定、带标签箭头与折线箭头，图形移动时绑定的箭头会跟着走。画布支持浅色与深色模式，文字可选多种字体，其中默认的 Excalifont 就是手绘笔迹风格。

框架（frames）可以把一组元素圈成一个独立区域，适合做多页草图或演示分镜；激光笔则方便协作者在画布上临时指一下位置，不用真的画上去。官方 README 还提到命令面板、场景内文字搜索以及图片拖入与裁剪，素材可以从公共素材库或自己的素材库里拖出来复用。

### 2. 画流程图可以少拖鼠标：快捷键和命令面板

官方入门页把常用键位写得很清楚：按 `R` 选择矩形工具，`Enter` 输入文字，`Esc` 结束输入；`Cmd/Ctrl + 方向键` 会在当前节点旁直接生成下一批节点，连续按就能把一条流程顺着画下去；`Tab` 把占位形状切换成菱形或椭圆；`Opt/Alt + 方向键` 在已有节点之间移动；`Shift + 1` 一键缩放适配全部元素；忘了快捷键时按 `?` 查看完整列表。

命令面板用 `Cmd/Ctrl + /` 打开，可以搜动作名直接执行；`Cmd/Ctrl + F` 在当前场景里搜索文字；`Cmd/Ctrl + K` 用来给元素或外部页面加链接；`Cmd/Ctrl + P` 则是在 Excalidraw+ 工作区里查找场景。仓库更新日志 2026-10-30 的条目还改进了流程图导航：Alt+方向键会按画面上的方位找下一个节点，不要求两个节点已经连过箭头。

### 3. 粘贴 Mermaid 或表格数据，直接变成可编辑图形

对经常写文档、做方案的人来说，最省事的是把已有内容直接变成图形。官方 AI 页面写明，粘贴一段 Mermaid 代码就能转换成 Excalidraw 原生形状，之后像普通图形一样拖动、改字、改颜色，这个过程不调用 AI、没有请求次数限制，同样的输入每次结果一致。对应的转换项目 excalidraw/mermaid-to-excalidraw 同样以 MIT 许可证开源；官方 CLI 文档列出的 Mermaid 类型包括流程图、时序图、类图、ER 图、状态图、思维导图、甘特图、象限图与时间线。

表格数据也能直接变图：README 写明，粘贴电子表格数据即可生成柱状图、折线图或雷达图。官方博客专门发过一篇介绍图表的文章，展示的成图同样是手绘坐标轴和浅色柱子的风格，和整张白板的笔迹统一。

![Excalidraw 官方博客展示的图表效果：手绘坐标轴上的浅蓝色柱状图](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/04-charts.jpg)

生成式 AI 属于网页版与 Excalidraw+ 的能力。定价页写明，免费版每天有 10 次生成请求，Excalidraw+ 每天 100 次或自带 API Key；AI 页面列出的入口有“文字生成图形”和“线框图生成代码”，定价页同时把 MCP 与 REST API（公开测试）列在 Excalidraw+ 里，AI 页面介绍了让外部 AI 客户端通过 MCP 把生成结果直接落到可编辑画布上的用法。官方 README 说明，这些网页版应用功能未来会以即插即用插件的形式提供给 npm 组件，目前组件本身专注编辑器能力。

### 4. 实时协作与分享：把链接发给对方就能一起画

![Excalidraw 官网主视觉：右侧是评论与协作者列表的编辑器界面](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/03-editor-comments.jpg)

README 写明，excalidraw.com 这个官方应用支持 PWA 离线使用、多人实时协作、端到端加密、本地优先自动保存，以及把画作导出成只读分享链接。官方入门页的常见问题进一步说明：免费版就可以邀请任意多人实时协作，右上角有分享按钮；在 excalidraw.com 上画作默认保存在当前设备浏览器的 LocalStorage 里，需要协作或分享时才经过网络，且传输与协作者看到的内容是端到端加密的，只有拿到分享链接的人能看到画布。

Excalidraw+ 是在开源编辑器之上搭的付费云端工作区，官方定价页列出的追加能力包括：无限场景自动云同步、团队工作区与访问管理、按编辑或只读权限分享、评论、语音与屏幕共享、演示模式、只读链接与嵌入，以及 MCP 与 REST API（公开测试）。需要提醒的是，官方开发文档明确写道，当前用 Docker 自托管的实例不支持分享与协作功能；本地联调协作时，需要另外部署协作服务 excalidraw/excalidraw-room。

### 5. 导出、素材库与中文支持

画完的东西要能带走。README 写明支持导出 PNG、SVG 和复制到剪贴板，也可以保存为 `.excalidraw` 的 JSON 文件，这是开放的文本格式，方便备份和版本管理。定价页显示，导出多页框架为 PDF 与 PPTX、把画布当幻灯片演示属于 Excalidraw+ 的附加功能；免费版则覆盖 PNG、SVG 与 JSON 文件导出。

素材与语言方面，公共素材库放在 libraries.excalidraw.com，免费版还能把常用素材存在浏览器里的个人库中；定价页把工作区素材库与“在素材库里搜索”标注为即将推出（soon）。官方仓库的 `locales` 目录下有 57 个语言文件，包含简体中文（zh-CN）、繁体中文（zh-TW）与 zh-HK，界面语言由社区翻译。针对中文手写观感，官方博客 2024-11-07 专门介绍了把「小赖字体」作为 CJK 后备字体的方案：它覆盖超过 40,000 个码位，包含简体与繁体汉字、日文假名和韩文、TTF 原文件约 22MB，被切成 209 个约 50–70KB 的分片按需加载，因此中文文字也能保持手绘观感而不拖慢首屏。

## 二、适合哪些使用场景？

- **日常办公画流程图与组织架构：** 临时梳理审批流程、业务流或团队架构，不必装办公绘图软件，用键盘连续生成节点，再把成图导出 PNG 贴进文档或汇报里。
- **产品与研发画架构图、线框图：** 框架、折线箭头、图片裁剪和网页嵌入都现成可用；已有的 Mermaid 定义或表格数据可以直接转成可编辑图形。
- **会议、课堂与远程讨论：** 免费版就支持不限人数的实时协作，配合只读分享链接和端到端加密，把链接发出去大家就能在同一张画布上写写画画。
- **老师、学生与家长做板书和思维导图：** 手绘风更适合讲解，黑板上说不清的关系可以边画边改，导出 SVG 或 PNG 放进课件、讲义和作业。
- **需要统一风格的文档配图：** 柱状图、折线图、雷达图也能画成手绘风，和整篇文章的示意图放在一起不会显得突兀。
- **把自己的产品嵌进去：** 开发者可以用 npm 组件把编辑器嵌入内部系统，或用 Docker 镜像自托管页面，再用 CLI 在脚本里批量把 `.excalidraw` 或 Mermaid 渲染成图片。

如果需求是严谨的 CAD 制图、印刷级矢量排版，或者要对大量图纸做企业级文档管理，那已经超出在线白板的范围。

## 三、优点与注意事项

**优点**

1. **免费开源，许可清楚：** MIT 许可证，GitHub 137,554 星、16,630 个 fork、364 位贡献者；仓库 2026-12-16 仍有提交，npm 包 0.18.1（2026-04-20），更新日志里新功能与修复持续密集。
2. **零门槛上手：** 打开网页即可画，无需注册账号；README 写明支持 PWA 离线使用，画作本地优先自动保存，断网也能继续。
3. **画图路径多、效率高：** 键盘连续生成流程图节点、Tab 切换形状、Mermaid 粘贴转原生图形、表格数据转柱状图／折线图／雷达图，覆盖从草稿到成图的主要环节。
4. **协作能力对免费用户很实在：** 不限人数的多人实时协作、端到端加密、只读分享链接；团队需要的权限、评论、语音、演示再交给 Excalidraw+。
5. **数据能带走：** 免费版可导出 PNG、SVG、剪贴板与 `.excalidraw` JSON 开放格式，不锁在专有文件里。
6. **中文体验完整：** 界面含简繁中文，57 个语言文件；小赖字体覆盖简繁汉字、日文假名与韩文，中文也能呈现手绘笔迹。
7. **可集成、可自托管：** npm 包最近一个月下载 8,200,544 次，Docker Hub 上 excalidraw/excalidraw 镜像累计拉取 11,198,044 次；官方还有 MIT 许可的 CLI（最新 1.4.0，2026-12-14）与 Mermaid 转换项目。

**注意事项**

1. 免费版只有 1 个无限画布场景；需要无限场景云同步、团队工作区、评论、演示、PDF 与 PPTX 导出、MCP 与 REST API 时，对应 Excalidraw+ 套餐。官网定价页显示为 6 美元／人／月，按年计费可省 14%，提供 14 天免费试用，实际价格以官网结算页为准。
2. 自托管的 Docker 镜像当前只提供客户端页面，官方开发文档明确说明不支持分享与协作功能；镜像本身不含分析或追踪库。
3. 生成式 AI 免费版每天 10 次请求；更高额度（每天 100 次）或自带 API Key 属于 Excalidraw+。npm 组件的协作与 AI 能力官方称未来以插件形式提供，目前不等同于网页版全部功能。
4. 在 excalidraw.com 上的画作默认保存在当前浏览器本地，换设备或清理数据前建议先导出 `.excalidraw` 文件，或使用 Excalidraw+ 的云工作区。
5. 自托管构建与源码运行需要 Node.js 22.13.0 及以上、pnpm 11.0.0 及以上；命令行工具要求 Node.js 22 及以上，老环境要先升级运行时。
6. 公共素材库与浏览器本地个人库现在就能用；定价页把工作区素材库与素材库内搜索标为即将推出，尚不能作为现成功能依赖。

## 四、安装方式

![Excalidraw 四种打开方式示意图：网页版、Docker 自托管、嵌入应用与命令行 CLI](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/05-four-ways.jpg)

### 1. 网页版：打开就用

浏览器访问 [excalidraw.com](https://excalidraw.com)，不需要注册或登录，直接用顶部工具栏作图。官方 README 写明网页版支持 PWA，可以像普通应用一样安装到桌面并离线使用；画作自动保存在本机浏览器，右上角 Share 按钮用于发起协作或生成分享链接。

### 2. Docker 自托管

官方开发文档给出了镜像的构建与运行方式，并说明发布到 Docker Hub 的镜像地址是 `excalidraw/excalidraw`。仓库的发布工作流在 `release` 分支构建 `excalidraw/excalidraw:latest`，覆盖 linux/amd64、linux/arm64、linux/arm/v7 三种平台；仓库根目录的 Dockerfile 先用 node:24 构建 `excalidraw-app`，再复制到 nginx:stable-alpine-slim 的 `/usr/share/nginx/html`。

```bash
# 直接运行官方镜像（官方文档示例把容器 80 端口映射到 5000）
docker run --rm -dit --name excalidraw -p 5000:80 excalidraw/excalidraw:latest

# 或者基于仓库源码构建后运行
docker build -t excalidraw/excalidraw .
docker run --rm -dit --name excalidraw -p 5000:80 excalidraw/excalidraw:latest

# 仓库还提供 docker-compose.yml，默认映射 3000:80
docker-compose up --build -d
```

官方开发文档同时注明：当前自托管实例不支持分享与协作功能，镜像中不含分析与其他追踪库。

### 3. 源码本地运行

仓库根目录 `package.json` 要求 Node.js ≥ 22.13.0、pnpm ≥ 11.0.0；官方开发文档给出的本地启动步骤是：

```bash
git clone https://github.com/excalidraw/excalidraw.git
cd excalidraw
corepack enable
pnpm install
pnpm start
```

启动后打开 `http://localhost:3000` 即可。若要在本地联调多人协作，官方文档说明需要另外部署协作服务 excalidraw/excalidraw-room。

### 4. 嵌入自己的网页（npm）

把编辑器作为 React 组件装进现有项目，README 给出的依赖与最小示例是：

```bash
npm install react react-dom @excalidraw/excalidraw
```

```tsx
import { Excalidraw } from "@excalidraw/excalidraw";
import "@excalidraw/excalidraw/index.css";

export default function App() {
  return (
    <div style={{ height: "100vh" }}>
      <Excalidraw />
    </div>
  );
}
```

README 特别提醒：Excalidraw 会填满父容器，所以父容器必须给定高度。npm 上最新版本为 0.18.1（2026-04-20），最近一个月下载量 8,200,544 次，可通过 props、命令式 API 与自定义界面扩展。

### 5. 命令行 CLI

需要批量出图或在脚本、AI 工作流里调用时，可以用官方 `@excalidraw/cli`：

```bash
# 把 .excalidraw 文件渲染成 PNG
npx @excalidraw/cli render drawing.excalidraw --out drawing.png

# 把 Mermaid 定义转成可编辑的 .excalidraw 文件
npx @excalidraw/cli mermaid flow.mmd --out flow.excalidraw
```

CLI README 写明它要求 Node.js 22 及以上，渲染在本地借助已有浏览器完成，不上传文件也不需要账号；支持导出 PNG 或 SVG（最高 16 倍）、浅色／深色／透明背景，以及按框架顺序把每页导出成单独的幻灯片图片。该包采用 MIT 许可证，最新版本 1.4.0（2026-12-14）。

官方项目地址：[github.com/excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

## 五、综合评价

![免费版与 Excalidraw+ 的能力边界示意图：免费版含完整编辑器、1 个场景、不限协作人数与 PNG/SVG/JSON 导出；Plus 增加云同步、团队、评论、演示与更高 AI 额度](/GitBoy/images/excalidraw-hand-drawn-whiteboard-review/06-free-vs-plus.jpg)

Excalidraw 把“随手画一张清楚的图”这件事做得足够轻：打开网页、不用账号、不用安装，手绘笔迹让草图不显得敷衍；真要画正式流程图时，键盘快捷键又比拖鼠标快得多。它把 Mermaid 转换、表格转图表、素材库、图片裁剪收进同一张无限画布，导出的 PNG、SVG 和 `.excalidraw` 文件也能直接拿去文档、课件和汇报里用。

协作是它另一个有分量的地方。免费版就允许不限人数的实时同屏协作和端到端加密分享，会议里边说边画、把只读链接甩给同事就能收集修改；需要云端场景管理、评论、演示、PDF 与 PPTX 导出时，再考虑每月 6 美元／人起的 Excalidraw+，先用 14 天试用试清楚是否用得着。对绝大多数日常办公、教学和轻量产品设计场景，免费网页版加导出就够用；开发者想嵌进系统或批量出图，npm 组件、Docker 镜像与 CLI 也都给到了。

**一句话评价：** Excalidraw 是一款免费开源、上手零门槛、手绘风格鲜明且协作能力扎实的在线白板，适合想快速画出流程图、架构图、图表和草图的普通办公与教学用户，前提是接受免费版单场景、自托管不含协作以及高级功能归 Excalidraw+ 的产品分层。

---

*资料来源：*

- [Excalidraw 官方 GitHub 仓库](https://github.com/excalidraw/excalidraw)
- [Excalidraw 在线白板](https://excalidraw.com)
- [Excalidraw 官方文档（SDK、自托管与 CLI）](https://plus.excalidraw.com/docs)
- [Excalidraw+ 定价与功能对比](https://plus.excalidraw.com/pricing)
- [Excalidraw Releases 与版本记录](https://github.com/excalidraw/excalidraw/releases)
