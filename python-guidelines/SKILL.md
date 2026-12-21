---
name: python-guidelines
description: Python 编码规范（轻量场景）——写、修改、审查 Python 脚本、小工具与轻量项目时的格式、命名、类型标注、错误处理、资源管理与简化档位。适用于单文件脚本、自动化任务与小型项目；不覆盖大型工程架构、框架选型与性能调优。
license: MIT
metadata:
  tags: python, coding-standards, lightweight, typing, error-handling
---

# Python 编码规范（轻量场景）

本规范面向单文件脚本、自动化任务、小工具与轻量项目：用最少的代码写出正确、可读、可验证的 Python。

## 1. 适用范围、版本与优先级

**项目已有规范、配置与代码风格优先于本 Skill。**

- 适用：一次性脚本、自动化任务、个人或团队小工具、轻量项目的 Python 代码。
- 不适用：大型应用架构设计、Web 框架选型、性能调优、打包与发布流程。
- 与项目规范冲突时，以项目配置为准，不为合规破坏向后兼容。

**版本跟随项目，不跟随记忆。**

写代码前读取 `pyproject.toml` 的 `requires-python`、`.python-version`、CI 配置或现有代码语法；均无声明时，以执行环境的 `python --version` 为准。只使用目标版本支持的语法；版本无法确认时，选择不依赖新语法的写法或询问用户。

本文示例按 Python 3.10+ 编写（使用 PEP 604 的 `X | Y` 与内置泛型）；目标版本更低时，改成 `typing` 中的等价写法。PEP 695 的类型参数与 `type` 语句需 Python 3.12+，目标版本未满足时禁止使用。

## 2. 最小实现

**只写完成当前任务所需的最少代码。**

- 不添加未要求的配置项、插件机制、类层次或面向未来的抽象。
- 优先标准库；引入第三方依赖须说明收益并写入项目的依赖声明；临时脚本使用非标准库时在说明中标注依赖。
- 同一逻辑重复 3 次以上再提取函数；一次性脚本允许直接顺序执行。

**正确**：

```python
from pathlib import Path


def read_names(path: Path) -> list[str]:
    return [
        line.strip()
        for line in path.read_text(encoding="utf-8").splitlines()
        if line.strip()
    ]
```

**错误**：

```python
class NameSource: ...  # 错误：一次性任务被拆成无需求的类层次


class NameSourceFactory:
    def create(self) -> NameSource:
        return NameSource()
```

## 3. 格式、命名与导入

**格式以项目格式化器的输出为准；命名按对象类别固定。**

- 缩进 4 空格，禁止 Tab；行宽遵循项目配置，未配置时上限 79 字符；每条语句独占一行。
- 函数、变量与模块用 `snake_case`，类用 `PascalCase`，常量用 `UPPER_SNAKE_CASE`，模块内部实现用单前导下划线；异常类以 `Error` 结尾，布尔变量用 `is_` / `has_` / `can_` 前缀。
- 导入按标准库、第三方、本地三组排列，组间空一行；使用绝对导入；禁止 `from x import *` 与未使用的导入。

**正确**：

```python
from pathlib import Path

DEFAULT_ENCODING = "utf-8"


def is_blank(line: str) -> bool:
    return not line.strip()
```

**错误**：

```python
from pathlib import *  # 错误：wildcard import 污染命名空间


def checkLine(Line):  # 错误：函数名与参数名不是 snake_case
    return not Line.strip()
```

## 4. 类型标注

**公共函数与公开方法必须标注参数和返回值类型，公共类属性必须标注字段类型；内部短函数与局部变量允许省略。**

- 优先内置泛型 `list[str]`、`dict[int, str]` 与 `X | None`；目标版本低于 3.10 时用 `typing` 中的等价写法。
- 不使用 `Any` 回避不确定的类型；无法表达时在边界处注明原因。
- `# type: ignore` 只用于类型检查器的真实误报，并带上错误码；禁止无错误码的全文件忽略。
- 一次性临时脚本允许省略全部标注；转为可复用代码或交给他人使用时，公共接口必须补齐。

**正确**：

```python
def find_user(users: dict[int, str], user_id: int) -> str | None:
    return users.get(user_id)
```

**错误**：

```python
def find_user(users, user_id):  # 错误：公共函数缺少参数与返回值标注
    return users.get(user_id)
```

## 5. 函数与数据

**函数只做一件事；跨函数传递的固定结构用命名类型表达。**

- 禁止可变对象作为默认参数；使用 `None` 作缺省并在函数体内创建新对象。
- 布尔型开关参数放在 `*` 之后，成为 keyword-only 参数。
- 同一结构在多个函数间传递时，用 `dataclass`、`TypedDict`、`Enum` 或 `NamedTuple` 取代裸 `dict` 与元组；一次性脚本内部数据允许保留 `dict` / `list`。

**正确**：

```python
def append_tag(tags: list[str] | None = None) -> list[str]:
    result = list(tags) if tags is not None else []
    result.append("new")
    return result
```

**错误**：

```python
def append_tag(tags: list[str] = []) -> list[str]:  # 错误：可变默认值被所有调用共享
    tags.append("new")
    return tags
```

## 6. 错误处理

**只捕获准备处理的异常，并让失败保持可见。**

- 禁止裸 `except:`；捕获具体异常类型。
- 禁止 `except ...: pass` 或打印一行后继续执行；恢复、返回明确的错误值或重新抛出三者选一。
- 重新抛出时用 `raise NewError("message") from exc` 保留原始原因；`try` 只包可能失败的调用；自定义异常继承 `Exception`，类名以 `Error` 结尾。

