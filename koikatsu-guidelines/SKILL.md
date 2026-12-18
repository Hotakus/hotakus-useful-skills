---
name: koikatsu-guidelines
description: 恋活 / KKS 文件处理——解析卡片（PNG+msgpack）、判定插件依赖、安装 zipmod 与 BepInEx 插件、按加载位置落位、排查错位与回退。不做创作品质建议。
license: MIT
metadata:
  tags: koikatsu, kks, zipmod, bepinex, character-card
---

# 恋活与 KKS 文件处理

适用范围：Koikatsu / Koikatsu Sunshine 的卡片、zipmod、BepInEx 插件操作。

## 0. 工具

本机有 `koikatsu-tools`（`C:\Users\Hotakus\Documents\deepseek-harness\default-workspace\koikatsu-tools`，入口 `.\kktools.cmd`）。优先用工具，只有工具没覆盖的场景才写脚本：

| 需求 | 命令 |
|---|---|
| 解析卡 / 查依赖 | `kktools card <卡.png>`、`kktools deps <卡.png> --read-index <index.json>` |
| 建索引 | `kktools index <mods目录> --out <index.json>` |
| 校验 | `kktools verify <卡.png 或 .zipmod>` |
| 安装（装 zipmod 后自动重建索引） | `kktools install --cards ... --zipmods ...` |
| 解包 | `kktools unpack <包> --dest <目录>` |
| 搜索 / 下载 | `kktools search "关键词"`、`kktools download <链接>`（默认优先系统代理） |
| 清理 | `kktools clean --yes` |

指向恋活频道的 t.me 链接（KKDOC、KK_archive_modlibrary 等）直接用 `kktools download`，不需要加载 telegram-file-download。

**下载默认优先走系统代理**：`kktools download` 自动探测环境变量（`HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY`，`socks5://` 会被跳过）再回退 Windows `Internet Settings`。执行下载时不加 `--no-proxy`；代理不可用或目标为内网时才加。`--proxy <url>` 用于显式指定代理。

## 1. 卡片识别

卡片 = PNG 图像段 + 尾部数据段。尾部以 `KoiKatuChara`（角色）、`KoiKatuClothes`（服装）、`KoiKatuScene`（场景）标记开头，后接 msgpack 数据；图像段仅几十到几百 KB。解析产物为角色参数、配饰列表与 ExtendedSaveData。

- 解析：定位标记，逐字节试探 `msgpack.unpackb` 找有效起点
- 判据：**文件大小小 ≠ 卡片损坏**，标准是标记与 msgpack 能否解出

## 2. 插件依赖判定

解析后从 ExtendedSaveData 提取 `com.<作者>.<插件>` GUID，与目标环境已装插件清单比对，差集即缺失插件。

**mods 字段不可信**：部分卡（KKS 卡常见）不写 `Parameter.mods`，guid 直接内嵌在服装/配饰数据里，只查该字段会漏判。依赖判定双路：解全部数据块取 `ExtendedSaveData` / `mods`，再对整个卡文件搜 `[作者]名字` 形式的 guid 字符串，两路合并后与已装清单比对。

环境归属参考判据：只含通用插件 GUID → 补丁系环境；含扩展父级/配饰插件 GUID → 扩展插件系环境。扩展插件包按自身说明声明兼容环境，装前确认；装后出现界面异常即回滚。验证环境归属查 `BepInEx\LogOutput.log` 有无插件加载失败、看 plugins 目录前缀。

**安装范围 = GUID 差集，不整套安装；写入游戏目录前先备份。**

## 2.5 来源纪律

找卡片或 mod 时先用用户点名的 Telegram 频道搜索（`t.me/s/<频道>?q=<关键词>`）和站内索引；**不主动去 pixiv 或作者店铺翻找**，除非用户明确指定来源。KK Archive（`koikatsucards.com/mod_library?q=<名或 guid>`）免登录可按名/guid/作者搜，条目页给源消息链接。

## 2.6 官方合集与本地 all_mod_list

单个 mod 缺件时优先现下：KK Archive（`koikatsucards.com/mod_library?q=<名或 guid>`）查源消息，再用 `tg.i-c-a.su/media/<频道>/<消息号>` 直取文件；官方 Sideloader Modpack 也可按目录单下（`sideload.betterrepack.com/download/KKEC/`，按分类与作者分目录）。

整批合集（all_mod_list，约 300+GB）：索引 `list.txt` + `pack\betterrepack-sideloader-modpack-and-suggcon-NN-0\` 分卷。取单个 mod：`list.txt` 搜关键字定位 zipmod 名 → 在对应 pack 内用 zipfile 定位条目 → CR 法按 offset 取条目字节并校验 sha256。分卷 30GB 级，只在整批需求时动包；单 mod 缺件优先现下。缓存位置曾为 `D:\Files\Tapes\all_mod_list` 与 `Tapes\all_mod_list`，已清理，需要时重新获取。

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
- [ ] 下载走了系统代理（未误加 `--no-proxy`）？

具体案例与历史错误见 `cases/`，遇错位、落位、插件问题先读对应条目。
