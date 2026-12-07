---
title: "OpenWorker：一个住在本机的 AI 同事，派完活拿回一份文件"
description: "OpenWorker 是吴恩达团队的 AI 桌面应用：本机运行、自带审批与沙箱、能接云端或本地模型，还能定时干活。功能、场景与安装方式评价。"
pubDate: 2026-12-07T09:28:25+08:00
tags: [开源软件, 效率工具, 工具]
---

![OpenWorker 的主界面：左边是对话和步骤进度，右边直接显示它做出来的简报文件，底部浮着一条等待批准的「发送邮件」请求](/GitBoy/images/openworker-ai-desktop-coworker-review/01-first-task.jpg)

让 AI 帮忙干活，卡住的地方往往不是它不会写，而是它动不了你的东西。网页版聊天窗口能给你一段文字，但要它去翻你电脑里那三份会议记录、把结论整理成一页纸、存进指定文件夹，就得你自己复制粘贴。另一端，一堆「AI 代理」演示视频看着很猛，真装上却要会写配置、会调 API、会在终端里跑脚本，普通人第一关就过不去。

**OpenWorker** 是吴恩达（Andrew Ng）团队做的 AI 桌面应用。它把模型、工具、你的文件夹放在同一台电脑上：你提一个要求，它在你的机器上读文件、跑命令、连你已经在用的服务和账号，最后交出一份能直接用的成品——一份简报、一个整理好的目录、一份改过的代码。它用 MIT 许可开源，仓库约 2.1 万星（2026-12-07 核对），桌面版目前标注为开放测试（open beta），macOS 与 Windows 都有安装包。

> 本文依据 OpenWorker 官方 GitHub 仓库、官方桌面版文档与 Releases 发布说明整理，属于资料型使用评价，不是对每个功能逐项实机测试。功能状态、系统要求与许可范围以官方仓库和最新发布说明为准。

## 一、核心功能

### 1. 一句话派活，产出是一件成品

OpenWorker 的界面就是一个对话窗口，但落点不在对话，而在「产物」。官方 README 给的第一个例子是：把一堆会议记录放进一个文件夹，交给它一句「读这个文件夹里的会议记录，做一页简报，写清关键决定、待确认的问题和下一步，存成 `brief.md`，原文不要改，写之前问我」。

界面上能看见三层信息：左边是对话与步骤进度（读了几份文件、查了哪个系统、卡在哪一步等你批准），右边是产物预览——`.html`、`.md`、表格都就地渲染，可以接着让它改。官网首页放的示例是「帮我准备 Northwind 续约电话」，它读完 HubSpot 里的客户往来，做成一份带增长曲线和谈判建议的简报页面，然后在底部弹出一条「把这封跟进邮件发给对方 CTO？」的批准请求。这就是它和普通聊天机器人的分界：**它不是给你一段话，而是在你的电脑上做出一份能用的东西**。

输入方式不止打字。桌面版内置本地听写，官方文档写明录音只在本机处理、不出机器，用的是 Whisper Base 英文模型（约 141 MiB）。Apple Silicon 的 Mac 上模型可以直接用系统自带能力，Windows 版需要下载 whisper.cpp 的模型；Intel Mac 目前不支持语音输入。

干不同的活，它换不同的角色。官方把这叫 coworker（同事）：默认的 OpenWorker 负责研究、分析、出脚本；Code 在代码库里改文件、跑 git 和 shell；Reviewer 审 PR；Security 那一组里还有 Cloud Posture、Dependency Audit、Security 三个，分别查云配置、审依赖、扫漏洞。官方说明里写着安全类的同事先发，其余角色陆续补。

![同事管理页：默认的 OpenWorker、代码代理、PR 审查，以及三个安全类同事，都可以单独开关，也能从 GitHub、本地目录或 zip 装新的](/GitBoy/images/openworker-ai-desktop-coworker-review/03-coworkers.jpg)

![OpenWorker 的工作方式示意：你提问，它在你电脑上调用任选模型、连你自己的工具，最后把结果以 Markdown、PDF 或图片交回给你](/GitBoy/images/openworker-ai-desktop-coworker-review/02-how-it-works.jpg)

### 2. 审批与沙箱：两道闸拦在动手之前

这是 OpenWorker 花最多篇幅讲的部分，也是它敢让你把文件夹交给 AI 的前提。

