# VisInk Android TV 深链（Deep Link）调用指南

用 TVQuickActions Pro 等按键映射工具，可以把遥控器按键绑定到 VisInk 的 13 个入口。建议先用 `visink://live` 测试，它无需登录，也不用填写任何参数。

> **版本要求**　VisInk Android TV 2.0.0 或更高版本。

## 配置遥控器按键

选择发送 **Activity Intent**，按下表填写并保存。切换目标页面时，只需更换 Data 里的完整 URI。

| 字段 | 填写内容 |
| --- | --- |
| Action（动作） | `android.intent.action.VIEW` |
| Package（包名） | `com.skymei.visink`，建议指定，避免其他应用接管同名协议 |
| Data（数据 URI） | 例如 `visink://live`，直接粘贴，无需引号 |
| Category（类别） | 留空或填 `android.intent.category.DEFAULT`。不支持 `android.intent.category.BROWSABLE` |
| Class / Component（组件） | 通常留空。工具要求填写类名时，用 `com.skymei.visink.ui.navigation.DeepLinkActivity` |
| MIME Type（类型） | 留空，指定类型会被拒绝 |
| Extras（附加参数） | 留空，VisInk 会忽略这些字段。所有参数都写在 Data 里 |

## 13 个入口

表中的 URI 可直接用作 Data。**带 ID 的示例只演示格式**，使用前请换成自己的 ID。无参数时，末尾不要加 `?` 或 `/`。搜索页和全部搜索结果都可以[指定搜索类型和聚合范围](#搜索类型和聚合范围)。

| 目标 | 参数 Key | 完整 URI 示例 | 需要登录 |
| --- | --- | --- | --- |
| 首页 | 无 | `visink://home` | 是 |
| 搜索页 | 可选 `scope`、`aggregate` | `visink://search` | 是 |
| 全部搜索结果（搜索“三体”） | 必填 `q`，可选 `scope`、`aggregate` | `visink://search?q=%E4%B8%89%E4%BD%93` | 是 |
| 我的 | 无 | `visink://mine` | 是 |
| 直播频道列表 | 无 | `visink://live` | 否 |
| 直播订阅列表 | 无 | `visink://live/subscriptions` | 否 |
| 节目单 | 无 | `visink://live/epg` | 否 |
| 播放指定频道 | `subscriptionId`、`channelId` | `visink://live/play?subscriptionId=abc-123&channelId=456` | 否 |
| 影片或剧集详情 | `itemId` | `visink://detail?itemId=123` | 是 |
| 人物详情 | `personId` | `visink://person?personId=456` | 是 |
| 媒体库分类 | `libraryId` | `visink://library?libraryId=789` | 是 |
| 设置 | 无 | `visink://settings` | 否 |
| 播放点播内容 | `itemId` | `visink://play?itemId=123` | 是 |

需要登录的入口使用 VisInk 当前选中的服务器和账号。未登录时会进入欢迎页，登录后请再按一次快捷键。

## 参数格式与取值

参数都用文本传递。第一个参数写成 `?key=value`，后续参数用 `&` 连接，顺序不限。参数名区分大小写，每个 Key 只能出现一次。只接受对应入口列出的参数，未标明可选的参数均为必填。

| Key | 值的格式和来源 | 参数示例 |
| --- | --- | --- |
| `q` | 搜索词，按 UTF-8 编码。解码并去除首尾空白后，长度为 1 至 128 个 UTF-16 代码单元 | `q=%E4%B8%89%E4%BD%93` |
| `scope` | 可选枚举，`name` 搜作品（片名或系列名），`actor` 搜人物（演员名）。默认 `name` | `scope=actor` |
| `aggregate` | 可选布尔值，`true` 聚合搜索，`false` 只搜当前服务器。省略时沿用应用内开关 | `aggregate=false` |
| `itemId` | 当前服务器上的电影、剧集或单集 ID，详情和播放共用 | `itemId=123` |
| `personId` | 当前服务器上的人物 ID | `personId=456` |
| `libraryId` | 当前账号在首页可访问的媒体库 ID | `libraryId=789` |
| `subscriptionId` | 这台电视上 VisInk 保存的直播订阅 ID | `subscriptionId=abc-123` |
| `channelId` | 上述订阅内的频道 ID | `channelId=456` |

五个 ID 的格式相同，均须完整匹配 `[A-Za-z0-9_-]{1,128}`。只允许 1 至 128 个英文字母、数字、下划线或连字符。请保留原始大小写和前导零，例如 `ch_01`、`00123`。

### 搜索类型和聚合范围

**是否传 `q` 决定打开哪个页面。** 省略 `q` 会打开搜索页，等你输入关键词。传入非空 `q` 会直接打开全部搜索结果。两种用法都可以单独或同时传 `scope` 和 `aggregate`，取值均为小写。

| 按键用途 | Data 填写示例 |
| --- | --- |
| 打开搜索页，默认搜作品，沿用应用内聚合开关 | `visink://search` |
| 打开搜索页，预选「演员」 | `visink://search?scope=actor` |
| 打开搜索页，预选「作品」，只搜当前服务器 | `visink://search?scope=name&aggregate=false` |
| 打开搜索页，预选「演员」并开启聚合搜索 | `visink://search?scope=actor&aggregate=true` |
| 按片名搜索“三体”，只搜当前服务器 | `visink://search?q=%E4%B8%89%E4%BD%93&scope=name&aggregate=false` |
| 按演员名搜索“成龙”，聚合搜索已保存的服务器 | `visink://search?q=%E6%88%90%E9%BE%99&scope=actor&aggregate=true` |

`aggregate=true` 会将搜索词发给已保存的服务器，当前服务器优先，最多搜索 5 台。链接只为这次进入搜索设置范围，**不会改写全局聚合搜索开关**。从全部结果返回搜索页会保留这次的关键词、类型和范围。下次用不带 `aggregate` 的链接进入时，重新读取应用内设置。

### 搜索词怎么编码

只编码参数值，VisInk 只解码一次。空格可用 `%20` 或 `+`，字面加号用 `%2B`，搜索词中的 `&` 用 `%26`。

| 想搜索的内容 | Data 填写示例 |
| --- | --- |
| 三体 | `visink://search?q=%E4%B8%89%E4%BD%93` |
| Star Wars | `visink://search?q=Star%20Wars` |
| C++ | `visink://search?q=C%2B%2B` |
| A & B | `visink://search?q=A%20%26%20B` |

### 点播 ID 从哪里取

以 Emby 为例，在网页端打开对应的影片、人物或媒体库，查看页面地址中的对象 ID，也可以使用服务器返回的对应对象的 `Id` 字段。只复制 ID 值。切换服务器或账号后，请确认新账号仍可访问目标内容。

- **详情**　传入单集的 `itemId` 时，会打开所属剧集的详情并定位到该集。
- **播放**　想播放指定一集，传入该集的 `itemId`。传入整部剧的 ID 时，沿用首页选集规则，优先播放下一集，没有下一集时尝试第一集。

### 直播 ID 怎么用

指定频道时，`subscriptionId` 和 `channelId` 必须同时提供，并且能在这台电视的同一份订阅中找到。它们是 VisInk 内部标识，不能用频道序号、频道名称、订阅地址或播放地址代替。

**当前界面暂未提供复制这两个 ID 的功能。** 如果手头没有 ID，可以先绑定 `visink://live` 打开频道列表，或绑定 `visink://live/epg` 打开节目单。节目单优先使用上次选中的有效订阅，其次使用首个可用订阅。没有订阅时会打开直播订阅列表。

## 用 ADB 验证

连接电视后，在电脑终端执行以下命令。保留内外两层引号，避免设备端 shell 把 `&` 当成命令分隔符。最后两条需先替换示例 ID。

```sh
# 打开直播频道列表
adb shell "am start -W -a android.intent.action.VIEW -p com.skymei.visink -d 'visink://live'"

# 聚合搜索演员“成龙”
adb shell "am start -W -a android.intent.action.VIEW -p com.skymei.visink -d 'visink://search?q=%E6%88%90%E9%BE%99&scope=actor&aggregate=true'"

# 打开影片详情
adb shell "am start -W -a android.intent.action.VIEW -p com.skymei.visink -d 'visink://detail?itemId=123'"

# 播放指定频道
adb shell "am start -W -a android.intent.action.VIEW -p com.skymei.visink -d 'visink://live/play?subscriptionId=abc-123&channelId=456'"
```

## 按键没有打开目标页面时

先确认安装的版本支持深链，工具发送的是 Activity Intent。请勿使用浏览器打开链接或直接启动内部页面。ADB 显示启动成功只表示系统已把 Intent 交给应用，仍需在电视上确认实际打开的页面。

| 无效示例 | 原因与修正 |
| --- | --- |
| `visink://home/` | 多了末尾的斜杠，改用 `visink://home` |
| `visink://search?q=` | 搜索词为空。只打开搜索页时，去掉整个 `?q=` |
| `visink://search?scope=person` | 搜人物请用 `scope=actor`，搜作品请用 `scope=name` |
| `visink://search?aggregate=1` | 聚合开关只接受小写的 `true` 或 `false` |
| `visink://detail?itemID=123` | 参数名大小写错误，应为 `itemId` |
| `visink://play?itemId=1&itemId=2` | 参数重复，只保留一个 `itemId` |
| `visink://live/play?channelId=456` | 缺少频道所属的 `subscriptionId` |
| `visink://live/epg?subscriptionId=abc-123` | 节目单自动选择订阅，请去掉参数 |

完整 URI 最长 2048 个 UTF-16 代码单元，协议、路径和参数名请按表中大小写填写。不支持 `#` 片段、控制字符或无效编码。格式正确仍打不开时，请检查当前账号的访问权限，或确认订阅和频道仍然存在。

**使用范围**　深链不提供登录、编辑订阅或更新图标的入口，也不接收账号凭证、服务器地址或外部播放 URL。设备上的其他应用也可以发起这些调用。播放链接会直接尝试起播，并按正常播放流程记录观看进度。
