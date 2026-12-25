<p align="center"><img src="docs/images/icon.png" width="96" height="96" alt="TVOD 全能播放器图标"></p>

<h1 align="center">TVOD 全能播放器</h1>

<p align="center"><b>免费影视播放器与 IPTV 电视直播软件</b><br>电影、电视剧、短剧、番剧、直播一个软件看完，支持 Windows 电脑、Android 手机、Android TV 智能电视与电视盒子</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases/latest"><b>Windows 版下载</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-arm64-v8a.apk"><b>Android 手机版下载</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-armeabi-v7a.apk"><b>电视版下载</b></a> ·
  <a href="https://t.me/cybertvod"><b>Telegram 讨论组</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20x64-3F7FF5" alt="平台：Windows x64">
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android-3F7FF5" alt="平台：Android">
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%20TV-3F7FF5" alt="平台：Android TV">
</p>

![TVOD 影视播放器主界面：按分类浏览电影、动画与电视剧](docs/images/home.png)

TVOD 是一款**免费、无广告的影视播放器**。按分类浏览电影、电视剧、短剧、动漫和综艺，也能看电视直播、播放本地视频和磁力链接。无需注册账号，电脑、手机、电视三端可用。

## 能看什么

| 内容 | 说明 |
|---|---|
| **电影、电视剧、综艺、动漫** | 按分类浏览，支持选集、清晰度切换、弹幕与多源搜索 |
| **短剧** | 分段选集；手机竖屏播放时上下滑切换分集 |
| **电视直播（IPTV）** | 电视版安装后即可观看央视、卫视等频道，也可填写自己的 M3U / M3U8 频道列表 |
| **网络直播** | 按分区浏览直播间，显示实时弹幕 |
| **磁力链接与 BT 种子** | 边下边播，无需等待下载完成 |
| **本地视频** | MKV、MP4、AVI、TS、RMVB 等常见格式，支持外挂与内嵌字幕 |
| **RSS 订阅** | 支持 RSS、Atom 与 Torznab，条目可直接播放 |

## 下载

