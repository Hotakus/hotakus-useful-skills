---
name: everything-search
description: 用 Everything（voidtools）的 ES 命令行按文件名、路径、扩展名、大小、修改时间快速检索 Windows 本机文件——当需要按关键词找本地文件、找大文件、找最近修改的文件、按目录或扩展名筛选时使用；走 es.exe 连接已运行的 Everything 索引，不用于读取文件内容（读内容用 read/grep）。
license: MIT
metadata:
  tags: everything, es, windows, file-search, cli
---

# Everything 文件搜索（ES CLI）

按文件名或路径做全盘检索时，Everything 的实时索引比逐目录遍历快几个数量级。本 skill 覆盖本机已安装的 `es.exe` 用法；不覆盖内容检索与文件读取。

## 1. 环境事实（2026-12-25 本机实测）

| 项 | 值 |
|---|---|
| Everything 主程序 | `C:\Program Files (x86)\Everything\Everything.exe`，版本 `1.4.1.1032`，已运行 |
| ES 可执行文件 | `Get-Command es.exe` 定位（不在 PATH 时查 `$env:USERPROFILE\.local\bin\es.exe`），版本 `1.1.1.40` |
| 连接方式 | ES 通过 IPC 连接正在运行的 Everything 实例（默认实例） |
| 官方文档 | https://www.voidtools.com/zh-cn/support/everything/command_line_interface/ |

## 2. 前置检查

每次会话第一次调用前，先确认 ES 与 Everything 的连通性：

```powershell
es.exe -version                  # 期望输出 1.1.1.40
es.exe -get-everything-version   # 期望输出主程序版本，如 1.4.1.1032
```

- `es.exe` 不在 PATH：先检查 `$env:USERPROFILE\.local\bin\es.exe`；不存在就用 `Invoke-WebRequest` 从官方下载页取 ES。
- 查询返回退出码 8 / 报 “Everything IPC window not found”：Everything 主程序没运行。报告用户后停止，不要空转重试。
- 退出码 9：仅在加了 `-no-result-error` 时表示“没有匹配结果”，不等于故障。

## 3. 核心规则

1. **PowerShell 下多词查询必须加 `-argv`**：PowerShell 会把自己的引号原样传给 ES，引号会被当成搜索文本的一部分，导致带空格的查询静默返回 0 条。把 `-argv` 放在查询串之前，或改用 `-search "<query>"`。实测：`es.exe -n 2 -json -argv 'path:C:\Projects\demo ext:md'` 带 `-argv` 正常返回匹配；去掉 `-argv` 同一查询返回 0 条。
2. **有界检索**：每次调用都带 `-n <num>`，并用 `path:`、`ext:`、`dm:`、`size:` 收窄范围；禁止无界输出整盘结果。
3. **机器解析用 `-json`**：JSON 输出是一个数组，用 `(& es.exe ... -json -argv '<query>' | Out-String) | ConvertFrom-Json` 解析；`-csv` / `-tsv` 同样可用。默认输出是纯文本路径。字段：配合 `-full-path` 时完整路径在 `filename`（没有 `full_path` 字段），`size` 是字节数，`date_modified` 是 Windows FILETIME（100ns 计数，如 `134416029350000000`），不是日期字符串。转换用 `[DateTime]::FromFileTime([int64]$_.date_modified)`；`[datetime]$_.date_modified` 会得到 `0426` 年的错误日期（实测）。路径含中文时不要走管道，见第 8 条。
4. **需要额外列时显式声明**：`-full-path`、`-size`、`-dm` 等；默认只输出文件名。
5. **检查 `$LASTEXITCODE`**：0 表示成功；非 0 时按第 5 节退出码处理。
6. **只按元数据匹配**：ES 用文件名/路径/属性匹配，不读取文件内容；拿到路径后再用 `read` / `grep` 看内容（`content:` 在 1.4 上慢，避免使用）。
7. **Everything 1.4 限制**：`-add-columns`、`-sort length` 等标记 “Requires Everything 1.5” 的选项不可用；只用通用选项。
8. **含中文路径时走文件导出**：ES 1.1.1.40 无 `-utf8` 开关（加它会 `Error 6: Unknown switch.`，退出码 6）；Windows 下从 PowerShell 管道捕获含中文的 stdout 会乱码。改用 `-export-tsv <临时文件>`（或 `-export-json`）导出，再用 `read` 读文件；导出文件带 `Filename / Size / Date Modified` 表头且日期已是可读本地时间。读完删除临时文件。实测 `-n` 与 `-sort dm` 在导出时同样生效。

## 4. 常用查询模板

