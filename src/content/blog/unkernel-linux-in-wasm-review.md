---
title: "unkernel：把 Linux 内核编译成 WebAssembly，在浏览器里跑真内核"
description: "把 Linux 内核编译成 WebAssembly 的 unkernel：真内核、真 MMU、真发行版软件包，浏览器与终端都能跑。功能、场景、限制与安装方式。"
pubDate: 2026-12-01T09:31:21+08:00
tags: [开源软件, 效率工具, 工具]
---

![unkernel 官方封面：真 Linux 在浏览器里跑](/GitBoy/images/unkernel-linux-in-wasm-review/01-cover.jpg)

想在浏览器或终端里随手拿到一个能用的 Linux，常见方案各有硬伤。整机模拟（v86、JSLinux 这一类）把 CPU 和内核一起模拟，行为忠实，但每个系统调用都要穿过模拟硬件，慢；重写系统调用的运行时（WebContainers、WASIX 这一类）快，但只覆盖运行时实现过的那部分 Linux；把程序重新编译成 wasm、跑在无 MMU 的内核上，也快，代价是原生二进制要重编，`fork` 这类依赖 MMU 的东西会失效或只能近似。

**unkernel 走的是第四条路：内核本身用真 Linux 编译成 WebAssembly，只有 CPU 是模拟的。** 用户程序是未修改的 aarch64 二进制，Alpine 与 Debian 的发行版软件包可以直接装、直接跑，不需要为 wasm 重新编译。项目由 Pooya Parsa（pi0）开发，仓库在 pithings/unkernel，主页是 unkernel.dev。

> 本文依据项目 README、官网与 npm 包信息整理。作者于 2026-12-01 用 Chrome 打开 unkernel.dev 实测一次（默认参数、未登录），并核对仓库元数据与最新发布。除这一次浏览器实测外，其余功能描述来自官方文档，属资料型评价，未对全部功能逐项验证。

## 一、核心功能

### 1. 真内核、真 MMU：fork 与 cgroups 跑的是原代码

内核是 Linux 7.3.4 加上 `arch/wasm` 移植补丁编译出的单个 wasm 模块，README 里统称 Linux 7.x。它有真实的 MMU（Sv48 页表），所以 `fork`、`mmap`、写时复制、共享内存、线程和信号的表现与硬件上一致，不是那种只能 `vfork`、程序受限的 NOMMU 移植。文件系统是 Linux 自己的 ext4、overlayfs、tmpfs、loop、FUSE 和 9p；网络是内核自带的 TCP/IP，带 DHCP 与 DNS；cgroups、namespaces、userfaultfd、fanotify、TUN 也在。官方称这套足够让 systemd 把 Ubuntu 26.10 起到 `multi-user.target`。

根文件系统是一个 overlay：只读的发行版镜像在下，你的改动写到上层的持久 ext4 磁盘，重新加载后还在；系统被改坏了，还有安全模式可以回去。

### 2. kwemu：只模拟 CPU，解释器加 JIT 两级

用户态程序跑在 **kwemu** 上——一个用 Zig 写的 aarch64 CPU，直接链接进内核。它遍历的是内核自己的页表，所以内存管理仍然是真 Linux 代码在做。程序发起系统调用时，kwemu 直接返回内核、按原生 wasm 处理，中间没有模拟的 trap，也没有模拟的内核态；任务切换用 JSPI（`WebAssembly.Suspending`）拿到可以挂起恢复的真栈。

执行分两级：先把 guest 代码块解码成紧凑操作，没有对应操作的交给参考解释器；热点代码由 JIT 在运行时编译成 wasm 模块，输出与解释器逐位一致。指令集覆盖 ARMv8.0-A 加 FP 与 AdvSIMD，以及 AES、PMULL、SHA1/2/512、SHA3、CRC32、LSE 原子指令，OpenSSL 的硬件加速路径不用改。

