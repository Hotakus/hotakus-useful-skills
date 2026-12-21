# REAPER 电贝斯轨规则

适用于通过 REAPER MCP 给当前工程添加或重写电贝斯轨。不负责钢琴或鼓组；入口路由见 [../SKILL.md](../SKILL.md)。

## 1. 为什么需要

电贝斯是和声根音与鼓组 kick 之间的律动连接。把 4 套两拍音型、七度经过音和反拍花样堆满会让低频失去重心；已经得到用户认可的基线是一条固定的一小节 riff：每小节同节奏、同相对音程，只随和弦根音换音高。写电贝斯前先读现有和声进行与鼓组 kick，再按本规则建轨、写音符、回读与配平。

## 2. 先确认状态与建轨

1. 调用 `get_project_summary` 记录轨道数、轨道名、音量与 FX；用 `get_track_items`、`get_midi_notes` 找到和声轨（取每两拍格的和弦根音）与鼓轨（取 pitch 36 的 kick 落点）。
2. 已有电贝斯轨时使用实际返回的索引；没有时用 `insert_track(index=None, name="电贝斯 (Ample Bass Y)")`，再用 `get_project_summary` 读取新轨索引。
3. 加音源前用 `list_installed_fx(kind="VST3", name_contains="Ample Bass")` 确认插件名称；用 `track_fx_add_by_name` 加 FX 后，`track_fx_get_list(目标轨索引)` 必须返回 `VST3i: Ample Bass Y (Ample Sound)` 且 `enabled=true`、`offline=false`。
4. 用 `create_midi_item(track_index=目标轨, position=0, length=project_length)` 建 item；用 `get_midi_item` 确认 `position`、`length`、`note_count`。写前在系统临时目录存原贝斯音符与推子快照。
5. 未授权时只读；授权只改电贝斯轨，不得顺手改钢琴、鼓组或它们的音量。

## 3. 固定一小节 riff（当前基准）

设每两拍为一个和弦格，格内音符都用该格的和弦根音 `R`。当前 C 大调工程的根音：`C = 36`、`F = 41`、`G = 43`；`OCT = R + 12`，`FIFTH = R + 7`。

前 11 小节，每小节固定 6 个落点：

| 相对小节起点（拍） | 音高 | 时值（拍） | 力度 | 所在和弦格 |
|---|---:|---:|---:|---|
| 0.0 | R | 0.55 | 112 | 第一格 |
| 0.75 | R | 0.30 | 92 | 第一格 |
| 1.5 | OCT | 0.32 | 102 | 第一格 |
| 2.0 | R | 0.45 | 110 | 第二格 |
| 2.5 | FIFTH | 0.32 | 98 | 第二格 |
| 3.25 | OCT | 0.48 | 102 | 第二格 |

- `2.0` 是第二个二拍格的和弦起点，必须使用第二格的和弦根音重新起根音；不得继续沿用第一格音高。
- 前两拍是 `R - R - OCT`，后两拍是 `R - FIFTH - OCT`；一拍内不写成密集经过音，不额外加小七度、减五度或自由经过音。用户已明确认可这条简化 riff，重写时不得擅自恢复到多套两拍音型轮换。
- 第 12 小节：先按固定型在 `44.0 / 44.75 / 45.5` 走 G 的 `R-R-OCT`，在 `46.0` 只留一个 C2（pitch 36、时值 1.7 拍、力度 114）收束；该小节后半不再写 46.5 / 47.25 的八度与五度装饰。
- 同音高相邻音必须不重叠：前音 `start_beat + length_beats` 必须小于或等于后音 `start_beat`。上述时值已保证根音在 0.75 前结束、八度在 1.82 前结束。

**贴着 kick：** 写后读取鼓轨 pitch 36 的 `start_beat`，逐项验证每小节的主 kick 落点都在贝斯落点集合中。当前 331 音鼓组有 59 个核心 kick 落点，固定 riff 全部覆盖；位于小节 `2.25` 拍的 5 个额外 ghost kick 不强行加入贝斯。若鼓组被改写，必须先重新读鼓点再验证或修改贝斯。

当前 12 小节、24 秒基准的贝斯音符数：`11 × 6 + 3 + 1 = 70`；不许少写 2.0 的根音，也不许在终止后再补音。

## 4. 回读与电平

1. 调 `get_midi_notes` 回读音符；以 `Counter` 按 `start_beat`、`end_beat - start_beat`、`pitch`、`velocity`、`channel` 对计划与回读逐条比对。回读时值有四舍五入量化误差，用两位小数容差，不得要求浮点严格相等。
2. 写后 `get_midi_notes` 的 `notes` 数必须为 70；`get_midi_events(type="all")` 必须没有事件；`get_project_summary` 的 `track_count` 只增加 1（若原本没有贝斯轨）。
3. 用 `measure_loudness(track_index=3, item_index=0)` 测贝斯，并与旋律、鼓同法实测比较。改后只调电贝斯轨推子：当前推子为 -24.26 dB；最近实测约 -38.6 至 -38.9 LUFS，有约 0.2 LU 的复测波动，目标是低于旋律（当前约 -37.93 LUFS）约 1 LU、与鼓组（约 -37.27 LUFS）同处一个节奏层。
4. 只在目标轨上 `set_track_volume`；随后 `get_track` 回读 `volume_db`，再测一次复测。把目标差不超过 0.3 LU 视为通过，禁止为 0.05 LU 在少量数据上追数值。
5. 复测 master：当前主输出约 -32.67 LUFS、真峰值约 -14.66 dBTP，无过载；回读其他轨的音符与推子必须与写前一致。报告未保存状态，不得调用保存。
6. 写失败时清空并写回快照中的原音符与原推子，随后删除临时脚本与快照。

## 5. 快速参考

| 用途 | 工具 |
|------|------|
| 读轨道 / 鼓点 / 和弦 | `get_project_summary`、`get_track_items`、`get_midi_notes` |
| 建轨 / 加音源 | `insert_track`、`list_installed_fx`、`track_fx_add_by_name`、`track_fx_get_list` |
| 写 MIDI | `create_midi_item`、`clear_midi_item`、`add_midi_notes_batch`、`get_midi_notes` |
| 测电平 / 改推子 | `measure_loudness`、`set_track_volume`、`get_track` |

当前已核实的轨道状态（2026-12-18）：第 4 轨 `电贝斯 (Ample Bass Y)`，FX `VST3i: Ample Bass Y (Ample Sound)`，item 0–24 秒，70 个音符，推子 -24.26 dB。

## 6. 自检要求

输出前检查：

- [ ] 已读当前工程状态并用实际索引；只改电贝斯轨，其他轨的音符与推子未变。
- [ ] 音源经 `list_installed_fx` 查名，`track_fx_get_list` 确认 Ample Bass Y 启用且非 offline。
- [ ] 每小节 6 个固定落点，前两拍 R-R-八度、后两拍换根音 R-五度-八度；没有多余经过音或第二套轮换型。
- [ ] 主 kick 落点逐项核对通过，同音高不重叠，终止在长 C2 收束。
- [ ] 回读 70 个音符逐条匹配，无 CC 事件，24 秒 item 未越界。
- [ ] 已实测并配平目标轨推子，报告 final `integrated_lufs`、`true_peak_dbtp` 和未保存状态。
