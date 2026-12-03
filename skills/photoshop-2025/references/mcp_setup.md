# Adobe Photoshop 2025 (PS2025) 核心功能与 MCP 自动化接入指南

> 本文档面向 **Windows 平台** 的 Adobe Photoshop 2025 学习与自动化实践，整理了 **Model Context Protocol (MCP)** 控制 Photoshop 的主流开源方案、典型工具能力、后续接入配置步骤，以及 **PS2025 核心新功能与无损编辑工作流**。

---

## 一、Antigravity Marketplace 插件检查结论

在 Antigravity Marketplace 中检索 `photoshop`、`adobe`、`mcp` 后，**目前暂无官方或内置的 Photoshop MCP 插件/Skill**。
因此，后续若要让 AI 助手（如 Antigravity / Claude / Cursor）直接控制本地 Photoshop 2025，需通过 **开源 Photoshop MCP Server** 以本地 `mcpServers` 配置方式接入。

---

## 二、如何通过 MCP 控制 Photoshop 2025

目前开源社区控制 Photoshop 的 MCP Server 主要采用 **3 种技术路线**，在 Windows 下各有优缺点：

| 方案类型 | 代表开源项目 | 通信链路 | 优点 | 局限性 |
| :--- | :--- | :--- | :--- | :--- |
| **1. UXP 插件 + WebSocket 代理** | `matrayu/adobe-mcp`<br>`Immersive-Media-Technologies/photoshop-mcp-imt` | MCP Server (Python/Node) ↔ 本地 WebSocket/Socket.io 代理 ↔ PS 内置 **UXP 插件** | 支持最新 PS 2024/2025 原生 UXP API 与 `batchPlay`；适合调用 **Generative Fill / Firefly**、处理模态状态 | 配置相对复杂，需通过 **Adobe UXP Developer Tool (UDT)** 加载插件 |
| **2. Windows COM 自动化 (Python)** | `loonghao/photoshop-python-api-mcp-server` (`photoshop-mcp-server`) | MCP Server (`uvx` / Python) ↔ `photoshop-python-api` ↔ **Windows COM 接口** | **无需在 PS 内安装插件**，纯 Python/COM 驱动，开箱即用，适合文档/图层/批量导出 | 仅限 **Windows**；部分最新 AI/UI 交互需借助 Action Descriptor (`ExecuteAction`) |
| **3. ExtendScript (JSX) 桥接** | `alisaitteke/photoshop-mcp`<br>`ajfonthemove/photoshop-mcp` | MCP Server (Node.js) ↔ 系统脚本桥接 (Windows COM / macOS AppleScript) ↔ **ExtendScript (.jsx)** | 工具生态丰富（部分项目提供 **110+ 工具**），涵盖图层、滤镜、文字、切图与批量导出 | JSX 属于旧版脚本引擎，复杂异步操作与现代 UXP UI 能力不如 UXP 原生 |

---

## 三、Photoshop MCP Server 典型暴露的工具能力

无论采用 UXP、COM 还是 JSX 方案，主流 Photoshop MCP Server 通常会围绕以下 **7 大类能力** 提供工具（Tools）：

1. **文档与画布管理（Document & Canvas）**
   - 新建文档（指定宽高、分辨率、RGB/CMYK、背景色）、打开/保存/另存为 PSD、关闭文档。
   - 修改图像大小（Image Size）、画布大小（Canvas Size）、裁剪（Crop）、切换色彩模式。
2. **图层与蒙版操作（Layers & Masks）**
   - 新建/复制/删除/重命名/合并/拼合图层，调整图层顺序与编组（Layer Groups）。
   - 修改不透明度（Opacity）、填充（Fill）、混合模式（Blend Modes，如正片叠底、滤色、叠加）。
   - 添加图层蒙版（Layer Mask）、剪贴蒙版（Clipping Mask）、智能对象（Smart Object）转换、调整图层（Adjustment Layers）。
3. **选区与修图（Selections & Retouching）**
   - 创建选区（矩形、椭圆、魔棒、色彩范围、主体选择 Select Subject）、羽化（Feather）、反选（Inverse）、取消选区。
   - 内容识别填充（Content-Aware Fill）、污点修复/局部填充。