JIT 的收益在官方 2026-11-18 的测试里是这样：一段 ash 循环从 4.0 秒降到 2.5 秒，`seq 100000 | sort -r` 从 7.1 秒降到 3.1 秒，`seq 250000 | gzip | gunzip` 从 6.5 秒降到 3.5 秒；guest 里的 OpenSSL 做 AES-128-GCM 约 100 MB/s、SHA-256 约 160 MB/s。同一份基准里 `fork` 比原生还快（57 µs 对 73 µs），README 也把这组数字照实写出来，但单次测量不宜当成普遍结论。

设备则是小的半虚拟化驱动，分别对接宿主的块设备（kwblk）、网络（kwnet）、显示输入与声音（kwfb、kwinput、kwsnd）、摄像头（kwcam）、virtio-gpu（kwvirtio）、vsock（kwvsock）、共享内存（kwshm）、串口（kwserial）、蓝牙（kwbt）和 USB（kwusb）。

![unkernel 三层结构：未修改的 aarch64 程序、kwemu 与真内核、宿主 SDK](/GitBoy/images/unkernel-linux-in-wasm-review/04-architecture.jpg)

### 3. 浏览器里是一台有桌面的机器

打开 unkernel.dev，页面先下载约 10 MB 的内核，然后出现一个带 Dock 的桌面，终端窗口里就是 shell。本次实测中，Chrome 依次完成了这些步骤：下载 4.0 MiB 的 `unkernel-smp.wasm`（1.84 s）、编译内核（5 ms）、找到 1.5 MiB 的基础 initramfs、分配 2048 MiB 内存、流式挂载 74.2 MiB 的 Debian 镜像、挂上一块新的数据盘，最后启动 Debian 13（trixie）的 aarch64 用户态，界面显示 "Booted in 6.76 s on 4 CPUs"，`uname -a` 返回的是 `Linux 7.3.4+ #603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 GNU/Linux`。

![浏览器中实测：Debian 13 在 unkernel 上启动，uname 显示内核 7.3.4+](/GitBoy/images/unkernel-linux-in-wasm-review/02-demo.jpg)

设备也接得比较全：`/dev/fb0` 帧缓冲、evdev 键鼠与触摸、ALSA 声音和麦克风、V4L2 摄像头、AF_VSOCK、与宿主共享内存；guest 的 Mesa 通过页面的 WebGL2 渲染，Vulkan 走 WebGPU，视频解码走 WebCodecs 的 VA-API；串口、蓝牙、USB 设备分别从 Web Serial、Web Bluetooth、WebUSB 直通进 guest，所以 `esptool`、`adb`、`fastboot` 这类工具在页面里也能用。在 Debian 下，Wayland 与 X11 应用会作为页面的窗口出现，装个 `foot` 再 `wland foot` 就能开出第一个终端窗口。

### 4. CLI 与 TypeScript SDK：Linux 可以嵌进程序

`npx unkernel` 在终端里起一个 Alpine（`--distro debian` 换 Debian），网络走宿主 socket。SDK 是零依赖的 TypeScript 包，同一个内核文件在 Node 和浏览器里都能跑，可以放进 Web Worker；磁盘可以是本地 ext4 镜像、用 range 请求读取的 http(s) 镜像，或者 OPFS / IndexedDB 里的持久盘。它还支持保存与恢复运行中的机器、从 Node 或页面加入 tailnet。终端会话各自带 pty 和 shell，宿主目录与内存文件系统能挂进 guest，另有 vsock 字节流和零拷贝共享内存，guest 程序可以把你的 JavaScript 当 host command 调用，中间不经过网络。

### 5. 可脚本化，也能当测试床

CLI 支持按时间表输入、到点超时停止，并用退出码汇报 guest 的结局：0 关机、1 halt 或启动失败、2 重启、124 超时、253 内核 panic、254 wasm trap、255 致命错误。把「在一台干净 Linux 上跑某条命令、看它怎么结束」写成脚本，是这套东西比较实用的一面。

## 二、适合哪些使用场景？

