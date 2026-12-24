---
title: "Open Ultron：免费开源的语音 AI 助手，说话就能操作 Windows 电脑和安卓手机"
description: "Open Ultron 是 Apache-2.0 开源的语音 AI 助手，Windows 与 Android 双端，支持唤醒词、Pilot 代操作、本地模型，功能、场景与安装方式评价。"
pubDate: 2026-12-24T08:22:42+08:00
tags: [开源软件, 效率工具, 工具]
---

![Open Ultron 标志：红色粒子球与 ULTRON 字样](/GitBoy/images/openultron-voice-assistant-review/01-hero.jpg)

想用语音助手，常见的路子是打开一个网页版 AI，手动打字提问；或者干脆自己记住快捷键，把提醒、查天气、开应用这些事一件件手动做完。如果想让 AI 直接替你点鼠标、在软件里替你把事情做完，市面上多数方案还是按年付费的订阅，数据也要交给云端。

**Open Ultron** 是一款免费开源的语音 AI 助手，采用 Apache-2.0 许可证，覆盖 Windows 10/11 电脑和 Android 手机。它把「说一句话就得到回答」和「说一句话由 AI 替你操作」放在同一个应用里：电脑端提供唤醒词「Ultron」、桌面悬浮粒子球和全屏 HUD 界面，Pilot 模式可以驱动 Windows 应用和网页；手机端提供独立的 APK 测试版，既能靠免费 API key 或手机上的本地模型工作，也能扫码连上自己的电脑，共用同一份对话和电脑上的工具。项目基于斯坦福大学 Hazy Research 与 Scaling Intelligence Lab 的 OpenJarvis 框架开发，保留上游的 Apache-2.0 许可与署名。

> 本文依据 Open Ultron 官方 GitHub 仓库的 README、CHANGELOG、SECURITY-ASSESSMENT、Android 说明与 Releases 页面整理（数据核对于 2026-12-24），属于资料型使用评价，未在一台本机电脑或手机上逐项实机测试。功能状态、模型与价格均以官方仓库为准。

## 一、核心功能

### 1. 唤醒词与离线语音：开口就能问

电脑端装上后，对着麦克风说「Ultron」再接一句问题即可，例如「Ultron, what's the weather?」。官方 README 写明，唤醒词检测和语音识别都在本机离线完成，默认用 Whisper 语音模型，回答以偏金属质感的合成语音播出。首次启动会请用户朗读三句短句来学习声纹，开启 Voice ID 后只回应属于用户本人的声音，电视声或旁人喊「Ultron」会被忽略；说「learn my voice」可以重录，说「forget my voice」可以关掉。

其中一部分指令不走 AI 调用，官方称时间、音量、媒体控制、亮度、锁屏和打开应用这类「即时指令」约 0.1 秒完成，网络不好时也能用。语音和文字两种输入都支持。官方列出的语言为英语、印地语和巴西葡萄牙语，其他语言可通过配置文件调整语音识别语言与回复语言。

### 2. Pilot 模式：让 AI 光标替你操作电脑和手机

Pilot 是 Open Ultron 最有辨识度的部分。在电脑上说出「Pilot mode」再交代任务，例如「Open Calculator and add 12 and 30」，屏幕上会出现一个红色 AI 光标，在应用窗口和浏览器里自己点击、输入、滚动。官方演示动图里，它接管 Windows 计算器按顺序完成了加法与 7×8 的乘法运算。

![Pilot 模式在 Windows 计算器中操作](/GitBoy/images/openultron-voice-assistant-review/04-pilot.jpg)

官方 README 对 Pilot 的边界写得很清楚：电脑端基于 Windows UI Automation，一次请求最多查看 8 个屏幕，长任务会停下来问要不要继续；按两次 Esc 或移动鼠标就会停止。它会复用已经打开的窗口和标签页，凡涉及发送、购买、删除、安装的动作都先弹出确认，等用户说「yes」才执行；密码不输入，密码框出现时不会截图。安卓端的 Pilot 要求 Android 11 及以上，需要在系统无障碍设置里授权，连续 5 分钟无操作或锁屏后自动关闭，并明确拒绝银行、支付、钱包、密码类应用；界面上常驻一个 STOP 按钮。官方坦言它是助手而不是保证，偶尔会点错位置，前几次使用建议在旁边看着。

