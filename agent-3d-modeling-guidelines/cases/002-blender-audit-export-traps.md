# 案例 002：Blender 审计、导出与运行环境陷阱

## 现象

- 2026-12-15 同会话，fufu 建模出现多次“工具成功但结果错误”：
  - 对 RAW 网格审计返回 fail（boundary/nonmanifold 154 个、GEO-hair-cap 含 2106 loose verts），而应用 Solidify 后同一对象 pass；
  - `save_as_mainfile` 之后内核场景对象数变为 0，随后导出的 GLB 仅 132 字节（空场景导出）；
  - 单独一次 `rt_do` 调用渲染/对比时场景只剩 1 个相机对象（`COL-fufu` 0 对象），出现全白/全透明剪影；
  - 正交渲染相机目标 z 误写成 3.195（设计单位）而不是 0.15975 m，画面全空白；
  - `film_transparent` 的 RGBA 渲染在对比脚本中 alpha 全 0，导致 mask 为空（zero-size array 错误）；
  - `rt_do` 内的 `K` 没有 `dsh_audit_api`，审计需要 headless 加载 `preload="audit"`。

## 排查路径

1. 导出后检查 `fufu.glb` 大小：132 B（异常）→ 检查场景对象数发现为 0；重建 → 先导出 GLB → 再保存 blend，恢复正常（约 3.2 MB）。
2. 对比脚本报 `ValueError: zero-size array` → 查看渲染图 alpha 全 0 → 改为黑背景 + white emission `material_override`，按 RGB 阈值取剪影。
3. 剪影渲染全空白 → 检查相机：正交尺度与目标 z 的单位不一致（米 vs 设计单位）→ 乘 `H_SCALE` 后恢复。
4. 审计 fail 的对象在应用修改器后复测 → pass；确认 RAW/APPLIED 网格差异，finalize 流程改为“应用修改器 → 保存 → 审计”。
5. 单次 `rt_do` 场景对象为 0 → 同一调用内执行 `exec(build_fufu.py)` + `exec(render_check.py)`；跨调用先确认对象数或重新打开 `.blend`。

## 解决

- 审计：headless（`preload="audit"`）对目标集合调用 `K.dsh_audit_api['mesh'](scope='COL-fufu', self_intersect=True, summary_only=True)`，结果是 JSON 字符串需 `json.loads`；最终 applied audit：110 objects / 193,556 tris / 0 SI / 0 normals / 0 boundary。
- 导出：`select_set(True)` 仅主体 → `export_scene.gltf(use_selection=True, export_format='GLB', export_apply=True)`；校验大小/MD5；fresh 打开 .blend 与导入 glb；最终 `fufu.blend` 2,338,543 B（md5 faa7f7bf5bf70d02d9ed763d1457690c）、`fufu.glb` 3,206,848 B（md5 7ca3307ee35fa2f7c51c3c3c8a6ad0b4）。
- 渲染：黑背景 + white emission material_override（1000×1000）+ RGB 阈值 mask；相机用米（H_SCALE=0.05），修复后三视图正常。

## 错误做法

- 用未应用 Solidify 的 RAW 网格审计 → 误报 fail；或反过来用渲染“看起来没问题”跳过审计。
- `save_as_mainfile` 后继续在当前内核场景导出/渲染 → 导出 132 B 空 GLB 或空白图。
- 把 `rt_do` 的成功回执当场景仍有对象；跨调用直接渲染 → 场景为空。
- 用 RGBA alpha 做剪影（透明 PNG 的 alpha 全 0）→ mask 为空。
- 把渲染/对比脚本与 build 分开在三次调用里执行且不检查对象数。

## 残留

- 该会话为 Blender 5.3.1 + 插件 addon 的环境实测；不同版本/插件实现可能表现不同，需以对象数/文件大小/MD5 复核。

## 来源

- 2026-12-15 本会话；`fufu-blender/METHOD_AND_ERRORS.md` 六~八章；`fufu-blender/render/compare.json`。
