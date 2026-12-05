---
name: photoshop-2025
description: >-
  Photoshop 2025 (PS2025) practical operations, layer/mask/filter recipes, digital painting/lineart/illustration
  workflows, Live2D VTuber PSD layer splitting & prep, and Windows MCP automation playbook built from
  100-episode course (BV15mtcz7EYH), painting series (BV1LE1TzVECk), and Live2D PSD prep guides. Use this skill
  whenever the user asks to edit images, design posters/effects, draw or color illustrations/lineart/hair/anatomy
  in PS, split or prepare Live2D model PSDs in PS2025, troubleshoot PS tools/layers/masks/color grading, learn
  PS2025 features (Selection Brush, Remove Tool, Generative Fill, Adjustment Brush), or control Adobe Photoshop
  2025 via MCP (COM, ExtendScript JSX, or UXP batchPlay).
license: MIT
---

# Photoshop 2025 (PS2025) 实战操作与 MCP 自动化技能

本技能整合了 B 站 100 集 Photoshop 系统教程（`BV15mtcz7EYH`，48 集实战全视频实录提炼 + 52 集基础精讲/标准 PS2025 补充）以及 Windows 平台 Photoshop MCP 接入与操作规范。

## 一、参考资料按需检索（Progressive Disclosure）

**不要一次性通读所有参考文件**。根据任务类型，仅用 `read_file` 按需读取对应文档的指定片段：

| 文件 | 内容覆盖 | 何时读取 |
| :--- | :--- | :--- |
| [references/basics_p001_p052.md](./references/basics_p001_p052.md) | 基础界面、分辨率/色彩模式、选区抠图、四大蒙版、六组混合模式、Camera Raw、调色与通道 | 需要基础工具路径、快捷键、调色原理或通道抠图细节时 |
| [references/cases_p053_p076.md](./references/cases_p053_p076.md) | 实战案例 `P053–P076`（24 集全参数：图层顺序、混合模式、滤镜数值） | 复现磨砂玻璃、木墩贴图、水果冰封/切割/薄膜、热成像、烈焰玫瑰、拉直身份证等 |
| [references/cases_p077_p100.md](./references/cases_p077_p100.md) | 实战案例 `P077–P100`（24 集全参数：图层顺序、混合模式、滤镜数值） | 复现剪纸风、公章制作、龟裂字、花瓶贴图、羽毛、火焰字、粉尘、放射光效等 |
| [references/mcp_setup.md](./references/mcp_setup.md) | Windows COM / ExtendScript JSX / UXP WebSocket 三种 MCP 配置与能力边界 | 用户准备接入、排查或选择 Photoshop MCP Server 时 |
| [references/local-bridge.md](./references/local-bridge.md) | 本机 `photoshop_local` UXP 直连 `batchPlay` 只读描述符排查（`numberOfDocuments` / `documentID`） | 状态查询返回空活动文档或 `photoshop_layers` 找不到文档 ID 时 |
| [references/syllabus.md](./references/syllabus.md) | 100 集完整分集标题与时长索引（`P001–P100`） | 查找特定集数编号与时长 |
| [references/illustration_painting_bv1le.md](./references/illustration_painting_bv1le.md) | PS 板绘环境与左手快捷键、套索/对称尺、降透起稿勾线、头发分束、两点透视与四肢手掌结构（`BV1LE1TzVECk` 13 集实录） | 进行 PS 板绘插画、二次元头发分束、人体透视起稿或配置绘画工作区时 |
| [references/live2d_psd_prep.md](./references/live2d_psd_prep.md) | PS2025 Live2D 拆层红线、五官/头发/身体/手臂补绘细则、MCP/JSX 体检脚本及 `psd-check` 闭环 | 准备或排查 Live2D VTuber 立绘拆层 PSD、补绘遮挡区或与 `live2d` 技能联动验收时 |

---

## 二、PS2025 核心工作流与无损黄金法则

执行任何修图、合成或指导用户操作时，始终遵循以下原则：

