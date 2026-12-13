---
title: "OmniVoice：录 10 秒声音，让电脑用这个音色读完 646 种语言"
description: "小米 AI Lab 的 k2-fsa 团队开源的零样本语音克隆 TTS：3–10 秒参考音频克隆音色，支持 12 种中文方言、646 种语言，可在本机运行。功能、硬件门槛、安装步骤与许可限制。"
pubDate: 2026-12-13T08:19:35+08:00
tags: [开源软件, 影音, 效率工具]
---

![OmniVoice 官方在线 Demo：左侧填写要合成的文本、上传参考音频，右侧输出试听，顶部是「声音克隆」和「声音设计」两个标签页](/GitBoy/images/omnivoice-voice-cloning-tts-review/01-omnivoice-demo-ui.jpg)

给视频配一段旁白、把公众号长文读成音频、给孩子做一段睡前故事，这些事用在线配音工具都能做，代价是按字符付费，而且要把自己或家人的声音样本传到别人的服务器上。想自己搭一套的人又会撞上另外几堵墙：能本地跑的开源 TTS 大多只覆盖十来种语言、中文味道很怪、克隆一个新音色要先训练几十分钟，界面还只有命令行。

**OmniVoice 是一个开源的零样本多语种语音合成（TTS）模型**，由小米 AI Lab 旗下 Next-gen Kaldi 团队（也就是 k2-fsa）发布，输入一段 3–10 秒的参考音频加任意文本，就能用那个音色把文字读出来；不给参考音频，也可以用「女声、中年、四川话」这样的文字描述造一个音色；什么都不给，它自己挑一个声音。官方口径是 646 种语言、58.1 万小时训练数据，输出 24 kHz 音频，权重约 3.3 GB，能装在自己电脑或服务器上跑，也可以直接用它的在线 Demo。

> 本文依据 OmniVoice 官方 GitHub 仓库（README、docs 目录、LICENSE）、Hugging Face 模型卡、官方演示页与发行记录整理，属于资料型产品评价。我没有在本机完整安装模型并逐条生成音频做主观试听，凡是效果类说法都注明是官方口径还是官方演示页样本；界面截图取自官方在线 Demo 与官方演示页。

![OmniVoice 的三种出声方式：给参考音频做克隆、给文字描述做声音设计、什么都不给让模型自选，输出统一为 24 kHz 的 WAV](/GitBoy/images/omnivoice-voice-cloning-tts-review/04-three-modes.jpg)

三种模式共用同一个模型和同一套参数，区别只在于你交给它什么提示。这个设计让「想复制一个具体的声音」和「只想要一个合适的声音」变成了两条可选的路，而不是两套工具。

## 一、核心功能

### 1. 一段参考音频，换一个能反复用的音色

克隆的用法在 README 里写得很具体：传 `ref_audio` 指向一段 3–10 秒的清晰录音，再给 `ref_text` 写明这段话的内容；懒得写就省略，模型会用 Whisper 自动转写参考音频。之后任何文本都能用这个音色念出来。

两个官方提醒值得先记住：参考音频超过 10 秒不会更准，反而让推理变慢、克隆质量下降；如果参考音频和目标文本不是同一种语言，生成的语音会带上参考音频那门语言的口音。想要稳定的中文效果，就用中文样本去读中文。

反复使用同一个音色时不用每次重新读音频。`create_voice_clone_prompt()` 可以把参考音频编码成一个提示文件存成 `.pt`，下次直接加载，省掉音频读取和自动转写这两步。对「同一个主播音色要读几十篇稿子」这种需求，这一步是省时间的关键。

### 2. 646 种语言，是逐条列出来的

README 的宣传语是「600+ 语言」，仓库里的 `docs/languages.md` 把这个数字落到了实处：文件名下第一行写着支持 646 种语言、合计 58.1 万小时训练数据，然后是一张 646 行的表，逐条列出语言名、OmniVoice 的语言 ID、ISO 639-3 代码和该语言的训练时长。阿迪格语、阿姆哈拉语、安多藏语、阿萨姆语这些都在表里，也有只录了几十分钟的小语种。

