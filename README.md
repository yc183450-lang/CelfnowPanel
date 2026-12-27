<div align="center">
  <img src="docs/images/icon-hollow.png" width="104" alt="Celfnow Panel">
  <h1>Celfnow Panel | 橙风面板</h1>
  <p>Minecraft 基岩版服务器桌面管理面板 · Windows / Linux</p>
</div>

> [!IMPORTANT]
> **1.8.2 是最后一个免费版本。2.0.0 起将收费，请前往 [minedream.top](https://minedream.top) 下载。**
>
> 当前免费版：[1.8.2 Release](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases/tag/beta_1.8.2)（Windows / Linux 单文件）

## 简介

Celfnow Panel 是给 Minecraft 基岩版服务器（BDS）用的桌面管理工具：开服、管理、备份、装插件都可以在同一个窗口里完成，不依赖浏览器。

## 支持范围

| 版本 | 状态 |
| --- | --- |
| Minecraft 基岩版 | ✅ 已支持（Windows / Linux x64） |
| Minecraft Java 版 | 🚧 即将支持 |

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

- **支持 Java 版服务器吗？** 目前只支持基岩版，Java 版已在计划中。
- **支持哪些操作系统？** Windows 与 Linux x64。
- **为什么要从面板里启动服务器？** 「在线排行」「入服欢迎」需要读取控制台日志，只有通过面板启动的服务器，面板才读得到。

## 文档

- [更新报告 v1.8.2](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新报告-v1.8.2.md)
- [更新说明 v1.8.2](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/更新说明-v1.8.2.md)
- [文档索引](https://github.com/yc183450-lang/CelfnowPanel-Beta/blob/main/docs/README-文档索引.md)

## 已知问题与反馈

目前仅支持基岩版，Java 版即将支持。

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

<sub>English: Celfnow Panel is a desktop manager for Minecraft Bedrock servers on Windows and Linux. v1.8.2 is the last free release; v2.0.0 will be paid. Download at [minedream.top](https://minedream.top).</sub>