1. **规格先行**：屏幕/网页/自媒体用 `RGB` + `72 ppi`；印刷/物料（名片、公章、喷绘）用 `CMYK` + `300 ppi`。
2. **智能对象保护**：缩放、旋转、透视或叠加滤镜前，优先将图层 **转换为智能对象**（避免反复 `Ctrl+T` 重采样变模糊，且智能滤镜参数可随时双击修改）。
3. **蒙版代替橡皮擦**：需要隐藏或过渡边缘时，添加 **图层蒙版**（黑隐白显），禁止直接擦除破坏原像素。
4. **调整图层 + 剪贴蒙版**：调色优先使用调整图层（色阶 `Ctrl+L`、曲线 `Ctrl+M`、色相/饱和度 `Ctrl+U`、色彩平衡 `Ctrl+B`），按 `Ctrl+Alt+G` 建剪贴蒙版仅作用于目标图层；调明暗不偏色时将调整图层混合模式改为 **明度**。
5. **PS2025 AI 优先路径**：
   - 粗选/配生成：优先用 **画笔选区工具（Selection Brush）** + **创成式填充/扩展（Generative Fill/Expand）**。
   - 去路人/电线/杂物：优先用 **移除工具（Remove Tool）→ 查找干扰物（Find Distractions）**。
   - 局部提亮压暗/调色：优先用 **调整画笔工具（Adjustment Brush）** 一笔自动生成带蒙版的调整图层。

---

## 三、Windows MCP 自动化执行协议

当已连接 Photoshop MCP Server（COM / ExtendScript / UXP）准备替用户自动操作 PS2025 时：

1. **前置检查**：
   - 确认 Photoshop 2025 与 MCP 客户端处于**相同 UAC 权限级别**（同为普通权限或同为管理员）。
   - 确保 PS 当前未停留在“另存为/滤镜确认/未提交文字”等**模态弹窗**中（否则 COM/JSX 会挂起超时）。
   - 执行快捷键前提醒或保持英文输入法。
2. **工具选型与闭环验证**：
   - 若会话已挂载 `photoshop_local` 类 UXP 直连工具：按 **`photoshop_status` → `photoshop_open`（获取文档 ID）→ `photoshop_layers`（获取图层结构与 ID）→ `photoshop_batch_play`（仅发送已知原生描述符，分阶段执行）→ `photoshop_export`（导出 PSD/PNG/JPG 验收）** 顺序操作；若状态查询报空活动文档（`Cannot read properties of null (reading 'id')`），按 [references/local-bridge.md](./references/local-bridge.md) 读取 `numberOfDocuments` 与 `documentID`。
   - 常规建文档、建组、改混合模式、调基础滤镜、批量导出优先直接调用 MCP 工具，**不要用 Computer Use 盲点屏幕坐标**。
   - 调用 PS2025 创成式填充/扩展需走 **UXP + `batchPlay`** 路线（以当前连接实际支持为准）；未封装的高级滤镜可通过 `ExecuteAction` / `batchPlay` 或运行预设 `.atn` 动作实现。
   - 复杂步骤执行完后，**导出一张预览图（PNG/JPG）用视觉检查图层融合与文字位置**，发现偏差再微调参数；遇到断连或超时先读回当前文档与图层状态再决定是否重试。
3. **人工接力边界**：涉及高度依赖肉眼看边缘的**自由手绘蒙版过渡、液化精修推拉、复杂钢笔手工打锚点**时，先尝试 `Select Subject` / `Color Range` / 蒙版羽化；若仍需精细手绘，明确指出画笔大小/硬度/流量并请用户手动涂抹该步。

---

## 四、48 集实战特效配方速查索引（P053–P100）

遇到类似需求时，先查下表定位编号与核心技法，再去对应 `references/cases_*.md` 读取精确图层顺序与数值：

