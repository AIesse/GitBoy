---
title: "ACE Music V1 Flash：输入描述和歌词，在自己电脑上生成一整首歌"
description: "ACE Music V1 Flash 是可在本机运行的开源 AI 音乐模型：输入描述与歌词生成最长 10 分钟的歌曲，边生成边播放，支持改谱、翻唱与导出。"
pubDate: 2026-12-20T08:16:04+08:00
tags: [开源软件, 影音, 工具, macOS]
---

![ACE Music V1 Flash 应用主界面：Songs / Speech / Sounds 三个页签、曲库、当前歌曲与底部播放器](/GitBoy/images/ace-music-flash-local-song-generation-review/01-app.jpg)

想做一首只属于自己的歌，多数人的第一反应是打开 AI 音乐网站：注册、登录、贴描述和歌词、生成几首，接着遇到下载要开会员、风格受限，或者犯嘀咕「我写的东西传到哪儿去了」。对只想给视频配一段原创 BGM、给家人写首生日歌的普通人来说，云服务不是不能用，只是隔着一层别人的服务器。

**ACE Music V1 Flash** 是把这件事搬回自己电脑的开源 AI 音乐模型：输入一段描述和可选的歌词，就能生成最长 10 分钟的 48 kHz 立体声歌曲，边写边播；也能把现成的歌翻唱成另一种编曲，或者先写出乐谱、改完再出声。项目由 TimeDomain 公司发布在 ACE-Music 组织下，仓库源码采用 Apache-2.0 许可证，提供 macOS、Windows、Linux 的桌面安装包与命令行工具，另附一个在线体验入口。

> 本文依据 ACE Music V1 Flash 官方 GitHub 仓库的 README 与 docs 文档、Releases 的 v0.3.2 发布信息，以及官网 acemusic.ai 的项目页与定价页整理，数据核对日期为 2026-12-20。本文属资料型评价，未在本机安装实测，速度与音质数字均为官方口径；界面配图取自官方仓库，流程图为据官方文档自绘。

## 一、核心功能

### 1. 一段描述加一段歌词，生成一整首歌

ACE Music V1 Flash 的创作输入只有两块文字。**描述**写歌曲听起来是什么样：曲风、乐器、人声类型、情绪、制作质感，官方 PROMPTING 文档建议按「风格 → 人声 → 乐器 → 情绪 → 制作 → 速度」的顺序写，可以是一段话，也可以是一串标签。**歌词**按段落写，用 `[Verse]`、`[Chorus]`、`[Bridge]`、`[Guitar Solo]` 等方括号标签分段，还能在标签后面加破折号写编曲提示，比如 `[Chorus - Full Band, Stacked Harmonies]`；只有标签没有歌词的段落会被当作纯器乐间奏。

按官方 README 与 PROMPTING 文档，它能生成最长 10 分钟、48 kHz 立体声的完整歌曲，支持约 30 种语言演唱，也可以生成纯音乐；描述为必填，描述与歌词合计上限 4,096 字符。歌词留空、或者只写了 `[Intro]` 这类标签时，会自动按 `[Instrumental]` 处理。歌曲长度与歌词量和段落数有关，也可以用参数把时长、速度（BPM）、调性、拍号直接写死。

不知道怎么写提示词，可以直接从内置示例起步：官方文档写明程序自带 200 条示例提示词，覆盖 30 种语言和 40 首纯器乐，界面里可按来源、语言、风格筛选，点「Use」只填入描述和歌词，不会直接开始生成；自己的描述也能收藏为常用提示词。

![提示词库：按来源、语言与风格筛选内置示例或收藏的提示词](/GitBoy/images/ace-music-flash-local-song-generation-review/02-prompts.jpg)

### 2. 边写边听：三个模型接力，流式出声

Flash 的核心卖点是「快于播放速度」的流式生成。按官方 README 与 docs/HOW_IT_WORKS.md，一条提示词要经过三个模型：先由改造自 Qwen3.5 2B 的**循环 Transformer** 语言模型（24 层权重、按 32 层深度计算，中间 8 层核心默认跑两遍）写出构思和可选的 ABC 乐谱，再按每秒音频 25 个 token 的节奏写音乐 token；可选的 **DSpark 草稿模型**一次提出多个候选 token，语言模型一遍校验、只保留自己会采样的那些；最后由一个 2B DiT 和卷积音频解码器，把 token 按每 30.72 秒一个窗口渲染成 48 kHz 立体声，相邻窗口重叠续写。

