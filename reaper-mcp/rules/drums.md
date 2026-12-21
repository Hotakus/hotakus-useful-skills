# REAPER 鼓组轨规则

适用于通过 REAPER MCP 给当前工程的现有旋律添加、替换或重做鼓组轨。本规则不改旋律轨，不负责编写旋律；入口路由见 [../SKILL.md](../SKILL.md)。

## 1. 为什么需要

TwelveTake REAPER MCP 1.15.0 没有直接把 `.RTrackTemplate` 插成轨道的工具，SSDSampler5 的鼓键位也不是通用 GM 鼓映射。把 `36/38/42/46` 直接套进 SSD 鼓组会让踩镲与 Crash 错位。按本规则从模板取 FX 状态与键位，再写 MIDI、回读并处理电平，才能让音色与工程状态都可控。

## 2. 先读当前工程

1. 调用 `get_project_summary`，记录 `track_count`、`tempo`、`time_signature`、`project_length` 与 `tracks[]` 的 `index`、`name`、`volume_db`、`fx_names`。
2. 调用 `get_track_items` 与 `get_midi_item`，找出已有旋律轨及其 MIDI item 的 `position`、`length`、`note_count`。鼓组 item 必须与旋律同起点、同长度。
3. 新建鼓轨后重新读取轨道列表，使用实际返回的索引，不沿用示例中的 0/1。
4. 用户未明确授权修改时只读；得到授权后只增改鼓组轨。

## 3. 模板与 FX 链导入

模板目录：`%APPDATA%\REAPER\TrackTemplates\`。

| 模板 | 模板内轨名 | 主 FX | 当前状态 |
|------|------------|-------|----------|
| `Drum.RTrackTemplate` | `鼓组1` | `VSTi: SSDSampler5 (Steven Slate) (48 out)` | 已载入套鼓 `Deluxe 2 Free Dry'n Tight` |
| `DrumKrimh.RTrackTemplate` | `Krimh鼓组` | `VST3i: Kontakt 7 (Native Instruments) (64 out)` | 键位未在本规则登记；使用前按第 4 节从状态提取 |

用户未指定模板时用 `Drum.RTrackTemplate`。

导入流程：

1. 用 `read` 读所选 `.RTrackTemplate`，确认模板内 `NAME` 与 `<VST ...>` 行；当前 Drum 模板的 FX 从第 34 行起。
2. 用 `insert_track(index=None, name="鼓组")` 在轨道末尾建空白轨，再从新的 `get_project_summary` 取得它的索引。
3. 在系统临时目录写临时 `.rpp`：第一行 `<REAPER_PROJECT 0.1 "7.86/win64" 0`，随后原样放入模板全文，末尾补 `>`。当前 REAPER 为 7.86 x64。
4. 调 `get_project_file_fx(rpp_path=临时路径)`，确认返回的 tracks 中有轨道 0、名字 `鼓组1`、FX `VSTi: SSDSampler5 (Steven Slate) (48 out)`。
5. 调 `import_fx_from_project(rpp_path=临时路径, src_track_index=0, fx_index=-1, dest_track_index=鼓轨索引, position=-1)`。
6. 调 `track_fx_get_list(鼓轨索引)`，必须只有一条 `VSTi: SSDSampler5 (Steven Slate) (48 out)`，且 `enabled=true`、`offline=false`。`get_fx_preset` 对 SSD 返回空字符串 `""`，不得据此判加载失败。
7. 导入后立刻删除临时 `.rpp` 和临时脚本。此方法只复制 FXCHAIN；模板内的轨道颜色、轨道高度等轨道级字段不会被复制，不得称整条模板轨已克隆。

## 4. 键位：从模板状态提取，禁止套 GM 鼓映射

### 4.1 解码 SSD 状态

