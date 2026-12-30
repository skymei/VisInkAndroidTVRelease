<p align="center">
  <img src="docs/logo-ink.png#gh-light-mode-only" height="56" alt="VisInk" />
  <img src="docs/logo.png#gh-dark-mode-only" height="56" alt="VisInk" />
</p>

<p align="center">
  <strong>A free Emby &amp; IPTV client built for Android TV and the remote</strong>
</p>

<p align="center">
  Direct Play · Native ASS Subtitles &amp; Danmaku · Cross-Server Following · Standalone Live TV · Phone QR Input
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat&logo=android&logoColor=white" alt="Android 7.0+" />
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases/latest"><img src="https://img.shields.io/github/v/release/skymei/VisInkAndroidTVRelease?style=flat&label=Release" alt="Latest release" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases"><img src="https://img.shields.io/github/downloads/skymei/VisInkAndroidTVRelease/total?style=flat&label=Downloads" alt="Downloads" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/stargazers"><img src="https://img.shields.io/github/stars/skymei/VisInkAndroidTVRelease?style=flat&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/issues"><img src="https://img.shields.io/github/issues/skymei/VisInkAndroidTVRelease?style=flat&label=Issues" alt="Issues" /></a>
</p>

<p align="center">
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases/latest"><strong>Download Latest Release</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#media-formats">Media Formats</a> ·
  <a href="#installation">Installation</a> ·
  <a href="docs/DEEP_LINKS.md">Deep Links (2.0.0+, Chinese)</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#feedback">Feedback</a>
</p>

<p align="center">
  <img src="docs/screens/home.jpg" alt="VisInk Android TV Home" width="880" />
</p>
<p align="center"><sub>Home · Hero showcase and Continue Watching</sub></p>

---

## Highlights

- **Built for TV & D-Pad**: Navigate every view smoothly with a remote control. Focus rings mark selection clearly, returning from details restores your exact scroll position, and adjustable poster sizes plus four UI text sizes (Small / Medium / Large / Extra large) keep everything legible from the couch.
- **Cross-Server Following & Search**: Stay signed in across multiple Emby servers and accounts, track ongoing shows in one device-wide **Following** shelf, search across all servers at once, and switch server versions straight from a title's detail page.
- **Standalone IPTV Live TV**: Jump into Live TV from the welcome screen or top bar without an Emby login — featuring M3U playlists, XMLTV guides, muted live previews, and press-and-hold channel switching without interrupting playback.
- **Direct Play, Dolby Vision & Danmaku**: Powered by Media3 with original-file direct play first, local Dolby Vision **Profile 7 → Profile 8.1** conversion for MKV, optional video frame-rate matching, built-in `libass` for native ASS/SSA rendering, Dandanplay/custom danmaku, and online subtitle search.
- **Zero-Keyboard Phone QR Input**: With your phone on the same LAN, scan a QR code to type searches, credentials, proxy URLs, danmaku servers, subtitle keys, IPTV playlists, or configuration backups.
- **Free & Clean Upgrades**: No ads, no subscriptions, and no account lock-in. Install new APKs directly over the previous build to keep your sessions, Following list, and preferences intact.

---

## Features

### 1. Library, Cross-Server Following & Discovery

- **Multi-Server & Multi-Line Connections**: Save a primary address alongside multiple fallback routes (DDNS / public IP) per server, each with independent protocol, credentials, and latency checks (reusing recent healthy probes). Supports passwordless accounts when allowed by the server, built-in avatar search, and custom icon libraries.
- **Cross-Server Series Following**: Tap **Follow** on any series detail page, or let VisInk follow automatically after 2 minutes of episode playback or completion (unfollow anytime). One device-wide list matches shows across servers via TMDB / IMDb / TVDB IDs, badges new episode updates, prefers your current server, and confirms before switching servers when another host has newer episodes. Data persists across cache clears and in-place upgrades.
- **Home & Mine**: Reorder, hide, or reset Home sections per server and account. Open **Mine** for Continue Watching, favorite people, recent favorites, and server counts for movies, series, and total media, plus optional per-account **Ryot** progress sync.
- **Flexible Library Browsing**: Browse by **All**, **Genre**, **Studio**, or nested **Folder** trees; switch between **Small / Medium / Large** poster sizes, filter by watch status (All / Unwatched / Watched), and sort by server-supported fields.
- **Cross-Server Search & Person Filmography**: Search by title or person on the current server or across all saved servers with QR input and search history. Open any title to launch episodes directly by season, pick versions on other servers, or explore cast bios and chronological filmographies.

<p align="center">
  <img src="docs/screens/detail.jpg" alt="Series details and following controls" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/library.jpg" alt="Library grid and poster sizes" width="47%" />
