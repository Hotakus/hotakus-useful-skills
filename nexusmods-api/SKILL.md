---
name: nexusmods-api
description: 查询 Nexus Mods 模组、文件与游戏元数据——当需要读取 Nexus Mods（含 Cyberpunk 2077 等游戏）的模组信息、版本号、文件列表或下载元数据时使用；走官方 REST v1 与 GraphQL v2 API，不抓取被 Cloudflare 拦截的网页，不覆盖下载链接生成与任何写操作。
license: MIT
metadata:
  tags: nexusmods, api, graphql, metadata, modding
---

# Nexus Mods 官方 API 只读查询

处理 Nexus Mods 信息时，网页抓取会被 Cloudflare 挑战拦住；官方 API 域名不走网页挑战，是获取模组元数据的唯一稳定通道。本 skill 只覆盖只读元数据查询，不覆盖文件下载与账号写操作。

## 1. 背景与适用范围

2026-12-15 在本机实测（curl.exe，同一出口）：

| 请求 | 结果 |
|------|------|
| `GET https://www.nexusmods.com/cyberpunk2077/mods/11077`（浏览器 UA） | HTTP 403，HTML 标题 `Just a moment...`（Cloudflare 挑战） |
| `GET https://api.nexusmods.com/v1/games/cyberpunk2077/mods/11077.json`（无 key） | HTTP 401，JSON `{"message":"Please provide an authentication method"}` |
| `POST https://api.nexusmods.com/v2/graphql`（匿名） | HTTP 200，返回 JSON 数据 |

> 适用：按模组 ID、游戏域名查模组信息、版本、文件列表、文件大小等元数据。
> 不适用：下载文件、生成 nxm 链接、endorse / track 等任何需要账号的写操作，以及**绕过 Cloudflare 的任何手段**。

## 2. 通道选择

| 需求 | 通道 | 认证 |
|------|------|------|
| 模组基本信息、版本、文件列表、游戏 ID 与模组数 | v2 GraphQL `https://api.nexusmods.com/v2/graphql` | 匿名可用（2026-12-15 实测） |
| 文件 md5、下载链接，或 GraphQL 查不到的 v1 字段 | v1 REST `https://api.nexusmods.com/v1/...` | 必须带 Personal API key |

**禁止把网页当兜底**：网页被拦后不要改用无头浏览器、FlareSolverr、浏览器扩展或让用户手工过 CF 来喂数据；改走 API。GraphQL 查不到某字段时，降级到带 key 的 v1 REST，而不是抓网页。

## 3. v2 GraphQL（首选，匿名只读）

### 3.1 端点与请求头

| 项 | 值 |
|------|------|
| URL | `https://api.nexusmods.com/v2/graphql` |
| 方法 | `POST` |
| 请求头 | `Content-Type: application/json`、带客户端标识的 `User-Agent`（如 `dsh-nexusmods-readonly/1.0`） |
| 文档 | <https://graphql.nexusmods.com/>（官方标注 Work in progress） |

- GraphQL 是单端点查询，参数走 JSON 的 `query` 字段。
- 匿名可用，但它是官方 WIP 端点：字段与类型可能变动，**每次结论都要写明查询日期**。
- 需要下载或 md5 时转 v1 REST（见第 4 节）。

### 3.2 实测可用的查询模板

```powershell
$ua = "User-Agent: dsh-nexusmods-readonly/1.0"

# 模组基本信息（gameId，不是游戏域名）
$q1 = '{"query":"query { mod(modId: 11077, gameId: 3333) { name version fileSize updatedAt } }"}'
curl.exe -sS --max-time 30 -X POST "https://api.nexusmods.com/v2/graphql" -H "Content-Type: application/json" -H $ua --data-raw $q1

# 游戏 ID 与模组总数
$q2 = '{"query":"query { game(domainName: \"cyberpunk2077\") { id name modCount } }"}'
curl.exe -sS --max-time 30 -X POST "https://api.nexusmods.com/v2/graphql" -H "Content-Type: application/json" -H $ua --data-raw $q2

# 某模组的全部文件
$q3 = '{"query":"query { modFiles(modId: \"11077\", gameId: \"3333\") { fileId name version category sizeInBytes date } }"}'
curl.exe -sS --max-time 30 -X POST "https://api.nexusmods.com/v2/graphql" -H "Content-Type: application/json" -H $ua --data-raw $q3
```

> 以上三条已在 PowerShell 7 实测通过（2026-12-15）。GraphQL 字符串字面量只接受双引号，JSON 请求体里写作 `\"`。

- 响应形如 `{"data": {...}}`；出错时是 `{"errors": [...]}`。
- `modFiles` 返回的**直接是数组**，不是 `{"nodes": [...]}`；实测 mod 11077 一次返回全部 954 个文件。
- 实测字段（2026-12-15）：`ModFile` 有 `fileId`、`name`、`version`、`category`、`sizeInBytes`、`date` 等；**没有 `md5` 字段**，md5 走 v1 的 `files.json`。
- 实测结果样例（2026-12-15）：`game(domainName: "cyberpunk2077")` → `id 3333`、`modCount 28808`；`mod(modId: 11077, gameId: 3333)` → `name "Lizzie's Braindances"`、`version "3.26"`。
- `gameId` 与 `domainName` 是两种入参：`mod` / `modFiles` 用数字 ID，`game` 用域名。