**第一道闸是审批。** 对话输入框旁边有个模式菜单，官方文档列出四种：`Discuss`（只读、只讨论，不动文件不跑命令）、`Ask for approval`（默认模式，需要决定的操作弹卡片等你点）、`Auto-approve`（实验性，由一个审查模型放行例行操作，拿不准的仍然交给人）、`Bypass approvals`（跳过普通审批，但受保护的操作照样要人确认）。每张审批卡片上都写着工具名、参数、目标位置和范围——写文件和执行脚本不是一回事，改本机和往外发也不是一回事。一次性的批准可以「毕业」成长期规则，再升到配置里的白名单，每一步都可见、可撤销；连续拒绝会触发熔断，把控制权交回给人。

官方还写明一条硬底线：一组危险且不可逆的操作永远只能由人来做，包括全自动模式在内，任何模式都不能把这条线降下来。无人值守的定时任务也不会自己给自己批准，需要决定的事会停在收件箱里等人回答。

**第二道闸是沙箱。** 0.3.0 版本起，OpenWorker 接入了 NVIDIA 的 OpenShell：每个代理跑在自己的 Linux 容器里，进程带 Landlock 和 seccomp，容器里只有这次会话打开的那几个文件夹，没有密钥、没有别的文件，网络只能访问白名单里的主机。代理循环、模型密钥和连接器都在墙外——就算某段提示词注入真的骗过了模型、让它去执行命令，命令也落在一个什么都没有的盒子里。在 Mac 上不用装 Docker 也有等价保护，走的是 macOS 自带的沙箱；Windows 上则用一个看不见的本地账户隔离。要用 OpenShell 那条路，Mac、Windows、Linux 都需要装 Docker（或 Docker Desktop）。

**审计轨迹**是配套的第三件事：每次工具调用都会记下它当初是怎么被放行的——自动批准、人工批准还是被拒绝，连同审查模型的理由，一起跟着对话存下来。事后想弄清「这封邮件是谁让它发的」，翻记录就有答案。

![OpenWorker 的审批与权限设置：自动批准开关、工作文件夹、受信任项目，以及随系统启动与保持唤醒两个开关](/GitBoy/images/openworker-ai-desktop-coworker-review/05-permissions.jpg)

### 3. 连接器、Slack 委派与 MCP

要让 AI 干正经活，绕不开你已经在用的那些服务。OpenWorker 在「设置 › 连接器」里做了引导式配置：填的不是配置文件，是一张表，粘 token 或走浏览器登录，填完会拿真实接口校验一次，再把账号身份回显给你。

按仓库源码里的连接器清单（`coworker/connectors/descriptors.py`），一共声明了 40 项，覆盖 Slack、Gmail、Google 日历、Google Drive、Outlook、GitHub、GitLab、Notion、Confluence、Jira、Linear、Asana、ClickUp、monday、HubSpot、Salesforce、Stripe、QuickBooks、Zendesk、Discord、Telegram、WhatsApp、Figma、Canva、Box、Dropbox、DocuSign，以及 Amplitude、Mixpanel、PostHog 这类分析工具。其中 Datadog、Salesforce、Descript、Clay、PagerDuty 五项在源码里还只是占位（标着 `available=False`），界面上显示为即将推出。连接器之外还能自己加 MCP 服务器，远程 URL 或服务器 JSON 都支持。

一个挺好用的细节是 Slack 委派：在 Slack 里 @ 一下 OpenWorker，任务会在你那台电脑上跑，结果回到同一个话题串里。也就是说，手机上发一句话，回家打开电脑看到活已经干完了——前提是那台机器开着。

权限这块官方说得比较克制，值得照抄一遍：连接账号和「为这次会话启用」是两件事。在会话的 Access 里关掉某个服务，只是这次不用它，不会把账号全局断开。

### 4. 模型自己选，包括国产和本地

OpenWorker 不带自己的模型，你接谁的都行。官方文档列出的直连厂商包括 OpenAI、Azure OpenAI、Anthropic、Google Gemini、Mistral、Cohere、Grok（xAI），以及国内的 DeepSeek、Kimi（Moonshot）、Qwen、GLM（Z.ai）、MiniMax、火山引擎方舟（Volcengine Ark）、BytePlus Ark；聚合渠道有 OpenRouter、OrcaRouter 和 Hugging Face Inference Providers，开源权重模型可以走 Together、Fireworks、Cerebras、SiliconFlow。