</p>
<p align="center">
  <img src="docs/screens/search.jpg" alt="Cross-server search" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/person.jpg" alt="Person details and filmography" width="47%" />
</p>
<p align="center"><sub>Series Details · Library Browsing · Cross-Server Search · Person Details &amp; Filmography</sub></p>

### 2. Playback, Danmaku & Subtitles

- **Direct Play & Fast Startup**: Prefetches playback metadata as you browse cards so playback starts faster. Plays the original file directly when supported, or falls back to Emby remuxing/transcoding; open **Media Info** anytime to inspect delivery mode, codecs, HDR format, and display refresh rate.
- **Dolby Vision P7 → P8.1 Compatibility**: For unencrypted single-video-track MKV Dolby Vision Profile 7 (MEL / FEL) streams, devices with Profile 8 decoding and Dolby Vision display capability convert RPU frames locally via built-in `libdovi` to **Profile 8.1** (dropping the enhancement layer without re-encoding the base layer) to trigger Dolby Vision on the TV; unsupported devices fall back cleanly to the HDR10 base layer.
- **Match Video Frame Rate**: Opt in under **Settings → Playback → Match video frame rate** (off by default) to switch to a display refresh rate at the current resolution that is an integer multiple of the video's frame rate (integrating with Android 12+ match-content preferences), restoring your prior display mode on exit.
- **Remote Gestures & Playback Preferences**: Tap OK with controls hidden to pause/resume, or hold OK for a temporary speed boost (2× default; 1.5×–3× or off). Choose a 5–60s seek step with hold-to-accelerate, and press Back twice within two seconds to exit. Remembers speed, audio, subtitles, version, and connection per title, with 6 aspect modes (Auto Fit, 4:3, 16:9, 16:10, Fill, Stretch).
- **Chapters, Skips & Sleep Timer**: Jump chapters, mark and auto-skip intros/credits, or return to the episode list at the watched episode after credits. Set a sleep timer by **duration** (1m to 23h 59m), **end of current video**, or **episode count** to save progress and exit playback or the app automatically.
- **Decoding & Audio Routing**: Hardware video decoding plus **Auto / Software (FFmpeg) / System-First** audio decoding, device-aware multichannel downmix, an independent HDMI passthrough toggle, audio delay adjustment, and language/codec preferences.
- **Native Subtitles & Online Search**: MKV prefers reading and rendering embedded ASS/SSA natively via built-in `libass`, preserving original positioning and styling. Supports SRT, WebVTT, and scalable/repositionable PGS, DVB, and VobSub image subtitles, bilingual dual-color styling, and per-track memory across episodes. Search **ASSRT**, **SubDL**, and **OpenSubtitles** right inside the player (with ZIP file selection, personal keys/accounts, and per-provider proxy tests).
- **Real-Time Danmaku**: Built-in **Dandanplay** official source plus custom compatible sources with automatic episode matching and manual search/override remembered across episodes. Comments stay synced with pause, seek, and speed, with customizable style, density, and timing offset.

### 3. Standalone IPTV Live TV

- **No Emby Login Required**: Launch Live TV straight from the welcome screen or switch anytime from the top navigation bar.
- **QR Playlist Setup & EPG Guide**: Scan a QR code to add or edit multiple M3U playlists and XMLTV guides, with custom per-subscription and per-playlist **User-Agent** support. Browse by channel group with muted live preview on focus, view now/next programs, open a full-screen EPG guide, and jump to favorites or recent channels.
- **Uninterrupted Channel Zapping**: Open the compact channel drawer during playback (with a live animated equalizer indicator on the active channel) and **press-and-hold** to preselect channels and switch on release without interrupting the current stream. Switch sources, audio tracks, and aspect ratios mid-stream.

<p align="center">
  <img src="docs/screens/player.jpg" alt="Player with live danmaku" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/live.jpg" alt="Standalone IPTV Live TV" width="47%" />
</p>
<p align="center"><sub>Player with Danmaku · Standalone IPTV Live TV &amp; Preview</sub></p>

### 4. Appearance, Proxies & Backup

- **9 Skins & 9 Languages**: Pick classic dark or 8 light skins (Neutral Mist, Cool Silver, Pearl White, Warm Ivory, Soft Fog, Glacier White, Light Sage, Soft Lavender) while keeping the player and danmaku dark. Choose whether skin switches update the app icon and TV banner or keep your current icon immediately. Supports 4 text sizes (Small / Medium / Large / Extra large) and 9 UI languages (System, Simplified/Traditional Chinese, English, Japanese, Korean, Spanish, French, German).
- **Immersive Carousel Screensaver**: Automatically enters a full-screen artwork carousel after idle timeout (with configurable timeout and keep-screen-awake option); press any key to return.
- **Global & Granular Proxies**: Configure a global HTTP/SOCKS proxy, or override per Emby connection, danmaku source, online subtitle provider, and per IPTV subscription (for playlist & guide downloads).
- **Backup & Maintenance**: Import/export modular JSON backups via phone QR or sync through **WebDAV**, previewing and choosing servers, Following list, Home layout, appearance, playback, subtitle, and danmaku settings before restore. Includes Power-Saving mode, categorized cache cleanup (media, artwork, subtitles, danmaku, updates), optional startup update checks, and open-source notices.

