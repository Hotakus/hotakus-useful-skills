---
name: naming-guidelines
description: 命名规范——为程序、项目、包、命令行子命令与参数、函数、变量命名时，按主谓宾结构表达意图并保持术语一致。适用于 CLI 工具、库与脚本的命名设计。
license: MIT
metadata:
  tags: naming, cli, api, convention
---

# 命名规范

适用范围：程序/项目/包、命令行子命令与参数、函数与变量、模块与文件。不覆盖 UI 文案与翻译风格。

## 1. 背景

命名错位的代价是长期的：一个叫 `get` 的命令既可能是下载也可能是读取，一个叫 `data` 的参数没人知道是哪个 data。主谓宾结构让名字自带语义——谁（主语）对什么（宾语）做什么（谓语），读一遍就懂。

## 2. 主谓宾结构

**名字读作一句主谓宾：谓语是动词，宾语是对象；主语由上下文决定，不写进名字。**

- 上下文已经明确了主语，名字里不再重复：`media-tools parse <file>` 里主语是 media-tools，命令名只写谓语 `parse`，不写 `media-tools-parse`
- 一个动作只用一个动词（见第 5 节）
- 宾语具体到对象类型：`parse_file`，不是 `parse_data`

**正确**：

```python
def parse_config(path):        # 谓语 parse + 宾语 config
def build_index(mods_dir):     # 谓语 build + 宾语 index
```

**错误**：

```python
def do_it(path):               # 无宾语，语义为零
def data(x):                   # 只有宾语，没有动作
def parse_data(path):          # 宾语模糊，不知道是哪种数据
```

## 3. 程序与项目命名

**程序名 = `<领域>-<功能或定位>`，用 kebab-case；包/模块用 snake_case。**

- 程序名体现"做什么"，不体现"用什么写的"：`media-tools` 而不是 `py-scripts`
- 可执行入口与包目录同名（或包内 `__main__`），一个工具只有一个名字
- 缩写只在领域内通用时使用，不通用就写全称

| 对象 | 格式 | 示例 |
|------|------|------|
| 程序/仓库 | kebab-case，领域-功能 | `media-tools` |
| Python 包 | snake_case | `media_tools` |
| 模块/文件 | 单数名词或动词短语 | `indexing.py`、`parse.py` |
| 数据/配置文件 | `<对象>.<用途>` | `index.json`、`sources.json` |

**正确**：`media-tools index "dir" --out "index.json"`

**错误**：`media_tools_v2_final`（版本与形容词进名字）、`Tool`（无领域、无功能）

## 4. 命令与参数命名

**子命令用谓语或宾语，不加冗余前缀；参数顺序固定为：位置参数 → 输入 → 输出 → 行为。**

- 子命令不重复工具名语境：根工具叫 `media-tools`，子命令用 `parse`，不用 `mt-parse`
- 本地对象用名词（`card`、`index`），动作命令用动词（`install`、`unpack`、`search`、`clean`）
- 布尔开关统一 `--dry-run`（只预览）、`--yes`（执行确认）、`--overwrite`（覆盖）；默认行为落在最安全的一侧
- 必需参数显式标 required，可选参数写明默认值

**正确**：

```text
media-tools index "mods" --out "index.json" --cache "cache.json"
media-tools install --input "a.zip" --dry-run
```

**错误**：

```text
media-tools run-index-dir "mods" "index.json"   # 无标签位置参数，顺序靠猜
media-tools mt-get --opts "force=true"          # 前缀冗余 + 键值混用
```

## 5. 函数与变量命名

**函数以动词开头、宾语随其后；布尔用 `is_`/`has_`/`can_` 前缀；带单位的量把单位写进名字。**

- 动词优先用业内惯用的：常见如 `read`/`parse`/`build`/`check`/`install`/`unpack`/`search`/`clean` 等，此表只作参考、并非封闭清单；同一语义只用一个动词（`read` 与 `load` 不混用）
- 变量 = 含义 + 单位（`total_bytes`、`timeout_s`、`size_mb`）
- 集合用复数（`cards`、`mods`），单个对象用单数

**正确**：

```python
def read_card(path): ...
def check_deps(card_path, index): ...
retry_limit = 3
is_ready = True
total_bytes = sum(sizes)
```

**错误**：

```python
def get_card(...)        # get/read 同义动词混用
def card_parse(...)      # 谓语置后，不知道是谁的动作
total = 1024             # 缺单位
ready = True             # 缺少 is_ 前缀，看不出是布尔
```

## 6. 术语一致性

**同一个概念全链路只用一个词：程序名、命令、参数、文档、错误信息统一。**

- 维护术语表：概念 → 唯一词（index 就永远叫 index，不出现 index/catalog/registry 混用）
- 参数名与文档示例里的参数名完全一致
- 错误信息里的对象名与用户输入的名字一致

**正确**：命令 `index`、参数 `--out`、文档"写入 index"。

**错误**：命令 `index`、参数 `--catalog`、文档"建立 registry"。

## 7. 快速参考

| 对象 | 规则 |
|------|------|
| 程序/仓库 | kebab-case，领域-功能 |
| 子命令 | 谓语或宾语，无前缀 |
| 参数顺序 | 位置 → 输入 → 输出 → 行为 |
| 布尔开关 | `--dry-run` / `--yes` / `--overwrite` |
| 函数 | 动词开头 + 宾语 |
| 布尔值 | `is_` / `has_` / `can_` 前缀 |
| 变量 | 含义 + 单位 |
| 术语 | 一词一义，全链路一致 |

## 8. 禁止事项

- 禁止在名字里塞版本号、形容词与 `final`/`new`/`old`
- 禁止一个动作多个动词（get/read/load 混用）
- 禁止无宾语的 `handle`/`process`/`manage`
- 禁止在子命令里重复工具名前缀
- 禁止同一项目混用 snake_case 与 camelCase

## 9. 自检要求

输出前请自检，如出现违反以上规则的输出，重新输出。
