---
title: "Cryptomator：给云盘里的文件上把锁，密钥只在你自己手里"
description: "开源客户端加密工具 Cryptomator：在 Dropbox、Google Drive、OneDrive 等云盘里建加密保险库，本机读写、云端只存密文，附价格、使用边界与各平台安装方式。"
pubDate: 2026-12-15T08:27:48+08:00
tags: [开源软件, 效率工具, 工具]
---

![Cryptomator 主窗口与解锁对话框：四个保险库分别放在 OneDrive、Google Drive、Dropbox 和本地目录](/GitBoy/images/cryptomator-cloud-encryption-review/01-unlock-dialog.jpg)

照片、证件扫描件、合同、工资单、体检报告，现在大多放在网盘里：手机拍完自动同步，电脑上随手一拖就传上去。方便是真方便，但文件在别人家的服务器上——网盘账号被盗、分享链接发错群、服务商内部人员照章排查，任何一环出问题，里面的内容都是明文。自己拿压缩包加个密码再上传？解压出来还是明文，密码还容易忘。

**Cryptomator 是一款开源的云存储客户端加密工具。** 它在你的云盘同步目录里建一个“保险库”（vault），用密码解锁后，这个保险库会以一个虚拟磁盘的形式出现在系统里，往里拖文件就会自动加密；云盘的同步程序只会看到一堆 `.c9r` 结尾的密文文件和被加密过的目录名，看不到真实文件名，也看不到内容。加密和解密都在这台电脑上完成，密码和密钥不会上传给云服务商。

> 本文依据 Cryptomator 官方 GitHub 仓库 README、官方文档站 docs.cryptomator.org（安全目标、安全架构、保险库加密、卷类型、密码与恢复密钥、支持的云服务、最佳实践）、cryptomator.org 的下载页与定价页、2026-12-01 的促销公告，以及 GitHub Releases 中 1.19.7 与 1.20.0-beta 的发布说明整理，属于资料型使用评价，未对每项功能逐条实机测试；具体行为以官方仓库和文档为准。

## 一、核心功能

### 1. 一个密码对应一个保险库，解锁后就是普通磁盘

Cryptomator 的基本单位是“保险库”。新建时选一个位置——可以是 Dropbox、Google Drive、OneDrive、Nextcloud 的同步目录，也可以是本机的任意文件夹——设一个密码，保险库就建好了。官方文档把保险库描述得很直白：对操作系统和其它软件来说，它就是一个装着加密文件的普通目录；只有 Cryptomator 在解锁它时，才能把这些内容解密。

主界面左侧列出全部保险库，右侧显示选中的那一个。官方截图里的四个保险库分别放在 OneDrive、Google Drive、Dropbox 和本地目录，每个都可以有各自的密码。点击 Unlock 会弹出密码框，可以勾选“Remember password”把密码交给系统钥匙串（macOS Keychain、Touch ID、Windows Hello、GNOME Keyring、KDE Wallet 等，各平台支持情况不同）。

保险库的选项也很实用：可以设置空闲自动锁定、启动时是否自动解锁、解锁后是否自动打开挂载位置；从列表移除保险库不会删除云端的加密文件，要彻底删除得自己去文件管理器里删掉目录。

![解锁后的保险库在 Finder 里就是一个名为 Vault 的普通磁盘，里面是 Contract.docx、Budget.numbers 等原始文件名的明文文件](/GitBoy/images/cryptomator-cloud-encryption-review/02-unlocked-vault-in-finder.jpg)

### 2. 云端只看到 `.c9r`：文件名、目录结构一起加密

解锁之前，去云盘的同步目录里看同一个保险库，看到的是另一番景象：一堆形如 `T6KQ3ZVW9J2RXA5M4YD7CB.c9r` 的密文文件，目录名也是一串乱码。官方文档写明，Cryptomator 加密的不只是文件内容，还包括文件和文件夹的名字，并对目录结构做混淆。

![未解锁时，Dropbox 同步目录里只有 .c9r 密文文件和加密过的文件夹名](/GitBoy/images/cryptomator-cloud-encryption-review/03-encrypted-files-in-dropbox.jpg)

具体做法在官方“保险库加密”文档里有完整说明：每个文件分块用 AES-GCM 加密，每块明文最多 32 KiB，密文块带 nonce 和认证标签，并把块序号与文件头 nonce 作为附加认证数据，防止密文被调换顺序；文件名和目录 ID 用 AES-SIV 加密，父目录 ID 作为关联数据，文件后缀为 `.c9r`；加密后的目录名统一放进保险库根目录的 `d/` 下，明文里嵌套多深的层级，在密文里都是扁平的兄弟目录。每个保险库还有自己的 256 位加密主密钥和 MAC 主密钥，用密码经 scrypt 派生的密钥（KEK）以 AES Key Wrap 包裹后存在 `masterkey.cryptomator` 里，`vault.cryptomator` 则是一份带签名的配置，标明保险库格式版本（当前为格式 8）和加密组合。