<p align="center">
  <img src="docs/screens/immersive.jpg" alt="Immersive carousel screensaver" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/settings.jpg" alt="Settings and customization" width="47%" />
</p>
<p align="center"><sub>Immersive Carousel · Settings &amp; Customization</sub></p>

---

## Media Formats

VisInk plays the original Emby file directly whenever your TV or box supports it, falling back to server remuxing or transcoding when needed. Dolby Vision playback requires a TV that supports Dolby Vision.

| Type | Supported | Notes |
| --- | --- | --- |
| **Video** | H.264 / AVC | MP4, M4V, MOV, MKV, TS; highest compatibility |
| **Video** | HEVC / H.265 | MP4, MKV, TS; standard 4K, Main10, and HDR usually direct-play |
| **Video** | AV1, VP8 / VP9 | MP4, MKV, WebM; requires matching device decoder |
| **Picture** | SDR, HDR10, HDR10+, HLG | Requires matching HDR display mode on the TV |
| **Dolby Vision** | Profile 5, 8 / 8.1 | Passed directly to the device to trigger Dolby Vision mode |
| **Dolby Vision** | Profile 7 | Unencrypted single-track MKV (MEL / FEL) converts locally to **Profile 8.1** to trigger Dolby Vision (dropping the enhancement layer); non-DV devices fall back to the **HDR10** base layer |
| **Dolby Vision** | Profile 8.4, 4 | Depends on the file and hardware capabilities |
| **Audio** | AAC, AC-3, E-AC-3, MP3, FLAC, Opus, Vorbis, DTS, DTS-HD, TrueHD, ALAC, WMA, PCM | Atmos / DTS:X output depends on device and HDMI / eARC link |
| **Container** | MP4, M4V, MOV, MKV, WebM, TS, HLS | The container is only the wrapper; internal streams decide direct play |

> [!NOTE]
> VC-1, WMV3, ProRes, 12-bit or 4:2:2 / 4:4:4 HEVC, as well as ISO, BDMV, RM, and RMVB are more likely to trigger transcoding; streams also transcode when resolution, bitrate, frame rate, audio, or subtitles exceed device limits. Transcoded streams may lose Dolby Vision or HDR10+ dynamic metadata — open **Media Info** during playback to inspect whether the current session uses Direct Play, Direct Stream, or Transcode.

---

## Installation

Grab the APK from [Releases](https://github.com/skymei/VisInkAndroidTVRelease/releases). For daily use, install the **Latest Release** (`Pre-Release` builds are for testing).

> [!IMPORTANT]
> Always **install over the existing app** when updating. Never uninstall first — uninstalling deletes your saved server credentials, Following list, and local settings.

| APK File | Target CPU | Notes |
| --- | --- | --- |
| `VisInk-*-armeabi-v7a.apk` | 32-bit ARM | **Recommended for most TVs and boxes** |
| `VisInk-*-arm64-v8a.apk` | 64-bit ARM | For devices running a 64-bit Android TV OS |
| `VisInk-*-universal.apk` | All ABIs | Largest file; use only if your device ABI is unknown |

---

## Requirements

| | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Android **7.0** (API 24) | Android **12** or newer |
| **Device** | Android TV / box with TV launcher and D-pad remote (phones and tablets are not supported) | 1080p or 4K TV / streaming box |
| **CPU** | 32-bit or 64-bit ARM | Match device architecture (`v7a` or `arm64`) |
| **Playback** | Hardware H.264 decoding | H.264 & HEVC decoding; other formats depend on device hardware |
| **Network** | Reachable Emby server or IPTV playlist/stream URLs | Same LAN or stable remote link |
| **Storage** | ~100 MB (single-ABI APK) | Extra space for artwork and playback cache |

The UI is designed for **1080p** TVs and scales cleanly on **4K** sets.

---

## Feedback

Android TV firmware varies widely across manufacturers, so hardware-specific edge cases can still surface. Please make sure you are on the latest stable Release before reporting an issue.

- Open an issue: [GitHub Issues](https://github.com/skymei/VisInkAndroidTVRelease/issues)
- Email: [support@visink.cc](mailto:support@visink.cc)

Please include your **Android version**, **VisInk version**, **TV or box model**, **media container & codec info**, **steps to reproduce**, and **expected vs. actual behavior** (screenshots or recordings help a lot).
