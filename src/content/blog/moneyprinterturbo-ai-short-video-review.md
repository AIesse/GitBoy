---
title: "MoneyPrinterTurbo：输入一个主题就能出片的开源 AI 短视频工具，文案、素材、配音、字幕一条流水线"
description: "免费开源的 AI 短视频生成工具 MoneyPrinterTurbo：给出主题即可自动生成文案、匹配素材、配音、加字幕并合成高清成片，支持竖屏、横屏和方形，提供桌面版、WebUI、Docker 与 CLI。"
pubDate: 2026-12-23T08:26:57+08:00
tags: [开源软件, 影音, 效率工具]
---

![MoneyPrinterTurbo WebUI：左侧写视频主题，中间选素材、配音与字幕样式，底部一键生成视频](/GitBoy/images/moneyprinterturbo-ai-short-video-review/01-webui.jpg)

做一条几十秒的短视频，真正花时间的通常不是剪辑本身：先想文案，再按关键词去素材站翻画面，逐段下载、裁尺寸，接着配音、对字幕、找配乐，最后才在剪辑软件里拼起来。对不熟悉剪辑的普通人和小团队来说，这套流程走一遍，半天就过去了；想做竖屏、横屏、方形几个版本，还得重来。

**MoneyPrinterTurbo 是一款免费开源（MIT 许可证）的一站式 AI 短视频生成工具，由 harry0703 用 Python 开发。** 只需提供视频主题或关键词，它就会按官方内置的流程自动生成视频脚本、提炼素材搜索关键词、匹配素材、合成配音、生成字幕和配乐，并用 FFmpeg 合成高清短视频；文案、素材、配音、字幕和配乐每个环节也可以换成自己的内容。

> 本文依据 MoneyPrinterTurbo 官方 GitHub 仓库说明、发布说明、配置文件示例与官方示例画廊整理（数据核对时间 2026-12-23），属于资料型使用评价，未逐项实机测试，功能与界面以官方最新版本为准。

## 一、核心功能

### 1. 从主题到成片的一条自动流水线

整个流程按步骤串在一起：输入主题（也可以先写好视频文案，或补充英文素材关键词）；大模型根据主题生成分段文案，并提炼每段对应的素材搜索词；程序按关键词从素材站取回视频片段；随后生成配音、按配音时间轴生成字幕，混入背景音乐，最后由 FFmpeg 拼接、裁剪并渲染成片。

官方说明写明，脚本、配音、素材、字幕、配乐和剪辑各环节都支持使用自定义内容，也支持批量生成多条成片与任务历史记录。v1.3.13 把生成进度和任务管理做了改进：从文案生成到视频合成可以逐步查看进度与运行日志，历史任务支持分页，删除任务及其文件前会再次确认。生成设置与 API Key 也支持导入、导出和恢复。

![从一句主题到一条成片：MoneyPrinterTurbo 的处理链路示意](/GitBoy/images/moneyprinterturbo-ai-short-video-review/05-workflow.jpg)

### 2. 脚本与模型：国内外的模型服务都能接

视频文案可由 AI 自动生成或改写，支持多语言脚本，也可以直接填入自定义文案。README 列出的模型服务覆盖了国内外主流选择：Kimi / Moonshot AI、OpenAI、Anthropic Claude、Google Gemini、DeepSeek、阿里云通义千问、Microsoft Azure OpenAI、火山引擎方舟、xAI Grok、MiniMax、小米 MiMo 等，同时兼容 OpenRouter、Ollama、OneAPI、LiteLLM 等统一网关、聚合平台和本地运行环境。

对国内用户来说，这一点比较实用：WebUI 里直接选择已经配置好的服务商即可，写作、提炼素材关键词和生成发布文案都会走同一个模型入口，不需要额外写提示词模板。

### 3. 素材来源：库存素材、本地上传与 AI 文生视频

画面素材有三条路。第一条是用免费库存素材站：Pexels、Pixabay 和 Coverr，默认素材来源是 Pexels；第二条是上传自己的本地图片和视频，或用 OpenAI 兼容的文生图接口生成图片；第三条是接入文生视频服务，按脚本或关键词生成片段，README 中列出的接入方包括火山引擎方舟 Seedance、HiAPI、WaveSpeed AI、MuAPI、胜算云 LoomLoom 等多家。

