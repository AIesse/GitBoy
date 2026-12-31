---
title: "HandBrake：免费开源的视频转码工具，把大视频压小、转成手机和电视都能播的格式"
description: "HandBrake 是免费开源的跨平台视频转码工具，内置设备与网页分享预设，支持 H.264、H.265、AV1 与硬件加速。本文整理它的核心功能、适用场景、注意事项与安装方式。"
pubDate: 2026-12-31T08:25:34+08:00
tags: [开源软件, 影音, 效率工具, 教程]
---

![HandBrake 主窗口：打开源文件后，在视频标签页调整编码器、质量与编码预设](/GitBoy/images/handbrake-video-transcoder-review/01-handbrake-main-window.jpg)

手机拍一段 4K 视频就是几百 MB，想发到聊天软件里不是超限就是压得看不清；相机、行车记录仪录下的 H.265 文件，拷到旧电脑上却提示没有解码器；从网上下来的 MKV 剧集，电视认不得里面的音轨，字幕也挂不上。这些麻烦指向同一个动作：把视频重新编码成更小、更通用、目标设备能播的格式，也就是“转码”。

**HandBrake** 是一款免费开源的视频转码工具，支持 Windows、macOS 和 Linux。它基于 FFmpeg 及 x264、x265、SVT-AV1 等编码器，把已有的视频转换成 MP4、MKV 或 WebM，并准备了一整套按设备、用途划分的官方预设；除了图形界面，还提供命令行版本 HandBrakeCLI。

> 本文依据 HandBrake 官网、官方文档与 GitHub 仓库 1.12.0 发布说明整理，属于资料型评价，并未在本地逐项进行实际转码测试。功能、版本与系统要求以官方仓库和文档为准。

## 一、核心功能

![从上到下：打开源文件、选预设、微调预览、开始编码或加入队列，最后输出 MP4、MKV 或 WebM](/GitBoy/images/handbrake-video-transcoder-review/02-workflow.jpg)

### 1. 官方预设：按设备、按用途选一个就能开工

HandBrake 把常见需求做成了一组组预设（Preset），每个预设就是一套针对特定设备或用途调好的参数。官方文档把预设分成几大类：

- **通用（General）**：MP4 容器，主打广泛兼容。默认的 **Fast 1080p30** 使用 H.264 视频和 AAC 立体声音频，官方推荐新手先用它；往上还有 Fast / HQ / Super HQ 系列，覆盖 480p 到 4K，以及 2160p60 的 AV1、HEVC 版本。
- **网页分享（Web）**：Creator 系列（720p60 到 2160p60 4K）面向上传视频网站，Social 系列按目标体积命名，例如 25 MB 30 秒 1080p60、10 MB 1 分钟 540p60，专门应对聊天群、Discord 这类有大小的分享场景。
- **设备（Devices）**：Amazon Fire、Android、Apple、Chromecast、PlayStation、Roku、Xbox 等，名称里标明了最大分辨率和帧率。
- **Matroska**：输出 MKV，包含 AV1、H.265、H.264、VP9 各档。
- **硬件加速（Hardware）**：NVENC、QSV、VCN、Apple VideoToolbox、Media Foundation 各平台的硬件编码预设；官方说明，检测不到对应硬件或驱动过旧时，相关预设会被禁用。
- **专业（Production）**：DNxHR、ProRes、Proxy 代理以及无损 Preservation，面向剪辑与归档，文档明确说明不适合普通用途。

预设的作用很直接：选了 720p30，1080p60 的片源会被降到 720p、帧率封顶 30；不含环绕声的预设只保留立体声。想省事的人选个预设点开始就行。

![Linux 版展开的预设菜单：General、Web、Devices、Matroska、Production 与 Legacy 等分组一目了然](/GitBoy/images/handbrake-video-transcoder-review/04-preset-categories.jpg)

![Windows 版界面：红框标注了预设菜单、预设栏和标签页，预设列表里按 Fast、HQ、Super HQ 分组](/GitBoy/images/handbrake-video-transcoder-review/03-windows-presets.jpg)

### 2. 画质与体积：恒定质量控制加实时预览

HandBrake 的默认设置和大多数官方预设采用**恒定质量**模式，用 RF（恒定质量因子）控制画质：滑块往右画质更高、文件更大，往左则相反。官方文档给了推荐范围：

