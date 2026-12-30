---
title: "tinyasr：30 多 MB 的模型，让浏览器离线把录音转成文字，支持 75 种语言"
description: "tinyasr 是把语音识别做成 28.7–37.9 MiB 小模型的 Rust 开源项目：覆盖 75 种语言，浏览器演示页打开即可离线录音转写，也能嵌入桌面与手机应用。"
pubDate: 2026-12-30T08:23:12+08:00
tags: [开源软件, 效率工具, 工具]
---

![tinyasr 官方网页演示页：选中文（简体）上传一段 11 秒语音，转写结果与原文一致](/GitBoy/images/tinyasr-offline-speech-recognition-review/01-web-demo-chinese.jpg)

会议录音、采访、网课、语音备忘，想把这些声音变成能搜索、能复制、能编辑的文字，过去通常只有两条路：要么上传到在线转写服务，按分钟付费，还得把录音交到别人的服务器上；要么在本机装一套 Whisper 之类的大模型，下载动辄几个 GB，跑起来还挑显卡。**tinyasr** 走的是第三条路：把每个语种的识别模型压到 30 MB 上下，再配一个零依赖的识别内核，小到能在浏览器、手机和普通笔记本上直接本地跑完。

**tinyasr** 是一套面向端侧的语音识别开源项目：一组量化到 INT4 的 Zipformer 语音模型，单个 28.7–37.9 MiB，按语种分文件打包，官方说明覆盖 75 种语言与文字变体；加一个纯 Rust、无第三方依赖的识别库，可在手机、桌面和浏览器（WebAssembly）本地运行。配套的官方网页演示页打开就能录音或拖入文件转写，页面写明“no audio leaves the device”——音频不离开设备。

> 本文依据 tinyasr 官方 GitHub 仓库的 README、头文件、多语言基准测试页与在线演示页整理，并在 2026-12-30 用本机 Chrome 打开官方演示页完成了一次中文转写（见首图）。属于资料型使用评价，并未对全部语种逐一实测；功能与数据以官方仓库为准。

## 一、核心功能

### 1. 打开网页就能转写：官方演示页

官方演示页（dkaraush.github.io/tinyasr/web/）是普通人接触 tinyasr 最直接的方式，整个页面只有一排控件：**● Record** 开始/停止录音，两个下拉框选“模型”和“语言”，**Transcribe a file…** 选择文件，**Clear** 清空文字。页面同样接受直接把音频或视频文件拖进来，文件在浏览器里被解码成 16 kHz 音频后交给模型。

- **自动识别语种**：模型下拉框默认是“Auto-detect language”，由 tinylid 先判断说的是哪种语言，再自动切到对应模型；也可以手动指定，比如选“Chinese (Simplified, Traditional)”后再选“中文（简体）”或“中文（繁体）”。
- **点词回放**：转写完成后，文字里每个词都可以点击，播放器会从那个词的位置开始播；播放时对应的词会同步高亮，适合拿来核对录音、做字幕初稿。
- **保存录音**：用 Record 录下的音频，可以点 Save audio 存成 WAV 文件。
- **加载状态**：页面就绪后状态栏会显示类似“Ready (4 threads)”的字样，表示它已经在浏览器里跑起了多线程 WebAssembly。

我们在 2026-12-30 用本机 Chrome 打开演示页做了次简单验证：选中文（简体），上传一段用系统语音合成生成的 11 秒中文语音，页面输出的文字与原文逐字一致，状态栏显示完成用时相当于“38.4× faster than real time on this device”，整个过程就在浏览器标签页里完成。

### 2. 一个语种一个模型，单个只有 30 MB 上下

tinyasr 能做到“小”，靠的是把语音模型量化到 INT4 再按语种拆分。仓库 `models/` 目录里一共放着 38 个 `.tzf` 模型文件，gzip 压缩后单个在 28.7–37.9 MiB 之间（约 30–40 MB），载入内存后官方给出的占用约 120 MiB。网页演示页提供其中 37 个可选，每个模型负责一组语言或文字变体：