不想把内容发出去，就本机跑：Ollama、llama.cpp、vLLM、LM Studio、Jan、Docker Model Runner、mlx-lm 都被当成独立厂商接进来，填地址即可，模型跑在这台机器或局域网另一台机器上都行。官方也提醒了一句实话——官方维护的模型清单标注了哪些验证过能稳定做工具调用，随便填一个模型名是自己的风险；聊天模板里没有工具调用能力的模型，做不了代理的活。

![模型与密钥设置页：本地硬件一组（Ollama、llama.cpp、vLLM），订阅一组，下面是各家 API Key，密钥只存在这台电脑上](/GitBoy/images/openworker-ai-desktop-coworker-review/04-models.jpg)

### 5. 定时任务与远程机器

侧栏里有 Automations，可以从模板起步，也可以自己写一条重复任务：每个工作日早上整理一份项目进展摘要、每周五汇总一次数据。官方建议第一次先跑「只出草稿、不外发」的版本，用「立即运行」验一遍输出，再决定要不要给它外发的权限。每次运行都留一段对话，能翻它读了什么、产出什么、卡在哪个审批上。

这里有一条容易被忽略的限制，官方文档自己也点出来了：**定时任务要求承载它的那台机器一直开着、进程一直在跑。合盖休眠的笔记本不是常驻工人。** 应用里有个「保持系统唤醒」的开关可以缓解，更稳的办法是把它挂到一台常开的机器上，或者用「远程机器」功能把任务建在另一台已加入的电脑上。

## 二、适合哪些使用场景？

- **每天要交固定格式的材料：** 周报、会议简报、竞品跟踪。把文件夹和模板交给它，每周省掉一遍复制粘贴。
- **文件散在几个地方要汇总：** 桌面、下载、网盘各一堆，让它读完按规则归档、重命名、生成一份清单。
- **想用 AI 但不愿把资料上传：** 本机跑 Ollama 这类模型，文件不出机器，适合合同、病历、内部资料这类敏感内容。
- **已经在 Slack 里干活：** @ 一下就把任务派给自己电脑上的代理，手机上也能发。
- **需要知道 AI 到底动了什么：** 审批卡片加审计轨迹，事后能查清每一步是谁批准的。
- **想给自己的产品加代理能力：** 仓库里那套 Harness SDK（npm 上的 `@openworkerai/harness-sdk`）可以把代理循环、工具调用、审批、流式输出直接嵌进自己的桌面或 Web 应用。
- **不适合的情况：** 只想问几个问题、写几段文案，网页版聊天工具更省事；团队要多人共享一个代理，现在的模型是「每人一台机器、各自的密钥」，没有共享席位这回事。

## 三、优点与注意事项

**优点**

1. 真正在本机干活。代理循环、对话、连接器 token、模型密钥都存在本机，官方写明唯一的云端组件只是连接器登录时的 OAuth 中转；不注册账号也能用，手动填 API Key 即可。
2. 安全模型是架构而不是插件。四档审批、只能由人触碰的硬底线、审查模型加熔断、容器级沙箱、逐次工具调用的审计记录，这几层是分开设计的，任何一层被绕过还有下一层。
3. 模型自由度高。云端十来家、聚合渠道三家、本地六种服务端，国内几家主流厂商都在直连清单里，切换只在一个设置页里完成。
4. 连接器覆盖日常办公。40 项里有 35 项可直接用，邮件、日历、云盘、文档、代码托管、CRM、财务工具基本齐了，还能自己接 MCP。
5. 开源可查。MIT 许可，Python 引擎加 Rust/Tauri 外壳，桌面端源码就在仓库里，能自己编译，也能改。
6. 更新勤。仓库 2026-07-20 建，四个月做到 2.1 万星；桌面版带自动更新，官方说修完的问题能很快到达安装。

**需要留意**

