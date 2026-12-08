---
name: koikatsu-guidelines
description: 恋活 / KKS 文件处理——解析卡片（PNG+msgpack）、判定插件依赖、安装 zipmod 与 BepInEx 插件、按加载位置落位、排查错位与回退。不做创作品质建议。
license: MIT
metadata:
  tags: koikatsu, kks, zipmod, bepinex, character-card
---

# 恋活与 KKS 文件处理

适用范围：Koikatsu / Koikatsu Sunshine 的卡片、zipmod、BepInEx 插件操作。

## 1. 卡片识别

卡片 = PNG 图像段 + 尾部数据段。尾部以 `KoiKatuChara`（角色）、`KoiKatuClothes`（服装）、`KoiKatuScene`（场景）标记开头，后接 msgpack 数据；图像段仅几十到几百 KB。解析产物为角色参数、配饰列表与 ExtendedSaveData。

- 解析：定位标记，逐字节试探 `msgpack.unpackb` 找有效起点
- 判据：**文件大小小 ≠ 卡片损坏**，标准是标记与 msgpack 能否解出

## 2. 插件依赖判定

解析后从 ExtendedSaveData 提取 `com.<作者>.<插件>` GUID，与目标环境已装插件清单比对，差集即缺失插件。

环境归属参考判据：只含通用插件 GUID → 补丁系环境；含扩展父级/配饰插件 GUID → 扩展插件系环境。扩展插件包按自身说明声明兼容环境，装前确认；装后出现界面异常即回滚。验证环境归属查 `BepInEx\LogOutput.log` 有无插件加载失败、看 plugins 目录前缀。

**安装范围 = GUID 差集，不整套安装；写入游戏目录前先备份。**

## 3. 落点与校验

| 文件 | 判据 | 落点 |
|------|------|------|
| zipmod | 扩展名 `.zipmod` | 游戏根 `mods\` |
| BepInEx 插件 | `.dll` | `BepInEx\plugins\` |
| 角色卡 | 尾部含 `KoiKatuChara` | `UserData\chara\female\`（男 `male\`，旧版 `old\`） |
| 服装卡 | 尾部含 `KoiKatuClothes` | `UserData\coordinate\` |
| 场景卡 | 尾部含 `KoiKatuScene` | `UserData\studio\scene\` |

落位前校验 sha256 与 zip 条目；两个 zipmod 的 `manifest.xml` guid 相同 → 互为替代只留一个。

## 4. 故障速查

**配饰错位时改卡片数据，不删配饰——恋活头发即配饰，删除即光头。**

| 现象 | 查什么 |
|------|--------|
| 头发/配饰落在脚边 | 卡内动态骨骼数据、扩展父级插件是否加载 |
| 改位置保存后回退 | 动态骨骼数据覆盖、卡内旧偏移 |
| 服装卡加载后光身 | 服装卡只含衣服，手动补发型与配饰 |
| 缺 zipmod 红字 | 卡片 GUID 与 mods 扫描清单比对 |
| 装插件后界面异常 | 环境不匹配，删插件回滚 |

## 5. 自检

- [ ] 先解卡片标记与 GUID，再下结论？
- [ ] 插件安装判过环境、做过备份？

具体案例与历史错误见 `cases/`，遇错位、落位、插件问题先读对应条目。