![Cryptomator 在本机加密，云盘只负责搬运密文](/GitBoy/images/cryptomator-cloud-encryption-review/06-how-encryption-works.jpg)

### 3. 跨平台：桌面三端，加上 iOS 和 Android

桌面版支持 Windows、macOS、Linux，界面和功能基本一致；Windows 版官方截图里可以看到同样的保险库列表和绿色解锁框。移动端有独立的 iOS 和 Android 应用，功能不是桌面端的缩小版，而是针对手机做了原生集成：Android 和 iOS 应用可以直接连接 Dropbox、Google Drive、OneDrive、pCloud 等云服务，不必依赖系统的同步客户端。

![iPhone 上的 Cryptomator：保险库列表、选择保险库所在云服务、以及集成进系统“文件”App 的 Cryptomator 位置](/GitBoy/images/cryptomator-cloud-encryption-review/04-iphone-screens.jpg)

官方“支持的云服务”文档列出的原生支持情况是：Android 与 iOS 都原生支持 Dropbox、Google Drive、OneDrive、pCloud、S3、本地存储、其它 App 提供的存储空间和 WebDAV；iCloud 和 Box 只在 iOS 上有原生支持，Android 不支持；MEGA 目前在两个移动端都还不能原生或通过 WebDAV 使用。桌面版则走另一条路：装上云服务自己的同步客户端，把保险库放在同步目录里即可，因此凡是能把本地文件夹同步上去的云盘都能用。

![Windows 版 Cryptomator 的解锁对话框，左侧保险库位于 OneDrive、Nextcloud、Dropbox 和 Google Drive](/GitBoy/images/cryptomator-cloud-encryption-review/07-windows-unlock.jpg)

### 4. 恢复密钥：忘了密码还能自己救回来

密码管理器里存的密码也有丢失的时候。Cryptomator 在创建保险库时可以生成一串由单词组成的“恢复密钥”，之后只要记得密码，也能在保险库选项的 Password 页里重新显示。它的本质是解密后主密钥的人类可读形式，和当前密码相互独立；为了安全，Cryptomator 不会把它存在硬盘上，而是每次按需即时推导出来。

官方文档特别提醒：恢复密钥可以重置保险库密码，所以要像密码一样保管。重置流程是打开 Vault Options → Password → Recover Password，输入恢复密钥，再设一个新密码；输入框带自动补全，适合打印在纸上的场景。系统只接受完全正确的那把恢复密钥，“格式有效但内容不对”的密钥会被拒绝，以免把旧数据弄成打不开的状态。重置密码后恢复密钥依然有效，不用丢弃。

![官方文档中的“显示恢复密钥”对话框：一串英文单词，可打印或复制保存](/GitBoy/images/cryptomator-cloud-encryption-review/05-recovery-key-dialog.jpg)

这里要分清两件事：换密码只是换了一把包裹主密钥的钥匙（KEK 变了），保险库里的文件不会重新加密。官方文档写明，如果数据已经同步到会保留历史版本的服务上，旧的主密钥文件可能还能被恢复，所以弱口令没法靠“改个密码”补救成强口令；确实需要时，应当新建一个保险库把数据搬过去，并清理旧保险库的所有备份。

### 5. 团队场景：Cryptomator Hub 与社区自托管版

个人用的是桌面应用本身，团队共享则交给 Cryptomator Hub。它给保险库加上用户与组管理、零知识密钥管理、审计日志，成员用各自的账号解锁共享保险库，密钥不再来自本地主密钥文件，而是由 Hub 实例按人分发。

Hub 分几种形态：社区版开源免费、只能自托管、含 5 个席位；标准版 €12.00/席位/月（不含增值税），提供 30 天免费试用，托管在欧洲 ISO/IEC 27001 认证的数据中心；企业版 €10,000/年起（不含增值税，50 席位起），含紧急访问、培训与专属客户经理。对普通用户来说这部分可以忽略，但家里或小团队如果确实要共享加密文件夹，社区版是个不花钱的起点。

## 二、适合哪些使用场景？

