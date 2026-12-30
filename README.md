<p align="center">
  <img src="docs/logo-ink.png#gh-light-mode-only" height="56" alt="VisInk" />
  <img src="docs/logo.png#gh-dark-mode-only" height="56" alt="VisInk" />
</p>

<p align="center">
  <strong>为 Android TV 大屏与遥控器打造的免费 Emby &amp; Jellyfin &amp; Plex &amp; IPTV 客户端</strong>
</p>

<p align="center">
  原片直连 · 原生弹幕与 ASS 字幕 · 跨服追剧 · 独立 IPTV 直播 · 手机扫码快输
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Emby-52B54B?style=flat&logo=emby&logoColor=white" alt="Emby" />
  <img src="https://img.shields.io/badge/Jellyfin-00A4DC?style=flat&logo=jellyfin&logoColor=white" alt="Jellyfin" />
  <img src="https://img.shields.io/badge/Plex-E5A00D?style=flat&logo=plex&logoColor=white" alt="Plex" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat&logo=android&logoColor=white" alt="Android 7.0+" />
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases/latest"><img src="https://img.shields.io/github/v/release/skymei/VisInkAndroidTVRelease?style=flat&label=%E6%9C%80%E6%96%B0%E7%89%88" alt="最新版本" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases"><img src="https://img.shields.io/github/downloads/skymei/VisInkAndroidTVRelease/total?style=flat&label=%E6%80%BB%E4%B8%8B%E8%BD%BD" alt="总下载" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/stargazers"><img src="https://img.shields.io/github/stars/skymei/VisInkAndroidTVRelease?style=flat&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/issues"><img src="https://img.shields.io/github/issues/skymei/VisInkAndroidTVRelease?style=flat&label=Issues" alt="Issues" /></a>
</p>

<p align="center">
  <a href="https://github.com/skymei/VisInkAndroidTVRelease/releases/latest"><strong>下载正式版</strong></a> ·
  <a href="#功能一览">功能一览</a> ·
  <a href="#媒体格式">媒体格式</a> ·
  <a href="#安装指南">安装指南</a> ·
  <a href="docs/DEEP_LINKS.md">Deep Link 指南（2.0.0+）</a> ·
  <a href="#运行环境">运行环境</a> ·
  <a href="#反馈">反馈</a>
</p>

<p align="center">
  <img src="docs/screens/home.jpg" alt="VisInk Android TV 首页" width="880" />
</p>
<p align="center"><sub>首页 · Hero 推荐轮播与继续观看</sub></p>

---

## 核心亮点

- **专为电视与遥控器设计**：整体界面采用 Apple 风格的布局，简化常用操作路径。全程方向键操控，焦点高亮与列表原位返回；支持调整媒体库海报尺寸与四档界面文字（小 / 中 / 大 / 超大），远距离观影依然清晰。
- **跨服追剧与多服协同**：支持多服务器多账号保存与切换，跨服共享「我的追剧」清单、聚合搜索与详情跨服选源，自动追踪剧集更新。
- **独立 IPTV 直播**：无需登录 Emby 即可从欢迎页或顶栏进入，支持 M3U 与 XMLTV 节目单、静音实时预览及不打断直播的长按预选换台。
- **原片直连、杜比视界与弹幕字幕**：基于 Media3 优先直连原片，支持未加密 MKV 杜比视界 **Profile 7 → Profile 8.1** 本地转换与帧率匹配；内置 `libass` 原生渲染 ASS / SSA 字幕，支持弹弹play / 自定义弹幕源及三大在线字幕库。
- **手机扫码零键盘输入**：同一局域网下手机扫码即可录入搜索词、登录凭证、代理地址、弹幕源、在线字幕密钥、IPTV 订阅与备份配置。
- **纯净免费、覆盖升级**：无广告、无内购、无账号绑定限制，直接覆盖安装即可保留登录态、追剧清单与全部个性化偏好。

---

## 功能一览

### 1. 媒体库、跨服追剧与发现