直接体验是歌还没写完，播放器就能出声：播放条会显示已有多少秒音频可播，生成中途可以暂停、继续或停止，停下来的歌保留已生成部分，仍可播放和下载。

![ACE Music V1 Flash 出歌流程：描述与歌词经语言模型、草稿模型、DiT 与解码器流式出声](/GitBoy/images/ace-music-flash-local-song-generation-review/03-pipeline.jpg)

官方给出的参考数字是：RTX 5090 上首段音频 4.4 秒、一首 3 分 40 秒的歌 55 秒完成，M5 Max 上首段音频 10.7 秒；在 README 列出的十一台实测机器上，生成速度全部快于实时播放，从 RTX 5090 的约 8 倍实时到 16 GB Radeon 的约 1.2 倍实时。官方 README 用两张图给出了横向对比：

![官方 README 的 WildSongBench 综合指数与首段音频耗时对比：Flash 位于左上角，官方标注为最快且综合指数最高](/GitBoy/images/ace-music-flash-local-song-generation-review/06-overview.jpg)

![官方 README 展示的 Artificial Analysis AA-Music-Vocal v1.1 榜单（2026-12-03）：ACE Music v1 以 1158 Elo 居首](/GitBoy/images/ace-music-flash-local-song-generation-review/07-leaderboard.jpg)

### 3. Plan 与 ABC 乐谱：可以改，也可以重写

Flash 不是「一键抽卡」就结束。每次生成前它都会先写一份 **Plan**（速度、调性、拍号、时长、语言）；在「Score + audio」模式下可以通过「Edit plan → Preview plan」先预览，改完 BPM 等字段再生成。完成后「当前歌曲」面板会列出这些参数，并保留可复用的描述、歌词与输入 JSON。

写了乐谱的歌可以在三种视图里查看和修改：**Roll** 是钢琴卷帘，拖动音符改音高、双击添加、按 Delete 删除；**Staff** 是五线谱；**ABC** 是 ABC 记谱法纯文本，改完点「Apply changes」即可。改完可以「Generate audio」按新乐谱重新出声，或「Redo from this bar」从播放位置所在的小节重写后半段；也能导入自己的 `.abc` 文件。命令行对应 `--abc`（先生成乐谱）、`--score song.abc`（按乐谱生成）与 `acemusic plan`。

针对「开头不错、后面跑偏」的情况，它提供**从指定秒数重写**（retake）：保留前 N 秒，只重写后面的部分，结果保存为一首新歌，原曲不动；命令行是 `acemusic retake SONG --at 30`。随机种子（seed）也可控：相同权重、后端、精度和并发设置下，同一 seed 与同一组设置会得到同一首歌，所以提示词快接近满意时，官方建议先换几个 seed 试试，而不是急着改写提示词。0.2.1 版起还支持 LoRA 适配器：在运行中的模型旁点「LoRA +」，填入匹配的 `.safetensors` 文件或 PEFT 目录，强度默认 1、上限 2，同一时间只启用一个，切换需重启服务。

### 4. 翻唱、曲库与导出

翻唱（Cover）保留原曲的旋律和和弦，把风格、乐器、人声、歌词换掉：在 Flash 下把曲库里的歌拖到「Reference song」，写清新的编曲描述，确定人声八度或整体移调后生成即可。按 docs/COVER.md，用乐谱生成的歌可直接翻唱；普通录音要先用 SheetSage2 转录成 ABC 乐谱——该组件需单独下载，首次使用时页面会给出步骤，权重为 CC BY-NC 4.0（非商用），需要 Python 3.10/3.11 与 FFmpeg。官方提醒转录错误会带进翻唱，生成前最好对照原曲检查乐谱。

曲库部分，README 与 APP 文档列出的能力包括：按标题、描述、歌词或 seed 搜索，按最新、最旧、最多点赞排序，支持列表或封面墙浏览；工作区与歌单用来把不同项目分开；可上传自己的音频（单个最大 300 MB）作参考或翻唱素材；歌曲还能改标题、换封面、点赞或踩。歌曲保存在设置里指定的音频目录，更新或卸载应用都不会删除。