- x264、x265 编码器：480p/576p 用 RF 18–22，720p 用 19–23，1080p 用 20–24，2160p 用 22–28；
- SVT-AV1 编码器：480p/576p 用 22–32，720p 和 1080p 用 25–35，2160p 用 25–40。

文档也提醒，不同编码器的 RF 数值不能直接横比，x264 的 RF 25 不等于 x265 的 RF 25；动画类片源适当调高画质往往效果更明显。

拿不准时不必整片跑完。**Preview 预览**可以指定起始位置和时长，只转一小段供你查看效果，配合调整画质或换预设，确认后再开始完整编码。

### 3. 格式与编码器：MP4、MKV、WebM 与四种主流视频编码

输出容器支持 MP4、MKV、WebM；视频编码器覆盖 AV1、H.265、H.264、MPEG-4、MPEG-2、VP8、VP9；音频编码器包括 AAC/HE-AAC、MP3、FLAC、AC3、E-AC3、Opus、Vorbis，也支持 AC-3、E-AC3、FLAC、DTS、DTS-HD、TrueHD、AAC、Opus、MP3、MP2 等音轨直通。光盘方面，HandBrake 能直接打开无版权保护的 DVD、蓝光目录与 ISO 镜像，也支持 ProRes、DNxHD/DNxHR 等专业格式。

1.12.0 版本（2026-12-20 发布）在编码上的更新包括：

- 新增 NVIDIA NVENC 的 H.264 10-bit（High10）硬件编码（Blackwell 显卡）和 AV1 NVENC 2160p 4K 预设；
- 新增 Intel QSV 的 VP9 硬件编码与 VP9 QSV 1080p30 预设，以及 AMD VCN 硬件解码（标注为实验性）；
- 新增 BM3D 降噪和 Deband 两个视频滤镜；
- 升级 FFmpeg 9.1、x265 4.4、SVT-AV1 4.3.1、libdav1d 1.5.5 等依赖，使用 NVENC 需要 610.00 或更新的驱动。

HDR 方面，官方文档写明所有支持 10-bit 的编码器都能做 HDR10 编码，并会自动直通母版显示与内容亮度元数据；HDR10+ 动态元数据支持 x265、SVT-AV1 和 Apple VideoToolbox HEVC；Dolby Vision 支持 x265、SVT-AV1 和 VideoToolbox HEVC，对应配置文件 5.0、7.6（仅基础层，转换为 8.1）、8.1、8.4。

### 4. 滤镜、字幕与音轨：老片修复和多语言处理

滤镜方面，HandBrake 提供去隔行、Decomb、Detelecine、降噪、去块、灰度、色彩空间、裁剪与缩放等工具，用来处理老素材的隔行扫描横纹、噪点和比例问题。1.12.0 又加入了音频类滤镜：Declick、Declip、FFT 降噪、NLMeans 降噪、噪声门、压缩器、限制器、对白增强、耳机交叉馈送、立体声扩展、响度标准化等，Windows 与 macOS 版还支持按音轨单独选择音频滤镜。

字幕支持读取 DVD 的 VobSub、蓝光 PGS、CEA-608 隐藏字幕以及 SRT、ASS/SSA，可外挂 SRT 并设置毫秒级时间偏移与字符编码。输出方式有两种：**硬烧**（把字幕压进画面，无法关闭）和**软字幕**（作为独立轨道，可开关）。官方文档给出的边界是：MP4 只能烧录 1 条字幕且不支持直通 PGS；MKV 可直通多条 PGS 与 VobSub；WebM 不支持软字幕。动画字幕常用的 ASS/SSA 硬烧时能保留全部样式。音轨则支持多轨道、音量与动态范围调整，以及把多声道下混为立体声或矩阵环绕声。

### 5. 批量队列、进程隔离与命令行

单个文件直接点 Start 即可；要处理一批文件，点 **Add to Queue** 加入队列。Mac 可用 File 菜单的 Add Titles to Queue，Windows 用队列菜单的 All Selection to Queue，Linux 用 Add Multiple；还能把一个装着多个视频的文件夹当成多标题源一次导入。Windows 和 macOS 版支持**进程隔离**：编码在独立进程中运行，某个任务崩溃不会拖垮界面，队列可以继续。