- **多服务器与多线路**：一台服务器可保存主地址及多个备用线路（DDNS / 公网 IP），独立配置协议与凭证并显示延迟；支持服务器允许的空密码账号、内置头像搜索与自定义图标库。
- **跨服「我的追剧」**：详情页可手动点击「追剧」，播放正片满 2 分钟或自然播完也会自动加追（随时可取消）；同一设备跨服共享清单，通过 TMDB / IMDb / TVDB 外部编号匹配同剧，自动标记「更新至」，优先本服播放并在外服有更新时确认后一键切服。
- **首页与「我的」**：按账号和服务器独立调整首页分区顺序或隐藏分区；「我的」页集中展示继续观看、收藏人物、最近收藏以及服务器电影、剧集和媒体总量统计。
- **播放记录同步**：支持将电影和剧集的播放记录同步到 **Trakt**，并按云端进度续播。也可按账号接入 **Ryot** 同步观看进度。
- **媒体库浏览**：支持 **全部 / 风格 / 工作室 / 文件夹（多层目录）** 四个维度，支持切换 **小 / 中 / 大** 三档海报尺寸、按观看状态筛选（全部 / 未看 / 已看）及多字段排序。
- **跨服搜索与人物履历**：支持按作品或演员搜索当前或全部已保存服务器，支持手机扫码输词与历史管理；详情页按季直接起播，可切换跨服版本并查看演职员简介与参演作品年表。

<p align="center">
  <img src="docs/screens/detail.jpg" alt="剧集详情与追剧入口" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/library.jpg" alt="媒体库分类浏览与海报尺寸" width="47%" />
</p>
<p align="center">
  <img src="docs/screens/search.jpg" alt="跨服务器聚合搜索" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/person.jpg" alt="人物详情与作品年表" width="47%" />
</p>
<p align="center"><sub>剧集详情 · 媒体库浏览 · 跨服聚合搜索 · 人物详情与作品年表</sub></p>

### 2. 播放控制、弹幕与字幕

- **直连优先与起播优化**：自动预取焦点条目播放数据，优先电视直连原片，不兼容时由 Emby 协商换封装或转码；可在「媒体信息」中查看当前投递方式、编码、HDR 与屏幕刷新率。
- **杜比视界 P7 → P8.1 兼容**：针对未加密的单视频轨 MKV 杜比视界 Profile 7（含 MEL / FEL）片源，支持杜比视界 Profile 8 的设备可在解封装后通过内置 `libdovi` 本地逐帧将 RPU 转为 **Profile 8.1**（舍弃增强层、保留基础层原码流与动态元数据），触发电视杜比视界；不支持的设备自动回退为 HDR10 基础层播放。
- **匹配电影帧率**：可在「设置 → 播放 → 匹配电影帧率」按需开启（默认关闭），播放点播视频时按当前分辨率自动匹配视频帧率整数倍的屏幕刷新率（Android 12+ 协同系统策略），退出播放后恢复原设置。
- **遥控器手势与播放偏好**：控件隐藏时轻按确认键暂停/继续，长按临时加速（默认 2×，可选 1.5×–3× 或关闭）；快进快退可选 5–60 秒步长并支持长按加速；两秒内连按两次返回键退出；按影片记住倍速、音轨、字幕、版本与线路，支持 6 种画面比例（自动适应 / 4:3 / 16:9 / 16:10 / 填充 / 拉伸）。
- **章节、跳过与定时退出**：支持章节跳转、本地标记并自动跳过片头/片尾、播完返回选集定位；定时退出可设 **时长**（1 分钟–23 小时 59 分钟）、**播完当前视频** 或 **再看指定集数**，到点保存进度并退出播放或应用。
- **音频解码与直通**：支持视频硬解，音频支持 **自动 / 软件（FFmpeg）/ 系统优先** 三档，按输出设备自动下混多声道，可单独开关 HDMI 直通、设置音频延迟与音轨语言/编码偏好。
- **原生字幕与在线搜片**：MKV 优先读取并原生渲染内封 ASS / SSA 字幕，保留原始定位与特效；支持 SRT、WebVTT 及 PGS / DVB / VobSub 图形字幕缩放与位置调整；支持双语分别配色与按轨道/剧集记忆样式偏移。播放器内可直搜 **ASSRT / SubDL / OpenSubtitles**（支持 ZIP 选片、个人密钥/账号及分源代理测试）。
- **实时弹幕**：内置 **弹弹play 官方源** 与自定义兼容源，自动按剧集匹配并可手动搜索纠偏、跨集记忆；弹幕跟随暂停、拖动与倍速，可调字号、透明度、密度与时间偏移。

