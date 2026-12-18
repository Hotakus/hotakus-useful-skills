# 案例 001：多视角参考与 primitive-only 建模陷阱

## 现象

- 2026-12-15，fufu 玩偶 Blender 建模会话：v2 版用椭球、圆管等简单 primitives 拼装，并在缺少多角度实拍时凭想象补了“耳机头梁弧/太阳穴侧弧”。渲染图看起来完整，用户判定“精度太低、和真实玩偶不同”。
- v2 官方三视图轮廓 IoU：front 0.881 / side 0.751 / back 0.816；但结构多处与实物不符（详见排查路径）。
- 后续改用手臂结构、发根套、双马尾根部、曲面发片、裙褶等后，v3 第三轮 IoU 为 front 0.8738 / side 0.7519 / back 0.8090，audit pass 110 objects / 193,556 tris / 0 缺陷，但造型仍未达到“实拍同款”验收。

## 排查路径

1. 对比官方三视图 `ref/L/prize_img_63659_1..3.jpg`（bbox 归一化 + 轮廓 IoU + 叠加图）→ 发现剪影接近但结构不对。
2. 下载实拍评测 24 张 `ref/review/review_01..24.webp`（からすねコウ，2023-12-10，https://karasunekou.com/sega-fuwapuchi-preciality-nuigurumi-hatsune-miku/）→ 确认实物结构：
   - 头顶是整片头发+中缝，没有“耳机头梁弧”；黑粉带子是双马尾根部发根套；
   - 肩/上臂裸露肤色，只有前臂是深灰缎面袖+青色袖口，前臂有红色“01”标记；
   - 双马尾是宽扁枕形布片（有中缝/底缝），末端宽扁收口；
   - 领口是深蓝缎带蝴蝶结+白圆徽章（月桂+皇冠+字）+青色饰带；
   - 婴儿服下摆有青色虚线并分叉，灰缎面裙有褶皱。
3. 建立 `fufu-blender/METHOD_AND_ERRORS.md`，记录正确方法、错误清单、方案与每轮指标。
4. 比较实拍视角：正面 review_22、左侧 review_07、右侧 review_08、背面 review_15、俯视 review_14、脸特写 review_13/17–21、徽章 review_03/04/09。

## 解决

- 参考：官方三视图 + 24 张实拍多角度图；用 bbox 归一化做正/侧/背轮廓比对。
- 造型：先 blockout 定比例，再用 `ribbon_sheet()` 曲面片 + Solidify/Subsurf 做发片；用非旋转月桂叶/皇冠块做徽章；用 pleat 几何做裙褶。
- 结果：BUILD 114 objects；applied audit pass 110 objects / 193,556 tris / 0 defect；IoU front 0.8738 / side 0.7519 / back 0.8090；`fufu.blend` 2,338,543 B（md5 faa7f7bf5bf70d02d9ed763d1457690c）；`fufu.glb` 3,206,848 B（md5 7ca3307ee35fa2f7c51c3c3c8a6ad0b4）。已验证（网格健康与文件），造型准确度验收未完成。

## 错误做法

- 单视图/无实拍就补全不可见结构 → 编造出不存在的耳机头梁弧与侧弧。
- 只用简单 primitives 拼成品 → 布艺/发片/分缝/折叠结构无法还原。
- 把 2D 轮廓 IoU 高或渲染好看当作造型准确 → 用户否定；BenchCAD 亦显示 2D IoU 0.95+ 但真实 3D 分 0.41–0.64。
- 直接压扁双马尾截面 → tail-L/R 各 74/77 处自交，回退。
- 旋转薄椭球做月桂叶 → 5 个对象法线反转 fail，改为非旋转椭球。

## 残留

- 双马尾扁片+中缝（压扁会自交，未解决）、蝴蝶结折叠布片网格、徽章文字/月桂浮雕精度、青色虚线/后摆分叉、实拍多视角（visual hull）交叉验证未完成。

## 来源

- 2026-12-15 本会话；実拍评测：https://karasunekou.com/sega-fuwapuchi-preciality-nuigurumi-hatsune-miku/ ；官方商品页：https://segaplaza.jp/prize/B103450/ ；3DHarnessBench：https://llada60.github.io/3DHarnessBench/ ；BenchCAD：https://benchcad.com/blog/2d-proxy