- **中文**：`zh.tzf` 37.2 MB，简体与繁体共用一个模型，同一段音频可以输出简体（zh-Hans）或繁体（zh-Hant）。
- **粤语**：`yue.tzf` 37.9 MB，是仓库里体积最大的一个。
- **日语 / 韩语**：日语 37.0 MB，含标准写法、纯平假名、纯片假名三套输出；韩语 36.0 MB。
- **多语合一**：英语 / 俄语 / 乌克兰语共用一个 33.4 MB 模型；阿拉伯语 31.3 MB，一个模型覆盖标准阿拉伯语与 11 种方言；法语 / 德语 32.3 MB，印尼语 / 马来语 31.3 MB。

官方 README 写明，这套模型共覆盖 75 种语言与文字变体。中文效果到底如何，官方基准测试页给出了自己的数字：中文（简体）在 FLEURS 上的词错误率（WER）为 9.97，在 AISHELL-1 上为 5.57，在 Common Voice 17 与 27 上分别为 13.11 和 12.12。

![tinyasr 官方基准测试页：25 个系统、73 种语言、209 项基准，tinyasr 平均 WER 12.3](/GitBoy/images/tinyasr-offline-speech-recognition-review/02-benchmark.jpg)

### 3. 实时录音和整段文件，两种模式各管一摊

库里把识别分成两种用法，对应两种真实场景。头文件 `include/tinyasr.h` 对它们的说明很直白：

- **实时会话（Session）**：对着麦克风边说边出字。流式首遍先给出草稿，还没定稿的句子会随下文刷新；到停顿处，再用完整上下文把这一句重算一遍。过程中 Silero VAD 负责分辨人声与静音，模型自带的“句尾判断头”判断说话人这句话有没有说完，说完就把这一句的文字定稿。
- **整段文件（Transcription）**：处理已经录好的音频。按停顿切成句子大小的片段后整段识别，逐段吐出结果，适合跑录音文件。

两种模式都接收统一的 16 kHz 单声道音频（浮点采样，范围 -1 到 1），输出带标点、大小写和词级时间戳的文本；中文按字给出计时单位。超过 300 字的长文，会由约 700 KB 的 tinypar 模型自动分段，读起来更像正常文章而不是一大坨文字。全上下文复算的默认 beam 宽度是 4，也可以设为 1 换成更快的贪心解码。

![tinyasr 一次识别的六个环节：语音端点、语种、流式首遍、整段二遍、标点与分段](/GitBoy/images/tinyasr-offline-speech-recognition-review/03-how-it-works.jpg)

### 4. tinylid：不知道说什么语言，先听完再选模型

tinyasr 的识别库有一条硬规则：**每次识别只认一种语言**，调用时必须明确指定语种代码，库自己不猜。负责“猜”的是同一库里的语言识别模型 **tinylid**：它基于 4-bit 的 Whisper-tiny 编码器，模型文件约 4 MiB，能识别 78 种语言，有独立的 C 接口 `include/tinylid.h`。

tinylid 只“听”Silero VAD 判定为人声的片段，音乐、噪声和静音会被排除在外，再输出各语种的概率。演示页选“Auto-detect language”时，页面上会显示候选语种及各自的百分比，就是它在实时工作。

### 5. 零依赖的 Rust 内核，能塞进手机、桌面和网页

从 `Cargo.toml` 可以看到，tinyasr 的依赖项一栏是空的：没有第三方 crate，纯 Rust 实现，甚至支持 `no_std`；核心代码关掉了不安全代码（`#![deny(unsafe_code)]`），并提供 C 头文件供其他语言调用。为了在不同芯片上都跑得快，它手写了 SIMD 内核，覆盖 ARM（i8mm、dotprod、NEON）、x86_64（AVX-512 VNNI、AVX-VNNI、AVX2、AVX）和 WebAssembly（SIMD128、Relaxed SIMD）。

多线程也有两种给法：让库自己起线程，或者把线程池交给宿主（`parallel_for` 回调），结果逐位一致。速度方面，官方 README 给出的数字是：三星 Galaxy Z Fold7 上约 48 倍实时，Apple Silicon M5 Pro 四线程约 155 倍实时，单线程 WebAssembly 约 65 倍实时（Chrome 四线程可到 90 倍以上）。官方基准测试页则从准确性角度给出汇总：在 73 种语言、209 项基准上，tinyasr 平均词错误率 12.3，模型参数量约 60M，下载体积约 34 MB。这些都是项目方公布的数据，第三方尚未独立复测。

