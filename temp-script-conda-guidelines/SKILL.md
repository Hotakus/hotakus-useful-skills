---
name: temp-script-conda-guidelines
description: 临时脚本与 conda Python 运行准则——编写并执行一次性脚本（下载、校验、探测、统计等轻任务）前的落点、编码、断言、清理准则；使用 conda 环境 Python 时按名字校验环境是否存在，环境缺失时必须征得用户同意，不得擅自新建。适用于所有一次性脚本任务，不绑定具体项目。
license: MIT
metadata:
  tags: temp-script, conda, python, sandbox, one-off
---

# 临时脚本与 conda Python 运行准则

适用于用一次性脚本完成下载、校验、探测、统计等轻任务的场景；不绑定具体项目。

## 1. 为什么需要

临时脚本最容易出三类事故：脚本落在交付目录变成垃圾；编码错误把文件写坏；用错解释器导致第三方包缺失或输出乱码。conda 环境还多一层风险：环境不存在时擅自 `conda create`，既可能被沙箱拒绝，也可能在用户不知情时污染环境清单。本准则把「脚本怎么写、丢哪、怎么删」和「用哪个 Python、环境不存在怎么办」固定下来。

## 2. 临时脚本编写准则

### 2.1 落点与生命周期

临时脚本必须写入系统临时目录或会话工作区，禁止写入交付目录；脚本执行完成后立即删除脚本与产物。

- 落点：`$env:TMP` 下的专用子目录（Windows）或会话工作区的 `.tmp` 目录；下载产物与脚本同目录，完成后一并清理。
- 生命周期：创建 → 执行 → 校验输出 → 删除。产物是交付物时才允许保留。

**正确**：

```powershell
$dir = Join-Path $env:TMP 'dsh_task_01'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
python "$dir\task.py"
Remove-Item -LiteralPath $dir -Recurse -Force
```

**错误**：

```powershell
# 落在工作区根目录，跑完不删，成为交付目录里的垃圾
python C:\project\task.py
```

### 2.2 编写方式

脚本必须用 `write` 工具写为独立 `.py` 文件后执行，禁止用内联 `python -c` / `node -e` 做多断言检查。

理由：内联命令跨 shell 引号转义易碎，多条件检查必然被截断或静默失败；独立文件可复用、可 review、可重跑。

- 文件编码：UTF-8 无 BOM（`write` 工具默认）。
- 禁止用 PowerShell `Set-Content` / `Out-File` 写脚本文件。
- 简单单行命令（`python --version`、`pip --version`）允许内联；只要涉及多步骤断言，落成文件。

### 2.3 输出与断言

脚本内的结果标记必须用 ASCII（`OK` / `FAIL` / `SKIP`），不得依赖 emoji 或非 BMP 字符。

理由：Windows GBK 控制台下，PowerShell stdout 的非 BMP 字符会损坏为 `?`，导致断言失效。

- 多条件检查在脚本内汇总：逐项打印 `[TAG] ... OK/FAIL`，末尾打印 `SUMMARY ok=N fail=M`。
- 校验逻辑用 ASCII 比较（`b"PNG" in data[:8]`、`x == y`），不依赖可能乱码的显示字符。
- 进程退出码表达结论：全通过 exit 0，有失败 exit 1。

**正确**：

```python
ok = fail = 0
try:
    data = download(url)
    print(f"[DL] size={len(data)} OK")
    ok += 1
except Exception as exc:
    print(f"[DL] FAIL {type(exc).__name__}: {exc}")
    fail += 1
print(f"SUMMARY ok={ok} fail={fail}")
sys.exit(0 if fail == 0 else 1)
```

**错误**：

```python
# 用 emoji 做标记，GBK 控制台下变问号，断言结果不可读
print("✅ 下载成功")  # 输出可能是 "? 下载成功"
```

### 2.4 编码安全

脚本读写文本必须显式指定编码：读 `encoding='utf-8'`，写 `encoding='utf-8'`。

- 读取外部文件用绝对路径 + 显式编码；不得依赖系统默认编码（Windows 上默认 GBK）。
- 向 stdout 打印中文前确认控制台可承载：GBK 控制台下优先用 ASCII 标记；必须输出中文时，可设 `PYTHONIOENCODING=utf-8` 或 `sys.stdout.reconfigure(encoding='utf-8')`，但不得修改用户环境变量。

### 2.5 自包含与超时

脚本必须自包含：优先标准库；使用第三方包前先探测其存在，不得假设。

- 网络请求必须设 `timeout`（建议 10–20 秒）。
- 循环必须设上限；大计算量任务先估算规模（如 100 万次循环量级），预估超过 30 秒时先告知用户。
- 下载后校验：大小、魔法字节或哈希至少校验一项。

## 3. conda Python 使用准则

### 3.1 环境存在性检查（按名字）

判断 conda 环境是否存在，必须直接检查解释器路径，禁止调用 `conda env list` / `conda info`（二者在沙箱内会因命名管道限制崩溃）。

