---
title: "不用再订阅修图软件：这个纯 Rust 重写的开源 Photoshop，能直接开 PSD"
description: "PhotoCraft 是一款用纯 Rust 从零实现的开源图像编辑器，能打开、编辑、保存真实 PSD 分层文件，免费、离线、跨平台。功能、场景、安装方式与注意事项。"
pubDate: 2026-12-06T08:14:25+08:00
tags: [开源软件, 效率工具, macOS]
---

![PhotoCraft 主界面：图层面板、曲线编辑器与调整图层同时在《神奈川冲浪里》上工作](/GitBoy/images/photocraft-photoshop-alternative-review/01-photocraft-ui.jpg)

修图这件事，普通人的需求其实很朴素：把 vacation 照片调亮一点、把背景抠掉换一张、给家里的活动做张海报、打开客户发来的 PSD 改几个字。可这些需求对应的桌面软件，现在大多是按月付费的订阅制，装一次几百兆起步，旧一点的笔记本打开就风扇起飞。

**PhotoCraft 是一款用纯 Rust 从零实现的开源图像编辑器，目标是把 Photoshop 的图层、蒙版、调整图层、文字、矢量、画笔和真实 PSD 文件重新做一遍。** 它由 ArtCraft 团队维护，按 MIT 或 Apache-2.0 双许可发布，免费、完全离线，覆盖 macOS、Windows、Linux、FreeBSD，桌面版之外还有编译成 WebAssembly 的浏览器版本。

> 本文依据 PhotoCraft 官方 GitHub 仓库的 README、ROADMAP、v0.24.0 发布说明与官网页面整理，属于资料型使用评价，未对全部功能逐项实机测试。功能细节、完成度与版本状态以官方仓库为准。

## 一、核心功能

### 1. 调整图层：改到满意为止，原图不动

PhotoCraft 的核心编辑思路和 Photoshop 一致：所有调整都以图层形式存在，原始像素不被改写。官方 README 列出 16 种调整图层，包括带分通道编辑的曲线、带实时直方图的色阶、黑白、通道混合器、渐变映射、照片滤镜、可选颜色和颜色查找（读 `.cube`、`.3dl`、`.look`），另外还有阴影/高光、替换颜色、匹配颜色、HDR 色调等直接作用于像素的功能。

实际用起来的好处很直接：调完发现太亮了，关掉那一层就行，不用撤回十步；只想改人物脸部，加个蒙版刷一笔，背景不受影响。同一套图层还能排序、复制、隐藏，配合 27 种 Photoshop 混合模式和 6 种 Paint.NET 混合模式，叠加效果是可控的。

![色阶与自然饱和度调整图层，右侧是实时直方图面板](/GitBoy/images/photocraft-photoshop-alternative-review/02-adjustment-layers.jpg)

图层样式也是齐的：投影、外发光、描边、斜面浮雕这类效果挂在图层上随时能改，文字层也能直接套。智能对象支持智能滤镜和可还原的变换、变形，滤镜套上去之后还能反悔。

### 2. 真 PSD：能打开、能改、能存回去

这是 PhotoCraft 最值得说的一点。它的 PSD 支持是照着 Adobe 公开规范独立写的（`craft-psd` 这个 crate），并用法外语料做过往返测试：官方 README 给出的结果是，psd-tools 测试集 309 个文件里 307 个重新保存后渲染一致，混合的 ag-psd/psd-tools 集 170 个文件里 169 个一致；没有建模的原始块与附加数据会被原样带过去，而不是丢掉。

同时支持 PSB 大文档、16 位和 32 位深度、CMYK 与 Lab 文档，以及分层 TIFF（Photoshop 的图层数据存在 TIFF 里，两种字节序都能读写）。

除 PSD 之外，格式面也比较宽：OpenRaster 可读可写（Krita、MyPaint、GIMP 通用），GIMP 的 XCF、Krita 的 `.kra` 可读，Paint.NET 的 PDN3 可读且保留图层和全部 14 种混合模式，SVG 打开后成为形状图层，还能当矢量智能对象放置。平面格式覆盖 PNG、JPEG、TIFF、WebP、GIF、BMP、TGA、ICO、QOI、PNM、OpenEXR、Radiance HDR，以及天文学常用的 FITS（8/16 位与 32 位浮点）。iPhone 拍的 HEIC 只读，AVIF 只写，Affinity 系列文件可原生打开但只读。

### 3. 七十个工具和一套真画笔引擎

官方 README 记的是 70 个工具：移动、画板、矩形与椭圆选框、套索、磁性套索、对象选择、快速选择、魔棒、裁剪与透视裁剪、切片、吸管、标尺、污点修复画笔、修复画笔、修补、内容感知移动、红眼、画笔、铅笔、混合器画笔、颜色替换、仿制图章、图案图章、历史记录画笔、橡皮擦、背景橡皮擦、魔术橡皮擦、渐变、油漆桶、模糊、锐化、涂抹、减淡、加深、海绵、钢笔与曲率钢笔、文字、路径选择、各种形状、抓手、旋转视图、缩放。

