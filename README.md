# Photoshop 2025 AI Skill & 百集实战全参数知识库

[![Skill Standard](https://img.shields.io/badge/Agent_Skill-photoshop--2025-blue)](./skills/photoshop-2025/SKILL.md)
[![Course Episodes](https://img.shields.io/badge/Episodes-100_(48_Cases_Full_Params)-brightgreen)](./raw_syllabus.md)
[![Photoshop](https://img.shields.io/badge/Adobe_Photoshop-2025_(v26.x)-31A8FF)](./ps2025_mcp_guide.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

将 B 站 100 集 Photoshop 零基础到实战教程（[`BV15mtcz7EYH`](https://b23.tv/vKTWzdN)，总时长 17 小时 11 分 33 秒）、PS 板绘插画教程（`BV1LE1TzVECk` 13 集）以及 **Live2D VTuber 拆层 PSD 官方规范与插件/脚本指南** 系统化整理为 **AI 可直接按需学习的“三合一” Agent Skill（`photoshop-2025`）**、**48 集全参数实战笔记** 与 **Windows Photoshop 2025 MCP 自动化接入指南**。

> **为什么值得装？**  
> 教程后半段 **48 个综合实战练习题（P053–P100）** 中有 35 集在原视频平台缺失或字幕错位，本项目已通过逐集读取原视频画面（图层面板、混合模式、滤镜弹窗）与讲师口播，**100% 补全了全部 48 集实战案例的真实图层顺序、菜单路径与精确数值参数**。

---

## 🤖 发送给你的 Agent（让 AI 一键学会 PS）

把下面这段话直接发给你的 AI 助手（**Antigravity / Claude Code / Codex / Cursor / OpenClaw** 等），它会自己读指南并把 Skill 装好：

```text
请阅读这个仓库的安装说明并帮我安装 photoshop-2025 技能：
https://github.com/DannyLoyal/photoshop-2025-skill/blob/main/AGENT_INSTALL.md

如果可以直接执行命令，优先用 npx skills add DannyLoyal/photoshop-2025-skill --skill photoshop-2025 安装；
如果不支持 npx，请按 AGENT_INSTALL.md 把 skills/photoshop-2025/ 安装到我的全局 skills 目录并校验文件完整性。装好后告诉我你学会了哪些 PS2025 能力。
```

> 如果是 **网页版 ChatGPT（无本地终端/文件系统）**：直接下载根目录的 [`PS2025_全量合集_发给GPT学习.md`](./PS2025_全量合集_发给GPT学习.md)（单文件约 284 KB，已包含修图特效 + 板绘插画 + Live2D 拆层全量内容）上传给 GPT 即可。

---

## 📦 命令行安装（人类开发者适用）

如果你使用 `skills` CLI（支持 Claude Code、Cursor、Codex、Antigravity 等）：

```bash
# 查看仓库内可用技能
npx skills add DannyLoyal/photoshop-2025-skill --list

# 安装 photoshop-2025 技能
npx skills add DannyLoyal/photoshop-2025-skill --skill photoshop-2025
```

或者直接下载仓库内的压缩包 [`photoshop-2025-skill.zip`](./photoshop-2025-skill.zip)，解压出 `photoshop-2025/` 放到 `~/.agents/skills/photoshop-2025/`（全局）或项目根目录的 `.agents/skills/photoshop-2025/`（项目级）。

---

## 🗂️ 仓库目录结构

```text
.
├── README.md                              # 项目主页与快速安装说明
├── AGENT_INSTALL.md                       # 专门写给 AI Agent 的自动安装与自检说明书
├── LICENSE                                # MIT 开源协议
├── photoshop-2025-skill.zip               # 单文件可分发 Skill 压缩包（约 108 KB，含 10 个文件）
├── PS2025_全量合集_发给GPT学习.md            # 单文件三合一全量合集（适合直接上传给网页版 GPT/Claude）
├── PS2025_学习笔记与MCP操作手册.md           # 100 集分阶段路线图 + MCP 映射 + 快捷键/避坑速查
├── notes_part1_basics.md                  # P001–P052 基础精讲与标准 PS2025 补充
├── notes_part2_cases_a.md                 # P053–P076 实战案例上（24/24 全参数）
├── notes_part3_cases_b.md                 # P077–P100 实战案例下（24/24 全参数）
├── ps2025_mcp_guide.md                    # Windows 下 PS2025 MCP 三路接入指南与新特性解析
├── raw_syllabus.md                        # 100 集原始分 P 标题与时长目录
└── skills/
    └── photoshop-2025/                    # 标准 Agent Skill 目录（npx skills 默认识别）
        ├── SKILL.md                       # 精简主指令（无损法则 + MCP 协议 + 48 集特效 + 板绘/Live2D 速查）
        ├── agents/
        │   └── openai.yaml                # Codex 显示名称与隐式触发配置
        └── references/                    # 按需加载参考库（Progressive Disclosure，共 8 份）
            ├── basics_p001_p052.md
            ├── cases_p053_p076.md
            ├── cases_p077_p100.md
            ├── illustration_painting_bv1le.md  # PS 板绘插画、头发分束与人体透视（13 集实录）
            ├── live2d_psd_prep.md              # Live2D 立绘拆层红线、Cubism 5 插件与官方脚本铁律
            ├── local-bridge.md                 # 本机 photoshop_local UXP 直连与文档 ID 排查
            ├── mcp_setup.md
            └── syllabus.md
```

---

## ✨ 内容亮点

1. **按需加载（Progressive Disclosure），不浪费上下文**：`SKILL.md` 仅保留核心规则与 **48 集实战特效配方索引表**，AI 需要做某个效果（如磨砂玻璃 `P053`、木墩贴图 `P054`、火焰字 `P091`、多彩油画 `P100`）时再去读取对应的参考章节。
2. **48/48 实战全参数覆写**：包含精确的画布尺寸/DPI、混合模式、3 层内阴影角度/阻塞/距离、混合颜色带 `Alt` 拆分、置换贴图比例、`Ctrl+Alt+Shift+T` 叠层次数等真实讲师参数。
3. **专为 PS2025 + MCP 实战设计**：
   - 梳理 **Windows COM**（免插件）、**ExtendScript JSX**（110+ 工具）、**UXP + WebSocket**（支持创成式填充 `batchPlay`）三条开源 MCP 接入路径；
   - 明确指出哪些任务直接走 MCP 秒级执行，哪些精细手涂/液化步需配合预览图或人工接力。
4. **拓展覆盖板绘插画与 Live2D 皮套拆层**：
   - 收录 `BV1LE1TzVECk` 13 集 PS 板绘环境配置、套索硬切边、头发大中小发束分层与人体透视四步法；
   - 收录 Live2D 立绘拆层红线（`RGB 8-bit sRGB`、禁用 `Fill`、半透明平直对缝）、Cubism 5 官方素材分割插件规则、`Live2D_Preprocess.jsx → Live2D_Cleaning.jsx` 执行铁律及 `psd-check` 验收闭环。

---

## 🙏 致谢与说明

- 原教程视频来源：B 站《【PS教程】100集（全）从零开始学Photoshop软件基础（2025新手入门实用版）》（[`BV15mtcz7EYH`](https://b23.tv/vKTWzdN)，UP 主：即梦AI漫剧干货）。
- 本仓库仅包含个人学习整理而成的 Markdown 笔记、Skill 指令封装与开源 MCP 配置文档（不包含原视频文件），采用 [MIT License](./LICENSE) 开源分享。