### 3. 独立 IPTV 直播

- **免登录即开即看**：从欢迎页直接进入直播，或从首页顶部导航随时切换，与 Emby 点播互不干扰。
- **扫码录入与 EPG 节目单**：手机扫码即可添加或编辑多份 M3U 订阅与 XMLTV 节目单地址，支持按订阅与播放列表配置自定义 **User-Agent**；支持按频道分组预览（列表停留静音播放预览）、查看当前及后续节目、打开全屏 EPG 节目单以及管理收藏与最近观看。
- **不打断直播的换台体验**：播放界面呼出紧凑频道抽屉（绿色动态音柱标示当前播放频道），支持 **长按预选、松键换台**，浏览频道列表不打断当前画面；播放中支持切源、换音轨与调整画面比例。

<p align="center">
  <img src="docs/screens/player.jpg" alt="播放器实时弹幕状态" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/live.jpg" alt="独立 IPTV 直播" width="47%" />
</p>
<p align="center"><sub>播放器与实时弹幕 · 独立 IPTV 直播与节目预览</sub></p>

### 4. 外观定制、网络代理与配置备份

- **9 套主题皮肤与语言**：提供经典深色与 8 套浅色皮肤（中性雾白、冷调银灰、珍珠白、暖米白、素雾灰、冰川白、浅鼠尾草、柔雾紫），播放器与弹幕保持深色沉浸；换肤可选同步更新桌面图标与 TV 横幅，或保留现有图标立即生效。界面支持 4 档字号（小 / 中 / 大 / 超大）与 9 种语言（跟随系统 + 简中、繁中、英、日、韩、西、法、德）。
- **沉浸轮播屏保**：空闲达到设定时长后自动进入全屏海报轮播（可设是否保持亮屏），按任意键立即返回。
- **全局与分源代理**：支持统一全局 HTTP / SOCKS 代理，也可分别为单条 Emby 线路、单个弹幕源、单个在线字幕源及每份 IPTV 订阅（获取列表与节目单时）指定直连、跟随全局或独立代理。
- **配置备份与运维**：支持通过手机导入导出 JSON 或 **WebDAV** 上传/恢复配置，恢复前可预览并勾选服务器、线路、追剧清单、首页布局、外观、播放、字幕与弹幕等模块；支持节能模式、分类清理缓存（音视频 / 图片 / 字幕 / 弹幕 / 更新包）、可选启动更新检查及开源许可查看。

<p align="center">
  <img src="docs/screens/immersive.jpg" alt="沉浸轮播屏保" width="47%" />
  &nbsp;&nbsp;
  <img src="docs/screens/settings.jpg" alt="设置与外观管理" width="47%" />
</p>
<p align="center"><sub>沉浸轮播屏保 · 设置与个性化管理</sub></p>

---

## 媒体格式

播放 Emby 媒体时优先让电视或盒子直接播放原片，设备不支持时再由 Emby 服务端换封装或转码。播放杜比视界片源需电视硬件支持对应规格。

