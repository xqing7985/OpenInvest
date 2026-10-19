# 架构

## 1. 仓库即工作区

OpenInvest 的仓库结构和用户的工作区结构是**同一套**。clone 一份副本，那就是你的工作区；往里放研究项目，不影响目录约定。

这决定了两个设计后果：

- 使用者看到的结构就是最终结构，不需要在仓库外另建一套目录。
- 仓库必须同时对两类人可读：做研究的人（读 `AGENTS.md`、用 `skills/`）和维护方法的人（读 `docs/development.md`、改 `skills/`）。

```text
OpenInvest/（你的副本）
├── skills/              官方 Skill 源，随上游更新
├── my-skills/           你自己建的 Skill
├── memory/              全局记忆
├── projects/            你的研究项目
│   └── <name>/
│       └── .openinvest/ 项目配置与记忆
├── templates/project/   新建项目时复制
└── docs/  schemas/  adapters/  examples/
```

## 2. 上游与副本

同一个目录结构，"发布源"和"你的工作区"靠 **Git remote** 区分，不靠目录区分。

| | 上游仓库 | 你的副本 |
| --- | --- | --- |
| 谁写 | 维护者 | 你 |
| 含研究内容 | 否 | 是，随便写 |
| 含个人偏好 | 否 | 是 |
| 接收 `projects/`、`memory/` 的提交 | **否** | 是，你自己版本化 |

上游只合并方法、规范、模板的改动。带真实研究数据或个人偏好的 PR 会被拒绝——这不是限制你的使用，而是防止别人的数据进入所有人的模板。

因此：**在自己的副本里怎么提交都行；向上游提 PR 前，确认 `projects/` 与 `memory/` 不含真实内容。**

## 3. 目录职责

| 位置 | 职责 | 使用者会改吗 |
| --- | --- | --- |
| `AGENTS.md` | AI 通用规则，研究与维护共用 | 一般不改 |
| `CLAUDE.md` | Claude Code 差异说明 | 不改 |
| `skills/<name>/SKILL.md` | 官方 Skill 源 | 改 = 参与开发 |
| `my-skills/<name>/` | 你自己建的 Skill | **天天可能改** |
| `schemas/` | 记忆、来源、项目配置的字段定义 | 一般不改 |
| `templates/project/` | 新项目骨架 | 复制，不直接改 |
| `projects/` | 研究项目 | **天天改** |
| `memory/` | 全局记忆 | 偶尔改 |
| `docs/` | 说明文档 | 维护时改 |
| `adapters/` | 数据接口占位 | v0.1 不涉及 |

一条规则只写在一个地方。改 `AGENTS.md` 里的规则时，不要在 `docs/` 里再写一遍，用链接引用。

## 4. 项目在哪里

两种接入方式，效果等价：

**A. 放在工作区里**（推荐新项目）

```bash
cp -r templates/project projects/my-research
```

**B. 指向已有目录**（推荐已有项目）

```text
<你原有的项目>/
├── .openinvest/
│   ├── config.yaml
│   └── memory/next-steps.md
├── notebooks/          原有，不动
└── data/               原有，不动
```

**识别规则只有一条：项目根目录下有 `.openinvest/`，它就是一个 OpenInvest 项目。** 不看它在哪，不看它叫什么。

这条规则的价值：你的项目可以分布在任何磁盘位置，OpenInvest 不需要接管它们，也不需要你搬家。

## 5. Skill 的三个位置

| 位置 | 是什么 | 谁维护 | 更新方式 |
| --- | --- | --- | --- |
| `skills/<name>/` | 官方源，进 Git | 维护者 | `git pull` |
| `my-skills/<name>/` | 你的源，进你自己的 Git | 你 | 你自己提交 |
| `.claude/skills/`、`.agents/skills/` | 安装落点，生成物 | 没人 | 重跑 `npx skills add` |

宿主只从固定目录读 Skill，所以源必须复制一份进去。这件事交给命令，不靠手工：

```bash
npx skills add ./skills        # 官方
npx skills add ./my-skills     # 你自己写了之后
```