![官方演示页的多语言样本区：可以切换 102 种语言，每行给出参考音频、目标文本和 OmniVoice 生成的音频，三栏并排试听](/GitBoy/images/omnivoice-voice-cloning-tts-review/02-language-samples.jpg)

需要区分两个数字：模型支持 646 种语言，而官方演示页的多语言对比区只能切换 102 种语言的样本（页面上写明样本来自 Seed-TTS 演示页、MiniMax-Multilingual-24 测试集和 FLEURS-Multilingual-102 测试集）。想验证某个具体语种，最可靠的办法是在演示页的下拉框里找，或者自己在本地跑一句。

### 3. 声音设计：不录音，用文字描述一个音色

这是我觉得对普通用户最实用的一项。不用找样本、不用录自己，直接在 `instruct` 里写属性，模型现场生成一个匹配的声音。可选的属性分六类：性别（男/女）、年龄（儿童到老年五档）、音高（极低到极高）、风格（耳语）、英语口音（10 种）、中文方言（12 种）。

中文方言这一栏是这批开源 TTS 里少见的：河南话、陕西话、四川话、贵州话、云南话、桂林话、济南话、石家庄话、甘肃话、宁夏话、青岛话、东北话。用在短视频方言配音、地方文旅解说这类内容上，比普通话加口音模仿自然得多。

![官方演示页的声音设计样本：同一段中文分别用「男，中年，极低音调」「女，青年，四川话」「男，老年，陕西话」生成，右侧是可试听的音频](/GitBoy/images/omnivoice-voice-cloning-tts-review/03-voice-design-table.jpg)

边界也写得很清楚：声音设计只在中文和英文的指令数据上训练过，其它语言能用但不稳定；英语口音只对英文文本生效，中文方言只对中文文本生效；如果同时给了参考音频和文字描述而且两者冲突，模型会优先跟随参考音频。属性不是随便叠加的，官方建议组合不生效时就把描述简化。

### 4. 细粒度控制：笑声、语气词和注音

文本里可以直接插入副语言标签，比如 `[laughter]` 会让那句话带上笑声，官方列出的标签一共 13 个，涵盖叹气、疑问、惊讶、不满这些语气。中文的读音可以用带声调数字的拼音纠正，官方示例是「打ZHE2出售」「SHE2本」「ZHE1腾」，用来处理多音字；英文则用 CMU 发音词典的音素写法覆盖默认读法。

数字读法要单独开：`normalize_text=True` 会把「123」展开成读法而不是逐位念，这个选项需要额外装 `omnivoice[tn]`（依赖 WeTextProcessing 和 num2words）。macOS 上 `pynini` 没有现成轮子，官方给的解法是先 `conda install -c conda-forge pynini` 再装。

### 5. 速度：官方口径 RTF 0.025，FlashInfer 还能再快一倍多

README 给的指标是 RTF 低至 0.025，也就是生成 1 秒音频平均只花 0.025 秒，约 40 倍实时。这个数字是在 GPU 上测的，官方没有给出 CPU 的对照。

NVIDIA 显卡上还能开 FlashInfer 加速，官方基准是在单张 H100、fp16、`num_step=32`、seed-tts 中文测试集 2020 条样本上跑的：batch=1 时 RTF 从 0.0899 降到 0.0430，开 CUDA graph 降到 0.0367；batch=8 时从 0.0298 降到 0.0115。也就是说单条生成大约快 2.1–2.4 倍，批量生成快 2.6 倍。对普通用户更实际的一点是：把 `num_step` 从默认 32 调到 16 也能提速，代价是音质。

## 二、适合哪些使用场景？