值得一提的是网页演示页的一个工程细节：GitHub Pages 没法自定义响应头，页面就用一个 Service Worker 给每个响应补上 COOP / COEP 头，让静态托管也能用上 SharedArrayBuffer 和多线程 WebAssembly。

![tinyasr 关键数字：75 种语言、38 个模型、约 120 MiB 内存、155 倍实时速度](/GitBoy/images/tinyasr-offline-speech-recognition-review/05-numbers.jpg)

## 二、适合哪些使用场景？

- **会议、访谈、课程录音整理**：把录音文件拖进演示页或交给库处理，直接得到带标点的文字，省去逐句敲字。
- **不方便上传的录音**：内部会议、客户沟通、个人语音备忘，音频只在浏览器或本机处理，不用先传到别人的服务器。
- **给视频配字幕做初稿**：词级时间戳加“点词回放”，校对时能直接跳到对应的声音位置。
- **小语种、方言内容**：除了常见的中英日韩，还覆盖粤语、阿拉伯语多种方言、乌兹别克语、高棉语等 75 种语言与文字变体。
- **不能随便装软件的电脑**：公司电脑只让用浏览器，打开演示页就能转写，不用安装任何客户端。
- **开发者做本地转写功能**：想给自己的 App 加上离线语音识别，又不希望依赖云端 API，可以直接嵌这个零依赖的 Rust 库（Apache-2.0，含模型文件）。

如果只是偶尔转一段普通话录音、对隐私也不敏感，系统自带的听写或者现成的在线服务可能更省事；tinyasr 的优势在于“本地、免费、体积小、语种多”。

## 三、优点与注意事项

**优点**

1. 小得实在：单个模型 28.7–37.9 MiB，手机上也能放得下；一个模型管一组语言，中文、粤语、日语都照顾到了。
2. 零门槛体验：官方演示页打开即用，支持录音、上传、拖拽音视频文件，点词回放对校对很友好。
3. 两种模式齐全：边说边出字的实时会话，和更高准确率的整段文件识别，共用同一套模型。
4. 工程底子扎实：Rust 零第三方依赖、支持 no_std、自带 SIMD 内核与 C 接口，Apache-2.0 许可（含模型文件），可商用。
5. 数据公开透明：README 列出各语种的 WER 对比表，单独做了可交互的基准测试页，209 项基准全部摆出来。
6. 更新很快：项目 2026-11-09 创建，一个多月就拿到 6,600 多星，最近一次提交在 2026-12-29。

**需要留意**

1. 项目还很年轻：2026-11-09 才创建，目前仓库没有打 GitHub Releases 或 Tag，版本以提交记录和 `Cargo.toml`（0.1.0，库 API 版本 10）为准。
2. 演示页是体验入口，仓库里没有打包好的 Windows / macOS / 手机安装包；移动端和桌面端需要开发者自己集成这个库。
3. 网页版第一次用某种语言时，需要先下载对应模型（中文 37.2 MB，其余 28.7–37.9 MiB），之后浏览器会缓存。
4. 每次识别只接受一种语言，多语种混说时要靠 tinylid 先判断或手动切换；交给库的音频需为 16 kHz 单声道，演示页会自动完成转换。
5. 许可证在 2026-12-29 从 GPL-3.0 调整为 Apache-2.0，引用早期资料或旧版本时需要注意这一变化。
6. 基准测试页的数据由项目方自己发布，可作为参考，不等同于第三方独立评测。

## 四、安装方式

### 网页版：三步上手（普通用户）

1. 打开官方演示页 https://dkaraush.github.io/tinyasr/web/ ，等状态栏出现 Ready。
2. 在模型下拉框选语言：保持“Auto-detect language”自动判断，或选“Chinese (Simplified, Traditional)”后挑简体 / 繁体。
3. 点 ● Record 对着麦克风说话，或点 Transcribe a file… 选文件，也可以直接把音频、视频文件拖进页面。