画笔引擎支持形状动态、散布、纹理、双重画笔、颜色动态、传递、湿边、堆积和防抖（含拉绳模式），由压感、倾斜、旋转和方向驱动，笔触可确定性重放。滤镜对话框全部在画布上实时预览，只作用在选区里；大半径高斯模糊走多核的滑动求和箱式算法，README 给的数字是 3.6 MP 图上半径 180 的高斯模糊一秒内完成。

### 4. 文字、变换与导出：日常那几步都在

文字层是活的，改字、改字号、改颜色都不需要重新输入；字符面板里有语言选择器，中日韩字体有专门处理——README 说明日文字体来自可选的 `craft-fonts` 构建输入，桌面正式版已内置，未包含时使用系统自带的 CJK 字体。

![文字层加外发光和描边，图层样式对话框里实时改参数](/GitBoy/images/photocraft-photoshop-alternative-review/03-layer-styles.jpg)

![实时文字层与图层面板，配图卡片带投影](/GitBoy/images/photocraft-photoshop-alternative-review/04-type-layers.jpg)

自由变换支持缩放、旋转、斜切、扭曲和透视，也有精确的 90°/180° 旋转与翻转，图层、文字、形状、蒙版、选区可以一起变换；历史记录面板逐步记下操作，能回到任意一步，历史记录画笔还能一笔一笔往回刷。

![自由变换手柄与历史记录面板](/GitBoy/images/photocraft-photoshop-alternative-review/05-free-transform.jpg)

导出走「导出为」，格式、质量、透明度和缩放都能设，带预览和即时的体积估算，另有一键快速导出 PNG。界面提供深色 Pro、明亮 Studio 和 Classic 三套主题。

![导出为对话框：JPG、质量 90、缩放 50%，带体积估算](/GitBoy/images/photocraft-photoshop-alternative-review/06-export-as.jpg)

### 5. 同一个引擎，界面之外的用法

PhotoCraft 把每个菜单项、工具和对话框都做成了一条命令，README 说命令注册表有 500 条以上。界面、命令行、JSON 控制通道和 MCP 服务器调的是同一套命令，所以能点出来的事，脚本也能做：

```sh
# 无界面：打开、锐化、加一条曲线调整、导出
photocraft-cli run wave.psd \
  --cmd filter.sharpen.smartSharpen --params '{"amount":80}' \
  --cmd layer.newAdjustmentLayer.curves --params '{"points":[[0,0],[64,48],[192,212],[255,255]]}' \
  --out wave-final.png

# 把一套动作批量套到一个文件夹
photocraft-cli batch --actions grade.json --in ./raw --out ./graded
```

对不写代码的人，这一层的意义在于「重复活有人干」：几十张活动照片统一调色、统一加水印式处理这类事，写成一次动作列表就能批量跑完。引擎和界面还能编译成 WebAssembly，浏览器里跑的是同一套东西，可以自托管静态站。

## 二、适合哪些使用场景？

- **家庭照片的日常修补：** 调亮度对比、去个路人、给老照片修修补补，不需要为一年的订阅付钱。
- **偶尔做图：** 活动海报、公众号头图、朋友圈长图，几周用一次也装得起、不用联网。
- **收到 PSD 要改：** 客户或设计师发来分层文件，改字、换图、调色之后原格式存回去。
- **旧电脑或没网的环境：** 原生应用而非 Electron 套壳，GPU 合成走 wgpu（Metal、Vulkan、DX12、WebGPU），不用为了修一张图开浏览器。
- **想批量处理图片：** 用命令行或动作列表，把一套调整套到一批文件上。
- **跨平台混用：** macOS、Windows、Linux、FreeBSD，外加浏览器版本，几台机器上体验一致。

如果一年只修两三张图、手机上自带的编辑功能就够，那没必要专门装一个桌面软件；PhotoCraft 的价值在「需要动图层和 PSD」的场合。

## 三、优点与注意事项

**优点**

- **免费且许可清楚：** MIT 或 Apache-2.0 双许可，商用、二次开发都有明确依据，没有账号、没有订阅、没有云同步要求。
- **原生实现：** 纯 Rust，无 Electron、无 WebView，UI 是 egui，画布在 GPU 上合成，文档模型与命令引擎分离，24 个 crate 之间用构建期检查约束分层。
- **PSD 往返有测试背书：** 不是「能打开」就算，而是拿真实语料做了保存后再渲染的比对，未建模的数据原样保留。
- **平台覆盖少见地全：** Intel 与 Apple Silicon 统一 DMG、Windows x64/ARM64 的 MSI 与免安装版、Linux 的 AppImage/Flatpak/deb/rpm/tar（含 riscv64）、FreeBSD，以及 WebAssembly 网页版。
- **安装包可信：** macOS 版签名并经 Apple 公证，Windows 安装程序代码签名，Releases 里附 `SHA256SUMS.txt` 校验值。
- **上手成本低：** 菜单、快捷键、面板位置按 Photoshop 的习惯摆放，⌘J 复制图层、⇧⌘D 这类肌肉记忆可以直接用。