命令是幂等的：重复执行就是把源覆盖到落点，所以不存在"改完忘了同步"。落点全在 `.gitignore` 里——版本管理只认源。

**两个源目录为什么必须分开**：它们的**所有权不同**。`skills/` 的改动要过评审才能进上游，`my-skills/` 的改动你自己说了算。混在同一个目录里，一次 `git pull` 或一次 PR 都可能把两边搅在一起，而"哪些是我的、哪些是别人的"这个判断会随着文件数增长越来越贵。

**宿主差异**：Claude Code 只读 `.claude/skills/`，官方文档没有 `.agents/skills/` 这条路径；`.agents/skills/` 是 Codex、Cursor、Copilot 等工具的约定。安装不依赖软链接——Windows 默认建不了符号链接，命令会自动退化成复制，结果一致。

## 6. 记忆分两层

| 层 | 位置 | 为什么放这里 |
| --- | --- | --- |
| 全局 | `<工作区>/memory/` | 工作区是你自己的地盘，直接可见，一眼能找到 |
| 项目 | `<项目>/.openinvest/memory/` | 项目目录是"别人的地盘"（可能已有自己的结构），只能加一个隐藏目录进去 |

两处路径不对称，是有意的：可见性跟着所有权走。工作区归你，就摆在明面上；项目可能原本属于另一个体系，就用 `.openinvest/` 收进去，不侵入。

判断一条内容该写哪层：**换个项目还成立吗？** 成立写全局，不成立写项目。

详见 [memory.md](memory.md)，字段定义见 [schemas/memory.md](../schemas/memory.md)。

## 7. 扩展位

| 位置 | 未来用途 | v0.1 状态 |
| --- | --- | --- |
| `adapters/` | 数据源与工具接口 | 仅说明文件 |
| `schemas/` | 新增数据类型时补字段规范 | memory / sources / config |
| `skills/` | 新增官方研究类 Skill | 3 个 |
| `my-skills/` | 你的 Skill 积累到可复用 | 仅 README |

新增扩展位的前提是已有真实需求。不为形式完整预留空目录。

## 8. 已确认的决策

记录于 2026-10-19，避免重复讨论。此表替代独立的 ADR 目录。

| # | 决策 | 选择 | 状态 |
| --- | --- | --- | --- |
| 1 | 仓库定位 | **仓库即工作区模板**：clone 下来直接可用，含 `projects/`、`memory/`、`templates/` 空骨架 | 现行 |
| 2 | 文档层级 | `README` + `AGENTS` + `CLAUDE` + 3 篇 `docs/` | 现行 |
| 3 | `AGENTS.md` 范围 | 一份文件：研究使用为主，维护规则导流到 `development.md` | 现行 |
| 4 | 记忆模型 | 全局 `memory/`（可见）+ 项目 `.openinvest/memory/`（隐藏） | 现行 |
| 5 | v0.1 Skill | `openinvest-core` + `memory-manager` + `skill-builder` | 现行 |
| 6 | 验证方式 | 不设 `tests/`，用提交前清单 | 现行 |
| 7 | 许可 | Apache-2.0 | 现行 |
| 8 | ~~仓库只发布方法，用户数据在仓库外~~ | ~~clone 后需在仓库外另建工作区~~ | **已废止**，被 1 取代 |
| 9 | Skill 源位置 | 官方 `skills/`、个人 `my-skills/`，两个目录不合并 | 现行 |
| 10 | Skill 安装方式 | `npx skills add <源目录>`，落点是生成物、不进 Git | 现行 |

第 8 条是初版设计的错误：它把仓库当成出版社，要求使用者到仓库外面去建 `.openinvest/`。结果是使用者一进来找不到自己的项目该放哪，`AGENTS.md` 也退化成了开发手册。**当前以第 1 条为准。**

第 9 条修正的是本节之前的判断：曾考虑把个人 Skill 与官方同放 `skills/`，靠 Git 的跟踪状态区分。否决理由是两个目录所有权不同——官方那份要过评审，个人那份自己说了算，混放后一次合并就可能把两边搅在一起。

改变任一决策时，先说明影响面，确认后更新本表并注明日期。