- **想在浏览器里临时要一个 Linux：** 手边只有一台装了 Chrome、Edge、Firefox 或 Safari 的机器，不想装虚拟机、不想开云主机。
- **需要发行版的原生软件包：** 直接 `apk add` 或 `apt install`，跑的是发行版自己的二进制，不需要为 wasm 重新编译。
- **做演示与教学：** 把一段命令、一个终端效果变成可以发链接的东西，对方点开就能用，不涉及安装。
- **把 Linux 嵌进产品：** 用 SDK 在 Node 服务或网页里跑一段隔离的 Linux，通过 pty、挂载目录、vsock 与宿主交换数据。
- **要一个可快照、可回滚的实验环境：** 改动落在持久盘上，快照能存能恢复，弄坏了退回安全模式。

反过来，如果目标是接近原生的算力——长时间编译、跑分、跑重负载服务——这套方案不合适。README 自己写明纯计算明显落后原生：`apk search` 扫主索引约 0.8 秒，`apk add python3` 约 3.4 秒。

## 三、优点与注意事项

**优点**

1. 路线选得准：内核编译成 wasm、只模拟 CPU，既保住了「真 Linux 行为」，又保住了「原生二进制直接跑」，比整机模拟快得多，比系统调用模拟忠实得多。
2. 系统调用开销接近原生。官方 2026-11-14 在 Node 下的数据：`getppid` 约 170 ns（原生 110 ns，qemu-system 约 1.7 µs），读 64 字节约 170 ns（原生 160 ns），`fork + exit + wait` 约 60 µs（原生约 70 µs，qemu-system 约 1.2 ms）。
3. 覆盖面超出「玩具 shell」：ext4、overlayfs、cgroups、namespaces、systemd 起 Ubuntu 26.10、GPU 渲染、Vulkan、摄像头、串口蓝牙 USB 直通，都在文档里有对应章节。
4. 三种用法齐备：网页直接用、`npx` 在终端跑、SDK 嵌进自己的项目，同一份内核文件通用。
5. 开源彻底、许可清楚：仓库为 GPL-2.0-or-later，`js/` 与 `web/` 是 MIT，npm 包的许可标注为 `MIT AND GPL-2.0-only`，没有闭源引擎或许可证密钥。截至 2026-12-01 仓库 4,932 星，最新发布 v0.3.0（2026-11-30），项目创建于 2026-11-12，迭代非常快。

![官方基准：系统调用耗时对比原生、qemu-user 与 qemu-system](/GitBoy/images/unkernel-linux-in-wasm-review/03-benchmarks.jpg)

**需要留意**

1. 浏览器有硬门槛：需要 JSPI。官方标注 Chrome / Edge 137+（桌面与 Android）、Firefox 153+、Safari 27+（macOS）、iOS / iPadOS 27 上的任意浏览器；宿主引擎不支持时会直接提示缺什么。
2. 默认单 CPU。SDK 与 CLI 只起一个 CPU，页面在能开的情况下才多开（`?cpus=`）；多 CPU 的 SMP 快照也只能在同样多的 CPU 上恢复。
3. 网络能力有边界：没有 IPv6，ICMP 只到网关，页面上的 UDP 仅限 DHCP 与 DNS，默认不接受入站连接（要靠 vsock 或 tailnet）。浏览器开不了裸 TCP，页面上的 guest 出网要走 Wisp 代理，代理能看到连接地址和明文流量。
4. CPU 密集型任务明显慢于原生，冷代码（比如 `npm` 的启动）会一直留在解释器上；宿主引擎没有 wasm SIMD 时，OpenSSL 的 AES 与 SHA 也走解释器。
5. 内核里一次 wasm trap 会结束整个会话；`gdb` 的 watchpoint 只有软件实现，靠单步。
6. 项目很年轻（2026-11-12 创建），版本号还在 0.3.x，功能与参数会变；文档里的性能数字都是 2026-11 中旬在自己环境下测的，换机器、换浏览器会有差异。

## 四、安装方式

### 在浏览器里直接用