导出格式有三种：无损 **FLAC**、**MP3（320 kbps）** 和 **WAV（24-bit）**，在「Current song」的 Download 处选择。桌面端下载会弹出系统的保存对话框；命令行用 `acemusic export SONG -o song.mp3`。

### 5. 不止唱歌：语音、音效与多种入口

0.3.0 版把歌曲、语音、音效合并到同一工作区：左侧切到 **Speech** 即可文本转语音，切到 **Sounds** 生成音效。按 docs/MODELS.md，语音可用 Kokoro 82M（Q8_0 GGUF，181 MiB，54 种声音，适合英文旁白）或 Supertonic 3，音效可用 MOSS-SoundEffect v2；音乐类还支持 ACE-Step 1.5、ACE-Step 1.0 与 YuE2 三种可选模型，在 Setup 的模型文件页按任务勾选下载。只用 Flash 不需要装这些。

![设置面板：查看当前运行配置，并在 Flash、YuE2、ACE-Step 1.5 / 1.0 之间切换生成模型](/GitBoy/images/ace-music-flash-local-song-generation-review/04-settings.jpg)

![Speech 页签：选择 Kokoro 82M 声音，把一段英文旁白转成语音，结果与歌曲共用同一个曲库](/GitBoy/images/ace-music-flash-local-song-generation-review/05-speech.jpg)

入口方面，`acemusic` 这同一个程序既是桌面应用、网页、命令行，也是带 HTTP API 的后台服务和智能体技能。桌面应用和浏览器打开同一张页面：浏览器访问 `http://127.0.0.1:23765`，页面跟随浏览器语言，也可在右上角切换；桌面版支持关闭窗口时最小化到托盘和可选自动更新。命令行常用命令有 `run`（生成）、`examples`、`list` / `show`、`retake`、`export`、`upload`、`hardware`（查看显卡与自动配置）与 `profile`（给电脑测速）。CHANGELOG 0.2.0 写明本地 API 会拒绝来自其他站点的请求。

## 二、适合哪些使用场景？

- **给短视频、活动视频、播客配原创音乐的人：** 不想用版权不明的曲库，也不想为一段几十秒的背景乐开会员，本地生成、导出即用。
- **想给家人朋友写歌的人：** 生日、纪念日、婚礼上放一首带名字的歌，歌词自己写，风格交给模型补全。
- **音乐爱好者和初学编曲的人：** 用 ABC 乐谱先看旋律和和弦，改两笔再让模型出声；也可以用 retake 反复打磨副歌。
- **想翻唱或改编的人：** 把自己录的旋律变成另一种编曲，但需额外装 SheetSage2，并接受转录误差。
- **在意素材不外传的人：** 模型、页面和服务都跑在本机，官网写明「nothing leaves your machine」。
- **需要旁白和音效的自媒体作者：** 同一个应用里的 Speech 与 Sounds 页签，顺带解决解说配音和转场音效。
- **有 NVIDIA 独显的 Windows/Linux 用户，或 Apple 芯片 Mac 用户：** 官方对这两类硬件的自动配置最完整。

如果只是偶尔想听个 AI 生成的旋律，不想下载十几 GB 模型、也不想折腾显卡环境，直接用官网的在线体验更省事。

## 三、优点与注意事项

**优点**

1. 免费开源、本地优先。源码采用 Apache-2.0 许可证；截至 2026-12-20 核对，仓库有 5,435 星、307 个 fork，创建于 2026-12-11，最近一次推送是 2026-12-19，仍处于高频维护状态。
2. 更新节奏极快。从 2026-12-11 发布 v0.1.0 到 12-18 发布 v0.3.2，8 天内连发 9 个版本，期间补上了翻唱转录、LoRA、Plan 预览、多模型工作区等功能，更新日志逐条写得清楚。
3. 硬件覆盖广。Apple 芯片走 MLX；NVIDIA 走 vLLM 加 PyTorch；AMD 在 Linux/Windows 有对应路径；其他显卡可走 Vulkan 或 CPU 的 C++ 后端，官方称最低 8 GB 显存的笔记本 GPU 也能跑（8 GB 用 `--staged` 分阶段模式）。
4. 速度是实打实的卖点。官方数据：RTX 5090 首段音频 4.4 秒、3 分 40 秒的歌 55 秒完成，M5 Max 首段 10.7 秒；官网项目页还列出 8 GB 显存的 RTX 5060 Laptop 首段 11.9 秒。
5. 可控性和完整性兼顾。既能一键出歌，也能改 Plan、改 ABC 乐谱、指定 BPM/调性/拍号、固定 seed、从指定秒数重写、加载 LoRA；导出覆盖无损 FLAC、MP3 320 kbps 与 WAV 24-bit，桌面/网页/CLI/API 四个入口共用同一套曲库。