- **视频旁白和口播**：一次克隆自己的音色，之后每条片子直接出配音，不用每次开口录。
- **把长文读成音频**：公众号文章、讲义、合同条款这类不想盯屏幕的内容，转成音频通勤时听。
- **有声书与故事机**：官方社区项目里有专门做有声书的工具（Auris 支持 EPUB/PDF/TXT 并按角色分配声音，tts-audiobook-tool 面向长文本），OmniVoice 只是它们背后的引擎。
- **方言内容**：四川话、东北话、陕西话这些方言属性直接写在描述里，做地方内容不用另找配音。
- **外语跟读材料**：同一段文本换语言生成，拿来做听力或跟读素材。
- **对隐私敏感的声音素材**：家人声音、客户配音稿不出本机，全部离线生成。
- **二次开发**：社区已有 OpenAI 兼容的 HTTP 服务端（`/v1/audio/speech`）、ComfyUI 节点、MLX 后端，接进现有流程不必自己写胶水。

## 三、优点与注意事项

优点：

- **语言覆盖面在这个体量里很罕见**：646 种语言逐条列在文档里，不是一句「支持多语言」带过。
- **三种模式覆盖了两种真实需求**：要复刻某个声音就克隆，只要一个合适的声音就写描述。
- **中文场景做得细**：12 种方言、拼音声调纠音、13 个语气标签，这些是英文优先的模型通常不管的部分。
- **本地运行**：模型、参考音频、生成的音频都在自己机器上，离线可用。
- **接口齐全**：Python API、三个命令行工具、一个本地 Gradio 网页界面，参数完全一致，不必为了换个用法重学。
- **代码许可干净**：仓库用 Apache-2.0，商用集成时不用为代码许可发愁（权重另有约束，见下）。
- **项目热度真实**：18,075 star、2,653 fork、91 个 open issue，创建于 2026 年 3 月，2026 年 12 月 11 日仍有提交；Hugging Face 上模型近 30 天下载约 393 万次。

注意事项：

- **权重是非商用许可**。代码 Apache-2.0，但预训练权重是 CC-BY-NC，模型卡写明原因是训练数据（如 Emilia）的限制。拿它做付费配音、商业视频旁白属于越界，这一点比任何功能细节都重要。
- **pip 版本落后于仓库**。PyPI 上最新是 0.2.1（2026-07-16 发布），而 master 分支到 2026-12-11 还在提交；想要新功能和修复，得用 `pip install git+https://github.com/k2-fsa/OmniVoice.git` 或直接克隆。
- **没有官方安装包**。仓库只提供 pip 包和命令行，没有 exe、没有 dmg。要 Python 3.10 以上、要独立虚拟环境（README 明确建议），依赖里 `transformers>=5.3.0` 这类版本较新，装进已有环境容易冲突。
- **权重约 3.3 GB**（主模型 2.45 GB + 声学分词器 0.81 GB），首次运行还要联网下载。国内网络可以按 README 的办法设 `export HF_ENDPOINT="https://hf-mirror.com"`。
- **官方只列了三条硬件路线**：NVIDIA 显卡（CUDA）、Apple 芯片（mps）、Intel Arc（XPU，README 提到已在 4 GB 的 Arc A310 和 16 GB 的 Arc Pro B50 上测过）。纯 CPU 的表现官方没有给数据，别指望笔记本核显能顺手。
- **这是研究产出，不是小米的正式产品**。README 的免责声明写得很直白：没有售后、没有技术支持，开发者不对使用结果负责。
- **效果有已知短板**：1–2 秒的短音频在没有参考音频时不可靠；闽南语只能用台罗拼音输入，不支持汉字；跨语种克隆会带口音；声音设计的属性组合不保证都生效。
- **合规红线**：官方明确禁止未经授权克隆他人声音、冒充、诈骗等用途，各国法律对声音人格权的保护也在收紧，用之前先确认你有这个声音的授权。

## 四、安装方式

![四条上手路径：网页 Demo 零安装、Colab 用免费 GPU、本机 pip 安装要 Python 和 3.3 GB 权重、社区桌面壳由第三方维护](/GitBoy/images/omnivoice-voice-cloning-tts-review/05-install-paths.jpg)

按「先试听、再决定装不装」的顺序来最省事。

### 先试：在线 Demo 与 Colab

