---
name: pixcall
description: 读写 Pixcall 图库——搜索、查看、移动条目，整理文件夹、标签与标签组，或排查 Pixcall MCP 与本地 HTTP API 的读写行为时使用。不覆盖 Pixcall 安装与界面设置。
license: MIT
metadata:
  tags: pixcall, mcp, library, tagging, api
---

# Pixcall 图库读写

Pixcall 的 MCP 工具与本机 `/api/v1` 操作同一份本地图库。官方 `SKILL.md` 约束 MCP 工具的选择与用法；本 skill 在同一套规则下补充 Pixcall 0.9.7 实测到的返回码、读延迟与分页坑。写操作按回读终态验收，不以返回码或单次列表当成功。

## 1. 适用范围与入口

- 适用：用户问 Pixcall 图库内容；搜索、查看、移动、归类条目，维护文件夹、标签与标签组。
- 不适用：安装或升级 Pixcall、修改 DSH 的 MCP 配置、修改应用界面设置。
- 开始操作前，先读当前库信息（MCP `get_current_library`）确认当前库。
- MCP server 可用时，不搜索本地文件系统来寻找 Pixcall 图库数据。读取 MCP 工具定义或 `/api/v1/openapi.yaml` 不属于查找图库数据。
- 工具参数、过滤运算符、响应字段与文件内容限制以对应 MCP 工具的 schema 与 description 为准。

## 2. 工具选择与连接

### 2.1 MCP 工具

- 在 DSH 中按需调用 `mcp__pixcall__load_tools` 加载本次要用的 `mcp__pixcall__*` 工具；零散读写走 MCP。
- 条目工具：`list_entries`、`search_entries`、`count_entries`、`get_entry`、`get_entry_path`、`get_entry_links`、`create_file`、`update_entry`、`trash_entry`、`restore_entry`、`delete_entry`、`add_entry_tags`、`remove_entry_tag`。
- 文件夹、看板、标签、标签组使用对应的资源专用工具；应用、当前库、能力与当前选区使用 service-level 工具。
- 用户提到“当前选中”时，先用匹配的 selected-ID 工具取得选中对象，再执行动作。
- 文件夹的创建、改名、移动使用 Folder 工具；**没有 `delete_folder`**。删除文件夹使用 Entry 工具的 `trash_entry` 或 `delete_entry`，文件夹属于 folder-type entry。

### 2.2 本地 REST（批量或校验时）

- 地址：`http://127.0.0.1:22510/api/v1`；端口以 `%LOCALAPPDATA%\Pixcall\server.port` 为准。契约：`GET /api/v1/openapi.yaml`。
- 鉴权：从 `C:\Users\Hotakus\.dsh\.credentials.yaml` 的 `PIXCALL_API_KEY` 取值，去掉 YAML 引号后放入 `Authorization: Bearer <key>`。禁止打印或写入回复、日志、普通文件。
- 单条回读：`GET /entries/{id}`；标签与文件夹也各有单条 GET 端点。写操作的 REST 路径与 MCP 共享同一后端。
- 标签增量：增加用 `POST /entries/{id}/tags`，移除用 `DELETE /entries/{id}/tags/{tag_id}`。禁止用整条 entry PATCH 去替换标签数组。
- 写调用异常时先按 §4.1 回读，不直接重放写请求。

## 3. 官方使用规则

| **规则** | **执行方式** |
|------|------|
| 分页 | MCP 集合工具用 `limit` + `cursor`；要全部结果就继续到 `next_cursor` 不存在。 |
| 计数 | 只需要总数时用 count 工具，不为计数而翻页；`count_entries` 禁止同时传 `q` 与 `filters`。 |
| 文件 | 小文件用 `create_file`；大文件复制或移动到当前库的 resource 文件夹，让 Pixcall 自动导入，禁止改用 Base64 发送。 |
| 永久删除 | 视为不可逆；必须取得用户明确确认，优先用 `trash_entry`。 |
| 标签增量 | 用 `add_entry_tags` 或 `remove_entry_tag`；禁止用会替换整个标签集的 `update_entry`。 |
| 过滤表达式 | `filters` 的语法与字段按各 MCP 工具 schema 中的公开定义执行。 |

## 4. 本机实测的坑（Pixcall 0.9.7，2026-12-21）

> 以下为直接观测到的行为；升级 Pixcall 后先复测再沿用。

### 4.1 写操作可能报 404 但已生效

**写入响应不是结果；按回读终态验收。** `update_entry` 等写调用出现过 `not_found: HTTP 404: entry not found`，但目标字段已经改变（如 `parent_id`）。

