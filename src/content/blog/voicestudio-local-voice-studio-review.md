---
title: "VoiceStudio：把声音克隆、视频配音和有声书装进本机的开源语音工作室，支持 646 种语言"
description: "VoiceStudio 是本地运行的 AGPL-3.0 开源语音工作室：内置 OmniVoice 引擎，支持 646 种语言的声音克隆、视频配音、声音设计、听写转写与有声书制作，无需账号，覆盖 Windows、macOS、Linux、Docker 与手机端。"
pubDate: 2026-12-31T08:13:29+08:00
tags: [开源软件, 效率工具, 影音]
---

![VoiceStudio 官方工作台首页：声音克隆、Design、Dubbing、Stories、Audiobook、Gallery、Transcribe、Workflows、Tools 九个入口](/GitBoy/images/voicestudio-local-voice-studio-review/01-overview.jpg)

给视频配一段外语音、把长文章念成有声书、用自己的声音批量生成口播稿，或者把一段会议录音转成带时间轴的字幕——这些事过去要靠好几个在线服务接力完成：声音克隆一个订阅、配音一个订阅、转写又一个订阅，音频还得先传到别人服务器上。**VoiceStudio** 的思路是把它们收进同一个本地应用里：模型跑在自己的电脑上，不注册账号也能用，功能直接开到声音克隆、视频配音、有声书和听写。

**VoiceStudio** 是 Palash Debnath（GitHub 账号 debpalash）开源的一套本地 AI 语音工作室，应用代码采用 AGPL-3.0 许可，默认引擎是独立的开源语音克隆模型 k2-fsa/OmniVoice。官方文档写明它支持 646 种语言、581k 小时训练数据，界面本身也有 50 种语言；当前稳定版为 v0.6.3（2026-12-24），仓库累计 82 个发行版，GitHub 上约 13.8 万星、1.55 万次 fork。

> 本文依据 VoiceStudio 官方 GitHub 仓库 README、docs 目录下的功能文档、发行说明与官网 voicestudio.sh 整理，属于资料型评价，并未在本机逐项实测。文中截图均取自官方仓库 docs/media/electron（截图中的星标数字是拍摄时的旧值）；Star、版本与价格数据截至 2026-12-31 核对。

## 一、核心功能

### 1. 声音克隆：给一段干净录音，让本机用这个声音朗读

打开首页的 **Voice cloning** 就是克隆工作台（见下方截图）：左边选一个已保存的声音，中间输入要朗读的文本，右边放参考音频和可选的说明信息，点 **Synthesize audio** 生成。官方界面卡片给出的建议是「用 5–15 秒干净语音」；音频质量文档则写明参考片段至少需要 2 秒有效语音，本地 WeSpeaker 编码器会截取最多 6 秒参考音频，与生成结果按每 6 秒一段做说话人相似度比对。

- **参考音频与文本**：OmniVoice 需要知道这段参考录音说了什么，可以手动输入，也可以打开本地语音识别自动转写；文档说明手动输入时参考片段上限 20 秒。
- **本地质量检查**：生成后可对结果打分，检查项包括说话人相似度、削波、段内静音和音高变化；克隆声音的每一处不合格项可以额外重试一次（Retake mismatched lines once）。
- **参考录音来源**：默认用麦克风，桌面版还可以在设置里开启「录制系统音频」，直接从正在播放的视频或播客里取材（Windows 支持；macOS 需 14.2 及以上；Linux 需要手动把 Monitor 源设为默认输入）。
- **保存与复用**：生成过的声音可以保存成声音档案，后续配音、故事和有声书都能直接调用。

![VoiceStudio 声音克隆工作区：左侧已保存的声音，中间脚本，右侧参考音频，底部一键合成](/GitBoy/images/voicestudio-local-voice-studio-review/02-voice-cloning.jpg)

### 2. 视频配音：转写、翻译、按时间轴重配音，导出双轨 MP4