### 3. 日常事务：提醒、日历、邮件、天气与系统管理

电脑端把这些零碎事务接进一个入口：提醒事项、晨间简报、天气、新闻和网页搜索；配置后可以读取 Google 日历（使用日历的 iCal 私密地址），也可以读取 Gmail 并起草邮件，但官方写明「只读和起草，从不发送」，登录用 Google 应用专用密码而不是账号密码。还可以让它查看剪贴板、打开本机文件、操作浏览器，以及查询系统状态、应用使用时长、开机启动项、关闭应用和清理临时文件。

此外还有两个偏实用的通道：其一是屏幕理解，问「What's on my screen?」时由本机视觉模型看图并解释，截图不离开电脑；其二是 Telegram，配置机器人令牌后可以从手机发文字或语音，收到语音回复。更新日志的未发布部分还列出一个「ADHD 模式」无障碍选项，默认关闭，开启后回答会先说下一步、用几句短话一步一步来。

### 4. 视觉模式与手机相机：把摄像头变成问答入口

电脑端的 Vision mode 会打开摄像头，把画面填进 HUD，可以问食物热量、鸡肉熟没熟、一件商品是什么、哪里买更便宜。官方说明每个问题只发送一帧画面、从不录像也不保存，由 NVIDIA 免费的 Nemotron VL 视觉模型回答，OpenRouter 和本地模型作为后备；画面上的手掌、人脸和身体追踪用 Google MediaPipe 在本机沙箱里运行，举起张开的手掌就能让它停止说话。

手机端把相机做成了独立功能：后置、前置或前后同时取景，对着菜单可以翻译，对着物品可以识别，也可以估算食物热量。对旅行点餐、看不懂外文菜单这类日常场景，这个入口比打字描述直接得多。

### 5. 免费模型与离线模型：不订阅也能跑

Open Ultron 不要求用户向它注册账号，也不收订阅费。电脑端的默认路线是：请求先发到本机的 OmniRoute 模型路由（`127.0.0.1:20128`），按顺序尝试配置好的免费模型——NVIDIA 在 build.nvidia.com 提供的 Nemotron 免费额度，以及 OpenRouter 上名字以 `:free` 结尾的免费模型；如果这些都不可用，则回落到本机 Ollama 上运行的默认模型 `qwen3.5:2b`（约 2 GB，4 GB 显存或纯 CPU 都能跑）。官方说明完全离线时跳过云端配置即可，代价是首字响应从不到 1 秒变成约 2–3 秒。用户也可以跳过 OmniRoute，直接填入 Gemini、OpenAI、Claude、GLM、DeepSeek 等任意一家的密钥，或自定义 OpenAI 兼容服务。

手机端给出三种「大脑」：连接电脑（经 Tailscale 和扫码配对，用电脑的模型、工具和语音，共用聊天记录）；填写 OpenRouter、NVIDIA、Google 的免费 key；或者在手机上直接运行 Google Gemma 4 E2B，首次下载约 2.5 GB，官方建议 6 GB 内存以上的手机，可离线使用、也能看图片。Claude 和 OpenAI 的付费 key 只有在用户明确打开并接受费用提示后才会启用。

![Open Ultron 在 Android 上的界面：人形外观、菜单翻译、记忆停车位、AI 密钥与配对电脑](/GitBoy/images/openultron-voice-assistant-review/03-android.jpg)

在数据流向上，官方 README 与 SECURITY-ASSESSMENT.md 写明：电脑端所有服务只监听 `127.0.0.1`；唤醒词、语音识别、声纹和屏幕理解都在本地完成；API key、验证码和卡号在发往云端模型前会被抹除；上游框架自带的 PostHog 统计、Supabase 排行榜和更新检查已在本项目中移除。手机端密钥用 Android Keystore 加密并排除在系统备份之外，配对只在电脑端发起，取消配对后手机立即失去访问权限（已复制的 key 需在手机上手动清除）。