### 3.3 参数拼装纪律

- 用临时文件装 JSON 请求体，不要在 shell 里反复转义长 query；写临时文件到 `$env:TMP`，用完即删。
- 只选你需要的字段；字段猜错时 GraphQL 会在 `errors` 里给出具体字段名。
- 先用最小 query 验证连通性，再扩大字段集合。

## 4. v1 REST（需 Personal API key）

### 4.1 Key 与请求头

- 生成页：<https://www.nexusmods.com/users/myaccount?tab=api>，只生成 **Personal** key，不生成用于分发的 key。
- key 存入环境变量 `NEXUS_API_KEY`，脚本里读 `$env:NEXUS_API_KEY`；**禁止把 key 写进文件、回答、日志**。
- v1 必需头：`apikey`、`Application-Name`、`Application-Version`、`User-Agent`、`Accept: application/json`。缺 `Application-*` 头会 401/403。
- AUP（<https://help.nexusmods.com/article/114-api-acceptable-use-policy>）：Personal key 仅限个人使用与测试；公开应用必须向 Nexus Mods 注册；禁止伪装其他应用或批量抓取。

```powershell
$headers = @{
  "apikey" = $env:NEXUS_API_KEY
  "Application-Name" = "dsh-nexusmods-readonly"
  "Application-Version" = "1.0"
  "User-Agent" = "dsh-nexusmods-readonly/1.0"
  "Accept" = "application/json"
}
Invoke-RestMethod -Headers $headers -Uri "https://api.nexusmods.com/v1/games/cyberpunk2077/mods/11077/files.json" -TimeoutSec 30
```

### 4.2 常用 v1 端点

| 目的 | 方法与端点 |
|------|------|
| 游戏列表 | `GET /v1/games.json` |
| 单个模组 | `GET /v1/games/{game_domain_name}/mods/{mod_id}.json` |
| 模组文件列表（含 md5） | `GET /v1/games/{game_domain_name}/mods/{mod_id}/files.json` |
| 文件下载链接 | `GET /v1/games/{game_domain_name}/mods/{mod_id}/files/{file_id}/download_link.json` |

- 以上端点均以 `https://api.nexusmods.com` 为前缀。
- 下载链接的边界：Premium 账号直接返回短时 CDN URL；免费账号必须带网页 `nxm://` 链接里的 `key` + `expires`，而这个链接只能在网页点击生成（网页会被 CF 拦）。因此**免费账号的文件下载不在本 skill 能力内**，遇到时直接告知用户，不要反复试。

## 5. 失败处置

| 现象 | 原因 | 处置 |
|------|------|------|
| 网页 403，`Just a moment...` | Cloudflare 挑战 | 停止抓网页，改用本 skill 的 API 通道 |
| v1 401 `Please provide an authentication method` | 没带 `apikey` 或 key 无效 | 检查 `$env:NEXUS_API_KEY` 与 `apikey` 头是否发出 |
| v1 403 | 缺 `Application-*`/UA 头，或 key 无权限 | 补齐请求头；确认是 Personal key |
| GraphQL 200 但带 `errors` | 字段名/入参拼错，或 schema 已变更 | 读 `errors[0].message`，用最小 query 重试；核对 <https://graphql.nexusmods.com/> |
| HTTP 429 / 限流提示 | 请求过频 | 降频、带真实客户端标识；不循环重试 |
| `data.mod` 为 `null` 或 `data.modFiles` 为空 | modId/gameId 错，或模组已隐藏/删除 | 先用 `game(domainName)` 确认 gameId，再复核 modId |
| 下载链接 401/403 | 免费账号限制或 key 权限 | 向用户说明边界，不再重试 |

## 6. 输出纪律

- 回答里写明数据来自 **Nexus Mods 官方 API**（注明 v1 REST 还是 v2 GraphQL），并带查询日期。
- 文件大小给原始字节值（可附换算）；版本号原样引用，不改写。
- 匿名 GraphQL 是 WIP 端点，不得承诺长期稳定；引用时带上 2026-12-15 的实测语境。
- 区分「实测返回」与「字段文档推断」；未实测的字段先发最小 query 验证再引用。

## 7. 禁止事项

- 禁止抓取 `www.nexusmods.com` 页面；禁止用无头浏览器、FlareSolverr、Byparr、扩展或让用户手工过 CF 来绕过挑战。
- 禁止把 API key 写进文件、命令输出或回答。
- 禁止调用写接口（endorse、track、投票、下载提交等），本 skill 只读。
- 禁止把 `md5` 当作 GraphQL `ModFile` 的字段。
- 禁止用 Default curl UA 伪装成其他官方应用；请求头里的客户端标识要如实。

## 8. 自检要求

- [ ] 只读元数据查询优先走 v2 GraphQL；需要 md5 才走带 key 的 v1 REST。
- [ ] 没有抓取 `www.nexusmods.com` 或用 CF 绕过手段。
- [ ] v1 请求带齐 `apikey`、`Application-Name`、`Application-Version`、`User-Agent`、`Accept`，key 来自环境变量且未外泄。
- [ ] GraphQL `modFiles` 按返回数组解析；没有把 `md5` 写进 GraphQL 字段。
- [ ] 输出标注官方 API 来源、通道（v1/v2）与查询日期。
- [ ] 失败按第 5 节处置，没有循环重试或改用网页抓取。
