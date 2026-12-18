---
name: reddit-archive-search
description: 检索 Reddit 帖子与评论——当需要按 subreddit、作者、关键词或时间范围查询 Reddit 内容，或读取某帖的评论树时使用；走 Arctic Shift 公开档案 API（免 key），不适用于 Reddit 发帖、回复、投票等写操作。
license: MIT
metadata:
  tags: reddit, archive, api, research
---

# Reddit 档案检索（Arctic Shift）

本 skill 只覆盖一件事：用 Arctic Shift 的公开档案 API 读 Reddit 的帖子与评论。Reddit 自身的匿名读取已被登录墙拦死，不要指望 `platform_search(reddit)` 或抓 reddit 页面。

## 1. 背景

Reddit 于 2026-05-28 关闭未认证 `.json` 接口、2026-06-30 起 old Reddit 要求登录。DSH 内置 `platform_search(platform="reddit")`（dsh-free-search 插件）仍请求 `old.reddit.com/search.json`，会被重定向到 `login/?reason=lor2` 后返回 404；`web_fetch` 抓 reddit 页面返回登录页或被 network-security 拦截。

Arctic Shift 是社区维护的 Reddit 公开档案，免费、免注册、免 API key，直接 GET 即可。它是第三方档案，不是 Reddit 官方授权接口。

| 项 | 值 |
|------|------|
| Base URL | `https://arctic-shift.photon-reddit.com` |
| 文档 | <https://github.com/ArthurHeitmann/arctic_shift/tree/master/api>（README 即完整参数表） |
| 状态页 | `https://status.arctic-shift.photon-reddit.com` |
| 交互搜索页 | `https://arctic-shift.photon-reddit.com/search` |
| 响应 | JSON，`{"data": [...]}` |

## 2. 核心规则

**2.1 只走档案 API，不碰 Reddit 匿名端点。**

不要调用 `platform_search(platform="reddit")`，也不要 GET `old.reddit.com/search.json` 或 `www.reddit.com/...json`——这两条在当前网络下必然失败。

**正确**：

```powershell
curl.exe -sS --max-time 30 "https://arctic-shift.photon-reddit.com/api/posts/search?subreddit=esp32&query=ota&limit=10"
```

**错误**：

```powershell
curl.exe -sS "https://old.reddit.com/search.json?q=ota"   # 匿名 .json 已被关闭，重定向到登录页后 404
```

**2.2 先定位帖子，再取正文，按需展开评论树。**

| 目的 | 端点 | 关键参数 |
|------|------|------|
| 搜帖子 | `/api/posts/search` | `subreddit`、`author`、`query`、`title`、`after`、`before`、`limit`、`sort`、`fields` |
| 搜评论 | `/api/comments/search` | `subreddit`、`author`、`link_id`、`parent_id`、`body`、`after`、`before`、`limit` |
| 某帖评论树 | `/api/comments/tree` | `link_id`（必填，如 `t3_x8i09x`）、`limit`（1–25000，默认 50）、`start_breadth`、`start_depth`（默认 4） |
| 按 ID 回查 | `/api/posts/ids`、`/api/comments/ids` | `ids`（逗号分隔，最多 500） |

```powershell
# 帖子列表
curl.exe -sS --max-time 30 "https://arctic-shift.photon-reddit.com/api/posts/search?subreddit=esp32&after=2026-11-01&limit=10&sort=desc"
# 某帖的评论树
curl.exe -sS --max-time 40 "https://arctic-shift.photon-reddit.com/api/comments/tree?link_id=t3_x8i09x&limit=200"
```

**2.3 用 shell 的 HTTP 客户端，不用 DSH 的 `web_fetch`。**

DSH `web_fetch` 经插件代理抓这个域名会失败（实测 2026-12-15 返回 `direct HTTP 400` / challenge 页）；`curl.exe` 与 `Invoke-RestMethod` 直接请求正常（实测 HTTP 200）。请求里不要带多余的自定义头，按默认即可。

**2.4 输出时标注来源与时效边界。**

回答里写明数据来自 Arctic Shift 档案 API，并指出它是非官方档案、可能滞后。不要把它说成 Reddit 实时页面。

## 3. 参数与取值

### 3.1 搜索端点的通用参数

