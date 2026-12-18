---
name: telegram-file-download
description: Telegram 公开频道文件下载——拿到 t.me/<频道>/<消息号> 链接需下载附件时使用，覆盖免登录镜像接口、tdl 登录下载、下载后完整性校验；恋活/KKS 附件优先转 koikatsu-guidelines 的 kktools download。不适用于私密/受限频道（那必须账号登录）。
license: MIT
metadata:
  tags: telegram, download, media, mirror, http
---

# Telegram 公开频道文件下载

适用于从公开 Telegram 频道（`t.me/<channel>/<post>`）下载附件，不绑定具体频道或文件类型。

## 1. 为什么需要

`t.me` 网页预览只渲染文本、缩略图和视频封面，不暴露文件直链。附件存放在 Telegram CDN 上，下载 URL 由账号 `auth_key` 派生，无法凭空构造。因此下载只有两类路径：借第三方镜像账号代下，或用自己的账号经 MTProto 下载。本 Skill 规定这两条路径的选择与实现。

## 2. 先判定链路

**下载前先判定频道可见性，再选路径。**

| 判定项 | 方法 | 结论 |
|------|------|------|
| 公开频道 | `https://t.me/s/<channel>` 能返回帖子列表 | 镜像与 tdl 两条路径都可用 |
| 私密/受限频道 | 上述地址 404 或无内容 | 只能登录账号下载 |
| 单条帖子 | `t.me/<channel>/<post>` 能解析出标题与附件名 | 记录频道名与消息号 |

### 2.1 消息号是下载主键

**任何路径都以 `<channel>` + `<post>` 定位，不从文件名反查消息。**

## 3. 免登录镜像路径

**需要免登录时优先用 telegramdownload.org，tg.i-c-a.su 作备用；两者都失败再走登录路径（第 4 节）。**

### 3.1 telegramdownload.org（首选）

元数据接口：

```http
POST https://telegramdownload.org/api/file-info
Content-Type: application/json

{"url": "https://t.me/<channel>/<post>", "name": "", "turnstileToken": ""}
```

响应 JSON 含 `name`、`size`、`token`；`turnstileToken` 传空字符串即可，无需过验证。

下载接口：

```http
GET https://telegramdownload.org/api/download?url=<原链接>&token=<token>
```

下载后比对 `len(body)` 与元数据 `size`。

### 3.2 tg.i-c-a.su（备用）

直链接口：

```http
GET https://tg.i-c-a.su/media/<channel>/<post>
```

响应 `Content-Type` 为 `application/octet-stream`；文件名从 `Content-Disposition` 取，带 `_<document_id>` 后缀，保存时去掉。

该镜像的 `/json` 元数据只作参考：实测其 `id` 索引会错位（请求某消息却返回同频道其他消息），不要拿 `/json` 的文件名/大小做最终校验；直链也可能出现 `IncompleteRead`（内容截断），以实际字节数为准。

### 3.3 镜像使用约束

**镜像有明确使用限制，超出即被临时封禁。**

| 镜像 | 限制 |
|------|------|
| telegramdownload.org | 每日 15 次；429 表示当日额度用完 |
| tg.i-c-a.su | 15 请求/分钟；仅公开频道；禁止当图床或媒体托管 |

两个镜像都走第三方服务器，敏感文件走登录路径。

### 3.4 镜像失效时的回退

**镜像返回非 200、内容为空或大小不符时，换下一个镜像；两个都失败再走登录路径，不对同一 URL 反复重试。**

### 3.5 媒体组必须取全

**帖子带 `grouped_id` 时，按 `grouped_id` 取全同组成员，不只下 `media` 返回的第一条。**

镜像对媒体组只返回组内第一条。同组成员是连续的 message id：逐条请求 `json/<channel>/?id=<post>`，比对 `grouped_id`，命中的全部下载。

**错误**：只下 `t.me/<channel>/<post>` 指向的那一条，漏掉同组其余文件。

示例：`/KKDOC/6128` 的 `grouped_id` 为 `14188624021747989`，组内成员是 6127 与 6128，两条都要下。

### 3.6 恋活/KKS 场景分叉

**目标为恋活/KKS 附件（KKDOC、KK_archive_modlibrary 等频道，或角色卡/zipmod）时，优先加载 koikatsu-guidelines 并用 `kktools download`；该工具已内置上述镜像 failover 与校验，本 Skill 只作兜底。**

## 4. 登录路径（tdl）

**镜像不可用或需要批量时，用 tdl 以自己账号下载。**

```bash
tdl login -T qr                  # 扫码登录；-T code 用手机号验证码登录
tdl dl -u <t.me 链接> -d <目录>  # 下载指定消息的附件
```