![Open Ultron 运行结构示意](/GitBoy/images/openultron-voice-assistant-review/05-architecture.jpg)

## 二、适合哪些使用场景？

- **想用语音处理日常小事：** 查天气、设提醒、问日程、暂停音乐、打开某个应用，说一句就能完成，不必切到网页或手机。
- **不想为 AI 助手订阅付费：** 用 NVIDIA、OpenRouter 的免费额度和本地模型组合，官方称全程不需要信用卡。
- **想让 AI 直接替自己操作电脑：** 重复性的点击、填表、在浏览器里翻页和输入，可以交给 Pilot 试跑，重要动作前有确认。
- **在意隐私、希望数据留在本机：** 配合 Ollama 或手机上的 Gemma，可以断开外网使用语音助手；屏幕理解和声纹识别本身就在本地跑。
- **同时用 Windows 电脑和 Android 手机：** 扫码把两端连起来，在客厅用手机问一句，电脑那边去查日历和邮件。
- **想找一个能折腾的开源底座：** 上游 OpenJarvis 的智能体、技能、预设、记忆后端和评测都能通过 `ultron` 命令行继续使用。

如果只需要在手机上用现成的语音助手设闹钟、查天气，系统自带功能已经够用；Open Ultron 的优势在于电脑与手机打通、可离线、可换模型，以及 Pilot 这类代操作能力。

## 三、优点与注意事项

**优点**

1. 免费开源，Apache-2.0 许可证，保留上游 OpenJarvis 的许可与 NOTICE 署名，没有自有账号体系和订阅费。
2. 双端覆盖：Windows 10/11 电脑与 Android 手机各有完整界面，扫码配对后共用对话记录、模型和工具。
3. 模型选择灵活：免费云模型、自己付费的任意兼容服务、本机 Ollama 或手机 Gemma 可以按需切换，断网也能用语音助手。
4. 安全设计比较完整：服务只监听本机、危险操作需口头确认、密钥与验证码脱敏、Pilot 拒绝密码与支付类应用，并单独提供了安全评估文档。
5. 更新非常勤快：项目 2026-11-28 创建，到 12-23 已合并 76 次作者提交和多位贡献者的改动；12-13 发布 1.1.0「Neural orb」，12-21 至 12-22 连续发布四个 Android 版本。目前仓库 3,523 星、574 个 fork。
6. 文档细致：README 覆盖安装、免费 key、模型路由、故障排查，另有 CHANGELOG、SECURITY-ASSESSMENT.md 与 Android 安装说明。

**需要注意**

1. 电脑端目前按源码方式安装，需要 Git、uv（Python 3.11–3.13）和 Node.js 22.22+；官方路线图里「一键 Windows 安装包」仍未完成。
2. Android 端是测试版 APK（arm64，约 38 MB），需要允许未知来源安装，暂无应用商店版本和 iPhone 版本。
3. Pilot 目前只支持 Windows 和 Android 11+，macOS 与 Linux 在路线图里；它是辅助工具，复杂界面可能点错，重要操作建议在旁边看着。
4. 免费模型额度与可用模型由 NVIDIA、OpenRouter 等提供方决定，官方提示免费档位会变、可能限流；免费档下 Google 可能用发送内容改进产品。
5. 完全离线需要额外下载本地模型：电脑端 Ollama 的 `qwen3.5:2b` 约 2 GB，手机端 Gemma 约 2.5 GB。
6. 官方列出的语音语言是英语、印地语和巴西葡萄牙语，中文使用需要按文档自行配置识别与回复语言。
7. Telegram、Gmail、Google 日历均为可选配置，要用才填；项目仍处于快速迭代期，版本与界面可能继续变化。

![Open Ultron 电脑端界面：左侧粒子球外观，右侧人形外观](/GitBoy/images/openultron-voice-assistant-review/02-hud.jpg)

## 四、安装方式

### Windows 电脑（源码安装）