片段层面可以调整时长、播放速度和转场，选择「裁剪填满」或「留边适配」，素材匹配方式可设为随机或按文案顺序。官方也写明，接入部分付费 AI 视频服务时，提交前需要先确认费用。

![官方示例成片（横屏 16:9）：库存素材、配音与字幕合成后的画面](/GitBoy/images/moneyprinterturbo-ai-short-video-review/03-example-landscape.jpg)

### 4. 配音、字幕与配乐

配音支持三种方式：自动配音、上传配音和无配音。自动配音里，WebUI 的「Azure TTS V1」基于 Edge TTS，官方写明免费且无需 API Key；此外还接入了 Azure TTS V2、SiliconFlow、Google Gemini、小米 MiMo、MiniMax、ElevenLabs，以及可自托管的 Chatterbox、Kokoro，和 Fish Audio、ModelBest VoxCPM 等。VoxCPM 还支持上传参考音频复刻说话人音色，README 标注上传文件最大 20 MiB、转换后的单个 WAV 最大 5 MiB。音色可以试听，也能预览整段配音。

字幕有两种生成方式：默认的 `edge` 模式直接用 TTS 时间戳生成，速度快、不需要 GPU；`whisper` 模式使用本地 faster-whisper 转写音频，适合需要更准确时间轴的场景，默认模型 `large-v3` 约 3 GB，也可以改成约 1.6 GB 的 `large-v3-turbo`。字幕支持整句或逐词显示、弹簧弹出入场动画，字体、位置、颜色、大小、描边和背景样式都能在界面里调；字幕字体放在项目的 `resource/fonts` 目录下，也可以自己放字体进去。

背景音乐位于 `resource/songs` 目录，可选随机配乐、试听预设歌曲或上传本地音乐，音量单独控制。

![官方示例成片（竖屏 9:16）：字幕样式与画面示意，左「第一班地铁穿过隧道」，右「并把能量储存在新的枝叶里」](/GitBoy/images/moneyprinterturbo-ai-short-video-review/04-example-portrait.jpg)

### 5. 输出规格与跨平台发布

成片支持竖屏 `9:16（1080×1920）`、横屏 `16:9（1920×1080）` 和方形 `1:1（1080×1080）` 三种画幅。README 写明支持一键跨平台发布：生成完成后可自动上传至 TikTok、Instagram 和 YouTube Shorts，发布时可由大模型生成标题、文案和话题标签，并可配置 YouTube 的可见性与是否面向儿童。

此外，官方还提供了一个可选的 CLI 本地视频项目功能（见 `docs/video-projects.md`）：把场景、素材和旁白记录成不可变修订，依赖和 SHA-256 校验一致时复用未改动的渲染产物，适合需要反复修改单个镜头、又不想整片重渲染的场景。

## 二、适合哪些使用场景？

- **做科普、清单、口播类短视频的自媒体：** 有一个主题就能先跑出文案、配音、字幕和画面都齐全的草稿，再按需替换素材和文案，省掉最耗时的找素材和拼接。
- **小团队做产品介绍、活动预告：** 把卖点和主题交给工具生成一段 9:16 或 16:9 的短片，用作社交平台的日常更新。
- **老师、培训讲师和知识分享者：** 把知识点转成带字幕、带配音的短视频，字幕和配音不必逐句手动制作。
- **不熟悉剪辑软件的人：** 不用打开专业剪辑工具，在浏览器里填主题、选画幅和音色，点击「生成视频」即可。
- **需要批量生产的开发者或团队：** 通过 API、CLI 或批量任务清单接入内部流程；也可以把官方提供的 Skill 文档交给支持终端的 AI Agent 代为安装、配置和出片。

如果只是偶尔剪一条生活视频、需要大量手动转场和调色，传统剪辑软件仍更合适；MoneyPrinterTurbo 的定位更偏向「按主题批量生成结构化成片」。