**Dubbing** 是另一个重头页面：拖入音频或视频文件（界面写明支持 MP4、MOV、MKV、WEBM、MP3、WAV、FLAC、M4A），或者粘贴视频链接，也可以直接导入原文字幕（Original SRT）或译文字幕（Translated SRT）。导入后工作区分成三栏：左侧是上传、源语言与目标语言设置，中间是画面与字幕对照，右侧是配音轨预览。

- **翻译方式可选**：内置翻译器包括本地运行的 Argos、NLLB 以及 Google 和可配置的 LLM；Argos 语言包在应用内按需安装，不联网也能完成翻译。翻译质量提供 Fast、Autofit、Cinematic 三档，其中 Cinematic 走 LLM 做更自然的语气润色。
- **逐句可控**：每一句字幕都能单独改时间、换说话人、换声音、调音量和语速，还能单句试听、单句重录；报告写明只改一句时，未改动的句子会复用已保存的配音片段，中断的配音任务也能接着跑。
- **多说话人**：可安装说话人分离（Diarisation）模型自动区分不同说话人，再为每个角色分配不同声音。
- **原生导出**：导出的是带三字母语言标签的原生 MP4，原声轨和配音轨同时保留，播放器能识别音轨语言（官方验收流程用 ffprobe 检查第二条轨标记为 `spa`）；也支持只导出目标语言音轨或逐句片段 ZIP。

![VoiceStudio 视频配音工作区：左侧上传与目标语言设置，右侧原声与西语配音双轨对照](/GitBoy/images/voicestudio-local-voice-studio-review/03-dubbing.jpg)

### 3. 声音设计与有声书：不录音也能造声音，长文分章节朗读

没有合适的声音素材时，可以用 **Design**：在输入框里写下想要的声音，例如截图中的「一位中年英国男声叙述者，音调偏低」，再通过 Auto / Male / Female 与年龄、音高、风格、口音等选项微调，或者直接从预设的 Narrator、News Anchor、Podcast、Storyteller、Whisper、Sichuan（四川话）等起始点里挑一个。文档说明种子（seed）固定时调整特征不会换身份，点 New seed 则生成另一个声音；调试满意后可保存为声音档案。

朗读长文分两个页面：

- **Stories**：适合多人对话的短篇，支持每行单独指定声音或语速，脚本里可以写 `[pause 0.5s]`、`[voice:NAME]`、`[emotion:TEXT]` 等标记；v0.6.0 起还能自动识别普通散文里的角色并分别配音。
- **Audiobook**：适合整本书，用 `# ` 开头的行自动建立章节；可设置作者、朗读者、封面与 ACX / 播客两种响度预设，维护发音词典，导出 MP3 或带内嵌章节的 M4B，并附一份 `HH:MM:SS  章节名` 的 cue sheet 文本。
- **朗读检查**：可选的 Check narration 会用本地语音识别逐段比对脚本与实际发音，并检测音高漂移、重复削波等问题，列出可点击回听的疑点；改错后还能只重录对不上的句子。

![VoiceStudio 声音设计工作区：用一句文字描述声音，下方提供多个预设起点与可调细节](/GitBoy/images/voicestudio-local-voice-studio-review/04-voice-design.jpg)

### 4. 听写与转写：全局快捷键说话成文，音视频一键出字幕

**Transcriptions** 页面同时承担两件事：上传音频或视频做整段转写，以及启动悬浮听写窗口。听写窗口不需要抢占键盘焦点，在设置里配好快捷键与「按住说话 / 切换」模式后，在任意输入框里按下快捷键说话，识别完成后就会把文字插入当前应用；如果系统不允许自动插入，文字会进入剪贴板等待粘贴。