识别结束后，文字会显示在下方的卡片里；点击任意一个词可以从该处回放，想重新开始就点 Clear。

![tinyasr 两种用法：网页演示页三步转写，或构建 Rust 库嵌进自己的应用](/GitBoy/images/tinyasr-offline-speech-recognition-review/04-how-to-use.jpg)

### 从源码构建 Rust 库

仓库需要 Rust 工具链（`Cargo.toml` 使用 edition 2024）。启用 `c-api` 特性即可构建出静态库和 C 头文件：

```bash
git clone https://github.com/dkaraush/tinyasr.git
cd tinyasr
cargo build --release --features c-api
# 静态库位于 target/release/libtinyasr.a
# 头文件位于 include/tinyasr.h 与 include/tinylid.h
```

### 模型文件与调用示意

模型文件以 gzip 压缩形式放在仓库的 `models/` 目录里，包括各语种的 `.tzf` 语音模型、`silero_vad.onnx.gz`、`tinylid.bin.gz` 和 `tinypar.tpar.gz`；HuggingFace 上也有同一套模型（TelegramMessenger/TinyASR）。按源码注释，库里读取的是未压缩的 `.tzf` 与 `.onnx`，由宿主负责解压后以字节形式交给库。

`include/tinyasr.h` 给出的典型调用顺序是：先用 tinylid 在候选语种里选出一种，再用对应模型创建识别对象。节选如下：

```c
char lang[32], err[512];
float p;

/* 在候选语种里选一个；没有人声时返回 0，这里退回默认语言 */
if (tinylid_detect(lid, pcm, n, "en,ru,uk", lang, sizeof lang, &p) != 1)
    strcpy(lang, "en");

/* m 为包含该语种的模型，lang 为上面选出的语种代码 */
tinyasr_file *f = tinyasr_file_new(m, lang, 0, err, sizeof err);
```

官方项目地址：[github.com/dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)

## 五、综合评价

tinyasr 抓住了一个很实际的需求：语音转文字正在变成像截图、压缩一样的日常操作，但很多人并不想把录音传到云端，也不愿意为了偶尔转几段音去折腾几个 GB 的大模型。它用一个 30 MB 上下的小模型加上一个零依赖的 Rust 内核，把“本地转写”的门槛压到了打开浏览器就能试的程度，而且还兼顾了实时听写和整段文件两种用法。

它最值得关注的地方有两点。一是体积与覆盖面的平衡：75 种语言与文字变体、单个模型 28.7–37.9 MiB，连粤语和阿拉伯语方言都单独照顾到了，中文还同时给出简体和繁体输出。二是工程完成度超出“新项目”的预期：零第三方依赖、手写多 SIMD 内核、C 接口、多线程、no_std 支持，还配了可交互的公开基准页和开箱即用的网页演示页，最后把许可证换成更宽松的 Apache-2.0。

如果你有录音要转文字、又在意隐私和成本，可以先打开演示页丢一段音频进去看看中文效果；如果你在开发桌面或手机应用，想要一个体积可控的离线语音识别引擎，这个库值得放进技术选型清单。需要提醒的是，项目上线才一个多月、还没有正式发行版，生产使用前建议先固定到某个提交，并留意后续接口与模型格式的变化。

**一句话评价：** 一个把 75 种语言的语音识别压缩到 30 多 MB 的开源项目，浏览器打开就能离线录音转文字，为本地转写提供了一个足够轻量的选择。

---

*资料来源：*

- [tinyasr 官方 GitHub 仓库](https://github.com/dkaraush/tinyasr)
- [tinyasr 在线演示页（浏览器本地转写）](https://dkaraush.github.io/tinyasr/web/)
- [tinyasr 多语言基准测试页](https://dkaraush.github.io/tinyasr/benchmark.html)
- [tinyasr 官方 README](https://github.com/dkaraush/tinyasr/blob/main/README.md)
- [tinyasr 许可证文件（Apache-2.0）](https://github.com/dkaraush/tinyasr/blob/main/LICENSE)
- [tinyasr 模型文件（HuggingFace）](https://huggingface.co/TelegramMessenger/TinyASR)