不想装任何东西，直接开 <https://huggingface.co/spaces/k2-fsa/OmniVoice>，就是本文首图那个界面：「Voice Clone」标签上传 3–10 秒参考音频、填文本，点「生成」出音频；「Voice Design」标签改成写属性描述。界面上「语种」留 Auto 会自动识别。

需要批量试或本地没有浏览器环境，用官方 Colab 笔记本：<https://colab.research.google.com/github/k2-fsa/OmniVoice/blob/master/docs/OmniVoice.ipynb>。

### macOS（Apple 芯片）

```bash
python3 -m venv ~/omnivoice-env
source ~/omnivoice-env/bin/activate
pip install torch==2.8.0 torchaudio==2.8.0
pip install omnivoice
omnivoice-demo --port 8001
```

装完打开 `http://127.0.0.1:8001`，就是和在线版一样的界面。Apple 芯片上设备参数要用 `mps`，不是 `cuda`。

### Windows 与 Linux（NVIDIA 显卡）

```bash
python -m venv omnivoice-env
omnivoice-env\Scripts\activate
pip install torch==2.8.0+cu128 torchaudio==2.8.0+cu128 --extra-index-url https://download.pytorch.org/whl/cu128
pip install omnivoice
omnivoice-demo --port 8001
```

CUDA 版本按自己显卡驱动选，这里用官方示例的 cu128。

### 用 uv 装（国内网络更省事）

```bash
git clone https://github.com/k2-fsa/OmniVoice.git
cd OmniVoice
uv sync --default-index "https://mirrors.aliyun.com/pypi/simple"
```

### 命令行生成单个音频

```bash
omnivoice-infer \
    --model k2-fsa/OmniVoice \
    --text "这是用参考音频克隆出来的声音。" \
    --ref_audio ref.wav \
    --ref_text "参考音频里这段话的文字" \
    --output hello.wav
```

把 `--ref_audio` 和 `--ref_text` 换成 `--instruct "女, 青年, 四川话"`，就是声音设计模式；两个都不给，就是自动音色。

### 批量生成

一次要出几十条音频时，用 `omnivoice-infer-batch` 读一个 JSONL 清单，每行一条任务，只要求 `id` 和 `text` 两个必填字段，其余可选：

```bash
omnivoice-infer-batch \
    --model k2-fsa/OmniVoice \
    --test_list test.jsonl \
    --res_dir results/
```

多显卡机器可以配合 `--batch_size` 和 FlashInfer 把吞吐拉起来。

## 五、综合评价

OmniVoice 的定位很清楚：它不是给普通用户双击安装的配音软件，而是一个「把多语种语音合成和零样本克隆做到开源可用」的模型加工具链。它的强项在覆盖面——646 种语言、12 种中文方言、13 个语气标签，还有一套能反复复用的克隆提示文件；弱项在易用性——没有安装包、依赖较新、pip 版本落后仓库几个月，普通用户最适合先走网页 Demo。

对内容创作者来说，比较务实的用法是：先用在线 Demo 验证你的声音样本和语种能不能出满意结果，确认可行再在本机装一套长期用。真正需要提前想清楚的是许可——代码是 Apache-2.0，权重是 CC-BY-NC，商业用途这条路是关着的。

**一句话评价：** 目前开源里语言覆盖最广的零样本语音克隆工具，中文和方言做得出乎意料地细，代价是要会一点命令行，并且不能商用。

---

*资料来源：*

- [OmniVoice 官方仓库（README / LICENSE / docs）](https://github.com/k2-fsa/OmniVoice)
- [支持语言清单（646 种，含训练时长）](https://github.com/k2-fsa/OmniVoice/blob/master/docs/languages.md)
- [声音设计属性文档](https://github.com/k2-fsa/OmniVoice/blob/master/docs/voice-design.md)
- [Hugging Face 模型卡（含许可与免责声明）](https://huggingface.co/k2-fsa/OmniVoice)
- [官方在线 Demo（Gradio 界面）](https://huggingface.co/spaces/k2-fsa/OmniVoice)