先安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)、[Node.js 22.22+](https://nodejs.org) 和（可选）[Ollama](https://ollama.com/download)，然后执行：

```powershell
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
uv sync --extra desktop --extra voice --extra ultron-desktop --extra browser
cd frontend && npx -y npm@11.19.0 install && cd ..
```

本地模型可以提前拉取：

```powershell
ollama pull qwen3.5:2b
```

接着到 build.nvidia.com 注册并生成免费 API key（以 `nvapi-` 开头），安装并启动本地模型路由，在 `http://127.0.0.1:20128` 后台添加 NVIDIA（可选再加 OpenRouter），创建名为 `ultron-free` 的组合：

```powershell
npm install -g omniroute
omniroute --no-open
```

把密钥写入 `C:\Users\<用户名>\.openjarvis\cloud-keys.env`，在 `~/.openjarvis/config.toml` 里把默认模型设为 `ultron-free`，最后双击仓库里的 `Start Ultron.cmd`，就能看到系统托盘图标、悬浮球和 HUD 界面。其他系统可以用 `uv run ultron gui` 启动服务与网页 HUD，再访问 `http://localhost:5173/ultron`（Pilot 仍限 Windows）。

### Android 手机

1. 在手机上打开 [Releases 页面](https://github.com/codeWithNitish01/OpenUltron/releases)，下载最新测试版 `Ultron-1.0.4-test-arm64.apk` 并允许安装。
2. 首次启动选择「大脑」：填写 OpenRouter、NVIDIA 或 Google 的免费 key，或在手机上载入 Gemma；也可以稍后在设置里与电脑配对。
3. 点球形按钮说话或打字；要用 Pilot，点准星按钮并在系统无障碍设置里授权「Ultron Pilot」。
4. 与电脑配对需要在两端登录同一个 Tailscale 账号，在电脑终端执行 `tailscale serve --bg 8001`，再到 HUD 的 Settings → Phone → Pair my phone 生成二维码，用手机扫码。

官方项目地址：[github.com/codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)

## 五、综合评价

Open Ultron 抓住的是两个正在合流的需求：一是语音助手要真的能替人办事，而不只是聊两句；二是这种助手不该只活在别人的云端和订阅里。它用唤醒词、悬浮球和 HUD 把语音入口做在桌面，用 Pilot 把「说一句、点到位」落到 Windows 应用和安卓屏幕上，再用免费模型额度和本地 Ollama / Gemma 兜住「不花钱」和「能离线」两条底线，这个组合在同类开源项目里并不多见。

从数据看，它在不到一个月里积累 3,523 星、574 个 fork，发布节奏也很密：1.1.0 带来 WebGL2 粒子球，安卓测试版几天内连出四版，路线图里还列着一键 Windows 安装包、macOS/Linux 的 Pilot、安卓后台唤醒词等待办。对于一个个人主导、刚开始迭代的项目，文档能写到 README、CHANGELOG、SECURITY-ASSESSMENT 三份齐全，也说明作者清楚用户会担心什么。

综合来看，如果你愿意花点时间按源码步骤装好 uv、Node 和免费 key，并且手边正好是 Windows 电脑加 Android 手机，Open Ultron 值得一试；先用语音问答和即时指令熟悉它，再打开 Pilot 在旁边看几次，最后决定要不要把它留在桌面上。

**一句话评价：** 一款免费开源、可离线、能代操作电脑和手机的语音 AI 助手，适合愿意动手安装、想把 AI 助手放在自己设备上的人。

---

*资料来源：*

- [Open Ultron 官方 GitHub 仓库](https://github.com/codeWithNitish01/OpenUltron)
- [Open Ultron 官方 Releases 页面](https://github.com/codeWithNitish01/OpenUltron/releases)
- [Open Ultron README（安装、模型、隐私与常见问题）](https://github.com/codeWithNitish01/OpenUltron/blob/main/README.md)
- [Open Ultron 安全与数据保护评估（SECURITY-ASSESSMENT.md）](https://github.com/codeWithNitish01/OpenUltron/blob/main/SECURITY-ASSESSMENT.md)
- [Open Ultron 上游框架 OpenJarvis（斯坦福 Hazy Research）](https://github.com/open-jarvis/OpenJarvis)