## 三、优点与注意事项

**优点**

1. 免费开源，MIT 许可证。截至 2026-12-23 仓库有 150,350 星、24,307 个 fork，约 1,370 次提交、约 220 位贡献者（含匿名），社区规模在开源 AI 视频工具里数一数二。
2. 更新节奏快：v1.3.11（11-23）、v1.3.12（12-08）、v1.3.13（12-15）几乎每周一版；v1.3.13 重新设计了服务商设置，还加入音色搜索筛选与更细的任务进度。
3. 入口齐全：桌面版、pip 安装的 WebUI、Docker、CLI、HTTP API 和 AI Agent Skill 都能用，同一套流水线可按环境选择。
4. 每个环节都能替换：文案、素材、配音、字幕、配乐都支持自定义，不是只能按固定模板出片。
5. 国内服务接入多：Kimi、DeepSeek、通义千问、火山引擎方舟、小米 MiMo、MiniMax 等模型以及多个国内配音服务都在支持列表里，中文文档和默认配音对国内用户比较友好。
6. 不需要独立显卡也能跑：默认字幕模式不依赖 GPU，GPU 只在启用 Whisper 转写、批量生成等场景下推荐。

**需要留意**

1. 多数在线服务需要自备 API Key：大模型、在线配音和素材站都要在 WebUI 里填写对应凭据（Pexels、Pixabay 的 Key 可免费申请），费用由各自服务商决定；Edge TTS 配音免费且无需 Key。
2. 桌面版有平台限制：macOS 版仅提供 Apple Silicon 包且要求 macOS 14 或更新，不支持 Intel Mac；Windows 为 x64；Linux 为 Ubuntu 22.04 x64。v1.3.13 三个 ZIP 包体积分别约 389 MB、434 MB 和 527 MB。
3. 本地部署需要 Python 3.11 或更高版本（推荐 3.11）；切换 Whisper 字幕后，首次使用需要下载约 3 GB 的默认模型，也可改用约 1.6 GB 的 `large-v3-turbo`。
4. GitHub 发布节奏与 PyPI 略有差异：桌面版已到 v1.3.13（2026-12-15），PyPI 上的官方包 `mpt` 最新为 1.3.12（2026-12-08 上传）。
5. 仓库自带的默认背景音乐来自 YouTube，README 提醒如有侵权可删除；对外发布时建议换成自己有授权的音乐和素材。文生视频等付费服务按服务商计费，提交前需确认费用。
6. 跨平台自动发布属于官方列出的功能，具体账号授权和支持的平台范围以官方最新界面为准。

## 四、安装方式

官方提供了多种安装途径：不想折腾的用桌面版；有 Python 环境的用 pip；想隔离环境的用 Docker；需要自动化的用 CLI 或 API。

![MoneyPrinterTurbo 的四种打开方式示意](/GitBoy/images/moneyprinterturbo-ai-short-video-review/06-ways.jpg)

### 桌面版