对习惯脚本的人，**HandBrakeCLI** 提供与图形界面同名的预设与参数，例如 `--preset-import-gui` 可以直接调用图形界面里的预设，1.12.0 还新增了 `--no-stdin` 选项。

![队列窗口：左侧是待处理任务，右侧汇总了预设、格式、尺寸、编码器与音频等参数](/GitBoy/images/handbrake-video-transcoder-review/05-queue-window.jpg)

## 二、适合哪些使用场景？

- **手机视频太大发不出去：** 4K 或高码率录像压到合适体积，或转成兼容性更好的 H.264 MP4。
- **换了设备放不了：** 旧电脑缺少 HEVC 解码、老电视只认特定格式、游戏机对容器和编码有要求时，用对应的设备预设转一份。
- **下载的 MKV 想在大屏上看：** 重新封装或转码，或者把外挂字幕烧进画面。
- **网络课程、会议录屏、游戏录像归档：** 体积大、数量多，用队列批量压小。
- **老素材修复：** 去隔行、降噪、裁剪黑边后再保存。
- **手头有正版且无版权保护的 DVD、蓝光：** 转成数字文件方便保存和播放。
- **进阶用户或 NAS/服务器：** 用 HandBrakeCLI 写进脚本，做定时批量转码。

如果只是偶尔剪一两段视频，或者需要把多段素材拼成一条片子、加转场特效，那是剪辑软件的活，HandBrake 并不负责。

## 三、优点与注意事项

**优点**

1. 免费开源，采用 GPLv2 许可证，Windows、macOS、Linux 三端齐全，界面含简体中文资源。
2. 预设覆盖面广：通用、网页分享、设备、Matroska、硬件加速、专业制作一应俱全，新手选默认的 Fast 1080p30 就能出片。
3. 编码器跟得上主流：H.264、H.265、AV1、VP9，支持 Intel QSV、NVIDIA NVENC、AMD VCN、Apple VideoToolbox 等硬件加速，也支持 HDR10、HDR10+ 与 Dolby Vision。
4. 功能链路完整：预览试转、队列批量、逐音轨滤镜、硬烧与软字幕、命令行工具一应俱全。
5. 项目活跃、文档扎实：GitHub 25,666 星，1.12.0 于 2026-12-20 发布，距上一版 1.11.2 约半年；官网下载页提供校验和与 OpenPGP 签名文件。
6. 下载渠道清楚：官网、GitHub Releases 与 Flathub，官方反复提醒认准这三个来源。

**需要注意**

1. **系统门槛不低：** 官方文档给出的最低配置是 Intel 第 9 代酷睿或 AMD Ryzen 及更新处理器、Apple M1 及以上；内存 16 GB（1080p 及以下）或 32 GB（4K）；系统为 Windows 10 及以上、macOS 10.13 及以上，Linux 走 Flatpak。
2. **Windows 版要装运行库：** 1.12.0 发布说明要求先安装 Microsoft .NET Desktop Runtime 10.0（x64 与 Arm64 对应不同安装包）。
3. **不处理版权保护：** 官方明确 HandBrake 不会破解任何形式的复制保护，带 DRM 的流媒体文件与加密光盘无法直接打开；只应转换自己拥有或有权复制的素材。
4. **它是转码工具，不是剪辑软件：** 不合并多个片段，不制作光盘，视频始终重新编码、不提供视频直通；能做的是按范围截取、裁剪、滤镜与重新编码。
5. **编码需要时间：** 软件编码画质与体积更可控但速度慢，硬件编码预设以速度为优先；官方提示同时运行多个任务建议 8 核以上处理器，硬件编码器一般只支持 1 到 3 个并发任务，Linux 版暂不支持进程隔离。
6. **防火墙提示属正常：** Windows 版的进程隔离会在本机 127.0.0.1 起一个小型本地服务，防火墙可能询问，该服务不能从局域网访问，可在“工具 → 首选项 → Advanced → Process Isolation”里关闭或改端口。
7. **注意下载来源：** 官方警告第三方下载站可能捆绑恶意程序；部分 Linux 发行版仓库里的打包被官方列为不支持的第三方构建，建议使用官网 Flatpak 或 Flathub。
8. **升级前备份：** 1.12.0 升级须知建议先清空队列并备份自定义预设，旧预设未必兼容新版本。