1. 找到模板中 `<VST ...>` 行到单独一行 `>` 的块；其间每行是空白缩进加 base64 文本。
2. 逐行读取。一行以 `=` 结尾表示一个 base64 块结束，先把当前缓冲解码，再开新缓冲。不得在 `==` 后直接续拼下一块，`Convert.FromBase64String` 会报非 Base64 字符。Drum 模板的块依次为 412 B 头、508,231 B 的 `VC2!` 状态、15 B 的 `Program 1`；包含 `<?xml ...><SSD_SAMPLER_STATE ...>` 的状态从字节 8 开始。
3. 该 XML 有重复属性（例如 `ArticulationInfoVersion` 出现两次），严格 XML 解析会报 `... is a duplicate attribute name`；不得用 `[xml]`，用正则直接匹配属性。
4. 每件鼓的触发键在 `SamplerInstrumentInfo_Idx_<乐器>ArticulationInfo_Idx_<奏法>m_nNativeNoteOn` 与同前缀的 `m_nRemappedNoteOn`，名字在同前缀 `m_name`。MIDI 用 `RemappedNoteOn`（当前与 Native 相同）。
5. 模板改动套鼓或键位映射后，必须重新走本节；下表只对应本次读取到的 `Drum.RTrackTemplate` 状态。不要把本表的键位套用到 `DrumKrimh.RTrackTemplate`。

正则模式（同前缀用捕获组回填）：

```regex
SamplerInstrumentInfo_Idx_(\d+)ArticulationInfo_Idx_(\d+)m_nNativeNoteOn="(\d+)" SamplerInstrumentInfo_Idx_\1ArticulationInfo_Idx_\2m_nRemappedNoteOn="(\d+)" SamplerInstrumentInfo_Idx_\1ArticulationInfo_Idx_\2m_nVolume="([^"]*)" SamplerInstrumentInfo_Idx_\1ArticulationInfo_Idx_\2m_name="([^"]*)"
```

### 4.2 当前 `Drum.RTrackTemplate` 键位

| 鼓件 | MIDI 键 | 名称 |
|------|---------|------|
| Kick | 36 / 35 | Kick / Kick Double |
| Snare | 38 / 40 / 37 / 39 / 21 / 34 / 33 | Center / Rimshot / Sidestick / Rimclick / Rolls / Side / Rimshot Edge |
| Hi-Hat Tip | 66；67–71 | Tip Closed；Tip 1/5–4/5 Open、Tip Open |
| Hi-Hat Shank | 60；61–65 | Shank Closed；Shank 1/5–4/5 Open、Shank Open |
| Hi-Hat 其他 | 72 / 73 / 22 / 42 / 44 | Pedal / Footsplash / Shank Closed eD / Tip Closed eD / Pedal eD |
| Ride | 51 / 52 / 53 / 59 / 58 | Bow Tip / Bow Shank / Bell / Edge / Choke |
| Crash L | 55 / 91 / 54 | Edge / Bow / Choke |
| Crash R | 57 / 92 / 56 | Edge / Bow / Choke |
| Toms 10 / 12 / 14 / 16 | 48 / 47 / 43 / 41 | Tom（由高到低） |
| Tom rimclick 10 / 12 / 14 / 16 | 19 / 17 / 14 / 12 | Tom Rimclick |
| Splash | 50 / 90 / 49 | Edge / Bow / Choke |
| China | 31 / 93 / 32 | Edge / Bow / Choke |

> 注意：`42` 在这个模板是 `Hi-Hat Tip Closed eD`，不是主踩镲；闭合 Hat 用 `66`。同一音符（如军鼓的 `38`）在模板中同时映射到两个军鼓乐器（1 与 12）是正常现象。

## 5. 写 MIDI 与编配

1. 用 `create_midi_item(track_index=鼓轨索引, position=旋律起点, length=旋律长度)` 建 item；item 索引使用返回值。默认 position 为 0、length 为 `project_length`。
2. 用 `add_midi_notes_batch(track_index, item_index, notes)` 一次写入；`notes` 每项含 `pitch`、`velocity`、`start_beat`、`length_beats`、`channel`。`start_beat` 是从 item 起点的拍数，不是秒；`channel` 用 0，`velocity` 取 1–127。
3. 必须收到 `ok=true` 且 `notes_added == len(notes)`。若失败，先调 `get_midi_notes` 回读已写入多少，再决定修复，不得直接重试整批。

编配基线（用户未指定风格时）：