- `--proxy` 是每条命令的全局参数，不持久化：`tdl dl -u <link> --proxy socks5://127.0.0.1:1080`
- 相册/多条消息加 `--group`；需要 HTTP 中转时用 `--serve`
- 登录态保存在本地命名空间，切换账号用 `-n <name>`

## 5. 下载后必须校验

**下载完成后按字节数与压缩包完整性校验，未通过的文件不交付。**

| 校验项 | 方法 | 通过标准 |
|------|------|---------|
| 字节数 | 对比 `Content-Length` 与元数据 `size` | 完全一致 |
| 压缩包 | `zipfile.testzip()` 或 `7z t` | 无错误 |
| 哈希 | SHA-256 与来源提供值比对 | 一致；来源未提供时记录现值 |

### 5.1 网络栈选择

**PowerShell/curl 的 TLS 报 `SEC_E_NO_CREDENTIALS` 时，改用 Python urllib，不重复重试同一命令。**

该错误是本机 Schannel 凭证故障，不是网络故障；Python 的 OpenSSL 栈可绕过。使用系统代理时，urllib 读取 `HTTPS_PROXY` 环境变量。

## 6. 落点约定（Koikatsu 项目）

**下载目标为 Koikatsu / Koikatsu Sunshine 游戏目录时，按游戏内加载位置落位，不把压缩包直接丢进 `mods`。**

游戏只加载 `mods` 下的 `.zipmod`。`zip`、`7z`、`rar` 外包与混在包内的卡片、预览图按类型分别落位。

| 类型 | 判定方法 | 落点 |
|------|---------|------|
| 资源本体 | 扩展名为 `.zipmod` | `<游戏根>\mods\` |
| 角色卡 | 与 zipmod 同帖发布的 png 主图 | `<游戏根>\UserData\chara\female\`（男性 `male\`，旧版 KK 卡 `old\`） |
| 服装卡 | png 内含 `KoiKatuClothes` 或 `KoiKatuClothesS` 数据块 | `<游戏根>\UserData\coordinate\` |
| 场景卡 | png 内含 `KoiKatuScene` 数据块 | `<游戏根>\UserData\studio\scene\` |
| 预览图、说明图 | png 无上述数据块 | 不放进游戏目录；用户指定位置时按指定位置放 |

### 6.1 png 主图默认按角色卡处理

**同一帖子中与 zipmod 一并发布的 png 主图，默认认定为角色卡，直接放入 `UserData\chara\female\`，不逐张询问。**

限制：本默认值只在 Koikatsu 语境生效。其他游戏，或帖子内不含 zipmod 的图片，回到第 6 节表格逐项判定后再落位。

### 6.2 包内变体取舍

**压缩包内含多版本或多引擎变体时，按 `manifest` 的 `guid` 判定是否互为替代。**

- `[KK]` 前缀给旧版 Koikatsu，`[KKS]` 前缀给 Sunshine；目标游戏为 Sunshine 时只取 `[KKS]`
- 同一 mod 存在 v2.2 与 v2.3 时取 v2.3
- 两包 `guid` 相同且仅版本号不同 → 互为替代，只保留最新版
- 两包 `guid` 不同 → 是两个独立 mod，全部保留

判定依据是 zipmod 内 `manifest.xml` 的 `guid`，不是文件名前缀，也不是 `unity3d` 的字节数。

## 7. 快速参考

| 场景 | 做法 |
|------|------|
| 公开频道单文件 | telegramdownload.org 元数据 → 下载 → 校验；失败换 tg.i-c-a.su |
| 恋活/KKS 附件（KKDOC 等） | 加载 koikatsu-guidelines，用 `kktools download` |
| 私密频道 | tdl 登录后 `tdl dl -u <link>` |
| 批量下载 | tdl 配合 `-f result.json` 或 `--group` |
| 镜像被限流 | 停止请求，切换另一镜像或登录路径 |

## 8. 禁止事项

- 禁止用 `t.me/s/` 页面抓文件直链——页面不暴露附件 URL
- 禁止跳过元数据直接下载，无法校验时不得交付文件
- 禁止把第三方镜像当媒体托管或高频抓取
- 禁止把镜像下载的文件当作可信来源，必须先校验完整性
- 禁止对失败的下载 URL 反复重试，先换路径

## 9. 自检要求

每个操作完成后立即自检。

- [ ] 是否先确认频道公开性与消息号？
- [ ] 下载前是否拿到元数据并与实际字节数比对？
- [ ] 下载后是否完成字节数与压缩包完整性校验？
- [ ] 落位前是否判定文件类型并放入对应目录？
- [ ] 代理参数是否只用于登录路径，未写入镜像请求？