打开 [unkernel.dev](https://unkernel.dev/)，等内核下载完，桌面和终端就绪。常用 URL 参数：`?mem=512` 改 guest 内存、`?cpus=2` 指定 CPU 数、`?net=0` 不联网、`?data=0` 不落持久盘、`?jit=0` 只用解释器、`?wisp=wss://...` 换成自己的 Wisp 代理。

### 在终端里跑

```sh
npx unkernel                      # Alpine，网络走宿主 socket，Ctrl-] 退出
npx unkernel --distro debian      # 换 Debian 13，镜像约 57 MB，只下一次
npx unkernel --data my-data.img   # 改动存到持久 /data 盘
npx unkernel --mount .:/work      # 当前目录挂到 guest 的 /work
npx unkernel --forward 8000:80    # 宿主 127.0.0.1:8000 转发到 guest 的 80
```

镜像第一次运行会从对应版本的 GitHub Release 下载，缓存在 `~/.cache/unkernel`，可用 `UNKERNEL_CACHE_DIR` 改位置。Alpine 镜像约 4 MB，Debian 约 57 MB，下载后按 release 里的 `distros.json` 核对大小与 SHA-256；不用 `--data` 时根文件系统的改动只留在内存，进程退出即丢弃。

### 嵌进自己的项目

```sh
npm install unkernel
```

```js
import { createKernel, fetchDistro } from "unkernel";

const vm = await createKernel({ distro: await fetchDistro("alpine") });
vm.onOutput((bytes) => process.stdout.write(bytes));
vm.write("uname -a; poweroff\n");
const { code, kind } = await vm.exited;
```

`createKernel()` 不传 `distro` 时启动内置的基础 shell（busybox 加 unkernel 自己的工具），不需要下载任何镜像。

### 自建页面

页面默认连官方的 Wisp 代理，只接受已知来源。把页面部署到别处时，要用 `KW_WISP=wss://your-proxy/` 重新构建，或者用 `?wisp=` 指向自己的代理；分发镜像的话自己托管，浏览器会用 range 请求按需读取。

官方项目地址：[github.com/pithings/unkernel](https://github.com/pithings/unkernel)

## 五、综合评价

unkernel 的价值不在于「浏览器里能跑 Linux」这句已经被说过很多次的话，而在于它选的那条实现路径：内核是真内核，编成 wasm 跑在原生速度上；用户态是未修改的 aarch64 二进制，靠一个只模拟 CPU、直接走内核页表的 kwemu 撑起来。系统调用只多花一百多纳秒、`fork` 与原生同量级，这不是包装出来的数字，是把内核留在关键路径上换来的。

实际用起来，它的完成度也超出「技术演示」的预期：桌面、终端、持久盘、GPU 渲染、摄像头、串口蓝牙 USB 直通、快照、tailnet、CLI 与 SDK 都在文档里有明确位置。本次实测在 Chrome 里从打开页面到拿到 Debian 13 的 shell 用了不到十秒，`uname -a` 输出了真实的 Linux 7.3.4+ aarch64 内核信息，这一点比任何截图都更有说服力。

它的短板同样明确：CPU 密集型任务跑不过原生，浏览器需要 JSPI，网络能力有边界，项目才刚起步、版本还在 0.3.x。所以它更适合「随手要一个干净 Linux」「跑发行版原生包」「把 Linux 嵌进产品做隔离环境」这类需求，而不是拿来当编译机或跑分工具。

**一句话评价：** 一条把真 Linux 内核留在关键路径上的技术路线，免费开源、许可清楚、完成度超出预期，适合随手取用与嵌入集成，不适合拿它拼算力。

---

*资料来源：*

- [unkernel 官方 GitHub 仓库](https://github.com/pithings/unkernel)
- [unkernel 官网（浏览器在线试用）](https://unkernel.dev/)
- [unkernel 官方 Releases](https://github.com/pithings/unkernel/releases)
- [unkernel npm 包](https://www.npmjs.com/package/unkernel)
- [unkernel 许可证文件（GPL-2.0-or-later）](https://github.com/pithings/unkernel/blob/main/LICENSE)