4. **滤镜与调色（Filters & Adjustments）**
   - 高斯模糊（Gaussian Blur）、动感模糊、锐化（Unsharp Mask / Smart Sharpen）。
   - 色阶（Levels）、曲线（Curves）、色相/饱和度（Hue/Saturation）、亮度/对比度、色彩平衡。
5. **文字与矢量图形（Type & Vector）**
   - 创建和编辑文字图层（字体、字号、颜色、行距、对齐方式）。
   - 创建基础矢量形状图层或路径描边/填充。
6. **生成式 AI 工作流（Generative AI — 主要由 UXP / `batchPlay` 支持）**
   - 触发 **创成式填充（Generative Fill）**、**创成式扩展（Generative Expand）** 并传入提示词（Prompt）。
7. **导出与批处理（Export & Batch Actions）**
   - 导出为 PNG / JPG / WebP / PDF，批量导出所有可见图层为独立图片。
   - 自动将长图/横幅切分为多张社媒轮播图（Carousel）。
   - 运行已录制的 Photoshop 动作（`.atn` Actions）。

---

## 四、后续在 Windows 上接入 PS2025 MCP 的配置步骤

当你准备将本机 Photoshop 2025 接入 MCP 客户端（如 Antigravity、Claude Desktop 或 Cursor）时，可按以下两条推荐路径选择其一进行配置：

### 路径 A：Windows COM 方案（推荐新手快速上手，免装 PS 插件）

