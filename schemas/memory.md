# schemas/memory.md — 记忆字段规范

本文件定义**字段与取值**。分层、写入时机、同步方式见 [docs/memory.md](../docs/memory.md)。

## 1. 前置元数据

每个记忆文件必须包含：

```yaml
---
type: decision | experiment | failure | next-step | preference | index
status: verified | experimental | speculative | pending
date: YYYY-MM-DD
project: <project-slug> | global
sources:
  - <文件路径 | URL | 用户对话>
---
```

| 字段 | 必填 | 取值 | 说明 |
| --- | --- | --- | --- |
| `type` | 是 | 见下 | 记忆类别 |
| `status` | 是 | 见下 | 可信度。缺此字段不得写入 |
| `date` | 是 | ISO 日期 | 事件发生日期，不是文件修改日期 |
| `project` | 是 | slug 或 `global` | 归属层 |
| `sources` | 是 | 列表 | 依据来源；无来源时写 `用户对话` |
| `archived` | 否 | `true` | 已失效但保留历史 |

### type 取值

| 值 | 用途 | 典型位置 |
| --- | --- | --- |
| `decision` | 做出的选择及其理由 | 项目 `decisions.md` |
| `experiment` | 一次实验的参数与结果 | 项目 `experiments.md` |
| `failure` | 失败原因、被推翻的结论 | 项目 `failures.md` |
| `next-step` | 进度、阻塞、下一步 | 项目 `next-steps.md` |
| `preference` | 长期偏好 | 全局 `preferences.md` |
| `index` | 项目或 Skill 的清单 | 全局 `projects-index.md` |

## 2. 可信度

| 值 | 含义 | 证据要求 |
| --- | --- | --- |
| `speculative` | 推测，未验证 | 无 |
| `experimental` | 做过一次，未独立复现 | 一次实验记录 |
| `verified` | 已确认 | 用户明确确认，或独立复现 |
| `pending` | 已计划未执行 | 无 |

升级路径：`speculative → experimental → verified`，每升一级必须补证据。

`pending` 不属于升级链，它描述"还没开始"。归档用 `archived: true`，不是靠降级可信度。

## 3. 正文结构

```markdown
# <一句话标题>

## 上下文
为什么记录这件事。

## 内容
事实、数据、理由。

## 后续
待办，或"无需后续"。
```

标题必须能独立看懂。不要用"记录 3"这类无语义标题。

## 4. 文件命名

| 类型 | 模式 | 示例 |
| --- | --- | --- |
| 固定角色 | `<role>.md` | `next-steps.md`、`decisions.md` |
| 主题 | `<topic-slug>.md` | `factor-momentum.md` |
| 带日期 | `<topic-slug>__<YYYY-MM-DD>.md` | `regression-check__2026-03-01.md` |
| 索引 | `<scope>-index.md` | `projects-index.md` |

主题 slug 用小写连字符，如 `pit-financials`、`rebalance-rule`。

## 5. 容量与归档

- 单文件超过 20 条记录：按主题拆分，或把旧条目移到 `<memory>/archive/YYYY-MM/`。
- 结论被推翻时：保留原条目，加 `archived: true`，并在新条目里引用它。**不删除、不改写历史**。
- 归档文件保留前置元数据，`archived` 置 `true`。

## 6. 最小反例

以下写法会被 memory-manager 拒绝：

```markdown
---
type: decision
date: 2026-03-01
---
# 改了参数
改了一下，效果好多了。
```

问题：缺 `status`（可信度不明）、缺 `sources`（无法追溯）、缺 `project`、标题无信息量、"效果好多了"不是可核对的事实。