| 类别 | 编号与效果名称 | 核心技法 / 关键参数提示 | 参考文件 |
| :--- | :--- | :--- | :--- |
| **材质质感** | `P053` 磨砂玻璃 | 圆角矩形填充 `10%` + 3 层滤色内阴影 + 正反双蒙版高斯模糊 `8.0px` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P054` 木墩贴图 | 图案另存 PSD → 木纹层 `纹理化 > 载入纹理`（缩放 `100%`、凸现 `8–9`、光照上） | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P065` 塑料薄膜 | 黑底 `云彩` → `液化` 推褶皱 → `铬黄渐变`(0/10) + 色阶 → 色彩范围提亮转 `强光` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P067` 磨砂背景 | 深底上方白色层 `添加杂色`(20%/平均/单色) 改 `叠加` + 复制反相微移降不透明度 `7%` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P074` 冷冻啤酒 / `P063` 冰封 | `混合选项 > 混合颜色带` 按 `Alt` 拆分滑块穿透冰块高光 + 蒙版遮挡过渡 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P077` 拉丝背景 | 云彩 → 铜板雕刻(短描边) → 连续 3 次径向模糊(缩放) → 正反旋转扭曲改 `变亮` | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| | `P087` 花瓶贴图 | 剪贴蒙版 `正片叠底` + 变形 `膨胀` + `混合颜色带` 拆分透高光 | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| **光影合成** | `P056` 飘散玫瑰 / `P097` 飞溅 | 动感模糊/液化残影 + 蒙版喷溅画笔 / 混合模式 `溶解` 造粒子噪点 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P057` 苹果水花 / `P064` 切割 | 蒙版画笔软过渡 + 变形贴合弧度；切割用椭圆选区拆分 + 椭圆斜切变形做截面 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P058` 汽车流光 / `P092` 风影 | `Ctrl+T` 非等比拉长+`透视` 改 `滤色`；风影用动感模糊(`250px`) + 取消通道 `R` 错位 + `风` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P059` 热成像 / `P060` 发光鹿角 | 热成像：5 层 `1.5` 倍递增动感模糊 + `渐变映射`；发光：3 层高斯模糊(`50/100/200`) + `颜色减淡` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P061` 水波纹 / `P086` 海浪 | 水波纹：云彩 + 径向模糊(`50`) + 铬黄渐变 + 色阶改 `强光`；海浪：两次 `波纹`(大/中) + `旋转扭曲` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P062` 水果爆炸 / `P078` 扩散之眼 | 盖印后 `风格化 > 凸出`（块/金字塔，大小 `5–30`，深度 `100–255`）+ 蒙版擦出主体 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P068` 梦幻线条 / `P069` 光斑 | 选区转路径描边 + `Ctrl+Alt+Shift+T` 连续缩放 25 层 + 光圈模糊；光斑用 `绘画涂抹` + `干画笔` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P070` 玫瑰倒影 | 倒影动感模糊(`90°/40px`) + 自制杂色/浮雕通道置换图 + `置换`(水平 `10`/垂直 `100`) | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P072` 流体星球 | 凸出 + 油画 + 液化纹理 → 正圆 `球面化`(`100%`) + `旋转扭曲`(`126°`) + 星环与光晕 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P073` 烈焰玫瑰 / `P079` 开灯 | 红通道反相两次极高光建 4 层 `线性减淡` 火焰；开灯 3 层柔边画笔（线性减淡取消透明形状图层 + 叠加 + 滤色） | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P088` 画烟雾 / `P095` 粉尘 | 烟雾：柔边白画笔 + `滤镜 > 其它 > 最大值`；粉尘：自定画笔开传递 + `溶解` + 渐变着色 | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| | `P093` 极速旋转 / `P098` 放射 / `P099` 发散光 | `1:1` 切变修缝垂直翻转 + `极坐标`；放射：`点状化`+`查找边缘`+`极坐标`+`风`+回转极坐标；发散：`径向模糊(缩放 100)` | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| **文字排版** | `P071` 路径文字 / `P075` 镭射3D | 选区扩展(`20–30px`)平滑(`8px`)建立工作路径排字；3D 圆环贴镭射漫射纹理 + 勾选白色 `线条` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P085` 龟裂字 / `P091` 火焰字 | `染色玻璃` 裂纹 + 渐变叠加/投影/自定义碎块笔刷；文字转形状加内外发光 + `渲染 > 火焰` 沿路径生成 | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| **抠图实用** | `P055` 拍立得 / `P076` 拉直身份证 | 矩形填充 `0%` 设 `挖空：深` + 底层必须为背景图层；身份证用 `透视裁剪` + 圆角矩形 + 仿制图章修边 | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P082` 钢笔抠图 / `P083` 公章 / `P089` 画中画 | 钢笔 `Ctrl`/`Alt` 调锚点手柄；`38×38mm` CMYK + `50%` 星形 + 内侧路径文字 + 划痕做旧；同次 `Ctrl+T` 对齐 + `Ctrl+Alt+Shift+T` | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| **插画海报** | `P066` 水墨 / `P080` 剪纸风 / `P081` 复古游戏 | 晶格化+中间值+光照效果+反向渐变映射；`Ctrl+Alt+Shift+T` 10 层叠影配投影(`22px/50px`)；缩像素 + `索引颜色(19色)` | [cases_p053_p076.md](./references/cases_p053_p076.md) |
| | `P084` 怪诞风 / `P090` 羽毛 / `P094` 剪贴花朵 | 分块错位 + `PL05` 调色；白条+`风`+`极坐标`+`切变`做羽毛；字母选区蒙版 + 跨界花朵 `3px` 羽化修边 | [cases_p077_p100.md](./references/cases_p077_p100.md) |
| | `P096` 粉笔 / `P100` 多彩油画 | 去色 + `查找边缘` + 反相改 `滤色` 叠多层；`油画` + `海报边缘(8/1/1-2)` + `渐变映射` + AI 立体字穿插 | [cases_p077_p100.md](./references/cases_p077_p100.md) |

---

## 五、PS2025 板绘插画与 Live2D PSD 拆层速查

1. **PS 板绘与结构起稿（详见 [illustration_painting_bv1le.md](./references/illustration_painting_bv1le.md)）**：
   - **画布与环境**：插画新建 **`300 ppi`**，禁用只勾 C 盘作暂存盘；`Alt`/`Z`/`C`/`A`/`S`/`D` 等左手集中键位后务必保存工作区；始终在背景层上方新建图层起稿。
   - **套索与头发分束**：`套索 + 隐藏蚂蚁线(Ctrl+H)` 一边卡重一边放轻塑造硬切边；头发先定「卤蛋」体块与发旋/发缝蓬松三角，按**前（刘海）/中（耳界侧发）/后（后发）**与大中小发束分层，AB 面扭转交接处主动加厚留隙，长发遇肩胸必做绕行转折。
   - **人体四步法**：`火柴人比例 → 降透梯形剪影 → 3D 几何体块+横截面 → 顺结构勾线`；透视严守「近长远短」。
2. **Live2D 立绘拆层与 PS2025 导出红线（详见 [live2d_psd_prep.md](./references/live2d_psd_prep.md)）**：
   - **硬性规格**：`RGB 8-bit sRGB`、透明底、推荐 `4000px` 高；导出前清空 `窗口 → 路径` 对称路径、缩览图剪切到图层边界查游离脏点、禁用 `Fill`（全 `100%` 改用 `Opacity`）、混合模式仅限 `正常/正片叠底/滤色/线性减淡(100%)`、单层定形蒙版全部应用、全模型剪贴蒙版 `≤ 64`（多束刘海投影合并为单层置于 `脸部线稿` 与 `脸部底色` 之间）。
   - **拆层与切口**：先拆后补；**半透明部件（薄纱/丝带）严禁用圆形交叠切口**（防 Alpha 叠加发黑），必须平直对缝；不透明关节用圆形/椭圆形交错切口。原画定稿后五官直切防外部生图漂移，补绘回传用 `差值` 对齐 + 套索蒙版局部融合。
   - **官方插件与脚本避坑**：Cubism 5 素材分割插件（`插件 → Live2D Cubism Material Separation`）非扩散生成、选区须 `≤ 400 万 px`；运行官方脚本严守顺序 **`Live2D_Preprocess.jsx`（不想被合并的组名开头加 `*`）→ `Live2D_Cleaning.jsx`（严禁重名层/组防误删）**。
   - **跨技能验收闭环**：PS 端保存母图 `*_master.psd` 与交付版 `*_cubism.psd` 后，移交 **`live2d`** 技能运行 `python "~/.agents/skills/live2d/scripts/live2d_cli.py" psd-check "<file.psd>" --json`（Windows PowerShell 可用 `"$HOME\.agents\skills\live2d\scripts\live2d_cli.py"`）自动体检，通过后再进 Cubism 绑定（面向 VTS/5.2 及更早版本时选「5.2 或更早版本的混合模式」导入）。