**需要留意**

1. 许可证要分层看。仓库源码是 Apache-2.0，但模型权重按《ACE Music v1 Flash Community License Agreement》发布，不是 Apache。许可原文写明：允许商用，但对外提供的产品、网站或服务需标注「ACE Music」并链接到 acemusic.ai；年收入首次超过 50 万美元须在 30 天内书面告知，之后需另签书面许可；把模型作为「以生成音乐或音频为主要目的」的服务对外提供（API、托管服务、主要用途为生成音乐的网站或应用），无论收入多少都要单独书面许可；官方对生成的 Outputs 不主张权利，输出合规由使用者负责。个人在自己电脑上使用不受商用条款约束，做产品前请读许可原文。可选的 YuE2、SheetSage2 权重是 CC BY-NC 4.0（非商用），Kokoro 82M 标注为 Community 许可。
2. 硬件与磁盘有门槛。INSTALL 文档写明四个模型目录约 13 GB，另加 Python 推理环境；最低 8 GB 显存（8 GB 用 `--staged`，一次只加载一个 worker）。macOS 只提供 Apple 芯片的 arm64 安装包，文档明确 Intel Mac 不在依赖锁定范围内；Windows 上的 AMD 显卡不能自动配置，要手动准备 ROCm 版 PyTorch 环境；NVIDIA 默认不启用 DSpark 草稿模型，需要 `acemusic setup --with-drafter`。
3. 项目很新，变化快。仓库创建至今只有一周多，目前开放的 issue 与 PR 计数为 82；CHANGELOG 0.3.0 还专门提示 Windows 老版本升级要先手动装一次 0.3.0 安装器。建议跟着 Releases 与更新日志升级，不要在创作中途频繁切版本。
4. macOS 首次打开需要手动放行。官方 README 给出步骤：打开 DMG、把 ACE Music 拖进「应用程序」，若系统提示无法验证，到「系统设置 → 隐私与安全性」点「仍要打开」。说明文档未写明签名与公证状态；首次启动还要下载模型和 Python 依赖，等待时间取决于网络。
5. 本地版和在线版是两套东西。本地软件免费（开源、免费运行）；官网在线服务按定价页分为 Free（每天 4 首、不可下载）、Creator 7.90 美元每月（按年计费省 24 美元）、Artist 16.58 美元每月（按年计费省 149 美元）。而 acemusic-v1-flash 体验页写的是「每天最多 10 首、一次一首、作品保存在他们的服务器」，两处数字口径不完全一致，以官网当日页面为准。
6. 基准成绩是官方口径。WildSongBench 综合指数 83.28、SongBench 6.582 等对比由项目方给出并称可按 REPRODUCE 复现；Artificial Analysis 人声榜截图（AA-Music-Vocal v1.1，2026-12-03）显示 ACE Music v1 以 1158 Elo 领先 Suno v6 的 1144，官网项目页写的是 1160 对 1144，同为官方展示，数值有更新差异。本文没有独立实测，音质与速度请以自己机器上的 `acemusic profile` 为准。

## 四、安装方式

### 桌面安装包（普通用户）

1. 打开官方 [Releases 页面](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest)，目前最新为 v0.3.2（2026-12-18）。按系统选择：
   - macOS（Apple 芯片）：`ACE-Music-macOS-arm64.dmg`，13.7 MB
   - Windows（x64）：`ACE-Music-Windows-x64-setup.exe`，307.8 MB；另有 `.msi` 307.3 MB
   - Linux：AppImage 91.9 MB，`.deb` 14.4 MB，`.rpm` 14.5 MB
