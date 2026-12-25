---
title: "Vaultwarden：自己架一个 Bitwarden 密码服务器，官方客户端全都能连"
description: "Vaultwarden 是用 Rust 写的 Bitwarden 兼容服务端：手机、电脑、浏览器扩展都能连到自己的密码库。本文梳理它的核心功能、适用场景、部署方式与备份要点，附本地 1.38.0 实例的真实界面截图。"
pubDate: 2026-12-25T08:55:13+08:00
tags: [开源软件, 自托管, 工具, 效率工具]
---

![Vaultwarden 网页保险库主界面：登录与安全笔记按文件夹归类，左侧是搜索与分类筛选](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/01-hero.jpg)

密码越攒越多：浏览器里存了一批，手机备忘录里记了几个，还有几个老网站一直在用同一套旧密码。把密码交给云服务当然省事，但不少人更愿意把这份「总钥匙」留在自己手里——家里的 NAS、小主机或者一台 VPS 常年开着，正好可以跑一个只属于自己家的密码库。

**Vaultwarden** 是一个用 Rust 写的 Bitwarden 兼容服务端（早期叫 bitwarden_rs）。它不自建客户端，而是实现 Bitwarden 客户端所需的 API，让官方 iOS / Android / 桌面 / 浏览器扩展直接连到你的服务器；网页保险库和管理后台随容器镜像一起提供。项目以 AGPL-3.0 开源，GitHub 上已有 73,246 Star、3,687 Fork，最新版本 1.38.0 于 2026-12-20 发布，官方定位是个人、家庭和小型组织。

> 本文依据 Vaultwarden 官方 GitHub 仓库（README、.env.template、src/config.rs）、官方 Wiki（功能列表、管理后台、Docker Compose、HTTPS、备份、加固、审计等条目）与 1.38.0 发布说明整理。文中的界面截图来自本文在本地 Docker 中搭建的 Vaultwarden 1.38.0 实例（示例数据）；创建账户、添加条目、密码生成器与管理后台经过实际操作，移动推送、单点登录、组织权限等未逐项实测，以官方文档为准。

## 一、核心功能

### 1. 一个服务端，接住所有官方 Bitwarden 客户端

Vaultwarden 实现的是 Bitwarden 客户端 API。官方仓库列出的支持项覆盖个人保险库、组织、文件夹、收藏夹、附件、网站图标、Send、紧急访问，以及验证码 App（TOTP）、邮件、YubiKey、FIDO2 WebAuthn、Duo 等多重登录方式；客户端侧不用换 App，只要登录时把服务器地址改成自己的域名。

网页保险库是随镜像打包的修改版 Bitwarden Web Vault，1.38.0 附带的是 2026.11.5；管理后台在 `/admin`。1.38.0 新增了几项能力：新的 V2 账户加密（新账户默认使用）、用通行密钥登录（目前支持网页保险库与 Chrome、Edge、Opera 扩展），以及开启组织数据归属策略后为每位成员生成的个人合集「My Items」。

同步方面，网页端、桌面端和浏览器扩展走 WebSocket 实时通知——官方文档写明该功能自 1.29.0 起默认开启，可设 `ENABLE_WEBSOCKET=false` 关闭；手机 App 则走 Bitwarden 云端推送（FCM / APNs），需要开启 `PUSH_ENABLED` 并填入在 Bitwarden 官网申请的安装 ID 与 Key，而且只对应用商店安装的官方 App 有效。

![Vaultwarden 与官方客户端、数据目录的关系：客户端负责加解密，服务端提供兼容 API 并保存数据](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/07-architecture.jpg)

### 2. 保险库本身：登录、卡片、身份、安全笔记、SSH 密钥

分类栏列出了能存的东西：登录、支付卡、身份、安全笔记、SSH 密钥。条目可以放进文件夹（新建文件夹时，在父文件夹名后加「/」即可嵌套），常用条目可加星标进收藏夹，删除先进回收站——`TRASH_AUTO_DELETE_DAYS` 默认不设，也就是不自动清理。每条记录除了用户名、密码、网站，还能写备注、上传附件、开启「主密码二次验证」、添加自定义字段。

