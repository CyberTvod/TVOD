<p align="center"><img src="docs/images/icon.png" width="96" height="96" alt="TVOD 全能播放器图标"></p>

<h1 align="center">TVOD 全能播放器</h1>

<p align="center">轻量、免安装的 Windows 无边框视频播放器，支持本地视频、磁力链接边下边播与 RSS 订阅</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases/latest"><b>下载</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD_Plugins/releases"><b>插件</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD_OpenAPI"><b>开放 API</b></a> ·
  <a href="https://t.me/cybertvod"><b>Telegram 讨论组</b></a>
</p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases"><img src="https://img.shields.io/badge/%E7%89%88%E6%9C%AC-v0.1.1-3F7FF5" alt="版本 v0.1.1"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20x64-3F7FF5" alt="平台：Windows x64">
</p>

![TVOD 无边框播放器的播放界面，底部为悬浮播放控制条](docs/images/player.png)

TVOD 是一款面向 Windows 的**轻量视频播放器**。主程序采用 C 语言与原生 Win32 开发，界面完全自绘，播放内核为 [mpv](https://mpv.io/)（libmpv），BT 引擎为 [libtorrent](https://www.libtorrent.org/)。它既是**本地视频播放器**，也是支持边下边播的**磁力播放器**，并内置 RSS 订阅与 Internet Archive（互联网档案馆）检索。

**[下载 TVOD v0.1.1（Windows x64，约 44 MB）](https://github.com/CyberTvod/TVOD/releases/tag/v0.1.1)**

## 插件与开放 API

TVOD 通过来源插件扩展内容来源，每个来源对应 `plugins` 目录中的一个独立 DLL。插件负责链接识别、搜索与解析，界面、播放、下载管理与播放记录由主程序统一提供。

| 入口 | 内容 |
|---|---|
| **[插件下载：TVOD_Plugins](https://github.com/CyberTvod/TVOD_Plugins/releases)** | 来源插件的安装包与功能说明 |
| **[开放 API：TVOD_OpenAPI](https://github.com/CyberTvod/TVOD_OpenAPI)** | 插件接口定义、开发文档与示例工程 |
| **[Telegram 讨论组](https://t.me/cybertvod)** | 使用交流与插件开发讨论 |

- 将插件 DLL 放入 `plugins` 文件夹，重新启动 TVOD 后生效
- 插件可提供链接识别、搜索、下载、直播与弹幕，弹幕的显示区域、字号与不透明度可在播放时调整
- 插件接口为标准 C ABI，当前接口版本为 16，自版本 15 起保持向后兼容
- 下载包内置「档案馆」与「订阅」两个来源

## 开发初衷

播放器的职责是播放。TVOD 希望让这件事回归简洁：

- **启动即为播放器**：主界面仅保留画面，不设首页推荐，不设广告位，片库、搜索与设置不占用播放空间。
- **降低 BT 播放的使用门槛**：将公共 BitTorrent 网络的边下边播能力封装为可直接使用的播放体验，粘贴链接即可观看。
- **由用户决定内容与数据**：内容来源由用户选择和添加，无需注册账号，播放记录保存在本机。
- **保持轻量与开放**：以原生代码实现界面，以插件接口扩展来源，使主程序保持精简。

## 功能特性

### 无边框播放器

- 自绘标题栏与悬浮控制条，播放时自动隐藏，画面铺满窗口
- 窗口尺寸自由调整，界面等比缩放，支持全屏播放
- **桌面壁纸播放**：可将画面嵌入桌面壁纸层，桌面图标保持可用

### 本地视频播放

- 基于 libmpv，优先使用显卡硬件解码，不可用时自动切换为软件解码
- 自动加载同目录下名称相近的字幕文件，支持多字幕、多音轨切换
- 提供 0.5 至 2.0 倍速，支持同目录视频的上一个、下一个切换
- 自动保存播放进度，再次打开时从上次位置继续

### 磁力播放器与 BT 边下边播

- 支持磁力链接与 `.torrent` 种子文件，无需等待下载完成即可播放
- 多文件种子支持选集，仅下载所选文件；拖动进度后优先获取对应位置的数据
- 支持 BT 下载与断点续传，可设置上传限速、缓存位置与缓存上限

### RSS 订阅与搜索

- 支持 RSS、Atom 与 Torznab 订阅，可在应用内添加、修改和删除地址，最多 64 个
- 订阅条目中的种子、视频与音频可直接播放
- 内置 Internet Archive 检索，支持在线播放、选集与清晰度切换

### 隐私与播放记录

- 无需注册账号，播放记录仅保存在程序目录的 `data` 文件夹
- 最近播放支持逐条删除与一键清理，相应的封面与播放进度同时删除

### 便携绿色播放器

- 解压即可运行，无需安装，不需要管理员权限
- 设置、记录与默认缓存均保存在程序目录，便于迁移与移除

## 界面截图

| 主界面 | 最近播放 |
|---|---|
| ![TVOD 播放器主界面，支持拖入视频或粘贴链接](docs/images/home.png) | ![最近播放界面，以封面墙显示播放进度，支持一键清理](docs/images/recent.png) |
| **RSS 订阅** | **设置** |
| ![RSS 订阅结果界面，列出 Blender 开放电影种子](docs/images/rss.png) | ![设置界面，包含下载位置、上传限速与缓存上限](docs/images/settings.png) |

## 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 11 x64 |
| 显卡驱动 | 支持 Vulkan 的显卡驱动 |
| 磁盘空间 | 程序约 108 MB；BT 缓存另计，默认上限为 20 GB |
| 界面语言 | 简体中文 |

## 下载与安装

1. 前往 [Releases](https://github.com/CyberTvod/TVOD/releases) 页面，下载 `TVOD-v0.1.1-win-x64.zip`。
2. 将压缩包完整解压至具有写入权限的文件夹，例如 `D:\TVOD`。
3. 运行 `TVOD.exe`。

校验下载文件（PowerShell）：

```powershell
Get-FileHash .\TVOD-v0.1.1-win-x64.zip -Algorithm SHA256
```

将结果与 Release 说明中的 SHA-256 比对。如需移除 TVOD，删除程序文件夹即可；若曾将其设为默认播放器，请先在 Windows 设置中更换默认应用。

## 快速上手

| 目标 | 操作 |
|---|---|
| 播放本地视频 | 将文件拖入窗口，或按 `Ctrl+O` 选择文件 |
| 播放磁力链接 | 复制链接后按 `Ctrl+V`，或点击「粘贴链接」 |
| 播放种子文件 | 将 `.torrent` 文件拖入窗口 |
| 添加 RSS 订阅 | 「设置」→「订阅地址」→「管理」 |
| 搜索内容 | 打开「搜索」，勾选来源并输入关键词 |
| 嵌入桌面 | 点击标题栏中最小化按钮左侧的按钮 |

**快捷键**

| 按键 | 功能 |
|---|---|
| `空格` | 播放 / 暂停 |
| `←` / `→` | 后退 / 前进 10 秒 |
| `↑` / `↓`、滚轮 | 调节音量 |
| `M` | 静音 |
| `F`、`F11`、`Enter`、双击画面 | 切换全屏 |
| `Esc` | 退出全屏或返回 |

## 支持的格式

| 类型 | 格式 |
|---|---|
| 视频 | MKV、MP4、AVI、MOV、TS、M2TS、FLV、WebM、WMV、M4V、MPG、MPEG、RMVB、RM、3GP、VOB |
| 字幕 | SRT、ASS、SSA、VTT，以及视频内嵌字幕 |
| 链接 | HTTP / HTTPS 媒体地址、磁力链接、`.torrent` 种子文件 |
| 订阅 | RSS、Atom、Torznab |

## 常见问题

**无痕播放器：如何管理和清除播放记录？**
TVOD 无需注册账号，最近播放仅保存在本机，用于续播，可逐条删除或一键清理，封面与播放进度同时删除。BT 缓存可在设置中单独清空。退出程序后删除 `data` 与 `cache` 文件夹，即可清除其余本机数据；已下载的视频保留在下载位置。

**如何设置 BT 上传？**
在「设置」→「分享与缓存」中调整。「边看边分享」默认开启，上传限速为 500 KB/s，可选择其他限速或关闭；关闭后上传限制为 1 KB/s。关闭视频后，做种随即停止。

**能否将 TVOD 设为 Windows 默认播放器？**
可以。在「设置」→「默认播放器」中登记支持的格式，然后在 Windows 默认应用设置中确认。

**提示无法播放或缺少组件时如何处理？**
请确认压缩包已完整解压，`libmpv-2.dll` 与 `TVOD.exe` 位于同一文件夹，并安装显卡厂商提供的最新驱动。

## 反馈与建议

欢迎通过 [Issues](https://github.com/CyberTvod/TVOD/issues) 提交问题报告、功能建议与使用反馈。附上系统版本、显卡型号与复现步骤，有助于更快定位问题。

使用交流与讨论：[Telegram 讨论组](https://t.me/cybertvod)

## 第三方组件与许可证

| 组件 | 版本 | 用途 | 许可证 |
|---|---|---|---|
| [mpv / libmpv](https://github.com/mpv-player/mpv/commit/af4a2cd74959d5f734f3d772dae7362c661cf740) | v0.42.0-303-gaf4a2cd74 | 播放内核 | [LGPL-2.1-or-later](licenses/mpv-LGPL-2.1.txt) |
| [FFmpeg](https://ffmpeg.org/) | 静态链接于 libmpv | 解复用与解码 | [LGPL-3.0](licenses/FFmpeg-LGPL-3.0.txt)（[附 GPL-3.0 文本](licenses/FFmpeg-GPL-3.0.txt)） |
| [libtorrent](https://github.com/arvidn/libtorrent) | 2.0.16（含两处针对边下边播的修改） | BT 引擎 | [BSD-3-Clause](licenses/libtorrent-LICENSE.txt) |
| [OpenSSL](https://github.com/openssl/openssl) | 3.5.10 | BT 的 HTTPS 连接 | [Apache-2.0](licenses/OpenSSL-Apache-2.0.txt) |
| [Boost](https://github.com/boostorg/boost) | 1.93.0 | libtorrent 依赖 | [BSL-1.0](licenses/Boost-BSL-1.0.txt) |

`libmpv-2.dll` 采用 [mpv-winbuild](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-21-af4a2cd749) 提供的 LGPL 构建，未作修改，以动态链接方式加载，可替换为接口兼容的其他版本。该文件还静态链接了其他第三方库，其清单与构建脚本见 [mpv-winbuild-cmake](https://github.com/zhongfly/mpv-winbuild-cmake)。

本仓库用于发布 TVOD 的安装包与说明文档，不包含主程序源代码。上述许可证仅适用于对应的第三方组件。
