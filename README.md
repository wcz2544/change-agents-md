# change-agents-md

一个面向 AI 编程助手（Antigravity、Codex、Claude Code、Cursor 等）的通用 **Agent Skill**。

在开发项目的某个 session 结尾调用它，自动从当前对话中提炼你明确表达过的项目规范、红线、测试要求、`In Scope` / `Out of Scope` 范围边界与踩坑教训，去重、检测冲突后归档到项目级 `AGENTS.md`、`SPEC.md` 或 `docs/` 分流文档中——让后续新任务直接读取这些文档，不再反复口头交代。

## 解决什么问题

- **隐性决策随 session 流失**：对话里说过的“别引入某库”“这个接口必须走统一错误码”“MVP 不做登录”，关掉窗口就忘了。
- **规则文件无序膨胀**：把所有细节往 `AGENTS.md` 里硬塞，很快撞上常驻上下文上限（例如 Antigravity 单文件 24 KB 限制，超出会被截断）。
- **多工具规则漂移**：同时用多个 AI 编程工具时，各自维护一份规则文件极易不一致。

## 核心设计

1. **项目级 `AGENTS.md` 为唯一真源**
   - `AGENTS.md` 放在项目根目录（或 monorepo 选定的子目录），只对当前项目生效，是项目的“局部/项目全局规范”。
   - 检测到 `CLAUDE.md`、`.cursorrules`、`.cursor/rules/`、`.github/copilot-instructions.md` 等其他工具入口时，不重复抄写内容，而是提醒你是否补充一行引用指针（如 `@AGENTS.md`）。
2. **双核心 + 弹性分流**
   - `AGENTS.md`（常驻、精炼）：常用命令、红线、开发规范、测试要求、高频短坑点、以及文档索引。
   - `SPEC.md`（按需、聚焦范围）：项目目标、业务规则、`In Scope` / `Out of Scope`、验收标准、关键决策。
   - 分流文档（默认放 `docs/` 或沿用项目已有布局）：不属于上述两类或内容过长的部分（如长篇排障 `docs/pitfalls.md`、测试手册、架构细节），由 `AGENTS.md` 保留 1 行索引。
3. **混合写入与拍板策略**
   - **无冲突新增** → 直接写入文件并展示 diff。
   - **冲突/替换、过时临时约束清理、新建分流文档、瘦身迁移、未经明确确认的 AI 推断、跨工具桥接** → 暂缓落盘，列入“待你拍板”清单等你确认。
4. **严格忠实当前 session + 中文祈使句**
   - 只提炼你明确说过的话、已确认的决策与踩过的坑；过滤一次性指令。
   - 默认以简洁中文祈使句写入，方便人和 AI 快速扫描执行。
5. **体积预警机制**
   - 以 **18,000 字节** 作为 `AGENTS.md` 软预警阈值，**24,000 字节** 为硬上限（匹配 Antigravity 单文件上限）。超限风险时主动提示下沉细节，避免静默截断。

## 目录结构

```text
change-agents-md/
├── README.md                 # 使用与设计说明
├── SKILL.md                  # Skill 核心指令与完整工作流
└── references/
    └── templates.md          # AGENTS.md / SPEC.md / 分流文档默认中文模板
```

## 安装

### Antigravity（全局安装，推荐）

直接克隆到 Antigravity 全局 skills 目录，所有项目均可调用：

```bash
git clone https://github.com/wcz2544/change-agents-md.git ~/.gemini/config/skills/change-agents-md
```

如果只想在单个项目中使用，也可以克隆到该项目的 `.agents/skills/change-agents-md`。

### 其他 Agent 工具复用

- **通用方式**：本仓库遵循标准 `SKILL.md` + `references/` 结构，可直接放到对应工具支持的 skills 目录中。
- **不支持 Skill 的工具**：也可以在 session 结尾直接让 agent 读取本仓库中的 `SKILL.md` 并按流程执行。

## 使用方式

在某个项目任务的 session 结尾，手动触发即可：

- “用 `change-agents-md` 整理一下我刚才说的项目要求”
- “触发 `change-agents-md`，把这轮的规范、红线和踩坑沉淀下来”
- “把这次对话里的 In Scope / Out of Scope 和规则更新到 `SPEC.md` / `AGENTS.md`”

### 执行后的固定报告结构

每次运行结束后，skill 会输出 4 个板块：

1. **已写入内容与 Diff**：列出实际修改的文件及 diff（非 git 项目显示前后对比）。
2. **体积与健康度**：报告 `AGENTS.md` 当前字节数 / 24,000 字节上限与是否触发 18 KB 预警。
3. **待你拍板**：冲突项、待清理过时项、建议新建的分流文档或瘦身方案、未明示确认的候选条目、其他工具入口桥接提醒。
4. **已跳过**：简述跳过的重复条目与被过滤的一次性指令。

## 默认路由规则速查

| 内容类型 | 归宿 |
| :--- | :--- |
| 常用命令、红线、核心代码/架构规范、测试要求、高频短坑点 | `AGENTS.md` |
| 项目目标、业务规则、`In Scope` / `Out of Scope`、验收标准 | `SPEC.md` |
| 长篇排障与根因分析 | `docs/pitfalls.md`（确认后新建，并在 `AGENTS.md` 留索引） |
| 其他专项规则或超限下沉细节 | `docs/<topic>.md`（优先沿用现有 `docs/` / `doc/` / `specs/`） |

## 个性化与约束说明

- 只有检测到 monorepo、已有子目录 `AGENTS.md` 或当前对话聚焦在子目录时，才会询问写入层级；普通单仓项目默认写入项目根目录。
- 如本轮对话没有任何值得沉淀的新项目级要求，skill 会直接说明未做改动，不会强行制造噪音条目。