1. **前置条件**：
   - 本机已安装 **Adobe Photoshop 2025**（Windows 版）。
   - 已安装 **Python 3.10+** 及 [`uv`](https://docs.astral.sh/uv/)（提供 `uvx` 命令）。
2. **在 MCP 客户端配置文件中添加服务**（例如 `mcp_config.json` 或 `claude_desktop_config.json`）：
   ```json
   {
     "mcpServers": {
       "photoshop-python": {
         "command": "uvx",
         "args": [
           "--python",
           "3.10",
           "photoshop-mcp-server"
         ],
         "env": {
           "PS_VERSION": "2025"
         }
       }
     }
   }
   ```
   > **提示**：如果遇到 `PS_VERSION` 识别问题，可尝试改回 `"2024"` 或留空让 `photoshop-python-api` 自动探测已注册的 COM ProgID。

### 路径 B：Node.js / ExtendScript 方案（工具数量多，适合图层/切图/批处理）

1. **前置条件**：
   - 本机已安装 **Adobe Photoshop 2025** 与 **Node.js (v18+)**。
2. **在 MCP 客户端配置文件中添加服务**：
   ```json
   {
     "mcpServers": {
       "photoshop": {
         "command": "npx",
         "args": [
           "-y",
           "@alisaitteke/photoshop-mcp"
         ]
       }
     }
   }
   ```

### 路径 C：UXP 插件方案（适合需要调用 PS2025 生成式 AI 与现代 UXP 接口）

1. **前置条件**：
   - 从 Adobe Creative Cloud 安装 **Adobe UXP Developer Tool (UDT)**。
   - 克隆对应仓库（如 `matrayu/adobe-mcp` 或 `Immersive-Media-Technologies/photoshop-mcp-imt`）。
2. **配置步骤**：
   - 在 Photoshop 2025 中开启插件开发权限：**首选项 → 插件 → 启用开发人员模式（Developer Mode）**。
   - 启动本地 Proxy/WebSocket 桥接服务（通常为 Node.js 服务）。
   - 打开 **UXP Developer Tool**，加载仓库中的 Photoshop UXP 插件（`manifest.json`）并点击 **Load**，使其在 PS2025 中运行。
   - 在 MCP 配置文件中注册对应的 Python/Node MCP Server。

### Windows 环境常见注意事项
- **权限一致**：Photoshop 2025 与 MCP 客户端（AI 编辑器）**不要一个用管理员权限运行、另一个用普通权限运行**，否则 Windows COM / 本地进程通信会被 UAC 拦截。
- **避免模态弹窗阻塞**：当 PS2025 处于打开对话框（如“另存为”弹窗、滤镜参数确认窗）或文本编辑未提交状态时，COM / ExtendScript 调用会挂起或超时；执行自动化前请确保处于常规画布状态。
- **先开 PS 或允许自动拉起**：建议先手动启动 Photoshop 2025 并打开目标文档，再由 AI 发起 MCP 工具调用，稳定性更高。

---

## 五、Photoshop 2025 (v26.x) 核心新功能与工作流要点

结合 PS2025 的核心更新（由 **Adobe Firefly Image 3** 驱动）与现代无损修图理念，学习时应重点掌握以下特性：

### 1. 画笔选区工具（Selection Brush Tool）
- **核心作用**：像使用画笔一样直接在画面上“涂抹”出选区，并实时以半透明彩色叠加层显示选区范围，支持加选与减选。
- **最佳搭配**：与 **创成式填充（Generative Fill）** 配合极佳——由于 AI 生成不需要像素级精确边缘，用画笔快速粗涂目标区域即可直接生成替换内容。

### 2. 移除工具与干扰物移除（Remove Tool & Distraction Removal）
- **查找干扰物（Find Distractions）**：PS2025 在移除工具中内置了 AI 自动检测，可一键识别并清除常见背景杂物：
  - **人物（People）**：自动扫描并高亮背景中的路人/杂乱人群，一键消除。
  - **电线与线缆（Wires and Cables）**：自动识别天空、建筑间的电线、电缆并清理，无需手动沿线涂抹。
- **生成式 AI 模式**：移除工具可根据场景复杂度自动或手动切换使用生成式 AI 补全复杂背景纹理。

### 3. 创成式填充 / 扩展 / 生成背景（Firefly Image 3）
- **创成式填充（Generative Fill）& 创成式扩展（Generative Expand）**：在 Firefly 3 引擎加持下，光影融合度、皮肤/材质细节与透视准确性显著提升。
- **生成类似内容（Generate Similar）**：当某次生成结果接近预期但还不够完美时，可直接基于该变体继续生成相似结果，无需重新输入提示词。
- **参考图像（Reference Image）**：可上传参考图引导 AI 的构图、风格与色调。
- **生成背景（Generate Background）**：主体抠图后在上下文任务栏一键替换并匹配环境光影的背景。

### 4. 调整画笔工具（Adjustment Brush Tool）
- **核心作用**：将“选区 + 调整图层 + 图层蒙版”三步合为一笔。
- **工作方式**：选择调整画笔并选定调整项（如曝光度、亮度、饱和度、对比度、色相、色温）后直接在画面涂抹，PS 会**自动生成对应的调整图层与蒙版**，非常适合人像局部提亮/压暗（Dodge & Burn）和局部调色。

### 5. 上下文任务栏（Contextual Task Bar）
- **核心作用**：跟随光标/选区动态变化的浮动快捷工具栏，大幅减少在顶部菜单和面板间来回切换的操作成本。
- **典型场景**：
  - 选区状态下：快速提供 **选择主体、移除背景、反选、羽化、创成式填充**。
  - 裁剪/变换状态下：快速提供 **旋转、翻转、创成式扩展**。

### 6. 现代无损编辑工作流（Non-Destructive Workflow）
在学习 100 集教程与后续使用 MCP 自动化时，始终坚持以下无损原则：
1. **保留原图**：背景图层复制一份或转为 **智能对象（Smart Object）** 后再缩放、变换与加滤镜（智能滤镜可随时双击修改参数）。
2. **用蒙版代替橡皮擦**：需要隐藏画面局部时使用 **图层蒙版（Layer Mask）**（黑隐白显），切勿直接用橡皮擦销毁像素。
3. **用调整图层代替直接调色**：优先使用曲线、色阶、色相/饱和度等 **调整图层（Adjustment Layers）**，配合 **剪贴蒙版（Clipping Mask）** 仅作用于特定图层，便于随时微调或通过 MCP 批量修改参数。