- **模型与清理**：听写默认推荐 Whisper Tiny，自动检测 90 多种语言；不接大模型时，应用会先把「uh、umm」这类语气词、重复词和大小写整理干净。Word replacements 列表可以纠正专有名词（如人名、产品名），听写、文件转写和参考文本都能受益。
- **字幕导出**：转写结果可按原始识别时间段导出 UTF-8 的 SRT 字幕，也能保存纯文本；历史记录保留最近 200 条，可搜索、修订、对比原文，或一键送去当克隆参考文本。
- **语种与说话人**：后端可选 WhisperX（默认）、Faster-Whisper、MLX Whisper、Parakeet TDT、Moonshine、FunASR、sherpa-onnx 等 10 余种识别引擎；原文有说话人变化时还能加说话人标签。

### 5. 本地模型管理：按需下载，标注每套模型的商用许可

所有模型都在 **Settings → Models** 里统一管理，分为 TTS、ASR、Dictation、Diarisation、Translation、LLM 六类。截图中的 TTS 列表显示共 18 项：默认选中并推荐的是 VoiceStudio（k2-fsa/OmniVoice，2.40 GB，Apple MPS），其余还有 KittenTTS（81.9 MB）、MLX-Audio、CosyVoice 3（Apache-2.0）、VoxCPM2（5.00 GB）、MOSS-TTS-Nano（409.6 MB）、GPT-SoVITS（MIT）、IndexTTS 2.5、OmniVoice GGUF、Supertonic-3、MOSS-TTS-v1.5、dots.tts 等。每一项都直接标出运行后端、体积，以及 **Commercial OK / Non-commercial** 的许可标签，只有点了「接受许可」才会真正下载。

苹果芯片用户还可以用 **Model packs** 一次配齐：按 Fast / Balanced / Quality / Max 四档选择，截图里的 Balanced 总下载 2.4 GB、安装后 4.8 GB，包含 OmniVoice TTS、Whisper large-v3 Turbo、Whisper Tiny 与 Parakeet TDT v3。除此之外，应用提供本地 API（默认 `127.0.0.1:3900`，并兼容 ElevenLabs 风格的调用路径）、MCP 服务、监视文件夹和批量队列，方便把语音能力接进自己的工作流。

![VoiceStudio 本地模型管理：TTS 列表显示引擎名称、体积、可用后端与商用许可标签](/GitBoy/images/voicestudio-local-voice-studio-review/05-models.jpg)

![VoiceStudio 模型包：为 Apple Silicon 准备的四档套餐，一次安装语音合成与语音识别模型](/GitBoy/images/voicestudio-local-voice-studio-review/06-model-packs.jpg)

## 二、适合哪些使用场景？

- **短视频与口播配音**：用自己的克隆声音给稿子配音，或给外语视频配中文、方言版本，保留原时间轴。
- **有声书、儿童故事**：把长文分章节渲染成 M4B / MP3，支持多角色分声线朗读和朗读质量自检。
- **录音转文字与字幕初稿**：会议、访谈、网课、播客录音拖进去即可转写，能直接导出 SRT。
- **听写输入**：不希望在线的语音输入服务，又想要全局快捷键说话成文的用户。
- **学术或阅读辅助**：把论文、长文章交给应用朗读，自己挑一个舒服或熟悉的声音。
- **在意隐私的敏感音频**：模型推理全部在本机完成，App 不算账号，不传云端也能用。
- **NAS 或小主机部署**：家里有常开的机器或服务器时，用 Docker 起一个服务，浏览器里就能操作。
- **个人音乐小样**：首页还集合了 ACE Music 的本地音乐生成（Music → Make Music），可以按文字描述生成器乐或带人声的歌曲小样。

## 三、优点与注意事项

**优点**

