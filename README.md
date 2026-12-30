<div align="center">
  <img src="docs/images/icon-hollow.png" width="104" alt="Celfnow Panel">
  <h1>Celfnow Panel | 橙风面板</h1>
  <p>Minecraft 基岩版服务器桌面管理面板 · Windows / Linux</p>
</div>

<p align="center"><a href="#english">English</a></p>

> [!IMPORTANT]
> **Java 版适配开发已完成，将在橙风面板 2 推出。**
> **Java Edition adaptation is complete and will be released with Celfnow Panel 2.**
>
> **1.8.2 是最后一个免费版本。2.0.0 起将收费，请前往 [minedream.top](https://minedream.top) 下载。**
>
> 当前免费版：[1.8.2 Release](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases/tag/beta_1.8.2)（Windows / Linux 单文件）

## 简介

Celfnow Panel 是给 Minecraft 基岩版服务器（BDS）用的桌面管理工具：开服、管理、备份、装插件都可以在同一个窗口里完成，不依赖浏览器。

## 支持范围

| 版本 | 状态 |
| --- | --- |
| Minecraft 基岩版 | ✅ 已支持（Windows / Linux x64） |
| Minecraft Java 版 | ✅ 适配开发已完成，将在橙风面板 2 推出 |

## 主要功能

- **快捷开服**：引导式搭建服务器，支持原版与 LeviLamina
- **多服务器管理**：运行状态、在线人数、运行时长、控制台与快捷命令
- **玩家与社区**：白名单、管理员、在线统计、入服欢迎、流量统计
- **备份**：完整 / 增量备份、热备 / 冷备、回档
- **地图**：只读存档俯视图，支持完整 / 选区 / 出生点 / 矩形范围
- **存储库**：插件、资源包、行为包集中管理与安装
- **文件管理、服务端设置、日志合并、内网穿透**（OpenFrp / 樱花 / 自建 frps）
- **界面**：深色 / 浅色主题

## 下载与使用

1. 前往 [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases) 下载对应平台的最新免费版。
   Windows 版双击即可启动；Linux 版见下方「Linux 版安装」。
2. 首次启动，点「添加服务器」，选择服务端所在的文件夹（Windows 为 `bedrock_server.exe`，Linux 为 `bedrock_server`）。
3. 想使用「在线排行」「入服欢迎」，请**通过面板启动服务器**——这些功能需要读取控制台日志。

> [!NOTE]
> Windows 版暂未做代码签名，可能触发「已保护你的电脑」提示。确认文件来自本仓库后，点「更多信息 → 仍要运行」即可。

> [!IMPORTANT]
> **本仓库与 Release 只发布可执行文件和文档，不提供、也不会上传源代码或源码包。** 源码仅保存在开发者本地。

### Linux 版安装

Linux 版是**单文件可执行程序**：不用安装、不需要 root，也不依赖系统里的 Python / Qt / Node。

1. 下载 `CelfnowPanel1.8.2Linux.celfnowpanel`。
2. 加执行权限：`chmod +x CelfnowPanel1.8.2Linux.celfnowpanel`
3. 终端运行：`./CelfnowPanel1.8.2Linux.celfnowpanel`
4. 首次启动会让你选「默认存储区」（默认 `~/CelfnowPanel`），确认后自动生成 `servers`、`downloads`、`library`、`backups`、`logs` 五个目录。

| 项目 | 要求 |
| --- | --- |
| 架构 | x86-64（amd64） |
| 系统 | 带图形桌面的 Linux（GNOME / KDE / XFCE 等） |
| glibc | ≥ 2.38（Ubuntu 26.04.1 上构建并验证；旧发行版未验证） |
| 权限 | 普通用户即可，**不要用 `sudo` 运行** |

> 面板是桌面程序，纯命令行环境启动不了。`.celfnowpanel` 扩展名在文件管理器里可能无法直接双击，建议用终端启动。

## 常见问题

- **支持 Java 版服务器吗？** Java 版适配开发已完成，将在橙风面板 2 推出；当前 1.8.2 版本仍只支持基岩版。
- **支持哪些操作系统？** Windows 与 Linux x64。
- **为什么要从面板里启动服务器？** 「在线排行」「入服欢迎」需要读取控制台日志，只有通过面板启动的服务器，面板才读得到。

## 文档

- [更新报告 v1.8.2](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新报告-v1.8.2.md)
- [更新说明 v1.8.2](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新说明-v1.8.2.md)
- [文档索引](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/README-文档索引.md)

## 已知问题与反馈

当前 1.8.2 版本仅支持基岩版；Java 版适配开发已完成，将在橙风面板 2 推出。

遇到 bug 或有新功能建议，欢迎到 [Issues](https://github.com/yc183450-lang/CelfnowPanel-Beta/issues) 提交。
报 bug 请尽量附上：面板版本（「关于」页可看）、服务端版本、复现步骤、截图或控制台报错。

## 关于我们

橙风面板由淮南小橘（橙黄菌 Chemu）带领的 Dreamland Studio 开发。

## 开源与许可

本软件为**闭源专有软件**，不是开源软件。完整条款见 [LICENSE](LICENSE)（最终用户许可协议）。

- **可以**：安装在自己的设备上，管理自己的 Minecraft 服务器
- **不可以**：再分发、转售、反向工程、修改后分发
- **例外**：软件内的 Qt / PySide6 组件仍按 LGPL v3 授权，其相关权利不受本协议限制
- 需要商业授权或二次分发许可，请通过下方联系方式联系我们

## 联系我们

| 渠道 | 信息 |
| --- | --- |
| Bilibili | [UID 3546394214271773](https://space.bilibili.com/3546394214271773) |
| 官方 QQ 交流群 | 1129932511（目前唯一的官方群，技术支持请进群） |

---

## English

<a href="#简介">简体中文</a>

Celfnow Panel is a desktop management tool for Minecraft Bedrock Dedicated Servers (BDS): start, manage, back up, and install plugins from one window — no browser required.

> [!IMPORTANT]
> **Java Edition adaptation is complete and will be released with Celfnow Panel 2.**
>
> **1.8.2 is the last free version. Celfnow Panel 2 (v2.0.0) will be paid — see [minedream.top](https://minedream.top).**
>
> Current free version: [1.8.2 Release](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases/tag/beta_1.8.2) (Windows / Linux single-file builds).

### Supported Editions

| Edition | Status |
| --- | --- |
| Minecraft Bedrock | ✅ Supported (Windows / Linux x64) |
| Minecraft Java | ✅ Adaptation complete — coming in Celfnow Panel 2 |

### Highlights

- **Quick Start**: guided server setup with Vanilla and LeviLamina support
- **Multi-server management**: status, player count, uptime, console, and quick commands
- **Players & community**: allowlist, operators, online stats, join welcome messages, traffic stats
- **Backups**: full / incremental backups, hot / cold backups, rollback
- **Map**: read-only top-down view of a world backup with Full / Selection / Spawn / Rectangle ranges
- **Library**: manage plugins, resource packs, behavior packs, and add-ons in one place
- **File manager, server settings, log merge, and tunneling** (OpenFrp / Sakura / self-hosted frps)
- **Interface**: dark and light themes

### Download & Usage

1. Go to [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases) and download the latest free version for your platform. Run the Windows build directly; for Linux see "Linux Installation" below.
2. On first launch, click "Add Server" and choose your server folder (`bedrock_server.exe` on Windows, `bedrock_server` on Linux).
3. To use "Player Ranking" and "Welcome Messages", **start the server from the panel** — these features need the console log.

> [!NOTE]
> Windows builds are not code-signed. If Windows shows "Windows protected your PC", confirm the file came from this repository and choose "More info → Run anyway".

> [!IMPORTANT]
> **This repository and its Releases only publish executables and documentation. We do not provide or upload source code or source archives.** The source code stays on the developer's local machine.

#### Linux Installation

The Linux build is a **single-file executable**: no installer, no root, and no system Python / Qt / Node required.

1. Download `CelfnowPanel1.8.2Linux.celfnowpanel`.
2. Make it executable: `chmod +x CelfnowPanel1.8.2Linux.celfnowpanel`
3. Run it in a terminal: `./CelfnowPanel1.8.2Linux.celfnowpanel`
4. On first launch, choose a default storage folder (default `~/CelfnowPanel`). The panel then creates `servers`, `downloads`, `library`, `backups`, and `logs` inside it.

| Requirement | Details |
| --- | --- |
| Architecture | x86-64 (amd64) |
| Desktop | A Linux desktop session (GNOME / KDE / XFCE, …) |
| glibc | ≥ 2.38 (built and verified on Ubuntu 26.04.1; older distributions untested) |
| Privileges | A normal user account — **do not run with `sudo`** |

> The panel is a desktop application and cannot start in a headless environment. Double-clicking `.celfnowpanel` files may not work in some file managers; launch it from a terminal.

### FAQ

- **Does it support Java Edition servers?** Java Edition adaptation is complete and will be released with Celfnow Panel 2. Version 1.8.2 currently supports Bedrock Edition only.
- **Which operating systems are supported?** Windows and Linux x64.
- **Why do I need to start the server from the panel?** "Player Ranking" and "Welcome Messages" need the console log, which the panel can only read when it started the server.

### Documentation

- [v1.8.2 Release Notes](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新报告-v1.8.2.md)
- [v1.8.2 Changelog](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新说明-v1.8.2.md)
- [Documentation Index](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/README-文档索引.md)

### Known Issues & Feedback

Version 1.8.2 supports Bedrock Edition only. Java Edition adaptation is complete and will be released with Celfnow Panel 2.

Found a bug or have a feature idea? Please open an [Issue](https://github.com/yc183450-lang/CelfnowPanel-Beta/issues).
For bug reports, include the panel version (shown on the About page), server version, steps to reproduce, screenshots or console errors.

### About Us

Celfnow Panel is developed by Dreamland Studio, led by Chemu (淮南小橘).

### Licensing

Celfnow Panel is **closed-source proprietary software**, not open-source software. See [LICENSE](LICENSE) for the full terms (End User License Agreement).

- **You may**: install it on your own devices and manage your own Minecraft servers
- **You may not**: redistribute, resell, reverse-engineer, or distribute modified versions
- **Exception**: Qt / PySide6 components in the software remain licensed under LGPL v3; their rights are not restricted by this agreement
- For commercial licensing or redistribution permission, contact us through the channels below

### Contact

| Channel | Details |
| --- | --- |
| Bilibili | [UID 3546394214271773](https://space.bilibili.com/3546394214271773) |
| Official QQ group | 1129932511 (the only official group; please join for technical support) |