- 保持工程原 tempo、拍号和旋律小节边界；鼓点对齐现有乐句，过门放在句末，重音落在段首或终止音。
- 4/4 轻段：Kick 在第 1、3 拍，Sidestick（37）在第 2、4 拍，闭合 Hat（66）走 8 分音符。
- 4/4 满编段：Kick 在第 1、3 及 3& 拍，Snare（38）在第 2、4 拍，Hat 走 8 分音符；中段换 Ride（51）并加 Hi-Hat Pedal（72）作层次。
- 句末过门用 16 分音符 Tom（48→47→43→41）；终止音处同时写 Kick（36）+ Crash（55）。
- 力度分层：Hat 正拍 78–84、反拍 56–60；Kick 96–104；Snare 96–102；Sidestick 84–86；Tom 88–104；Crash 92–100。16 分过门的末音力度最高。
- 音符长度：Hat/Ride 0.25 拍；Kick 0.5 拍；Snare 0.3 拍；16 分 Tom 0.2 拍；Crash 段落 4 拍、终止 2 拍。所有 `start_beat + length_beats` 不得超出 item 结束拍。
- 同一 `(pitch, start_beat)` 不得重复。拍号不是 4/4 时，按小节重音重新定位，不照搬四拍位置。

## 6. 回读与电平

1. `get_midi_item` 的 `note_count` 与 `get_midi_notes` 的 `ret` 都必须等于写入数。`get_midi_notes` 取 `notes`，逐项核对 `pitch`、`start_beat`、`velocity`、`channel`，并用 `end_beat - start_beat` 得到回读长度（回读字段是 `end_beat`，没有 `length_beats`）；同时确认所有 `end_beat` 不超过旋律结束拍。
2. 核对原旋律轨的 `note_count` 与改动前相同；若是新建鼓轨，`get_project_summary` 的 `track_count` 必须只多 1。
3. 调 `measure_loudness(track_index=鼓轨索引, item_index=item_index)` 测鼓组 0 dB 的 `integrated_lufs`；用同一工具测既有旋律轨当前的 `integrated_lufs`。
4. 用 `set_track_volume(鼓轨索引, volume_db)` 把新鼓轨调到与主奏的 `integrated_lufs` 相差不超过 1 LU。不得改已有轨的音量。模板导入后鼓轨默认 0 dB；若鼓组 `integrated_lufs` 比主奏高出超过 1 LU，按差值下调，差值必须本轮回测，不得套用上次的数值。
5. 用 `get_track` 确认 `volume_db`，再 `measure_loudness` 复测鼓组；报告 `integrated_lufs` 与 `true_peak_dbtp`。工程未保存时明确报“未保存”，不自行保存。
6. `measure_loudness` 的 `audible_seconds` 受音量门限影响；`integrated_lufs` 非空且不是静音值即可确认鼓组有输出，不把 `audible_seconds` 的变化当故障。

## 7. 快速参考

调用顺序：

```text
get_project_summary → get_track_items/get_midi_item → insert_track → 写临时 rpp → get_project_file_fx → import_fx_from_project → track_fx_get_list → create_midi_item → add_midi_notes_batch → get_midi_item/get_midi_notes → measure_loudness → set_track_volume → get_track/measure_loudness → 删除临时文件
```

主要工具：

| 用途 | 工具 |
|------|------|
| 读工程/轨道 | `get_project_summary`、`get_track_items`、`get_midi_item`、`track_fx_get_list`、`get_track` |
| 建轨/导入模板 FX | `insert_track`、`get_project_file_fx`、`import_fx_from_project` |
| 写/读鼓 MIDI | `create_midi_item`、`add_midi_notes_batch`、`get_midi_notes` |
| 测电平/改推子 | `measure_loudness`、`set_track_volume` |

## 8. 自检要求

输出前检查：

- [ ] 已按当前 `get_project_summary` 的轨道索引操作，旋律轨的 MIDI 与音量未改动。
- [ ] 模板通过临时 `.rpp` 的 `get_project_file_fx` → `import_fx_from_project` 导入，且 `track_fx_get_list` 显示 SSDSampler5 enabled、非 offline。
- [ ] 临时 `.rpp` 与临时脚本已删除。
- [ ] 键位来自模板状态的 `m_nRemappedNoteOn`，未套用通用 GM 鼓映射；模板改动后已重新提取。
- [ ] `get_midi_item` 的 `note_count`、`get_midi_notes` 的 `ret` 均与计划一致，`end_beat - start_beat` 与计划长度一致，旋律轨音符数未变。
- [ ] 已用 `measure_loudness` 实测并按差值设置新鼓轨推子，已回读 `volume_db` 与复测响度。
- [ ] 报告中写明了改动轨道、未改动轨道以及工程未保存状态。