2. 安装包体积小是因为模型另下。首次启动会走四步向导：检查显卡与内存 → 确认自动选出的运行配置 → 选择模型文件目录 → 开始下载并启动。
3. 之后打开应用即可进入创作页面；也可以手动在浏览器打开 `http://127.0.0.1:23765`，桌面应用与网页共用同一套后台服务。应用菜单里的「Setup…」可以重新打开向导。
4. macOS 首次打开若提示无法验证，按 README 到「系统设置 → 隐私与安全性」点「仍要打开」；如果提示应用「已损坏」，删掉重新从官方 Releases 下载。

### 命令行一行安装

macOS（Apple 芯片）与 Linux（x86-64）：

```sh
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh
```

Windows（PowerShell）：

```powershell
irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex
```

官方 INSTALL 文档说明，脚本会核对发布校验和，程序装到 `~/.local/bin`（Windows 为 `%USERPROFILE%\.local\bin`），不会修改 PATH 和 shell 配置文件。装好后先列示例、再生成第一首歌：

```sh
acemusic examples
acemusic run --example 009 -o duet.flac
acemusic run "warm jazz piano, rain at night, soft female vocal" --lyrics-file lyrics.txt -o song.flac
acemusic service start
```

首次运行会自动启动后台服务并准备好对应的 Python 环境，之后打开 `http://127.0.0.1:23765` 就能在网页里听和改。

### 从源码运行

需要 Git、uv、Python 3.12 及以上（Windows 用 vLLM 时是 3.13，ROCm 为 3.14），构建命令行需要 Rust 1.89+（桌面端 1.90+）：

```sh
git clone https://github.com/ACE-Music/ACE-Music-V1-Flash.git
cd ACE-Music-V1-Flash
uv sync --extra mlx                               # Apple 芯片 Mac
uv sync --extra pytorch --extra vllm              # Linux NVIDIA
uv sync --extra vllm                              # Windows NVIDIA（Python 3.13）
cargo build --release --locked
```

AMD、海光 DCU、摩尔线程 GPU 与 C++ 后端的安装步骤各不相同，见官方仓库 docs/INSTALL.md 及对应专题文档。以上仅整理官方命令，本文未实机编译验证。

## 五、综合评价

ACE Music V1 Flash 做的事很具体：把「一句话生成一整首歌」从云端会员功能变成了本地软件。它不只是能出声的玩具，而是把整条创作链路都摆在用户面前——先看 Plan，再看 ABC 乐谱，不满意可以改谱、换 seed、从指定秒数重写，也可以拿现成的歌翻唱；导出无损 FLAC、320 kbps MP3 和 24-bit WAV，作品文件留在自己的硬盘里。

它最值得肯定的有三点：免费开源且本地优先，官网写明素材不出本机；硬件覆盖从 Apple 芯片到 NVIDIA、AMD 乃至 Vulkan/CPU，8 GB 显存笔记本也能起步；迭代极快，一周多时间连发 9 个版本，文档把安装、提示词、翻唱、API 都写得很细。需要提前知道的也很明确：模型权重是社区许可而非 Apache，做产品、对外提供服务或商用要对照条款；13 GB 模型加 8 GB 显存起步是硬门槛；项目才起步一周多，版本更新频繁，macOS 首次打开需要手动放行。

**一句话评价：** 一款把完整 AI 写歌工作流装进自己电脑的免费开源工具，适合愿意准备 8 GB 显存以上显卡、重视素材留在本机的创作者；不想折腾硬件的人，先用官网在线体验试听再决定。

---

*资料来源：*

- [ACE Music V1 Flash 官方 GitHub 仓库](https://github.com/ACE-Music/ACE-Music-V1-Flash)
- [ACE Music V1 Flash 官方项目页](https://acemusic.ai/acemusic-v1-flash/)
- [ACE Music 官方定价页](https://acemusic.ai/pricing)
- [ACE Music V1 Flash 官方 Releases 发布页](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases)
- [ACE Music V1 Flash Hugging Face 模型页（含权重许可原文）](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
- [ACE Music V1 Flash 源码许可证（Apache-2.0）](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE)