| 设备 | 文件 | 系统要求 |
|---|---|---|
| Windows 电脑 | [最新版本](https://github.com/CyberTvod/TVOD/releases/latest)中的 `win-x64.zip` | Windows 10 / 11 x64，解压即用，无需安装 |
| Android 手机、平板 | [`TVOD-arm64-v8a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-arm64-v8a.apk) | Android 8.0 或更高版本 |
| 智能电视、电视盒子（32 位系统） | [`TVOD-TV-armeabi-v7a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-armeabi-v7a.apk) | Android 5.0 或更高版本，支持老电视 |
| 智能电视、电视盒子（64 位系统） | [`TVOD-TV-arm64-v8a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-arm64-v8a.apk) | Android 8.0 或更高版本 |

不确定电视是 32 位还是 64 位时，请下载 `TVOD-TV-armeabi-v7a.apk`。三个版本都可以在程序内更新。

## 电视版：IPTV 电视直播与影视

![TVOD 电视版的 IPTV 频道列表，包含分组、台标、正在播放的节目与节目单](docs/images/tv-live.png)

- **安装即看**：内置频道列表，自动更新；也支持自定义 M3U、M3U8、TXT 频道列表与 XMLTV（EPG）节目单
- **自动换线路**：同一频道有多条线路时优先选择清晰、快速的一条，播放中断时自动切换
- **遥控器操作**：上下键换台，数字键选台，可收藏频道、手动选择线路
- **影视与直播**：分类浏览、搜索、选集、倍速与弹幕
- **手机扫码输入**：搜索内容和频道地址可用手机填写，不必用遥控器逐字输入
- **支持老电视**：最低 Android 5.0，优先使用电视的硬件解码

![TVOD 电视版的影视页，使用遥控器按分类浏览](docs/images/tv-home.png)

## 手机版：Android 影视与短剧播放器

<img src="docs/images/phone.png" width="300" align="right" alt="TVOD Android 手机版主页，按分类浏览影视内容">

- **找片方便**：打开即可按分类浏览，支持单独搜索与多源搜索
- **竖屏看短剧**：上下滑切换分集，直播时上下滑切换直播间
- **投屏到电视**：支持 DLNA，手机里的视频、磁力链接、影视内容与直播均可投屏，切到后台继续播放
- **手势操作**：左右滑动快进快退，屏幕左侧调节亮度、右侧调节音量，双击暂停或跳转，长按加速
- **弹幕**：视频弹幕与直播弹幕，显示区域、字号与不透明度可调
- **本地视频与磁力链接**：直接打开手机里的视频文件，磁力链接边下边播
- **继续观看**：自动记录播放进度，在「最近播放」中接着看
- **程序内更新**：有新版本时直接在手机上更新

<br clear="both">

## 功能特性

### 弹幕播放器

- 视频弹幕与直播弹幕，显示区域、字号与不透明度可调
- 弹幕随拖动进度、暂停与倍速同步

### 磁力播放器与 BT 边下边播

- 支持磁力链接与 `.torrent` 种子文件，多文件种子可选集，仅下载所选文件
- 拖动进度后优先获取对应位置的数据，支持断点续传
- 可设置上传限速、缓存位置与缓存上限

### 本地视频播放器

![TVOD 无边框视频播放器，底部为悬浮播放控制条](docs/images/player.png)

- 播放内核为 [mpv](https://mpv.io/)（libmpv），优先使用硬件解码，不可用时自动切换为软件解码
- 自动加载同目录下名称相近的字幕，支持多字幕、多音轨与倍速播放
- 记录播放进度，再次打开时从上次位置继续
- Windows 版为无边框窗口，可嵌入桌面作为动态壁纸播放

### 免费、无广告、保护隐私

- 不设广告位，无需注册 TVOD 账号
- 播放记录仅保存在本机，可逐条删除或一键清理

## 最近播放

![最近播放界面，以封面墙显示播放进度](docs/images/recent.png)

## Windows 版快速上手

| 目标 | 操作 |
|---|---|
| 看电影、电视剧 | 启动后按分类浏览，或在搜索框输入片名 |
| 同时搜索多个来源 | 点击标题栏中的「多源搜索」 |
| 添加更多内容 | 点击标题栏中的「插件」，点击「安装」，完成后点击「重启」 |
| 播放本地视频 | 将文件拖入窗口，或按 `Ctrl+O` |
| 播放磁力链接 | 复制链接后按 `Ctrl+V` |
| 播放种子文件 | 将 `.torrent` 文件拖入窗口 |
| 添加 RSS 订阅 | 「设置」→「订阅地址」→「管理」 |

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
| 频道列表 | M3U、M3U8、TXT（「频道名,地址」格式），节目单为 XMLTV |
| 订阅 | RSS、Atom、Torznab |

## 常见问题

**电视怎么安装 TVOD？**
将 `TVOD-TV-armeabi-v7a.apk` 复制到 U 盘，插入电视后在文件管理器中打开安装。电视提示禁止安装时，请在系统设置中允许安装未知来源的应用。

**电视版支持多老的电视？**
32 位版本最低支持 Android 5.0，可在电视的「设置」→「关于」中查看系统版本。

**怎么添加自己的 IPTV 直播源？**
在电视版的频道列表中选择「频道地址」，填写 M3U、M3U8 或 TXT 列表的地址，也可以用手机扫码填写。

**TVOD 收费吗？**
不收费，也没有广告。

**怎么把 TVOD 设为 Windows 默认播放器？**
在「设置」→「默认播放器」中登记支持的格式，然后在 Windows 默认应用设置中确认。

**怎么清除播放记录？**
在「最近播放」中逐条删除或一键清理，封面与播放进度同时删除。

**如何设置 BT 上传？**
在「设置」→「分享与缓存」中调整。「边看边分享」默认开启，上传限速为 500 KB/s，可选择其他限速或关闭。关闭视频后，做种随即停止。

**Windows 版提示无法播放或缺少组件？**
请确认压缩包已完整解压，`libmpv-2.dll` 与 `TVOD.exe` 位于同一文件夹，并安装显卡厂商提供的最新驱动。

## 反馈与建议

开发者可通过 [开放 API](https://github.com/CyberTvod/TVOD_OpenAPI) 为 Windows 版开发扩展。

欢迎通过 [Issues](https://github.com/CyberTvod/TVOD/issues) 提交问题报告与功能建议，附上设备型号、系统版本与复现步骤有助于更快定位问题。使用交流请加入 [Telegram 讨论组](https://t.me/cybertvod)。

## 第三方组件与许可证

下表为 Windows 版使用的组件。

| 组件 | 版本 | 用途 | 许可证 |
|---|---|---|---|
| [mpv / libmpv](https://github.com/mpv-player/mpv/commit/af4a2cd74959d5f734f3d772dae7362c661cf740) | v0.42.0-303-gaf4a2cd74 | 播放内核 | [LGPL-2.1-or-later](licenses/mpv-LGPL-2.1.txt) |
| [FFmpeg](https://ffmpeg.org/) | 静态链接于 libmpv | 解复用与解码 | [LGPL-3.0](licenses/FFmpeg-LGPL-3.0.txt)（[附 GPL-3.0 文本](licenses/FFmpeg-GPL-3.0.txt)） |
| [libtorrent](https://github.com/arvidn/libtorrent) | 2.0.16（含两处针对边下边播的修改） | BT 引擎 | [BSD-3-Clause](licenses/libtorrent-LICENSE.txt) |
| [OpenSSL](https://github.com/openssl/openssl) | 3.5.10 | BT 的 HTTPS 连接 | [Apache-2.0](licenses/OpenSSL-Apache-2.0.txt) |
| [Boost](https://github.com/boostorg/boost) | 1.93.0 | libtorrent 依赖 | [BSL-1.0](licenses/Boost-BSL-1.0.txt) |

`libmpv-2.dll` 采用 [mpv-winbuild](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-21-af4a2cd749) 提供的 LGPL 构建，未作修改，以动态链接方式加载，可替换为接口兼容的其他版本。该文件还静态链接了其他第三方库，其清单与构建脚本见 [mpv-winbuild-cmake](https://github.com/zhongfly/mpv-winbuild-cmake)。

本仓库用于发布 TVOD 的安装包与说明文档，不包含主程序源代码。上述许可证仅适用于对应的第三方组件。