## 四、安装方式

官方建议只从 handbrake.fr、GitHub Releases 和 Flathub 获取安装包，下载后可对照官网校验和与 `.sig` 签名文件。

### Windows

1. 打开 [handbrake.fr/downloads.php](https://handbrake.fr/downloads.php)，按处理器选择 Intel/AMD（x64）或 Qualcomm（ARM64）版本。
2. 1.12.0 的安装包为 `HandBrake-1.12.0-x86_64-Win_GUI.exe`（约 25.5 MB）与 `HandBrake-1.12.0-arm64-Win_GUI.exe`（约 18.9 MB）；不想安装可用便携版 `HandBrake-1.12.0-x86_64-Win_GUI.zip`（约 35.2 MB）。
3. 先安装 Microsoft .NET Desktop Runtime 10.0，再运行安装包。
4. 需要命令行时，另下载 `HandBrakeCLI-1.12.0-win-x86_64.zip`（约 26.0 MB）。
5. 校验文件示例：

```
certUtil -hashfile HandBrake-1.12.0-x86_64-Win_GUI.exe SHA256
```

### macOS

1. 下载通用镜像 `HandBrake-1.12.0.dmg`（约 48.8 MB），打开后把 HandBrake 拖进“应用程序”。
2. 单独的 CLI 镜像为 `HandBrakeCLI-1.12.0.dmg`（约 38.0 MB）。
3. 校验文件示例：

```
shasum -a 256 ~/Downloads/HandBrake-1.12.0.dmg
```

### Linux

1. 在 Flathub 安装（官方文档命令）：

```
flatpak install fr.handbrake.ghb
```

2. 或从官网下载 `HandBrake-1.12.0-x86_64.flatpak`（约 31.6 MB）；需要 Intel Quick Sync 时另装 `HandBrake.Plugin.IntelMediaSDK-1.12.0-x86_64.flatpak`。
3. 源码包为 `HandBrake-1.12.0-source.tar.bz2`（约 11.3 MB），编译方法见官方文档的开发者章节。

### 命令行示例

官方文档给出的 H.264 + AAC 立体声转码示例：

```
HandBrakeCLI -i "input.mov" -e x264 -q 22.0 -E aac -B 160 --mixdown stereo -o "output.mp4"
```

调用图形界面里保存的预设（需已安装 GUI 版）：

```
HandBrakeCLI -i "input.mov" --preset-import-gui --preset "HQ 2160p60 4K AV1 Surround" -o "output.mp4"
```

Windows 下命令为 `HandBrakeCLI.exe`，完整参数见官方命令行参考文档。

## 五、综合评价

HandBrake 处理的是一类很常见、但系统自带工具通常做不好的需求：把一段视频变成“体积合适、到处都能播”的文件。它的做法不是让你面对一堆编码参数，而是先给出一组分门别类的官方预设，再用恒定质量、实时预览、队列和命令行覆盖从新手到进阶的全部路径。1.12.0 又把 AV1、硬件编码、HDR 与音频滤镜往前推了一步，多年积累下来的文档也相当完整。

对普通用户来说，只要记住三步就够了：打开文件，选 Fast 1080p30（或按设备挑一个预设），预览确认后开始编码。需要批量处理或放进脚本时，再去看队列和 HandBrakeCLI。真正要提前弄清楚的只有两点：它是转码工具，不做剪辑也不破解版权保护；Windows 版记得先装好 .NET Desktop Runtime 10.0。

**一句话评价：** 免费开源、预设省心、编码器跟得上时代的视频转码工具，适合每一个需要把视频压小或换格式的普通用户。

---

*资料来源：*

- [HandBrake 官方 GitHub 仓库](https://github.com/HandBrake/HandBrake)
- [HandBrake 官网](https://handbrake.fr/)
- [HandBrake 官方文档](https://handbrake.fr/docs/en/latest/)
- [HandBrake 1.12.0 发布说明与下载](https://github.com/HandBrake/HandBrake/releases/tag/1.12.0)
- [HandBrake 官方预设说明](https://handbrake.fr/docs/en/latest/technical/official-presets.html)
- [HandBrake 系统要求](https://handbrake.fr/docs/en/latest/technical/system-requirements.html)