**注意事项（客观前提）**

- **官方标注为 early alpha：** README 明确写着「还不是可日常专业工作的 Photoshop 替代品」。ROADMAP（2026-10-22 更新）给出的量化是：功能广度约 76%，菜单 628/628 已接通，工具 56/68，面向基础用户的完成度约 61%，「可投入实际工作」约 45%。日常修图够用，专业流程还有距离。
- **部分格式是单向的：** HEIC 只读，AVIF 需可选构建特性且只写，JPEG XL 不支持，Affinity 文档可打开但只读，导出不可用。
- **Linux Wayland 的拖放暂不可用：** 官方 issue #386 说明是窗口库限制，可用「文件 › 打开」或复制粘贴，或在 XWayland 下运行；小数缩放（125%/150%）时 XWayland 窗口会被合成器放大而显得发虚（#1072）。
- **源码构建需要 Rust 工具链：** 普通用户直接下安装包即可，`cargo` 那条路是给开发者的。
- **官网与 GitHub Releases 是唯一推荐入口：** 第三方打包（如 Gentoo overlay）由社区维护，不是官方团队产物。

## 四、安装方式

### 从官网下载

打开 [getartcraft.com/apps/photocraft](https://getartcraft.com/apps/photocraft)，按系统选对应安装包，这是官方推荐的最省事路径。

### 从 GitHub Releases 下载

在 [Releases 页面](https://github.com/storytold/photocraft/releases) 取最新版本（当前为 v0.24.0，2026-12-05 发布）：

- macOS：`photocraft-<版本>-macos-universal.dmg`，Apple Silicon 与 Intel 通用，已签名并公证。
- Windows：`photocraft-<版本>-windows-x64.msi` 或 `-windows-arm64.msi`，也有 `-portable.zip` 免安装版。
- Linux：AppImage（自带更新，配 `.zsync`）、Flatpak、deb、rpm、tar.gz 任选，x86_64 与 aarch64 都有。
- FreeBSD 15.1 及以上：解压到 `/usr/local` 的 tar 包。

Linux 的 Flatpak 需要 Flathub 的 freedesktop runtime：

```sh
flatpak install --user photocraft-<版本>-linux-x86_64.flatpak
flatpak run ai.storyteller.photocraft
```

### 浏览器里直接用

Releases 附带的 `photocraft-web-<版本>.zip` 是一个静态站，放到任意静态服务器上就能在浏览器里打开，也可以按 `packaging/web/README.md` 用 Docker 自托管。

### 从源码运行

```sh
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd
cargo test --workspace
```

需要 Rust 工具链；想内置日文字体，再把 `craft-fonts` 克隆到同级目录并用 `CRAFT_FONTS_DIR` 指过去，否则使用系统 CJK 字体。

## 五、综合评价

PhotoCraft 解决的是一个很具体的问题：想要 Photoshop 那套图层工作流，但不想被订阅绑住，也不想为一个偶尔用一次的功能付一整年的钱。它的做法不是做一个「轻量版」凑合，而是从公开规范和观察行为出发，把文档模型、命令引擎、PSD 读写、画布合成一层层重写，再用语料和测试去验证——307/309 的 PSD 往返一致率、1,700 多个测试、CPU 合成器与 GPU 合成器互相对照，这些是能查证的工程细节，不是营销话术。

对普通用户，它现在的定位很清楚：日常修图、小尺寸排版、改 PSD、批量处理，这些够用且免费；要拿它替代专业工作流，官方自己都说还不到时候。知道这条边界之后，它就是一个很实在的选择——装上去、断网也能用、文件在自己硬盘上、许可允许你商用。

**一句话评价：** 一款免费开源、原生跨平台、能真正读写分层 PSD 的图像编辑器，适合把「偶尔修图」从订阅制里解放出来的普通用户，专业重度使用则等它走出 alpha。

---

*资料来源：*

- [PhotoCraft 官方 GitHub 仓库（README 含功能清单、格式支持与平台说明）](https://github.com/storytold/photocraft)
- [PhotoCraft 官网产品页（官方推荐下载入口）](https://getartcraft.com/apps/photocraft)
- [官方 Releases（v0.24.0 及各平台安装包）](https://github.com/storytold/photocraft/releases)
- [官方 ROADMAP（完成度数据与阶段说明）](https://github.com/storytold/photocraft/blob/main/ROADMAP.md)
- [MIT 许可原文（双许可之一）](https://github.com/storytold/photocraft/blob/main/LICENSE-MIT)