1. **一套应用覆盖多种语音需求**：声音克隆、声音设计、视频配音、故事、有声书、听写、转写、音乐都在同一个界面里，不必在多个订阅之间倒腾音频。
2. **本地优先、无账号也能用全功能**：官方 README 写明上述功能全部免费、运行在自己的硬件上、无需账号；官网对比表给出开源版与 Pro 版的 7/7 核心功能全部一致，账号、云服务均为「No」。
3. **语言覆盖惊人**：默认 OmniVoice 引擎按文档支持 646 种语言、581k 小时训练数据，常见语种和大量小语种都列在官方语言表内（含中文、粤语等）；界面也有 50 种语言。
4. **引擎可替换、许可标签透明**：二十余个 TTS 引擎条目与十余种识别引擎可以混搭，模型管理器直接把商业可用 / 非商用标签写在每个模型旁边。
5. **安装渠道齐全**：macOS、Windows、Linux 桌面端，Microsoft Store，Docker 镜像，Android 与 iOS 预览版，还有 Homebrew、AUR、Snap 和一条命令安装脚本。
6. **迭代速度快**：2026-04-09 建仓，八个多月拿到约 13.8 万星，累计 82 个发行版；12 月里从 v0.5.10 更到 v0.6.3，12 月 30 日仍在发布 v0.6.4 beta。

**需要注意的前提**

1. **模型权重有单独许可**：应用代码是 AGPL-3.0，但不覆盖模型权重。默认的 OmniVoice 权重是非商用的 CC-BY-NC，做客户项目前要在模型管理器里逐个确认许可；需要商业授权的可以考虑官方的 Pro 许可。
2. **磁盘与硬件门槛**：官方各平台安装文档都写明需要约 10 GB 空闲磁盘（应用、Python 环境与模型权重）；不配 GPU 也能在 CPU 上跑，只是更慢。macOS 仅支持 13.3 及以上的 Apple Silicon，Intel Mac 只能跑界面并连接另一台机器的后端；Linux 只提供 x86_64 包，需要 glibc 2.35 及以上。
3. **Windows 安装包签名状态**：Windows 安装包目前尚未做 Authenticode 签名，安装时 SmartScreen 会弹「Windows 已保护你的电脑」，需要选择「仍要运行」；官方文档写明正在申请 SignPath Foundation 的免费代码签名，状态为待批。Microsoft Store 版本由微软签名，但稳定版要等微软认证，可能比 GitHub 慢一步；beta 只在 GitHub 发布。
4. **Pro 与 Cloud 是另一条线**：Pro 是闭源付费版，需要账号，按官网当前价格页，Pro 为每用户每年 99 美元（首发价，标价 199 美元）、Lifetime 为 199 美元（标价 499 美元），含 1 用户 3 设备同时使用、商业许可与多 GPU 分发等；Cloud 托管 API 尚未上线，当前只能加入抢先体验。个人本地使用用免费开源版即可。
5. **联网行为**：应用只在需要时从 Hugging Face 下载模型权重，不会主动上传音频；产品分析默认关闭，需要用户在首次提示里明确同意才会开启，且只记录固定页面名与操作标签，不含文本、音频与文件名；崩溃报告需手动提交，并会先做凭据擦除。
6. **更新节奏快**：稳定版 v0.6.3 与最新测试版 v0.6.4 beta 5 之间还隔着多个 beta；v0.6.3 的发行说明特别提醒 Windows 用户直接跳过 0.6.2 及更早版本——旧版在更新或卸载时会删掉装在应用目录里的声音、项目和模型。
7. 声音克隆涉及他人声音时，请先取得本人同意并遵守当地法律；项目在 VoiceStudio Cloud 的说明里也写明克隆功能按「经同意」设计。

## 四、安装方式

### macOS（Apple Silicon，macOS 13.3+）

Homebrew（先添加仓库并信任 cask）：

```sh
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio
```

也可以从 Releases 下载 DMG 拖入「应用程序」，或者用官方一键脚本：

```sh
curl -fsSL https://voicestudio.sh/install | sh
```

macOS 安装包已使用 Developer ID 签名并通过 Apple 公证。官方文档提醒，如遇「VoiceStudio 已损坏，无法打开」，那是 Gatekeeper 的隔离属性导致的，按文档里的放行步骤处理即可。

