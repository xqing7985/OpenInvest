---
name: memory-manager
description: 规范全局记忆与项目记忆的写入、读取、整理与版本原则。区分已验证 / 实验性 / 推测 / 待验证内容；写入前检查来源、日期与可信度是否齐全。
metadata:
  version: 0.4.0
  status: candidate
  applies_when:
    - 需要记录重要决策、研究进度、实验结论、失败经验
    - 跨项目复用的用户偏好需要沉淀
    - 需要在新对话中恢复上下文
  inputs:
    - 待记录的决策 / 结论 / 失败 / 下一步
    - 目标记忆层（global / project）
    - 来源（用户明确 / 实验验证 / 模型推测 / 待验证）
  outputs:
    - 写入或更新后的记忆文件（Markdown + YAML frontmatter）
    - 记忆整理建议（合并、拆分、归档）
  dependencies:
    skills:
      - openinvest-core（任务开始读取，实质工作后维护项目记忆）
  related_skills: []
  failure_modes:
    - 未经用户同意就写入记忆
    - 把模型推测写成事实
    - 单一记忆文件无限追加
    - 跨设备同步冲突时自动覆盖
---

# memory-manager — 记忆管理

## 1. 用途

规范两级记忆：

- **全局记忆**：`<workspace>/memory/` — 跨项目共享，沉淀长期偏好、个人 Skill 索引、研究项目索引。
- **项目记忆**：`<project>/.openinvest/memory/` — 单个研究项目的决策、实验、失败、下一步。

记忆以本地、易读的 **Markdown + YAML frontmatter** 保存，可用 Git 管理版本与同步。**不存在后台读写服务或自动同步程序**：AI 在执行任务时主动读、主动写，不执行任务时文件保持静止。

完整字段表见公共仓库 `schemas/memory.md`。若该文件未随 Skill 一同安装，以本文件第 2、3 节为准。

## 2. 前置元数据

每个记忆文件必须包含：

```yaml
---
type: decision | experiment | failure | next-step | preference | index
status: verified | experimental | speculative | pending
date: YYYY-MM-DD
project: <project-slug> 或 global
sources:
  - <文件路径 | URL | 用户对话>
---
```

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `type` | 是 | 记忆类别 |
| `status` | 是 | 可信度，避免把推测写成事实 |
| `date` | 是 | 事件发生日期，不是文件修改日期 |
| `project` | 是 | `global` 或具体项目 slug |
| `sources` | 是 | 依据；没有外部来源时写 `用户对话` |

## 3. 可信度

| 状态 | 何时使用 |
| --- | --- |
| `verified` | 用户明确确认，或实验已独立复现 |
| `experimental` | 已有一次实验结果，未独立复现 |
| `speculative` | 模型推测，未做实验 |
| `pending` | 已计划但未执行 |

升级路径：`speculative → experimental → verified`，每升一级必须附实验记录、复现报告或用户确认。`pending` 不属于升级链。归档用 `archived: true`。

## 4. 全局记忆结构

`<workspace>/memory/`：

- `preferences.md` — `type: preference`，长期偏好。
- `projects-index.md` — `type: index`，有哪些研究项目及各自路径。
- `experiences.md` — 跨项目可复用的方法经验。
- `<topic>.md` — 按主题拆分，如 `pit-data.md`。

不要把对话记录追加到单一文件。

## 5. 项目记忆结构

`<project>/.openinvest/memory/`：

- `next-steps.md` — 进度、阻塞、下一步。**唯一建议建项即建的文件**。
- `decisions.md` — 关键决策与理由。
- `experiments.md` — 实验参数、数据口径、结果。
- `failures.md` — 失败原因、被推翻的结论。
- `<topic>.md` — 按主题拆分。

没有真实内容前不要创建空壳文件。

## 6. 步骤：写入流程

1. **取得授权**：说明要记什么、建议存哪一层、为什么，得到用户明确同意后才动笔。没回应或回答含糊都算未授权（问法与时机见工作区 `AGENTS.md`「记忆」一节）。
2. 明确类别（`type`）与可信度（`status`）。
3. 写全 `date`、`project`、`sources`。
4. 选择目标层：会影响其他项目 → 全局；只对该项目有效 → 项目。判断标准是"换个项目还成立吗"。
5. 必要时拆到独立文件，避免单文件膨胀。
6. 与既有记忆冲突时，先引用旧条目，再说明变更依据，**不静默覆盖**。
7. 完成后给 1–2 行摘要，便于日后检索。

## 7. 权限边界与维护范围

- 项目明确后，任务开始读相关记忆。**写入前必须取得用户明确同意**，不在未授权时自行记录。
- 可以创建缺失的项目记忆文件，但不创建未确定的研究项目。目标不明确时先问。
- 不把私人研究写进公共仓库目录。
- 日期、项目、来源、可信度缺一不可；未运行的实验标 `pending`，单次实验标 `experimental`。
- 记忆写入**不授予**运行代码、清理输出、改数据或改已有函数的权限。
- 跨项目记忆、偏好、全局索引的变更需要单独授权，不从项目收尾自动推广。
- AI 工具自带的用户级记忆是另一个系统，遵守其自身规则，不互相复制。

## 8. 整理与归档

- 单文件超过 20 条：按主题拆分，或把旧条目移入 `archive/YYYY-MM/`。
- 每季度或每个里程碑：人工复查 `decisions.md` 与 `failures.md`，失效条目标 `archived: true`。
- 同步冲突：保留双方文件与冲突说明，人工决定，不自动合并。

## 9. 失败条件

- 缺 `status`：拒绝写入，先确定可信度。
- 缺 `date` 或 `sources`：拒绝写入，先补全。
- 全局记忆被推测性内容污染：拆分或降级 `status`。
- 同步冲突时自动覆盖：必须先保留冲突副本。
- 项目归属不明：不写任何位置，先问。

## 10. 不在 v0.1 实现

- 后台自动读写、自动同步服务、向量检索。
- 把完整聊天记录归档为记忆。
- 自动合并 Git 冲突。
- 记忆的可视化界面。

## 11. 相关文档

公共仓库中的 `docs/memory.md`（分层与同步约定）与 `schemas/memory.md`（字段表）。两个文件属于开发源，不随 Skill 安装；缺失时不影响本 Skill 执行。