1. 还是 beta。README 明确写着桌面版处于开放测试，仓库有 466 个未关闭的 issue，官方也承认「还在打磨粗糙的地方」。别把关键流程全押上去。
2. 平台限制要说清。macOS 要求 12 以上，Apple Silicon 已签名并公证；Windows 10/11 x64 的安装包**还没有代码签名**，首次运行会弹 SmartScreen 警告，官方说签名正在进行。Intel Mac 的语音输入目前不支持。
3. 沙箱要装 Docker。走 OpenShell 那条路，Mac、Windows、Linux 都得有 Docker；不想装就走系统自带沙箱，保护级别不同，官方文档分开写了。
4. 模型的钱自己出。官网目前没有价格页，桌面版是开源应用，但你接的每一家 provider 都按自己的账单收费；Auto-approve 模式每次审批还要多花一次审查模型的调用。
5. 定时任务不是云服务。「它凌晨三点帮我跑完了」的前提是那台机器三点开着，官方文档写得很直白，别指望它像云端定时任务一样可靠。
6. 中文场景要自己试。界面与文档以英文为主，连接器清单里没有国内常用的网盘、协同文档和即时通讯工具，接国内的账号体系基本要靠 MCP 或自定义连接器补。

## 四、安装方式

### macOS

官网或 README 的下载入口是 `download.openworker.com/mac`，要求 macOS 12 或更新，Apple Silicon 版本已签名并公证，装完自动更新。装好后打开应用，进「设置 › 模型与密钥」接一个云端厂商，或者指向本机 Ollama，然后给会话指定一个工作文件夹，就能开始第一条任务。

### Windows

对应入口是 `download.openworker.com/windows`，支持 Windows 10/11 x64。安装包尚未代码签名，SmartScreen 会拦一下，需要点「更多信息 › 仍要运行」。语音输入需要额外下载 whisper.cpp 模型。

### 从源码运行（可选）

需要 Python 3.10+、Node 20+，以及通过 rustup 装的 Rust 工具链：

```bash
git clone https://github.com/andrewyng/openworker
cd openworker

# 一次性初始化，创建 .venv
bash packaging/setup_dev_env.sh

# 启动本地代理服务
.venv/bin/python -m coworker.server.run --cwd ~/some/project --port 8765
```

再开一个终端起界面：

```bash
cd surfaces/gui
npm install
npm run dev      # 浏览器版界面
# 或 npm run tauri dev，起完整桌面窗口
```

独立服务会在状态目录里生成一次性令牌 `sidecar-8765.token`，直接调接口时放进 `X-OpenWorker-Token` 头里。

## 五、综合评价

OpenWorker 想解决的其实是一个很具体的问题：把「聊天窗口里的一段建议」变成「硬盘上的一份文件」。为了这件事，它必须同时解决三个更硬的难题——模型怎么随便换、错误操作怎么拦住、干完活的证据留在哪。它的答案是：模型用一层统一接口接住几十家；操作靠四档审批加容器沙箱双重限制；证据是逐次工具调用的审计记录。这套东西在开源桌面 AI 应用里不算常见，尤其沙箱那部分，是把 NVIDIA 的 OpenShell 直接做进了默认路径。

它的定位也很清楚：给「每天要交材料、文件散在几处、又不放心把资料全传上云」的人用。装上、接个模型、指一个文件夹，五分钟能跑通第一条任务；真要让它每天定时干活，还得有一台常开的机器和一套想清楚的权限规则。这两件事都不是它替你决定的。

需要提醒的是它还年轻。开放测试、四百多个待办 issue、Windows 包未签名、中文生态基本空白，这些都是现在的真实状态。它适合愿意先拿一件不致命的小事试手、看着它一步步改好的人；不适合要求「装上就零维护」的场景。

**一句话评价：** 一个真正在本机动手、把审批和沙箱当架构做的开源 AI 桌面应用，适合愿意花十分钟配置、换回每天少干一遍重复活的人。

---

*资料来源：*

- [OpenWorker 官方 GitHub 仓库](https://github.com/andrewyng/openworker)
- [OpenWorker 官网](https://openworker.com)
- [桌面版官方文档（审批、沙箱、连接器、模型、定时任务）](https://github.com/andrewyng/openworker/tree/main/docs/desktop/guides)
- [OpenWorker Releases（含 v0.3.0、v0.3.1 发布说明）](https://github.com/andrewyng/openworker/releases)
- [OpenWorker 的 MIT 许可证文件](https://github.com/andrewyng/openworker/blob/main/LICENSE)