1. 打开 [官方 Releases 页面](https://github.com/harry0703/MoneyPrinterTurbo/releases)，下载最新版对应系统的 ZIP：Windows x64、macOS ARM64（macOS 14+，Apple Silicon）或 Ubuntu x64。
2. 解压整个包：Windows 双击 `MoneyPrinterTurbo.exe`；macOS 打开 `MoneyPrinterTurbo.app`；Ubuntu 运行 `MoneyPrinterTurbo/bin/mpt-desktop`。
3. 按首次启动的分步引导填写大模型、素材来源和配音服务，即可开始生成。

### 通过 pip 安装 WebUI

需要 Python 3.11 或更高版本。官方 PyPI 包名为 `mpt`（由 harry0703 维护）：

```shell
python3 -m venv .venv
source .venv/bin/activate
python -m pip install mpt
mpt webui
```

Windows 下激活虚拟环境用 `.venv\Scripts\Activate.ps1`。指定端口且不自动打开浏览器可运行 `mpt webui --port 8503 --headless`。首次启动会自动创建 `config.toml`，安装版的数据目录为：

- macOS：`~/Library/Application Support/MoneyPrinterTurbo`
- Windows：`%LOCALAPPDATA%\MoneyPrinterTurbo`
- Linux：`~/.local/share/MoneyPrinterTurbo`

启动前设置 `MPT_HOME` 可以更改目录，生成的视频位于其中的 `storage/tasks` 下。后续升级运行 `python -m pip install --upgrade mpt`。

### Docker 部署

先在仓库目录把 `config.example.toml` 复制为 `config.toml`，再启动官方预构建镜像：

```shell
cd MoneyPrinterTurbo
cp config.example.toml config.toml
docker compose -f docker-compose.release.yml up
```

镜像为 `ghcr.io/harry0703/moneyprinterturbo:latest`，会同时启动 WebUI（`127.0.0.1:8501`）和 API（`127.0.0.1:8080`），并挂载 `./config.toml` 与 `./storage`。默认只监听本机 `127.0.0.1`。如果本地重新构建（`docker compose up`），构建默认使用中国大陆的 apt/PyPI 镜像源；在海外可加 `--build-arg DOCKER_BUILD_MIRROR=default --build-arg PIP_USE_OFFICIAL=1`。

### 源码运行、CLI 与 API

```shell
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
sh webui.sh        # Windows 用 webui.bat
```

启动 API 服务用 `uv run python main.py`，默认监听 8080 端口，接口文档在 `http://127.0.0.1:8080/docs`。

不想开浏览器时可以直接用命令行生成视频：

```shell
uv run python cli.py --video-subject "人工智能如何改变日常生活"
```

顺序执行多个任务可传入 JSON 或 JSONL 清单，清单最多 100 个任务且不超过 1 MiB：`uv run python cli.py --batch-file ./tasks.json --stop-at video`。命令行也支持把官方 Skill 文档（`docs/skill/SKILL.md`）交给支持读取文档并操作终端的 AI Agent，由其自动完成安装、配置和生成；README 注明目前支持 macOS 和 Windows。

![MoneyPrinterTurbo API 文档页面：视频、字幕、音频、任务、素材与发布文案等接口](/GitBoy/images/moneyprinterturbo-ai-short-video-review/02-api.jpg)

官方项目地址：[github.com/harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

## 五、综合评价

MoneyPrinterTurbo 把一条短视频从选题到成片的重复劳动拆成几个清晰环节，再用大模型和 FFmpeg 把它们串起来：输入主题，得到文案、素材关键词、配音、字幕、配乐和最终画面。对需要稳定产出短视频的普通创作者来说，它最大的价值不是「全自动替代剪辑」，而是把最耗时的找素材、配字幕和拼接先跑通，让人把精力留给选题和调整。

它的选择面也够宽：不想折腾可以下桌面版，有 Python 环境可以 `pip install mpt`，团队可以 Docker 部署，开发者可以用 CLI、API 或 AI Agent 接入。国外模型、国内大模型、免费与付费配音、库存素材与文生视频都在可选范围内，换服务商不用换工具。

当然，成片质量取决于所选模型和素材，在线服务需要自己准备 API Key 并承担相应费用；只要接受这些前提，把它当作短视频生产的流水线工具是合适的。

**一句话评价：** 一款免费开源、入口齐全、更新勤快的 AI 短视频生成工具，适合想用「主题→成片」流水线稳定产出短视频的普通创作者和小团队。

---

*资料来源：*

- [MoneyPrinterTurbo 官方 GitHub 仓库](https://github.com/harry0703/MoneyPrinterTurbo)
- [MoneyPrinterTurbo 官方 Releases](https://github.com/harry0703/MoneyPrinterTurbo/releases)
- [官方 PyPI 包 mpt](https://pypi.org/project/mpt/)
- [官方示例成片画廊（mpt-assets）](https://harry0703.github.io/mpt-assets/)
- [官方 AI Agent Skill 文档](https://github.com/harry0703/MoneyPrinterTurbo/blob/main/docs/skill/SKILL.md)
- [MIT 许可证原文](https://github.com/harry0703/MoneyPrinterTurbo/blob/main/LICENSE)
