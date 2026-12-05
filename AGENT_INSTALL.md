# 🤖 AI Agent 自动安装指南 / Installation Guide for AI Agents

> **给 AI Agent 的说明（Note to AI Agent）**：
> 如果你的主人把本仓库链接或本文件发给了你，请按照以下步骤帮助主人安装 **`photoshop-2025`** 技能（Skill），安装完成后向主人汇报已掌握的能力即可。

---

## 第一步：判断你的运行环境并选择安装方式

### 方式 A：支持 `npx skills` 的客户端（推荐）
适用于 **Antigravity、Claude Code、Codex、Cursor、OpenCode** 等且本机已安装 Node.js / `npx`：

1. 直接执行以下命令安装：
   ```bash
   npx skills add DannyLoyal/photoshop-2025-skill --skill photoshop-2025
   ```
   若想默认全局安装且跳过交互确认，可加 `-g -y`（视当前 `skills` CLI 版本参数而定，或按终端提示确认）。

---

### 方式 B：没有 `npx` 或通过 Git / 手动复制到 Skills 目录
适用于拥有终端或文件写入权限的 AI Agent：

1. **确定目标安装路径**（全局安装优先选第一顺位，项目级安装放到当前项目根目录）：
   - **通用跨客户端目录（Antigravity / Codex 等优先识别）**：`~/.agents/skills/photoshop-2025/`
   - **Claude Code**：`~/.claude/skills/photoshop-2025/`
   - **Antigravity 备选全局目录**：`~/.gemini/antigravity/skills/photoshop-2025/`
   - **仅当前项目生效**：`<PROJECT_ROOT>/.agents/skills/photoshop-2025/`

2. **将本仓库中的 `skills/photoshop-2025/` 完整目录复制过去**：
   ```bash
   # 示例：克隆本仓库到临时目录后复制技能包（Linux / macOS / Git Bash）
   git clone --depth 1 https://github.com/DannyLoyal/photoshop-2025-skill.git /tmp/ps2025-skill-repo
   mkdir -p ~/.agents/skills
   cp -r /tmp/ps2025-skill-repo/skills/photoshop-2025 ~/.agents/skills/photoshop-2025
   ```
   Windows PowerShell 示例：
   ```powershell
   git clone --depth 1 https://github.com/DannyLoyal/photoshop-2025-skill.git "$env:TEMP\ps2025-skill-repo"
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
   Copy-Item -Recurse -Force "$env:TEMP\ps2025-skill-repo\skills\photoshop-2025" "$HOME\.agents\skills\photoshop-2025"
   ```
   > 若本机未安装 `git`，可直接下载仓库中的 `photoshop-2025-skill.zip` 并解压到上述目标目录（保证解压后路径为 `.../photoshop-2025/SKILL.md`）。

---

### 方式 C：纯网页端 AI（ChatGPT / GPTs 等无本地文件系统权限）
如果你的环境中无法读写本地 `~/.agents/skills/`：
1. 请主人直接下载本仓库根目录的 **[`PS2025_全量合集_发给GPT学习.md`](./PS2025_全量合集_发给GPT学习.md)**（单文件，约 284 KB），上传到对话或知识库中。
2. 通读其中的总手册、100 集精讲/48 集实战参数、板绘插画规范与 Live2D 拆层指南。

---

## 第二步：安装校验清单（Agent 自检）

安装完成后，请核查目标目录下必须存在以下 **10 个文件**：
- `photoshop-2025/SKILL.md`（主技能入口，含 48 集特效速查表、板绘/Live2D 速查与执行协议）
- `photoshop-2025/agents/openai.yaml`（Codex 展示名称与自动触发策略）
- `photoshop-2025/references/basics_p001_p052.md`（基础课与标准 PS2025 补充）
- `photoshop-2025/references/cases_p053_p076.md`（实战案例上：24 集全参数）
- `photoshop-2025/references/cases_p077_p100.md`（实战案例下：24 集全参数）
- `photoshop-2025/references/illustration_painting_bv1le.md`（PS 板绘插画、头发分束与人体透视）
- `photoshop-2025/references/live2d_psd_prep.md`（Live2D 拆层红线、Cubism 5 插件与官方脚本铁律）
- `photoshop-2025/references/local-bridge.md`（本机 `photoshop_local` UXP 直连与文档 ID 排查）
- `photoshop-2025/references/mcp_setup.md`（Windows PS2025 MCP 三路接入指南）
- `photoshop-2025/references/syllabus.md`（100 集完整课程目录与时长）

---

## 第三步：可选进阶 — 连接本地 Photoshop 2025 MCP

如果主人希望你**直接动手控制本地安装的 Adobe Photoshop 2025**：
- 请读取刚刚安装的 `photoshop-2025/references/mcp_setup.md`；
- 根据主人需求推荐：
  - **路径 A（Windows COM，免装 PS 插件）**：`uvx --python 3.10 photoshop-mcp-server`
  - **路径 B（ExtendScript JSX，110+ 工具）**：`npx -y @alisaitteke/photoshop-mcp`
  - **路径 C（UXP 插件，支持创成式填充等 PS2025 AI 接口）**：通过 Adobe UXP Developer Tool 加载。

---

## 第四步：向主人汇报（回复模板）

完成安装并读取 `SKILL.md` 后，请简洁告知主人：
1. `photoshop-2025` 技能已安装的路径及文件校验结果（10/10 文件就绪）。
2. 你已掌握的核心能力（PS2025 无损工作流、48 个海报/修图/特效实战完整图层与参数配方、PS 板绘插画与人体透视、Live2D 皮套拆层与官方脚本/插件规范，以及后续接入 Photoshop MCP 的操作规范）。
3. 询问主人当前是想**咨询修图/设计做法**，还是需要你**协助配置 Photoshop 2025 MCP 直接实操**。
