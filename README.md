# OpenInvest

开源、跨平台、以 Agent Skills 为核心的投资研究工作区。

这个仓库本身就是**使用模板**：clone 下来，它就是一个可以直接开工的 OpenInvest 工作区——自带官方 Skills、记忆结构、项目模板。你在里面放自己的研究项目，不需要改变任何已有目录。

OpenInvest 提供**工作方法与文件结构**。研究的执行依赖你自己的 AI 工具与本地计算环境：没有独立运行时，没有数据服务，没有内置回测引擎。

## 快速开始

```bash
git clone <仓库地址> OpenInvest
cd OpenInvest
```

**第一步：装 Skills。** 宿主工具只从固定目录读取 Skill，一条命令装进去：

```bash
npx skills add ./skills
```

装完不用管生成的 `.claude/skills/`、`.agents/skills/`——它们已在 `.gitignore` 中。以后改了 `skills/` 里的源文件，重跑同一条命令就是同步。

没有 Node 环境时，手工复制一次也可用：`mkdir -p .claude/skills && cp -r skills/* .claude/skills/`。

**第二步：看有没有你的项目。**

```text
projects/            放新项目，从 templates/project/ 复制
<你已有的项目路径>     已有项目不用搬，加一个 .openinvest/ 即可
```

**第三步：开始对话。** 告诉 AI 当前项目路径和这一轮的目标。它会读 `memory/preferences.md` 与项目记忆，接续上次进度。

**第四步：收尾。** 每轮实质工作结束，让 AI 更新项目 `.openinvest/memory/next-steps.md`。不靠聊天记录。

**要写自己的 Skill 时**，放进 `my-skills/`，不要放进 `skills/`——后者是官方发行物，随上游更新，你改的东西会被覆盖。

```bash
npx skills init my-skills/<skill-name>
npx skills add ./my-skills
```

## 目录

```text
OpenInvest/                      ← 这就是你的工作区
├── AGENTS.md                    ← AI 通用规则，日常只读这一份
├── CLAUDE.md                    ← Claude Code 入口，只写差异
├── README.md
├── LICENSE  NOTICE              Apache-2.0
├── skills/                      官方 Skill 源，随上游更新，不往里加自己的
├── my-skills/                   你自己建的 Skill
├── schemas/                     字段规范：记忆、来源、项目配置
├── templates/project/           新建研究项目的骨架
├── projects/                    你的研究项目（初始只有说明）
├── memory/                      全局记忆：长期偏好、跨项目经验
├── docs/
│   ├── architecture.md          目录为什么这样分
│   ├── memory.md                记忆怎么存、怎么同步
│   └── development.md           改 Skill、发布、维护仓库
├── adapters/                    数据接口占位（未实现）
└── examples/                    最小使用走查
```

## 三个概念

| 概念 | 位置 | 说明 |
| --- | --- | --- |
| 工作区 | 本仓库根目录 | 一个 clone 副本就是一个工作区 |
| 研究项目 | `projects/<name>/` 或任意已有目录 | 靠项目内的 `.openinvest/` 识别 |
| 记忆 | 全局 `memory/`、项目 `.openinvest/memory/` | 全局跟人走，项目跟项目走 |

新建项目用 `templates/project/`：

```bash
cp -r templates/project projects/my-research
```

然后改 `projects/my-research/.openinvest/config.yaml` 里的项目名。

已有项目只需两件事：

```text
<你的项目>/.openinvest/config.yaml
<你的项目>/.openinvest/memory/next-steps.md
```

原有 `notebooks/`、`data/`、`src/` 一个都不动。

## 提供哪些 Skill

不在这里列清单，**进目录看**：

| 位置 | 是什么 |
| --- | --- |
| `skills/` | 官方发行物 |
| `my-skills/` | 你自己建的 |

每个 `<name>/SKILL.md` 开头的 `description` 就说明它做什么、什么时候该用。新增 Skill 时本节不用改。

从 [skills/openinvest-core/SKILL.md](skills/openinvest-core/SKILL.md) 开始读——它是任务入口，负责识别目标、分配任务。

## v0.1 不提供什么

- **研报阅读与因子复现**：无对应 Skill，无 Notebook 模板。
- **投资观点蒸馏**：无对应 Skill。
- **数据连接器、MCP、回测引擎、实盘、网页界面**：均未开始，`adapters/` 只有说明。
- **自动更新**：没有检查新版本的机制。`npx skills add` 按当前文件重装，不做版本比对。

能力缺失时 AI 会直说，不会假装能跑。

## 文档

按需读，不要一次全读：

- 想理解目录为什么这样分 → [docs/architecture.md](docs/architecture.md)
- 想搞清记忆怎么存、怎么同步 → [docs/memory.md](docs/memory.md)
- 想写或改 Skill、向上游提交 → [docs/development.md](docs/development.md)

## 许可

[Apache License 2.0](LICENSE)，含专利授权。贡献即表示同意按同一许可授权。