```powershell
# 最近修改的 20 个 PDF
es.exe -n 20 -sort dm -json -argv 'ext:pdf'

# 指定目录下的 Markdown，排除 node_modules
es.exe -n 30 -json -argv 'path:C:\Projects\demo ext:md !node_modules'

# 先看数量，再决定是否列举
es.exe -argv 'path:D:\Media ext:mp4' -get-result-count
es.exe -argv 'path:D:\Media ext:mp4' -get-total-size

# 大文件（给 -full-path -size -dm 三列）
es.exe -n 20 -sort size -full-path -size -dm -argv 'size:>1gb'

# 今天修改过的文档，无结果时退出码 9
es.exe -n 50 -json -no-result-error -argv 'ext:pdf;docx;xlsx dm:today'

# 结构化解析
$rows = es.exe -n 20 -json -argv 'ext:md dm:today' | Out-String | ConvertFrom-Json
$rows.filename

# 导出完整结果到文件
es.exe -export-json "$env:TMP\matches.json" -argv 'path:C:\Projects ext:ts'

# 含中文路径：导出 TSV 再用 read 读（Windows 下避开管道乱码）
$out = "$env:TMP\es-export.tsv"
es.exe -n 50 -sort dm -export-tsv $out -full-path -size -dm -argv 'ext:clip'
# 然后用 read 工具打开 $out；读完删除该临时文件
```

查询语法要点：

| 写法 | 含义 |
|---|---|
| `ext:pdf;docx` | 多个扩展名 |
| `dm:today` / `dm:7days` / `dm:2026-12-01` | 修改时间 |
| `size:>1gb` / `size:1kb..1mb` | 大小范围 |
| `path:C:\Projects` / `parent:src` | 路径 / 直接父目录 |
| `!node_modules` | 排除词 |
| `regex:^test_.*\.py$` | 正则（也可用 `-regex`） |
| `/ad` / `/a-d` | 仅文件夹 / 仅文件 |
| `dupe:` / `empty:` | 重名 / 空目录 |

常用开关：

| 开关 | 作用 |
|---|---|
| `-argv` | 原生参数传递（PowerShell 多词查询必加） |
| `-search "<query>"` | 把查询串作为整体追加（替代 `-argv`） |
| `-n <num>` | 最多返回条数 |
| `-sort <name\|path\|size\|date-modified\|...>[-ascending\|-descending]` | 排序 |
| `-json` / `-csv` / `-tsv` / `-export-json <file>` | 输出格式 |
| `-export-tsv <file>` | 导出 TSV 文件（表头 `Filename / Size / Date Modified`，日期为可读本地时间；含中文路径时用它） |
| `-full-path` `-size` `-dm` `-dc` `-da` | 增加列 |
| `-regex` `-case` `-whole-word` `-match-path` | 匹配方式 |
| `-timeout <ms>` | 等数据库加载的超时（默认不等待） |
| `-no-result-error` | 无结果时退出码 9 |
| `-instance <name>` | 命名实例（本机默认实例，不要乱加） |

## 5. 退出码

| 码 | 含义 |
|---|---|
| 0 | 成功 |
| 4 | 缺少开关参数或参数非法 |
| 6 | 未知开关 |
| 7 | IPC 查询失败 / 回复无效 |
| 8 | 找不到 Everything IPC 窗口 → Everything 没运行 |
| 9 | 带 `-no-result-error` 且无结果 |

## 6. 禁止事项

- 禁止在 PowerShell 里用裸引号传多词查询；不带 `-argv` / `-search` 的 `'ext:md foo'` 会静默得到 0 条，误判成“没有文件”。
- 禁止不带 `-n` 就输出全盘匹配；先 `-get-result-count` 看规模。
- 禁止用 ES 替代内容检索；`content:` 与 `width:` 等慢函数会让 Everything 阻塞其他查询。
- 禁止在 Everything 未运行时反复重试；直接报告退出码 8。
- 禁止修改 Everything 索引设置、实例名等配置来“修”连接问题。
- 禁止在 ES 1.1.1.40 上使用 `-utf8`（未知开关，退出码 6）；含中文路径时用 `-export-tsv` / `-export-json` + `read`。
- 禁止把 `-json` 的 `date_modified` 当日期字符串或直接 `[datetime]` 强转（FILETIME 会得到 `0426` 年）；用 `[DateTime]::FromFileTime()` 或直接读 `-export-tsv` 的可读日期。

## 7. 自检要求

- [ ] 多词查询是否加了 `-argv`（或改用 `-search`）？
- [ ] 是否带了 `-n` 并用 `path:` / `ext:` / `dm:` 收窄了范围？
- [ ] 是否用 `-json`（或明确列）让结果可解析，并检查了 `$LASTEXITCODE`？
- [ ] 是否区分了 8（Everything 未运行）与 9（无结果）？
- [ ] 拿到路径后是否用 `read` / `grep` 验证内容，而非把 ES 当 grep？
- [ ] 含中文路径的检索是否走 `-export-tsv` + `read`，而不是经 PowerShell 管道（会乱码）？
- [ ] `date_modified` 是否用 `[DateTime]::FromFileTime()` 转换（或直接用 TSV 导出的可读日期）？