| 参数 | 取值 | 说明 |
|------|------|------|
| `author` | 用户名（不带 `u/`） | 按作者过滤 |
| `subreddit` | 版名（不带 `r/`） | 按版块过滤 |
| `after`、`before` | ISO 8601、epoch 秒/毫秒、相对时间（`7d`、`1year`） | 发布时间范围 |
| `limit` | 1–100 的整数，或 `auto` | 默认 25；`auto` 返回 100–1000（看服务器余量） |
| `sort` | `asc` / `desc` | 按 `created_utc` 排序 |
| `fields` | 逗号分隔的合法字段名 | 缩小响应体积 |
| `md2html` | `true` / `false` | 附加自动生成的 HTML 字段 |

帖子检索的 `query` 同时搜 `title` 与 `selftext`；`title`、`selftext` 单独用只与 `author` 或 `subreddit` 搭配生效。评论检索的 `body` 同理只与 `author`、`subreddit`、`link_id`、`parent_id` 搭配生效。

### 3.2 `fields` 的合法取值

- 帖子与评论通用：`author`、`author_fullname`、`author_flair_text`、`created_utc`、`distinguished`、`id`、`retrieved_on`、`subreddit`、`subreddit_id`、`score`
- 帖子：`crosspost_parent`、`link_flair_text`、`num_comments`、`over_18`、`post_hint`、`selftext`、`spoiler`、`title`、`url`
- 评论：`body`、`link_id`、`parent_id`

**正确**：

```powershell
curl.exe -sS "https://arctic-shift.photon-reddit.com/api/posts/search?subreddit=esp32&limit=1&fields=id,title,created_utc,score,num_comments"
```

**错误**：

```powershell
curl.exe -sS "https://arctic-shift.photon-reddit.com/api/posts/search?subreddit=esp32&limit=1&fields=id,title,permalink"   # permalink 不是合法字段，实测返回 400
```

帖子的链接自己用 ID 拼：`https://www.reddit.com/comments/<id>`（或 `https://www.reddit.com/r/<subreddit>/comments/<id>/`）。

### 3.3 评论树返回

返回嵌套结构，节点 `kind` 为 `t1`（评论）或 `more`（被折叠）。`more` 节点的 `children` 是折叠掉的评论 ID 列表；调大 `limit` 或 `start_breadth` / `start_depth` 可展开。拿不到全部时报告"被折叠"，不要假装完整。

## 4. 失败处置

| 现象 | 原因 | 处置 |
|------|------|------|
| 429 | 动态限流 | 读 `X-RateLimit-Reset`（剩余秒数）或 `X-RateLimit-Reset-At`（时间戳），等到再发；不要循环重试 |
| `Query timed out` | 过滤条件太少或组合未优化 | 加 `after`/`before`/`subreddit`/`author` 缩范围、降 `limit`；重试一次可能因缓存命中而成功 |
| 400 `'xxx' is not a valid field` | `fields` 里塞了未公开字段（如 `permalink`） | 删掉该字段或换 3.2 里的合法字段 |
| `data` 为空 | 档案未收录或关键词太窄 | 放宽关键词/时间，或换 `query` 写法 |
| `web_fetch` 400 / challenge | DSH fetch 通道不适配 | 改用 `curl.exe` |
| 抓 reddit 页面 404 / 登录页 | 登录墙 | 放弃该路子，改本 skill |

## 5. 边界与禁止事项

> Arctic Shift 未获 Reddit 正式授权，配套插件 README 声明仅限个人研究，禁止转售或用于训练。引用时保留这一边界说明。

- 禁止调用 `platform_search(platform="reddit")` 或 `old.reddit.com/search.json` 作为检索通路。
- 禁止把 Arctic Shift 的数据称为 Reddit 官方数据或实时数据。
- 禁止在 `fields` 里写未公开字段（如 `permalink`）。
- 禁止对 429 盲目重试；禁止用大量宽泛请求把 API 当爬虫打（批量采集改用作者的月度 dump）。
- 发帖后约 36 小时内 `score`、`num_comments` 等仍是入库初值（1 或 0），超过约 36 小时才追平；引用刚发的新帖数据时必须说明。
- 不要携带任何 cookie 或登录凭据；该 API 只需匿名 GET。

## 6. 自检要求

- [ ] 请求的是 `https://arctic-shift.photon-reddit.com/api/...` 的 GET 端点，而不是 `platform_search(reddit)` 或 old.reddit.com。
- [ ] 带上了收敛参数（subreddit / author / query / after / limit），没有无边界的宽查询。
- [ ] 用 `curl.exe` 或 `Invoke-RestMethod`，没用 `web_fetch`。
- [ ] `fields` 只用了合法字段。
- [ ] 回答里标注了来源（Arctic Shift）和"非官方档案、可能滞后"。
- [ ] 遇到 429 / 超时按处置表处理，没有盲重试。