**正确**：

```python
try:
    count = int(raw_count)
except ValueError as exc:
    raise ValueError("count 必须是整数") from exc
```

**错误**：

```python
try:
    count = int(raw_count)
except:  # 错误：裸 except 连 KeyboardInterrupt 也一起吞掉
    count = 0
```

## 7. 资源与安全

**资源用完立即释放；不可信输入不进入危险求值路径。**

- 文件、连接、锁等资源使用 `with` 语句释放；文本文件显式传 `encoding="utf-8"`，路径拼接使用 `pathlib.Path`；需要时间时使用带时区的对象，例如 `datetime.now(timezone.utc)`。
- 子进程使用参数列表，禁止把外部输入拼入 `shell=True` 的命令字符串。
- 禁止用 `eval` / `exec` 处理不可信数据；凭据从环境变量或配置读取，禁止写入源码、日志与异常消息。

**正确**：

```python
from pathlib import Path

with Path("records.txt").open(encoding="utf-8") as file:
    first_line = file.readline()
```

**错误**：

```python
subprocess.run(f"big_tool {path}", shell=True, check=True)  # 错误：外部输入拼进 shell
```

## 8. 文档与注释

**公共 API 用一行说清做什么；注释只解释代码本身看不出的理由。**

- 模块、公共类与公共函数必须有 docstring；单行 docstring 以句号结尾；多行按 PEP 257 写：摘要行、空行、详细说明，闭合引号独占一行。
- 类型写在标注里，不在 docstring 重复；docstring 说明行为、副作用、异常与调用约束。
- 注释解释“为什么”和非显然的边界条件，不复述代码；禁止“修改为”“新增”“优化为”等改动痕迹；临时一次性脚本允许省略 docstring，涉及副作用或危险操作时补一行注释。

**正确**：

```python
def format_name(first: str, last: str) -> str:
    """返回按“名 姓”排列的姓名。"""
    return f"{first} {last}"
```

**错误**：

```python
# 修改为：读取缓存后再判断  # 错误：暴露修改痕迹，且复述代码
cached = cache.read()
```

## 9. 临时脚本与轻量场景

**一次性脚本允许省略工程化包装；正确性、安全与错误可见性不可省略。**

| 项目 | 一次性脚本 / 临时任务 | 可复用代码与小项目 |
|------|----------------------|-------------------|
| 类型标注 | 可省略 | 公共接口必须标注 |
| docstring | 可省略 | 公共 API 必须有 |
| 测试 | 用代表性输入运行一次，确认输出与退出码 | 为公共行为补回归测试 |
| 错误处理 | 预期异常给出可读消息，失败时以非零退出码结束 | 同左，并区分异常类型 |
| 结构 | 顺序直写，允许模块级脚本逻辑 | 提取函数，用命名类型传数据 |
| 依赖 | 标准库优先；第三方依赖在说明中标注 | 写入项目依赖声明 |

- 必须保留：不吞异常、资源释放、不可信输入的安全边界、无硬编码凭据、交付前实际运行。
- 允许省略：类型标注、docstring、测试文件、配置项、抽象基类、自定义异常层次、日志系统。
- 一次性脚本转为长期维护或交给他人复用时，按可复用档位补齐标注、docstring 与回归测试。

**正确**：

```python
from pathlib import Path

path = Path("records.txt")
lines = [line.strip() for line in path.read_text(encoding="utf-8").splitlines()]
print(f"record_count={len(lines)}")
```

**错误**：

```python
try:
    lines = Path("records.txt").read_text(encoding="utf-8").splitlines()
except Exception:  # 错误：静默吞掉所有读取失败，后续拿到空结果
    lines = []
```

## 10. 禁止事项

- 禁止裸 `except:` 或捕获后静默继续。
- 禁止使用可变对象作为参数默认值。
- 禁止 `from x import *`。
- 禁止把不可信输入拼入 `shell=True` 命令，或传给 `eval` / `exec`。
- 禁止硬编码凭据，或在日志、异常消息中泄露凭据。
- 禁止写入目标 Python 版本不支持的语法。
- 禁止为通过检查而删除断言、清空测试或扩大 `# type: ignore` 的范围。

## 11. 自检要求

交付代码前逐项核对，任一项不满足则修正后再输出：

- [ ] 只实现当前任务，未添加未要求的抽象、配置项或依赖。
- [ ] 目标版本允许所用语法；未破坏项目既有配置与风格。
- [ ] 命名、导入与格式符合第 3 节。
- [ ] 公共接口有完整类型标注与 docstring；临时脚本按第 9 节豁免。
- [ ] 无裸 `except`、无吞异常、无可变默认参数、无 wildcard import、无硬编码凭据、无危险求值。
- [ ] 资源由上下文管理器或在函数结束时释放；时间与文件编码处理正确。
- [ ] 已用代表性输入实际运行并确认输出与退出码；可复用代码有对应测试。

## 12. 依据

- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)（Active）
- [PEP 257 – Docstring Conventions](https://peps.python.org/pep-0257/)（Active）
- [PEP 604 – Allow writing union types as X | Y](https://peps.python.org/pep-0604/)（Python 3.10）
- [PEP 695 – Type Parameter Syntax](https://peps.python.org/pep-0695/)（Python 3.12）