内置的密码生成器支持「密码 / 密码短语 / 用户名」三种模式：密码长度可在 5 到 128 之间调，A-Z、a-z、0-9 和特殊字符各自可勾选，还能限制数字与特殊字符的最少个数、避免易混淆的字符。每个账户也可以开启两步登录，内置 TOTP 验证码；管理后台的通用设置里还留有 HaveIBeenPwned（HIBP）API Key 的配置项。

![条目详情弹窗：所属文件夹、用户名、默认隐藏的密码、匹配用的网站和备注](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/03-item.jpg)

![密码生成器：长度、字符集和易混淆字符都可以单独设置](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/04-generator.jpg)

### 3. 家庭与小组共用：组织、收藏、紧急访问与 Send

一个人的密码库解决的是「记住」，一家人的密码库解决的是「共享又不失控」。Vaultwarden 支持 Bitwarden 的组织（Organization）、集合（Collections）、共享文件夹与密码共享，成员角色、分组（需开启对应环境变量）、事件日志（需开启）、管理员重置密码、目录同步与策略也在支持范围内。1.38.0 的实验性自定义角色（`EXPERIMENTAL_CUSTOM_ROLES=true`）还能把「管理成员、管理组、管理策略」等权限拆出来单独授予。

给家人用的另一个常被低估的功能是紧急访问（Emergency Access）：指定的人可以在你失联或忘记主密码时申请接管保险库。网页端的 Send 用来把一段文本或一个文件安全地发给别人，1.38.0 起可限定「只有指定邮箱的人能看」，前提是配置好 SMTP。基于 OpenID Connect 的单点登录同样写在官方文档里，只是项目自己也说明，SSO、目录同步这类主要面向大型组织的功能不是开发重点。

### 4. 管理后台 /admin：用户、配置与诊断

设置 `ADMIN_TOKEN` 之后，`/admin` 就能使用。后台分为 Settings、Users、Organizations、Diagnostics 四块：Users 页列出已注册用户的创建时间、最近活跃、条目数、附件数和所属组织，可以对单个用户执行「取消会话授权、禁用、删除」，也能在关闭公开注册后主动邀请新用户；Diagnostics 页把版本（服务端、网页保险库、数据库）、系统架构、反向代理识别、Internet 连通性、WebSocket 是否开启等一次性列出来。

需要注意配置的优先级：管理后台保存的 `config.json` 会覆盖环境变量，官方 Wiki 明确不建议用 `config.json` 做日常配置，推荐用环境变量或 `ENV_FILE`；后台里标记为只读的选项必须改环境变量并重建容器。管理令牌建议用镜像自带的 `vaultwarden hash` 生成 argon2id PHC 串，而不是明文；登录后的后台会话默认 20 分钟（`ADMIN_SESSION_LIFETIME`）。

![管理后台的 Registered Users 页：已注册用户、条目数、邀请入口都在同一屏](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/05-admin-users.jpg)

![管理后台的 General settings：域名、Send、HIBP Key、存储限额、回收站自动删除天数等](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/06-admin-general.jpg)

## 二、适合哪些使用场景？

- **一家人共用一个密码库**：把自己的、伴侣的、父母的关键账号收进来，用文件夹或组织分开管理；需要时把某一条共享给家人，而不是把密码写在纸条上。
- **多设备同步，换手机不丢**：手机、平板、公司电脑、家里电脑和浏览器扩展连同一个地址，桌面端与扩展靠 WebSocket、手机靠推送，改动很快同步过去。
- **数据想放在自己手里**：保险库数据库和附件就在宿主机的 `data` 目录里，备份、迁移、加密保存都由自己决定。
- **家里有 NAS 或小主机**：官方 Wiki 的兼容性记录里有群晖 DSM、QNAP QTS、Unraid 等设备型号；跑一个容器，就能把 NAS 变成家庭密码中心。
- **临时给同事或客户发敏感信息**：用 Send 生成带有效期、可设查看次数的一次性链接，1.38.0 还能限定指定邮箱（需 SMTP）。
- **小型工作室或团队**：几个人到几十人的小团队，用组织 + 集合 + 角色就能完成共享和审计，不必上企业级方案。

如果只是想在浏览器里勾选「记住密码」，系统自带的密码管理器就够用；Vaultwarden 适合的是「想自己掌握这份密码数据、又希望继续用成熟客户端」的人。