- 检查法：`Test-Path 'G:\SoftWares\anaconda3\envs\<name>\python.exe'` 或 `Get-ChildItem 'G:\SoftWares\anaconda3\envs' -Directory`。
- 列出环境：直接列 `envs\*` 目录，不经过 conda CLI。
- 检查某环境内的包：`conda list -n <name>`（此命令可用），或 `<env python> -c "import <pkg>"`。
- 已知环境清单（本机）：`py3.12`、`test`（`test` 无 python.exe，不可用）。

### 3.2 环境选择与调用方式

默认按任务类型选环境，并用绝对路径调用解释器。

| 任务类型 | 解释器 | 实测启动 |
|---|---|---|
| 标准库 / 网络 / JSON / 文本处理 | `G:\SoftWares\anaconda3\envs\py3.12\python.exe` | 中位 152 ms |
| 数值 / 数据分析（numpy/pandas） | `G:\SoftWares\anaconda3\python.exe`（base） | 中位 324 ms |
| 必须按环境名语义化指定 | `conda run --no-capture-output -n <env> python` | 中位 3457 ms |

- `py3.12` 环境只有 `requests 2.34.2`，无 numpy/pandas；`base` 有 numpy 2.1.3 等科学栈。选环境前先确认目标包在不在。
- 需要 `conda run` 时必须带 `--no-capture-output`：默认 capture 模式会把子进程 UTF-8 输出按系统代码页二次解码，中文变 mojibake。
- 禁止 PATH 注入方案：Windows `CreateProcess` 先搜调用方 exe 目录，在 Python 父进程下注入 PATH 会命中错误的解释器。

### 3.3 环境缺失的处置（征得同意）

目标环境不存在时，必须停止并征得用户明确同意后才能新建；不得擅自 `conda create`。

处置流程：

1. 报告缺失：说明环境名、存在的环境清单、该任务需要的包。
2. 给出用户可执行的命令：`conda create -n <name> python=3.12`，并在沙箱外执行。
3. 等待用户明确肯定指令（「创建吧」「可以」）。疑问句与追问不构成同意。
4. 用户同意后仍须验证：新建环境在本沙箱内通常不可行——`envs` 目录写入被沙箱拒绝（实测 `Access denied`），`conda create` 还会因 conda context 构建触发命名管道崩溃。若确需由本 agent 创建，必须申请一次性提权（`danger-full-access`）并说明理由；否则请用户在沙箱外创建后告知，再继续任务。

> 禁止把「询问」当作「获准」：用户只说「缺什么」不等于同意新建。

### 3.4 已知限制（实测事实）

- `conda env list` / `conda info` 崩溃：CUDA 虚拟包探测 `context.SimpleQueue()` → 命名管道 → `WinError 5`；`CONDA_NO_PLUGINS=true` 无法绕过。
- `multiprocessing` 在所有解释器上均失败（`WinError 5`）：沙箱禁命名管道。并行任务改用 `threading` 或 subprocess 直调。
- `pip install` 写入 conda 环境目录会被沙箱拒绝：本 agent 不得执行 `pip install`，需要装包时请用户处理。
- `conda run` 启动 >3 秒：仅在必须按环境名指定时使用，轻任务用绝对路径。

## 4. 快速参考

| 场景 | 做法 |
|---|---|
| 写临时脚本 | `write` 到 `$env:TMP` 专用子目录，独立 `.py` 文件 |
| 多条件断言 | 脚本内 `[TAG] OK/FAIL` + `SUMMARY`，ASCII 标记，退出码 0/1 |
| 读写的文本 | 显式 `encoding='utf-8'` |
| 查环境是否存在 | `Test-Path 'G:\SoftWares\anaconda3\envs\<name>\python.exe'` |
| 轻任务 | `py3.12` 绝对路径（152 ms） |
| 数值任务 | base 绝对路径（324 ms，numpy 2.1.3） |
| 环境缺失 | 停止，报告，等用户明确同意 |
| 清理 | 执行完删除脚本与产物 |

## 5. 禁止事项

- 禁止用内联 `python -c` / `node -e` 做多条件断言。
- 禁止用 PowerShell `Set-Content` / `Out-File` 写脚本或数据文件。
- 禁止把临时脚本与下载产物留在交付目录。
- 禁止用 emoji 或非 BMP 字符做结果标记。
- 禁止调用 `conda env list` / `conda info` 判断环境；禁止 PATH 注入方案。
- 禁止在未获用户明确同意时新建 conda 环境。
- 禁止执行 `pip install` 改动 conda 环境。
- 禁止在沙箱内使用 `multiprocessing`。
- 禁止用系统默认编码读写文件（必须显式 UTF-8）。

## 6. 自检要求

输出前请自检，如出现违反以上规则的输出，重新输出。

- [ ] 脚本是否落在临时目录，执行后是否已清理？
- [ ] 多条件检查是否用独立脚本文件，而非内联 `-c`？
- [ ] 输出标记是否全部 ASCII，断言是否依赖了 emoji？
- [ ] 文本读写是否显式指定 UTF-8？
- [ ] 网络请求是否带 timeout，下载是否做了校验？
- [ ] 使用 conda Python 前，是否用 `python.exe` 路径确认了环境存在？
- [ ] 环境缺失时，是否停止并等待了用户的明确同意？
- [ ] 是否避开了 `conda env list`、PATH 注入、`multiprocessing`、`pip install`？