- **把敏感文件放在网盘里但不放心服务商：** 证件、合同、财务表格放进加密保险库再同步，网盘账号泄露也只是一堆 `.c9r`。
- **手机拍完自动备份到云盘的照片：** 桌面端把照片整理进保险库，手机端用 App 或文件 App 里的 Cryptomator 位置查看。
- **用 iCloud、Google Drive、OneDrive 等现成云盘，不想换服务：** 只要云盘能把本地文件夹同步上去，就能配合使用，桌面版甚至不要求云盘有 API。
- **给家人共享一台旧电脑上的加密文件夹：** 每个保险库独立密码，给孩子、长辈各建一个，互不可见。
- **笔记本丢在咖啡馆、硬盘被顺手牵羊：** 云端的文件是密文，别人拿到同步目录也看不出内容。

- **小团队要共享一批敏感资料：** 用 Hub 社区版自托管，或者用标准版托管，按人分配权限并留审计记录。

## 三、优点与注意事项

**优点**

1. 开源且可持续：桌面端以 GPL-3.0 发布（另提供商业授权），截至 2026-12-15 仓库有 16,695 颗星、1,476 个 fork，仓库创建于 2014-02-02，约 87 位贡献者（含匿名）；当前稳定版 1.19.7 发布于 2026-11-18，2026-12-09 还在更新 1.20.0-beta3，主干在 12-14 仍有提交。
2. 加密在本机完成，不需要注册账号：官方 README 写明“无账号、不与任何在线服务共享数据”；密码只用于解锁，密码派生与密钥包裹都在本地完成。
3. 不绑定云盘：桌面版与任何能把本地目录同步上去的服务配合，Dropbox、Google Drive、OneDrive、Nextcloud、ownCloud、pCloud 都在官方支持列表的覆盖范围内。
4. 体验透明：解锁后就是一个普通磁盘，任意软件直接打开、保存，不需要先“导出解密”再“加密回传”。
5. 恢复机制清晰：恢复密钥、改密码、重置密码的边界在文档里写得很清楚，不会让用户误以为服务商留有后门。
6. 桌面端功能全部免费：官方下载页 FAQ 写明桌面端所有功能与加密特性完全免费，Supporter Certificate 只是解锁桌面端深色模式并支持开发，不是使用许可；截至 2026-12-31 的十二月促销中，iOS 应用、Android 应用与 Supporter Certificate 均为 14.99 欧元（原价 29.99 欧元），2027-01-01 起两款移动应用调整为 39.99 欧元，Supporter Certificate 不变，且均为一次买断、订阅只是移动端的可选方式。
7. 安全维护跟得紧：1.19.7 专门修复了 CVE-2026-114938（Java4Shell）相关攻击面；1.20.0-beta 系列又加入了 Windows 内置更新器、文件被其它设备改动时的保存提醒，以及面向 TLS 1.3 的后量子混合密钥交换。

**需要留意**

1. 不保护本机：官方安全目标页写明，本机若被能读取密码和已解锁文件内容的恶意软件感染，或其它程序在工作时自行生成备份副本，Cryptomator 不提供保护；它也不是备份方案，官方建议另建备份策略。
2. 部分元数据不加密：为兼容云同步，文件与文件夹的访问/修改/创建时间、文件与文件夹数量、文件大小不加密；它也不是隐写工具，`.c9r`、`vault.cryptomator`、`masterkey.cryptomator` 这些文件名本身就表明这里用了 Cryptomator。
3. 依赖系统驱动：Windows 的 EXE 安装包内置 WinFsp，另有不含依赖的 MSI；macOS 没有 FUSE 驱动时默认用 WebDAV，官方建议 Intel 机型装 macFUSE、Apple Silicon 装 FUSE-T（实验性，部分用户反馈偶发异常）；Linux 需要 `fuse3`。
4. Windows 上用 WebDAV 卷类型有明显限制：单文件上限 4 GB、路径超过 260 个字符的文件无法访问、显示的剩余空间不准确，官方因此推荐 WinFsp。
5. 系统门槛：官网下载页标注 Windows 10（1803 及以上）、macOS 11 及以上；Android 应用 3.1.0 要求 Android 8.0 及以上；iOS 在下载页标注 17.0 及以上，而文档安装页写的是 iOS 14.0 及以上，两处口径不一致，实际以下载页与 App Store 为准。
6. 移动端免费版只读：iOS 与 Android 免费下载后只能读取保险库，写入需要内购、买断或年订阅；各平台许可互不通用、没有捆绑包；Android 的 Google Play 免费增值版内购无法通过家庭库共享，F-Droid 版本不支持 Google Drive，主 F-Droid 仓库版本还不支持任何需要 API 密钥的云服务。
7. 忘记密码又丢了恢复密钥就无法找回：官方文档明确“我们无法以任何方式为您重置密码”。另外密码受键盘布局影响，切换输入法后特殊字符可能对不上，文档建议设完密码立刻锁上再解锁验证一次。
8. 1.20.0 目前还是测试版：内置更新器、保存失败提醒、FSKit 卷类型（仅 Apple Silicon + macOS 27 以上的 beta1）都还没进入稳定版，日常使用建议留在 1.19.7。

