<p align="center"><img src="docs/images/icon.png" width="96" height="96" alt="TVOD media player icon"></p>

<h1 align="center">TVOD Media Player</h1>

<p align="center"><b>Free video player and IPTV player for Windows, Android and Android TV</b><br>Movies, series, short dramas, anime, live TV, torrents and local files in one app</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  <a href="https://github.com/CyberTvod/TVOD/releases/latest"><b>Download for Windows</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-arm64-v8a.apk"><b>Android phone APK</b></a> ·
  <a href="https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-armeabi-v7a.apk"><b>Android TV APK</b></a> ·
  <a href="https://t.me/cybertvod"><b>Telegram group</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%20x64-3F7FF5" alt="Platform: Windows x64">
  <img src="https://img.shields.io/badge/platform-Android-3F7FF5" alt="Platform: Android">
  <img src="https://img.shields.io/badge/platform-Android%20TV-3F7FF5" alt="Platform: Android TV">
</p>

![TVOD video player home screen with movies, animation and series by category](docs/images/home.png)

TVOD is a **free, ad-free video player**. Browse movies, series, short dramas, anime and variety shows by category, watch live TV, and play local files or magnet links. No account is required. The interface is in Simplified Chinese.

## What you can watch

| Content | Details |
|---|---|
| **Movies, series, variety shows, anime** | Browse by category, with episode lists, quality switching, on-screen comments (danmaku) and multi-source search |
| **Short dramas** | Episode ranges; swipe up and down between episodes on a phone |
| **Live TV (IPTV)** | The TV version includes a channel list and accepts your own M3U / M3U8 playlist |
| **Live streams** | Browse rooms by category, with live comments |
| **Magnet links and torrents** | Streaming while downloading |
| **Local video** | MKV, MP4, AVI, TS, RMVB and other common formats, with external and embedded subtitles |
| **Feeds** | RSS, Atom and Torznab entries play directly |

## Download