| 类型 | 支持范围 | 说明 |
| --- | --- | --- |
| **视频** | H.264 / AVC | MP4、M4V、MOV、MKV、TS，兼容性最佳 |
| **视频** | HEVC / H.265 | MP4、MKV、TS，常见 4K、Main10 与 HDR 片源通常可直连 |
| **视频** | AV1、VP8 / VP9 | MP4、MKV、WebM，需设备具备对应硬解或解码能力 |
| **画面** | SDR、HDR10、HDR10+、HLG | 需电视支持对应的 HDR 显示模式 |
| **杜比视界** | Profile 5、8 / 8.1 | 原样交给设备输出，可触发电视杜比视界模式 |
| **杜比视界** | Profile 7 | 未加密单视频轨 MKV（MEL / FEL）支持本地转为 **Profile 8.1** 触发杜比视界（舍弃增强层）；不支持的设备自动回退为 **HDR10** 基础层播放 |
| **杜比视界** | Profile 8.4、4 | 视片源与设备能力而定 |
| **音频** | AAC、AC-3、E-AC-3、MP3、FLAC、Opus、Vorbis、DTS、DTS-HD、TrueHD、ALAC、WMA、PCM | Atmos / DTS:X 透传能力取决于设备与 HDMI / eARC 链路 |
| **封装** | MP4、M4V、MOV、MKV、WebM、TS、HLS | 后缀仅为容器，内部音视频与字幕轨道仍影响能否直连 |

> [!NOTE]
> VC-1、WMV3、ProRes、12-bit 或 4:2:2 / 4:4:4 HEVC，以及 ISO、BDMV、RM / RMVB 更容易触发转码；当分辨率、码率、帧率、音轨或字幕超出设备能力时也会触发转码。转码后可能无法保留杜比视界或 HDR10+ 动态元数据，可在播放中打开 **「媒体信息」** 查看当前是直接播放、直接串流还是服务端转码。

---

## 安装指南

安装包发布在 [Releases](https://github.com/skymei/VisInkAndroidTVRelease/releases)，日常使用建议下载最新的正式版（**Latest Release**）；`Pre-Release` 为测试构建。

> [!IMPORTANT]
> 更新时请**直接覆盖安装**，切勿先卸载旧版，否则会清除已保存的服务器凭证、追剧清单和本地设置。

| 安装包文件名 | 适用芯片 | 说明 |
| --- | --- | --- |
| `VisInk-*-armeabi-v7a.apk` | 32 位 ARM | **绝大多数智能电视与盒子选此包** |
| `VisInk-*-arm64-v8a.apk` | 64 位 ARM | 适用于确认运行 64 位系统的电视 / 盒子 |
| `VisInk-*-universal.apk` | 全架构通用 | 体积较大，仅在不确定芯片架构时使用 |

---

## 运行环境

| 维度 | 最低要求 | 推荐配置 |
| --- | --- | --- |
| **系统** | Android **7.0**（API 24） | Android **12** 或更新版本 |
| **设备** | 带电视桌面与方向键遥控器的电视或盒子（不支持手机与平板） | 常用 1080p 或 4K 智能电视 / 机顶盒 |
| **芯片** | 32 位或 64 位 ARM | 与系统架构匹配（`v7a` 或 `arm64`） |
| **解码** | 支持 H.264 播放 | 支持 H.264 与 HEVC；其余格式以设备实际能力为准 |
| **网络** | 点播可达 Emby，直播可达订阅与频道地址 | 同一局域网，或稳定的远程线路 |
| **存储** | 约 100 MB（单架构包） | 预留适当空间用于封面与播放缓存 |

界面基于 **1080p** 电视大屏设计，完全兼容 **4K** 电视。

---

## 反馈

Android TV 设备与系统实现差异较大，正式版仍可能遇到特定机型的兼容问题。反馈前请确认已更新至最新的正式版 Release。

- 提交问题：[GitHub Issues](https://github.com/skymei/VisInkAndroidTVRelease/issues)
- 邮件联系：[support@visink.cc](mailto:support@visink.cc)

反馈时请尽量附上以下信息以便快速定位：**Android 版本**、**VisInk 版本**、**电视或盒子型号**、**片源封装与编码格式**、**操作步骤**、**预期结果与实际表现**（附带截图或录屏更佳）。