## 四、安装方式

### Windows

从官网下载页获取 `.exe` 安装包（已内置 WinFsp），或下载不含依赖的 `.msi`。要求 Windows 10 1803 及以上，当前版本 1.19.7。

### macOS

从官网下载页获取 `.dmg`，分 Apple Silicon（arm64）与 Intel（x64）两个包，要求 macOS 11 及以上。也可以用 Homebrew 安装：

```bash
brew install --cask cryptomator
```

官方建议同时装上 FUSE 驱动：Intel 机型用 macFUSE（需进入恢复模式放行内核扩展），Apple Silicon 用 FUSE-T。不装也能用，只是会退回 WebDAV 卷类型。

### Linux

官网提供 AppImage、Flatpak、PPA 与 AUR 四种方式。AppImage 下载后赋予执行权限即可运行：

```bash
chmod +x Cryptomator-1.19.7-x86_64.AppImage
./Cryptomator-1.19.7-x86_64.AppImage
```

Flatpak 与 Ubuntu PPA 分别用对应的包管理器安装：

```bash
flatpak install flathub org.cryptomator.Cryptomator
```

```bash
sudo add-apt-repository ppa:sebastian-stenzel/cryptomator
sudo apt install cryptomator
```

Arch 用户可从 AUR 安装 `cryptomator-bin` 或 `cryptomator`。Linux 下 FUSE 卷类型要求系统装有 `fuse3`。

### iOS 与 Android

iOS 在 App Store 搜索 Cryptomator 即可，免费下载、内购解锁写入权限，也有不含内购的完整版（未公开上架，仅通过官方链接获取，面向无法使用内购的机构）。Android 在 Google Play 有免费增值版与付费完整版两个应用，也可以在官网 APK Store、Cryptomator 自建 F-Droid 仓库、F-Droid 主仓库或 Accrescent 获取，非 Google Play 渠道的许可密钥在官网购买，可在自己所有 Android 设备上使用，并与最多 5 位家庭成员共享。官网 Android 页面标注当前 APK 版本 3.1.0，最低 Android 8.0。

### 从源码构建

桌面端用 Java 编写，README 要求 JDK 27，构建与本地运行命令为：

```bash
./mvnw clean install
./mvnw -Prun compile exec:exec
```

加 `dev` 配置（`-Prun,dev`）可以使用独立的配置、日志与挂载目录，不会干扰已安装的正式版。官方项目地址：[github.com/cryptomator/cryptomator](https://github.com/cryptomator/cryptomator)

## 五、综合评价

Cryptomator 解决的是一个很具体、也很普遍的问题：文件必须放进网盘才好用，但放进网盘就意味着把明文交出去。它的做法不是另起一套云存储，而是在你和现有网盘之间加一层只在本机运行的加解密——云盘继续负责同步和容量，密码和密钥留在自己手里。这种“不改变使用习惯、只改变信任边界”的思路，比自建 NAS 或整套加密方案现实得多。

产品成熟度也摆在那里：从 2014 年维护至今，桌面三端加移动双端，加密方案有公开文档逐层可查，安全事件有明确的修复版本，价格策略简单——桌面端全功能免费，移动端一次买断。官方对能力的边界同样写得清楚：不防本机恶意软件、不隐藏文件大小与时间戳、不是备份工具。知道它不做什么，反而更容易判断它适不适合自己。

如果你的工作或生活里有一批文件“必须放云盘，但不能被云盘看到”，Cryptomator 是目前少数把易用性和透明性都做到了位的选择；如果只是普通照片备份、并不介意服务商看到内容，系统自带的加密和两步验证其实已经够用。

**一句话评价：** 开源免费、跨平台的云盘加密层，密码和密钥留在本机，云端只收到密文，边界写得清楚、价格也足够简单。

---

*资料来源：*

- [Cryptomator 官方 GitHub 仓库](https://github.com/cryptomator/cryptomator)
- [Cryptomator 官方网站](https://cryptomator.org/)
- [Cryptomator 官方文档](https://docs.cryptomator.org/)
- [安全架构（Security Architecture）](https://docs.cryptomator.org/security/architecture/)
- [卷类型（Volume Types）](https://docs.cryptomator.org/desktop/volume-type/)
- [GitHub Releases](https://github.com/cryptomator/cryptomator/releases)
- [2026 年 12 月促销公告](https://cryptomator.org/blog/2026/12/01/december-sale-2026)
