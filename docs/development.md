# 开发与 Skill 维护

## 1. 装与更新

```bash
npx skills add ./skills        # 官方三个
npx skills add ./my-skills     # 你自己写的
```

重复执行就是更新。落点 `.claude/skills/`、`.agents/skills/` 已在 `.gitignore` 里，**不要直接改**——下次安装会覆盖。没有 Node 时手工复制一次，改完再复制。

## 2. 写一个 Skill

放在 `my-skills/<name>/SKILL.md`，目录名与 `name` 字段完全一致。`npx skills init my-skills/<name>` 能把目录和文件建好，但它写的 `name` 会带上路径前缀（`my-skills/foo`），必须改成纯目录名 `foo`，否则宿主认不出。

```markdown
---
name: my-skill
description: 一句话说明何时该用，第一句就写触发场景与边界。
metadata:
  version: "0.1.0"
  status: draft
---

# 名称

## 用途

解决什么，不解决什么。

## 何时使用

具体场景，以及不该使用的情况。

## 步骤

1. …

## 权限边界

可读什么、可写什么，哪些操作必须先确认。

## 失败条件

什么情况下停下来问，而不是继续猜。
```

| 字段 | 规则 |
| --- | --- |
| `name` | 等于目录名，小写连字符，不用下划线或驼峰 |
| `description` | 写**何时触发**，不是内容摘要——宿主靠它决定是否加载 |
| `metadata` | `version` 改行为提 `minor`、改触发条件或权限提 `major`、改措辞可不提；`status` 未验证写 `draft`，跑过一次真实场景改 `candidate` |

正文能短则短：Skill 的价值在边界清晰，不在篇幅。**未验证就标 `stable` 是本仓库最严重的问题**，它会让使用者以为行为可靠。

## 3. 改官方 Skill 与提回上游

**不要直接改 `skills/` 里的文件**。那是发行物，随上游更新——`npx skills add ./skills` 一跑，你的改动就没了。

- 想长期用改过的版本 → 复制到 `my-skills/` 再改，改个名字，不要叫 `openinvest-*`。
- 认为官方版本本身有问题 → 提 PR。

| 可以提 | 不要提 |
| --- | --- |
| `skills/`、`schemas/`、`templates/`、`docs/`、根目录说明 | `projects/` 里的研究内容 |
| `my-skills/` 里成熟且脱敏的 Skill（移进 `skills/`） | `memory/` 里的个人偏好 |
| 修正文档错误、补链接 | 个人路径、账号、密钥、受限原文 |

提之前跑 `git status` 与 `git diff --stat`，确认改动落在左列。在自己副本里怎么提交都行。

## 4. 提交前看六条

- [ ] 目录名与 `name` 一致，小写连字符。
- [ ] `description` 写的是触发场景，不是内容摘要。
- [ ] 五节齐全：用途、何时使用、步骤、权限边界、失败条件。
- [ ] 无个人路径（`E:\`、`/Users/`、`C:\Users\`）、账号、密钥、真实项目名。
- [ ] 相对链接都指向真实文件（逐个点开，不靠猜）。
- [ ] 未验证的内容标 `draft`。

改目录或路径前先读 [architecture.md](architecture.md) 的"目录职责"：本仓库的结构就是使用者的结构，**新增一个目录等于给所有人新增一个目录**。`templates/project/` 是例外，只在建项目时复制一次，所以保持最小，不预建 `notebooks/`、`results/` 这类空目录。