### Windows（10/11 x64）

PowerShell 一行安装：

```powershell
irm https://voicestudio.sh/install.ps1 | iex
```

或者从 Releases 下载安装包，或在 Microsoft Store 搜索 VoiceStudio（商品 ID `9PDMFM4FG106`）。首次启动时应用会自动准备 Python、FFmpeg 与模型权重，无需自己装工具链。

### Linux（x86_64）

```sh
sudo snap install voicestudio
sudo snap connect voicestudio:audio-record
```

Arch 系可走 AUR：`yay -S voicestudio-bin`；也提供 `.deb` 与 AppImage。

### Docker（无头服务器 / 需要常开）

```sh
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d --name omnivoice \
  -p 127.0.0.1:3900:3900 \
  -e OMNIVOICE_API_KEY \
  -e OMNIVOICE_DATA_DIR=/app/omnivoice_data \
  -v omnivoice-data:/app/omnivoice_data \
  ghcr.io/debpalash/voicestudio:stable
```

运行后浏览器打开 `http://localhost:3900`，填入终端打印的 API key 即可；需要 NVIDIA 或 AMD GPU 加速时，官方文档另外给了 CUDA / ROCm 与 Compose 写法。

### 手机端（预览版）

Android 10 及以上可下载 APK，或通过 F-Droid 仓库、Obtainium 安装；iPhone / iPad 需要 iOS / iPadOS 17 及以上，可从 App Store 安装，或下载未签名的 IPA 自行签名侧载。

### 上手三步

装好后打开应用，按官方「Get started」的说明：进入 **Voice cloning**，选一个声音或添加一段干净的参考录音，输入文本后生成。应用会在下载任何模型之前先征求你的同意。

## 五、综合评价

VoiceStudio 切中的是一个正在变大的日常需求：声音正在成为内容生产里的常用素材，但绝大多数人并不想为此同时订阅五六个在线服务，更不想把录音和稿件交给陌生服务器。它把声音克隆、配音、主持朗读、听写和转写做成了一款本地桌面软件，而且把最常用的七项核心功能在开源版里全部开放——不登录、不付费，也能完整走完「克隆一段声音、配一条视频、做一本有声书」的流程。

它最突出的三个地方：一是覆盖面，646 种语言、十余种可切换引擎，加上界面直接标注商用许可，既照顾了普通用户也照顾了挑剔的用户；二是完成度，素材从麦克风、文件、视频链接、系统音频都能进来，输出能落到 MP4 双轨、M4B、SRT 等真正可用的格式，还配了本地 API 和 MCP 供自动化调用；三是维护活跃度，八个多月 82 个发行版、13.8 万星的社区规模，官网还自称问题修复中位数为 1 天。

使用前只要心里有数：模型权重（尤其是默认的 OmniVoice）是非商用许可，做商业项目需要单独确认；准备好约 10 GB 磁盘，Windows 安装包目前还需在 SmartScreen 里手动放行。如果你只是偶尔转写一段录音，在线工具或手机自带听写也许更省事；但如果你想把声音克隆、配音和有声书整套流程搬回自己电脑，VoiceStudio 是目前开源选项里覆盖最全的一个。

**一句话评价：** 把声音克隆、视频配音、听写转写和有声书合进一个本机应用的开源语音工作室，646 种语言、无需账号，适合想低成本把语音内容做起来的普通用户。

---

*资料来源：*

- [VoiceStudio 官方 GitHub 仓库](https://github.com/debpalash/VoiceStudio)
- [VoiceStudio 官方网站](https://voicestudio.sh)
- [VoiceStudio Pro 价格与功能对比页](https://voicestudio.sh/pro)
- [VoiceStudio 发行版与下载（GitHub Releases）](https://github.com/debpalash/VoiceStudio/releases)
- [VoiceStudio 许可证文件（AGPL-3.0）](https://github.com/debpalash/VoiceStudio/blob/main/LICENSE)
