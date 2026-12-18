---
name: dsh-session-ops
description: DSH 会话读取（Agent 视角）——排查失败会话时直接读会话存档与元数据缓存定位错误，或读取其他会话的状态与产出；主体是直接读通道（projcache 元数据 + 多帧 zstd 解压 + 事件分析），装了 session-utils 时另附工具捷径。不覆盖人工 GUI 操作与写操作。
license: MIT
metadata:
  tags: dsh, session, session-read, zstd
---

# DSH 会话读取（Agent 视角）

本 skill 以「直接读会话文件」为主线：无需安装任何插件，本机实测可行。装了 `@qeggs-dev/dsh-session-utils` 时另有工具捷径，见 §5。

## 1. 为什么需要

两个场景卡在同一件事上：读不到别的会话。

- 排查失败会话：要知道它报了什么错、失败在哪一步、当时上下文多大。
- 协同其他会话：要知道对方在做什么、跑完没有、产出是什么。

GUI 只能人看、Markdown 只能人读、ZIP 对模型零可见；直接读存档是本机唯一不依赖插件的通道。

## 2. 直接读会话（默认路径）

### 2.1 定位会话文件

- 会话 id 形如 `session-8ade67da-63b6-455b-b8fa-948cd4a1a499`。
- 存档目录：`$DSH_HOME\sessions\<workspaceKey>\<session-id>\`
  - `workspaceKey` 是工作区路径编码，如 `--C-Users-Hotakus-Documents-deepseek-harness-default-workspace--`。
  - 会话文件：`session.v4.jsonl.zstd`（版本号随 DSH 升级，当前 v4）。
- 元数据缓存：`$DSH_HOME\storages\session_projcache\sessions\<session-id>.json`（JSON 文本，约 1MB）。

找不到时用 glob 在 `$DSH_HOME\sessions` 下按 `session-id` 搜索，不要猜目录。

### 2.2 先读 projcache 判型（成本低，先做）

结构：`record.rows.<字段>`，关键字段：

| 字段 | 内容 | 用途 |
|---|---|---|
| `contextPressure` | `surfaceTokens`、`contextWindow` | 判断上下文是否逼近窗口 |
| `sessionStats` | 轮数、步数、工具调用数、用户消息数 | 判断会话规模与活跃度 |
| `tokenUsage` | 输入/输出 token | 判断成本与增长 |
| `llmRetry` | 最近失败请求 | 判断是否在重试 |
| `maxTokens` | 完成预算 | 计算评审请求总量 |

判型：`surfaceTokens` 接近或超过 `contextWindow` → 优先怀疑评审/请求越窗，再解存档验证。

### 2.3 解压多帧 zstd

本机实测事实：

- 存档是**多帧拼接**：每帧以魔数 `28 B5 2F FD` 开头；Node 流式解压只输出首帧（约 246 字节后报 `Unknown frame descriptor`）。
- Windows 没有 `zstd` 命令；Python 3.12 没有 `zstandard` 模块。

**首选 Bandizip（装了就用它）**：`bz.exe`（Bandizip 控制台版，7.47 实测）。`bz` 在 PATH 中时直接调用；不在时用 `Get-Command bz.exe` 或安装目录定位，不要在脚本里写死盘符与目录。单命令解多帧：

```
bz x -y -o:<输出目录> <session.v4.jsonl.zstd>
```

实测 11.6MB 存档 0.3 秒解出 38MB JSONL（15,572 行，首尾完整）。输出目录必须用 `-o:` 指定，解出的文件名同存档名去掉 `.zstd`。

**没有 Bandizip 时用 Node 逐帧脚本**（22.15+）：按魔数切帧、逐帧 `zlib.zstdDecompressSync`、容错跳过失败帧。

脚本（Node，临时文件执行，用完删除）：

```js
const fs = require("fs"), zlib = require("zlib");
const buf = fs.readFileSync(process.argv[2]);
const magic = Buffer.from([0x28, 0xb5, 0x2f, 0xfd]);
const cuts = [];
let i = buf.indexOf(magic);
while (i >= 0) { cuts.push(i); i = buf.indexOf(magic, i + 4); }
const parts = [];
for (let k = 0; k < cuts.length; k++) {
  const s = cuts[k];
  const e = k + 1 < cuts.length ? cuts[k + 1] : buf.length;
  try { parts.push(zlib.zstdDecompressSync(buf.subarray(s, e))); } catch {}
}
fs.writeFileSync(process.argv[3], Buffer.concat(parts));
```

实测基线：11.6MB 存档 → 9218 帧全部解压 → 37.5MB JSONL；另一会话 8788 帧 → 35.5MB。

### 2.4 分析事件

JSONL 每行一个事件，排查关键类型：

| type | 用途 |
|---|---|
| `tool/result` | `data.message.isError=true` 为失败；`data.error.name` 是错误名 |
| `tool/call` | 工具名与参数 |
| `approval/asked` | 评审或权限拦截 |
| `step/start` / `step/end` | 轮次与步进 |
| `assistant/message` | 模型输出与推理 |
| `session` | 会话头 |

统计口径：

- isError 的 `tool/result`：总数、按 turn/step/seq 的分布、错误名分布。
- `AutoReviewFailedError`：首次/末次 seq，以及错误原文里的 `messages + completion > window` 数值。
- 其它错误（`ToolTimeoutError`、请求 400 等）单独统计。

### 2.5 常见错误形态（本机实测）

- 评审越窗：`Error: Auto review of tool "X" failed; its body was not executed: auto-review: reviewer ended with error CONTEXT_WINDOW_EXCEEDED: ... requested 1049202 tokens (793202 in the messages, 256000 in the completion)`。判定式：`messages + completion > contextWindow`。
- 工具超时：`Error: tool call timed out after 30000ms`，`error.name=ToolTimeoutError`。多发生在长任务或网络探测。

## 3. 结论输出

- 先结论，后证据：会话 id、seq、错误原文一行。
- 分层标注：「直接观测」（解压出的错误原文与数值）与「推断」（如为什么会触发该请求）。
- 结论必须给时间线：首次出现与末次出现的 turn/step/seq。
- 读不到时停手说明卡点，换关键字或换事件类型重扫，不补猜。

## 4. 协同其他会话

- 读状态：按 2.1 找目录，2.2 读 `sessionStats`。
- 读产出：2.3 解压后取末尾若干事件里的 `assistant/message`。
- 需要对方继续：装了 session-utils 用 `session_send`；没有则让用户转达。

## 5. 工具捷径（装了 @qeggs-dev/dsh-session-utils 时）

- `session_list` / `session_exists` / `session_info` / `session_search` / `session_wait`。
- `session_search` 没有 `session_id` 参数：按 `workspace_id` 或全局扫描，结果按会话分组。
- 每次调用必须带 `description`（≤500 字符、无换行）。
- 未安装时不要为读取去安装插件——直接读通道已覆盖。

## 6. 禁止事项

- 禁止为读取会话安装插件；直接读通道不需要。
- 禁止用流式 zstd 解压整份存档（只出首帧）。
- 禁止把 GUI 导出的 Markdown/ZIP 当作读取结果。
- 禁止在结论里写没有证据的错误类型或数值。

## 7. 自检要求

- [ ] 先看了 projcache 的 `surfaceTokens` 与 `sessionStats` 吗？
- [ ] 解压用的是逐帧魔数切分，而不是流式解压吗？
- [ ] 统计了 isError 事件分布与错误原文吗？
- [ ] 结论写了 seq/turn/step 与错误数值吗？