## 三、优点与注意事项

**优点**

- **官方客户端直接连**：手机、桌面、浏览器扩展、网页保险库都是现成的 Bitwarden 客户端，不需要学新 App，换服务器只是登录时填个地址。
- **覆盖功能全**：从个人保险库、文件夹、附件、Send、TOTP、紧急访问，到组织、集合、权限、事件日志、SSO，官方仓库 README 和 Wiki 都逐项列出了支持情况。
- **部署轻**：一个多架构容器镜像同时支持 SQLite、MySQL 和 PostgreSQL，官方推荐 SQLite；数据集中在一个 `data` 目录，备份时带上数据库和附件就行。
- **更新活跃**：2018 年创建至今发布了 90 个版本，仓库有 240 位贡献者（含匿名提交者）；最近三个月发布了 1.37.4、1.37.5、1.38.0 三个带安全修复的版本，1.38.0 还跟上了 Bitwarden 新的 V2 加密与通行密钥登录。
- **有第三方审计**：德国联邦信息安全办公室（BSI）在 CAOS 项目中对 v1.30.3 做过代码审计并公开报告；2024 年 10 月的另一次第三方渗透测试发现的问题已按负责任披露流程交给项目方处理，Wiki 的 Audits 页有完整记录。

**注意事项**

- **必须用 HTTPS**：网页保险库依赖浏览器的 Web Crypto，官方文档明确要求 HTTPS 和反向代理（如 Caddy）；内置的 Rocket TLS 不推荐用于生产环境。
- **它不是 Bitwarden 官方产品**：README 在醒目位置提醒，用 Vaultwarden 遇到问题请回报给 Vaultwarden 社区，不要走 Bitwarden 官方支持渠道。
- **版本要跟着客户端更新**：Bitwarden 客户端会自动升级，客户端 2026.12.0+ 需要 Vaultwarden 1.38.0；而 1.38.0 新建或升级到 V2 加密的账户，无法再用 2026.10.1 之前的旧客户端访问。
- **默认允许公开注册**：`src/config.rs` 中 `SIGNUPS_ALLOWED` 默认为 true，官方加固指南建议建好第一个账户后关闭（`SIGNUPS_ALLOWED=false`），或用 `SIGNUPS_DOMAINS_WHITELIST` 限定邮箱域名。
- **移动推送走 Bitwarden 云端**：需要 `PUSH_ENABLED` 和 Bitwarden 官方申请的 ID / Key，且 F-Droid 等第三方商店安装的 App 不带 Firebase Messaging，收不到推送。
- **主密码忘记无法找回**：注册页就写着「主密码忘记后，将无法恢复」；可以提前配置紧急访问和两步登录，并保留恢复代码。
- **备份要自己做**：官方明确不承担数据丢失责任，建议定期用内置的 `vaultwarden backup` 导出数据库，并把 `data` 目录（含附件）另存一份到异地。
- **管理后台默认英文界面**：需要另行翻译或直接看英文；`ADMIN_TOKEN` 用明文时后台会给出橙色警告，建议改用 argon2 PHC 串。
- **许可与定位**：AGPL-3.0；项目主要服务个人、家庭和小型组织，大型组织专属的功能并非优先项。

## 四、安装方式

Vaultwarden 推荐的安装方式只有一种：官方容器镜像，发布在 ghcr.io、Docker Hub 和 quay.io 三个仓库；标签有 `latest`（最新稳定版）、`testing`（跟踪主分支提交）、具体版本号 `x.y.z`，以及对应的 alpine 变体。官方不单独提供独立程序下载，需要单文件时可以从 Alpine 镜像里提取；社区也有第三方软件包，但可能滞后于官方版本。

### 首次配置清单

![创建账户时设置主密码：强度条、主密码提示与已知数据泄露检查](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/02-signup.jpg)

1. 浏览器打开 `https://你的域名`，创建账户并设好主密码（注册页提示至少 12 个字符，带强度条），按需勾选「检查已知的数据泄露是否包含此密码」。
2. 创建完账户后把 `SIGNUPS_ALLOWED` 改成 `false`，重建容器。
3. 需要给家人开账号时，在 `/admin` 的 Users 页邀请，或放进组织。
4. 在手机 App、桌面应用、浏览器扩展里把服务器地址设为自己的域名并登录。
5. 配一个每日备份任务：`docker exec -it vaultwarden /vaultwarden backup`，再把 `data` 目录同步到另一块盘或云端。

