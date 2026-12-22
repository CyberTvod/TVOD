<p align="center"><img src="docs/images/icon.png" width="96" height="96" alt="TVOD media player icon"></p>

<h1 align="center">TVOD Media Player</h1>

<p align="center">A lightweight, portable, borderless video player for Windows with magnet link streaming and RSS feeds</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases/latest"><b>Download</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD_Plugins/releases"><b>Plugins</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD_OpenAPI"><b>Open API</b></a> ·
  <a href="https://t.me/cybertvod"><b>Telegram group</b></a>
</p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases"><img src="https://img.shields.io/badge/release-v0.1.1-3F7FF5" alt="Release v0.1.1"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-3F7FF5" alt="Platform: Windows x64">
</p>

![TVOD borderless video player during playback, with a floating control bar](docs/images/player.png)

TVOD is a **lightweight video player for Windows**, written in C on native Win32 with a fully custom-drawn interface. Playback is powered by [mpv](https://mpv.io/) (libmpv) and BitTorrent by [libtorrent](https://www.libtorrent.org/). It plays local video files, **streams torrents and magnet links while they download**, and includes RSS feeds and Internet Archive search.

**[Download TVOD v0.1.1 (Windows x64, about 44 MB)](https://github.com/CyberTvod/TVOD/releases/tag/v0.1.1)**

## Plugins and open API

Content sources are added through plugins. Each source is a separate DLL in the `plugins` folder that handles link recognition, search and parsing, while TVOD provides the interface, playback, download management and history.

| Link | Contents |
|---|---|
| **[Plugin downloads: TVOD_Plugins](https://github.com/CyberTvod/TVOD_Plugins/releases)** | Source plugin packages and feature descriptions |
| **[Open API: TVOD_OpenAPI](https://github.com/CyberTvod/TVOD_OpenAPI)** | Plugin interface definition, development documentation and sample project |
| **[Telegram group](https://t.me/cybertvod)** | Usage questions and plugin development |

- Copy the plugin DLL to the `plugins` folder and restart TVOD
- Plugins can provide link recognition, search, downloads, live streams and on-screen comments (danmaku); the display area, font size and opacity of comments are adjustable during playback
- The interface is a standard C ABI, currently at version 16 and backward compatible from version 15
- The download includes two built-in sources: Internet Archive and Feeds

## Why TVOD

A player should play. TVOD was created to keep that experience simple:

- **It opens as a player.** The main window shows only the picture, with no recommendation feed and no advertising space. Library, search and settings stay out of the way.
- **Torrent streaming should be accessible.** TVOD turns the streaming capability of the public BitTorrent network into something ready to use: paste a link and watch.
- **Users decide on content and data.** Sources are chosen and added by the user, no account is required, and playback history is stored locally.
- **It stays light and extensible.** The interface is native code, and new sources are added through plugins, which keeps the main program small.

## Features

### Borderless video player

- Custom title bar and floating control bar that hide during playback; the picture fills the window
- Freely resizable window with a proportionally scaled interface, plus full screen
- **Desktop wallpaper playback**: embeds the video in the desktop wallpaper layer while desktop icons remain usable

### Local playback

- Based on libmpv, with GPU hardware decoding where available and automatic software fallback
- Loads subtitle files with similar names from the same folder; multiple subtitle and audio tracks
- Playback speed from 0.5x to 2.0x, and previous / next file within the folder
- Saves the playback position and resumes where you left off

### Torrent and magnet link streaming

- Plays magnet links and `.torrent` files without waiting for the download to finish
- Episode selection for multi-file torrents; only the selected file is downloaded, and seeking reprioritizes the data needed
- BitTorrent downloads with resume support, upload limit, cache location and cache size settings

### RSS feeds and search

- RSS, Atom and Torznab feeds, managed inside the application (up to 64)
- Torrent, video and audio entries play directly
- Built-in Internet Archive search with online playback, episode selection and quality switching

### Privacy and playback history

- No account required; playback history is stored only in the `data` folder next to the program
- Delete entries individually or clear the entire history, including thumbnails and playback positions

### Portable

- Extract and run: no installer and no administrator rights required
- Settings, history and the default cache are kept in the program folder

## Screenshots

| Home | Recently played |
|---|---|
| ![TVOD home screen: drop a video or paste a link](docs/images/home.png) | ![Recently played wall with playback progress and a clear-all button](docs/images/recent.png) |
| **RSS feed** | **Settings** |
| ![RSS feed results listing Blender open movie torrents](docs/images/rss.png) | ![Settings page with download location, upload limit and cache size](docs/images/settings.png) |

## System requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 11 x64 |
| Graphics driver | GPU driver with Vulkan support |
| Disk space | About 108 MB for the program, plus the BitTorrent cache (20 GB limit by default) |
| Interface language | Simplified Chinese |

## Download and installation

1. Open the [Releases](https://github.com/CyberTvod/TVOD/releases) page and download `TVOD-v0.1.1-win-x64.zip`.
2. Extract the entire archive to a writable folder, for example `D:\TVOD`.
3. Run `TVOD.exe`.

To verify the download in PowerShell:

```powershell
Get-FileHash .\TVOD-v0.1.1-win-x64.zip -Algorithm SHA256
```

Compare the result with the SHA-256 value in the release notes. To remove TVOD, delete its folder. If it was set as the default player, choose another default app in Windows Settings first.

## Quick start

| Task | Action |
|---|---|
| Play a local video | Drop the file on the window, or press `Ctrl+O` |
| Play a magnet link | Copy the link and press `Ctrl+V` |
| Play a torrent file | Drop the `.torrent` file on the window |
| Add an RSS feed | 设置 (Settings) → 订阅地址 (Feeds) → 管理 (Manage) |
| Search | Open 搜索 (Search), select sources and enter a keyword |
| Embed in the desktop | Click the button to the left of Minimize in the title bar |

**Keyboard shortcuts**

| Key | Function |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Seek backward / forward 10 seconds |
| `↑` / `↓`, mouse wheel | Volume |
| `M` | Mute |
| `F`, `F11`, `Enter`, double-click | Toggle full screen |
| `Esc` | Leave full screen or go back |

## Supported formats

| Type | Formats |
|---|---|
| Video | MKV, MP4, AVI, MOV, TS, M2TS, FLV, WebM, WMV, M4V, MPG, MPEG, RMVB, RM, 3GP, VOB |
| Subtitles | SRT, ASS, SSA, VTT and embedded subtitles |
| Links | HTTP / HTTPS media URLs, magnet links, `.torrent` files |
| Feeds | RSS, Atom, Torznab |

## FAQ

**Private playback: how do I manage and clear my history?**
No account is required. Recently played items are stored only on your computer so that playback can be resumed, and can be deleted individually or cleared all at once, together with their thumbnails and playback positions. The BitTorrent cache can be emptied in Settings. To clear the remaining local data, exit TVOD and delete the `data` and `cache` folders; downloaded videos stay in the download location.

**How do I configure BitTorrent uploads?**
Open 设置 (Settings) → 分享与缓存 (Sharing and cache). Sharing while watching is enabled by default with a 500 KB/s limit; choose another limit or turn it off, which limits uploads to 1 KB/s. Seeding stops when the video is closed.

**Can TVOD be the default video player in Windows?**
Yes. Register the supported formats under 设置 (Settings) → 默认播放器 (Default player), then confirm in the Windows default apps settings.

**What should I do if a component is missing or playback fails?**
Make sure the archive was fully extracted and that `libmpv-2.dll` is in the same folder as `TVOD.exe`, then install the latest driver from your GPU vendor.

## Feedback

Bug reports, feature requests and general feedback are welcome in [Issues](https://github.com/CyberTvod/TVOD/issues). Including your Windows version, GPU model and steps to reproduce helps us resolve problems faster.

Community and discussion: [Telegram group](https://t.me/cybertvod)

## Third-party components and licenses

| Component | Version | Purpose | License |
|---|---|---|---|
| [mpv / libmpv](https://github.com/mpv-player/mpv/commit/af4a2cd74959d5f734f3d772dae7362c661cf740) | v0.42.0-303-gaf4a2cd74 | Playback engine | [LGPL-2.1-or-later](licenses/mpv-LGPL-2.1.txt) |
| [FFmpeg](https://ffmpeg.org/) | Statically linked into libmpv | Demuxing and decoding | [LGPL-3.0](licenses/FFmpeg-LGPL-3.0.txt) ([GPL-3.0 text](licenses/FFmpeg-GPL-3.0.txt)) |
| [libtorrent](https://github.com/arvidn/libtorrent) | 2.0.16 (with two modifications for streaming) | BitTorrent engine | [BSD-3-Clause](licenses/libtorrent-LICENSE.txt) |
| [OpenSSL](https://github.com/openssl/openssl) | 3.5.10 | HTTPS for BitTorrent | [Apache-2.0](licenses/OpenSSL-Apache-2.0.txt) |
| [Boost](https://github.com/boostorg/boost) | 1.93.0 | libtorrent dependency | [BSL-1.0](licenses/Boost-BSL-1.0.txt) |

`libmpv-2.dll` is the unmodified LGPL build from [mpv-winbuild](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-21-af4a2cd749). It is loaded dynamically and can be replaced with a compatible build. It also statically links other third-party libraries; see [mpv-winbuild-cmake](https://github.com/zhongfly/mpv-winbuild-cmake) for the list and build scripts.

This repository hosts TVOD releases and documentation and does not contain the source code of the main program. The licenses above apply only to the respective third-party components.