- 收到 404 或 `not_found`：先 `get_entry` / `GET /entries/{id}` 读取目标字段；已是期望值就按成功处理，禁止重放同一个写请求。
- 仍为旧值才排查后重试；创建类请求重试前先查重，防止重复创建。

### 4.2 写后立刻读列表可能得到旧值

**写完立刻读列表、计数或 `file_count`，可能仍是旧值。** 标签创建、删除与分组后，单读 `list_tags` 曾短暂与单条结果不一致。

- 单条验收用 `get_entry` 或单条 GET 回读；列表与汇总数用于稍后的对账。
- 第一次列表没变不能判写失败，更不能直接重放写；轮询到稳定或对比前后快照后再判定。

### 4.3 REST 分页的 `has_more` 会夸大完成度

**REST 单页最多 20 条，`has_more` 可能在还有结果时为 false。** 实测 `/entries/search` 的返回条数被封顶；一个有 21 项的文件夹，`has_more=false` 时仍拿不全。

- 要穷举：按文件夹、大小等条件分桶，直到每桶少于 20 条；按 entry id 去重，再与 `/entries/count` 及全部 `file_count` 合计对账。
- 文件夹过滤包含子文件夹。逐层累加 `file_count` 会重复计数；从顶层汇总后不得再重复累加子孙文件夹。
- MCP 集合工具按官方口径使用 `limit` + `cursor` 直到 `next_cursor` 不存在；REST 的 `has_more` 行为不能外推到 MCP。

### 4.4 回收站里的文件夹仍可能出现在无 q 的列表里

**文件夹进回收站后，REST 无 `q` 的 `list_folders` 仍可能返回该记录；按旧 id `get_entry` 也仍会返回记录且 `is_deleted` 为 false。**

- 验证目录是否还在：看 `list_folders(q=...)` 的过滤结果，不靠单条 GET 判活。
- 删除文件夹前确认 `file_count == 0`；经 Entry 的 `trash_entry` 或 REST 的 entry trash 入口操作，不存在的 `delete_folder` 禁止调用。永久删除须用户明确确认。

## 5. 批量写的固定流程

1. 写前读取现状，记录待改对象的 ID 与旧值，保存快照（内存或临时文件，用完删除）。只读查询不需要批准；写操作必须已获用户批准。
2. 小批分步写；每个对象的期望变更必须能由回读验证。
3. 写后逐条回读目标字段；异常响应按 §4.1 先回读，不直接重试。
4. 对账：`/entries/count`、去重后的条目集合、活跃文件夹的 `file_count` 合计、标签关联总数必须能互相对上；不该动的字段保持旧值。
5. 标签合并：先给旧标签命中的每条 entry 增加目标标签并回读确认，再用 `remove_entry_tag` 去掉旧标签，最后才删除旧标签。
6. 用户只批准分类或移动时，不顺手改标签、描述或文件内容。

## 6. 禁止事项

- 禁止用返回码、单次列表结果或 `has_more=false` 判成功或判穷尽。
- 禁止在收到 404 后不回读就重试同一个写；禁止未查重就重试创建。
- 禁止调用不存在的 `delete_folder`。
- 禁止用 `update_entry` 替换整个标签集。
- 禁止把各层文件夹的 `file_count` 直接相加，子目录会被重复计数。
- 禁止未经用户批准写入或删除；没有明确确认禁止永久删除。
- 禁止打印、回显或写入 API key。

## 7. 自检要求

- [ ] MCP 可用时先走 MCP，未为图库数据搜索本地文件系统。
- [ ] 参数、过滤器与字段按对应工具 schema 定义。
- [ ] 写后用 `get_entry` 或单条 GET 回读目标字段；遇到 404 先回读，不忙着重试。
- [ ] 列表或计数有延迟时，等到稳定并与前后快照对上。
- [ ] REST 穷举已处理 20 条封顶、`has_more` 提前 false、子文件夹包含与按 ID 去重。
- [ ] 删除文件夹走 Entry 回收站入口；永久删除有明确确认。
- [ ] 标签用增量接口；删除旧标签前已确认所有旧条目的新标签。
- [ ] 批量写前有快照，写后有对账。
- [ ] 输出与文件中没有 API key。

## 8. 来源与维护

- 底稿：Pixcall 0.9.7 内置 `SKILL.md`（`export-mcp-skill`，2026-12-21 取自 `G:\SoftWares\Pixcall\resources\app.asar` 的 preferences renderer）。
- 补充：同版本上的实测坑与验收流程（2026-12-21）。Pixcall 升级后重新验证 §4 的每一条，再修改本文。
