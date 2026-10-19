# examples/ — 最小使用走查

一次完整但不涉及研究内容的走查：建项目、开始对话、记一条决策、下次接续。

不提供虚构的实验结果、因子数据或回测指标。示例只演示**文件怎么组织**。

## 场景 A：从零建一个新项目

```bash
cp -r templates/project projects/my-research
```

改 `projects/my-research/.openinvest/config.yaml`：

```yaml
project:
  name: my-research
  title: 复现某某研报的动量因子
  created: 2026-10-19
```

写第一版 `projects/my-research/.openinvest/memory/next-steps.md`：

```markdown
---
type: next-step
status: pending
date: 2026-10-19
project: my-research
sources:
  - <研报文件名>
---

# 当前进度与下一步

## 已完成

- 登记原文位置。

## 阻塞

- 原文未给样本筛选口径，等确认。

## 下一步

1. 读第 3 节，列出复现所需参数。
```

此时**不要**建 `decisions.md`、`experiments.md`——没有内容就不建。

## 场景 B：接入一个已有项目

假设你原本就有 `<你的项目>/`，里面是 `notebooks/`、`data/`、`src/`。只加两个文件：

```text
<你的项目>/
├── .openinvest/
│   ├── config.yaml
│   └── memory/next-steps.md
├── notebooks/         原有，不动
└── data/              原有，不动
```

`config.yaml` 与 `next-steps.md` 从 `templates/project/.openinvest/` 复制。原有内容一个都不改。

## 开始对话

向 AI 说明两件事：

```text
当前项目：projects/my-research
目标：读完原文第 3 节，列出复现所需参数
```

AI 应读取 `.openinvest/memory/next-steps.md` 与全局 `memory/preferences.md`，然后确认理解。v0.1 没有研报复现 Skill，它会明确说明，而不是直接给出一套因子代码。

## 记一条决策

假设原文有个参数未明确，你决定按口径 A 处理。写入 `.openinvest/memory/decisions.md`：

```markdown
---
type: decision
status: experimental
date: 2026-10-19
project: my-research
sources:
  - 用户对话
---

# 未明确参数按口径 A 处理

## 上下文
原文第 3 节给出公式但未说明样本筛选规则。

## 内容
采用口径 A（剔除上市不足 12 个月的样本）。理由：与原文数据区间一致。

## 后续
若结果与原文差异超过阈值，回查此决策。
```

关键是 `status`。这里只是决定，还没验证，所以是 `experimental` 而非 `verified`。

## 下次接续

新开对话只说："继续 `projects/my-research`"。AI 读 `next-steps.md` 就能恢复进度，不需要你重述上下文。

## 反例

| 做法 | 后果 |
| --- | --- |
| 把所有记录写进一个 `notes.md` | 无法按类型检索，且与原文摘录混在一起 |
| 项目记忆写在全局 `memory/` | 项目搬走或换电脑后记忆留在原地 |
| 决策里不写 `status` | 半年后分不清哪条验证过 |
| 把 notebook 输出粘进记忆 | 记忆膨胀，且与结果文件重复 |
| 为了"整齐"预建 6 个空目录 | 空目录不携带信息，只增加决策负担 |

## 一个提醒

示例中的日期、项目名、参数都是占位。不要把它们当成推荐值，复制后记得替换。