![从 docker run 到全家都能用：起服务、补 HTTPS、建账户、各端登录并备份](/GitBoy/images/vaultwarden-selfhosted-password-manager-review/08-rollout.jpg)

### Docker 命令行

官方 README 给出的命令如下，把宿主机目录挂到容器的 `/data`，按需设置 `DOMAIN`：

```bash
docker pull vaultwarden/server:latest
docker run --detach --name vaultwarden \
  --env DOMAIN="https://vw.domain.tld" \
  --volume /vw-data/:/data/ \
  --restart unless-stopped \
  --publish 127.0.0.1:8000:80 \
  vaultwarden/server:latest
```

容器默认监听 80 端口，只把宿主机的 8000 暴露在回环地址上，HTTPS 交给前面的反向代理。想关掉公开注册，加 `-e SIGNUPS_ALLOWED=false`；想开管理后台，加 `-e ADMIN_TOKEN=...`，令牌可用下面的命令生成 argon2id PHC 串：

```bash
docker run --rm -it vaultwarden/server /vaultwarden hash
```

### Docker Compose

官方 README 自带的最小 Compose 文件，结构简单，适合后面再叠一层 Caddy 或 nginx：

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://vw.domain.tld"
    volumes:
      - ./vw-data/:/data/
    ports:
      - 127.0.0.1:8000:80
```

要让 Caddy 自动申请证书，官方 Wiki 的 Using Docker Compose 页给了完整模板（vaultwarden 不暴露端口，Caddy 负责 80/443 并反向代理到 `vaultwarden:80`）；Proxy examples 页还有 nginx、Apache、Traefik 等示例。用反向代理时注意把 WebSocket 的 `Upgrade` / `Connection` 头透传，否则桌面端与扩展的实时同步会失效。

### 其他安装途径

如果不想用容器，官方 Wiki 的 Pre-built binaries 页说明了如何从 Alpine 镜像中提取静态编译的 `vaultwarden` 与 `web-vault`；也可以参考 Building binary 页从源码编译，或使用社区维护的第三方软件包（配置方式可能与官方文档有出入，以对应打包方的文档为准）。

官方仓库地址：[github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden)

## 五、综合评价

Vaultwarden 做的事情可以用一句话说清：把 Bitwarden 的服务端重写成一个轻量的 Rust 服务，让官方客户端那套已经成熟的体验原封不动地跑在自己的硬件上。它没有另起炉灶做新客户端，所以手机、电脑、浏览器扩展的学习成本几乎为零；它也没有把功能做残，个人、家庭乃至小团队需要的组织、共享、两步登录、紧急访问、Send 都有人维护。

更实际的价值在于「可控」：数据库、附件和配置都在一个目录里，一条内置命令就能导出 SQLite 备份，配合一台常开的 NAS 或小主机，就能让全家人的密码有一个不依赖订阅的落脚点。代价同样清楚——你得自己搞定 HTTPS、自己关注版本更新、自己做好备份。对愿意折腾一次、换来长期省心的人来说，这笔账是划算的。

**一句话评价：** 用官方客户端、存自己的数据，Vaultwarden 是自建密码库最省事的一条路——把 HTTPS 和备份安排好，它可以稳稳当当地陪你和家人用很多年。

---

*资料来源：*

- [Vaultwarden 官方 GitHub 仓库](https://github.com/dani-garcia/vaultwarden)
- [Vaultwarden 官方 Wiki（功能、部署、备份与审计文档）](https://github.com/dani-garcia/vaultwarden/wiki)
- [Vaultwarden 1.38.0 发布说明](https://github.com/dani-garcia/vaultwarden/releases/tag/1.38.0)
- [Vaultwarden 备份指南（Backing up your vault）](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault)
- [Vaultwarden 审计记录（Audits）](https://github.com/dani-garcia/vaultwarden/wiki/Audits)
- [AGPL-3.0 许可文件（LICENSE.txt）](https://github.com/dani-garcia/vaultwarden/blob/main/LICENSE.txt)