| Device | File | Requirements |
|---|---|---|
| Windows PC | `win-x64.zip` in the [latest release](https://github.com/CyberTvod/TVOD/releases/latest) | Windows 10 or 11 x64; portable, no installation |
| Android phone or tablet | [`TVOD-arm64-v8a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-arm64-v8a.apk) | Android 8.0 or later |
| Android TV or TV box, 32-bit system | [`TVOD-TV-armeabi-v7a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-armeabi-v7a.apk) | Android 5.0 or later |
| Android TV or TV box, 64-bit system | [`TVOD-TV-arm64-v8a.apk`](https://github.com/CyberTvod/TVOD/releases/latest/download/TVOD-TV-arm64-v8a.apk) | Android 8.0 or later |

If you are not sure which TV file to use, choose `TVOD-TV-armeabi-v7a.apk`. All versions update inside the app.

## Android TV version: IPTV player and videos

![TVOD for Android TV: IPTV channel list with groups, logos and program guide](docs/images/tv-live.png)

- **Ready to watch**: includes a channel list that updates itself; custom M3U, M3U8 and TXT playlists and XMLTV (EPG) guides are supported
- **Automatic line switching**: picks a clear, fast line for each channel and changes it when playback stops
- **Made for the remote**: channel up and down, number keys, favorites and manual line selection
- **Videos and live streams**: categories, search, episodes, playback speed and danmaku
- **Type on your phone**: scan a QR code to enter searches and playlist addresses
- **Works on older TVs**: Android 5.0 and later, using the TV's hardware decoder where possible

![TVOD for Android TV: browsing videos by category with a remote](docs/images/tv-home.png)

## Phone version: videos and short dramas on Android

<img src="docs/images/phone.png" width="300" align="right" alt="TVOD for Android phones: browsing videos by category">

- **Easy to browse**: categories on the home page, single-source and multi-source search
- **Short dramas in portrait**: swipe up and down between episodes, and between live rooms
- **Cast to a TV**: DLNA casting for files on the phone, magnet links, online videos and live streams, continuing in the background
- **Gestures**: swipe sideways to seek, up and down for brightness and volume, double-tap to pause or skip, hold to speed up
- **Danmaku**: comments for videos and live streams, with adjustable area, size and opacity
- **Local files and magnet links**: open video files on the phone, or stream a magnet link while it downloads
- **Resume playback**: progress is saved and listed under 最近播放 (Recently played)
- **In-app updates**

<br clear="both">

## Features

### Danmaku player

- On-screen comments for videos and live streams, with adjustable area, size and opacity
- Comments follow seeking, pausing and playback speed

### Torrent and magnet link streaming

- Plays magnet links and `.torrent` files; only the selected file is downloaded
- Seeking reprioritizes the data needed, and downloads can be resumed
- Upload limit, cache location and cache size settings

### Local video player

![TVOD borderless video player with a floating control bar](docs/images/player.png)

- Powered by [mpv](https://mpv.io/) (libmpv), with hardware decoding and automatic software fallback
- Loads matching subtitles from the same folder; multiple subtitle and audio tracks; adjustable speed
- Resumes from the last position
- Borderless window on Windows, which can also play in the desktop wallpaper layer

### Free, ad-free and private

- No advertising and no TVOD account
- Playback history stays on the device and can be deleted at any time

## Recently played

![Recently played wall with playback progress](docs/images/recent.png)

## Quick start on Windows

| Task | Action |
|---|---|
| Find something to watch | Browse by category, or type a title in the search box |
| Search several sources | Click 多源搜索 (Multi-source search) in the title bar |
| Add more content | Click 插件 (Plugins) in the title bar, click 安装 (Install), then 重启 (Restart) |
| Play a local video | Drop the file on the window, or press `Ctrl+O` |
| Play a magnet link | Copy the link and press `Ctrl+V` |
| Play a torrent file | Drop the `.torrent` file on the window |
| Add a feed | 设置 (Settings) → 订阅地址 (Feeds) → 管理 (Manage) |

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
| Playlists | M3U, M3U8, TXT (`name,address`), with XMLTV guides |
| Feeds | RSS, Atom, Torznab |

## FAQ

**How do I install TVOD on a TV?**
Copy `TVOD-TV-armeabi-v7a.apk` to a USB drive and open it in the TV's file manager. If installation is blocked, allow apps from unknown sources in the system settings.

**Which TVs are supported?**
The 32-bit version runs on Android 5.0 and later; the system version is shown under Settings → About.

**How do I add my own IPTV playlist?**
Choose 频道地址 (Channel address) in the channel list and enter the address of an M3U, M3U8 or TXT list, or scan the QR code to enter it on a phone.

**Is TVOD free?**
Yes, and it has no advertising.

**Can TVOD be the default video player in Windows?**
Yes. Register the formats under 设置 (Settings) → 默认播放器 (Default player), then confirm in the Windows default apps settings.

**How do I clear my history?**
Delete items one by one or all at once on the 最近播放 (Recently played) page.

**How do I configure BitTorrent uploads?**
Open 设置 (Settings) → 分享与缓存 (Sharing and cache). Sharing while watching is on by default with a 500 KB/s limit. Seeding stops when the video is closed.

**Playback fails or a component is missing on Windows?**
Make sure the archive was fully extracted and that `libmpv-2.dll` is in the same folder as `TVOD.exe`, then install the latest driver from your GPU vendor.

## Feedback

Developers can extend the Windows version through the [open API](https://github.com/CyberTvod/TVOD_OpenAPI).

Bug reports and feature requests are welcome in [Issues](https://github.com/CyberTvod/TVOD/issues); please include the device model, system version and steps to reproduce. Join the [Telegram group](https://t.me/cybertvod) for discussion.

## Third-party components and licenses

The table lists the components of the Windows version.

| Component | Version | Purpose | License |
|---|---|---|---|
| [mpv / libmpv](https://github.com/mpv-player/mpv/commit/af4a2cd74959d5f734f3d772dae7362c661cf740) | v0.42.0-303-gaf4a2cd74 | Playback engine | [LGPL-2.1-or-later](licenses/mpv-LGPL-2.1.txt) |
| [FFmpeg](https://ffmpeg.org/) | Statically linked into libmpv | Demuxing and decoding | [LGPL-3.0](licenses/FFmpeg-LGPL-3.0.txt) ([GPL-3.0 text](licenses/FFmpeg-GPL-3.0.txt)) |
| [libtorrent](https://github.com/arvidn/libtorrent) | 2.0.16 (with two modifications for streaming) | BitTorrent engine | [BSD-3-Clause](licenses/libtorrent-LICENSE.txt) |
| [OpenSSL](https://github.com/openssl/openssl) | 3.5.10 | HTTPS for BitTorrent | [Apache-2.0](licenses/OpenSSL-Apache-2.0.txt) |
| [Boost](https://github.com/boostorg/boost) | 1.93.0 | libtorrent dependency | [BSL-1.0](licenses/Boost-BSL-1.0.txt) |

`libmpv-2.dll` is the unmodified LGPL build from [mpv-winbuild](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-21-af4a2cd749). It is loaded dynamically and can be replaced with a compatible build. It also statically links other third-party libraries; see [mpv-winbuild-cmake](https://github.com/zhongfly/mpv-winbuild-cmake) for the list and build scripts.

This repository hosts TVOD releases and documentation and does not contain the source code of the main program. The licenses above apply only to the respective third-party components.
