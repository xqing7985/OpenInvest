# CLAUDE.md — Claude Code 入口

通用规则见 [AGENTS.md](AGENTS.md)。本文件只记录 Claude Code 特有的差异，不重复任何规则。

- **这是一个工作区**，不是纯代码仓库。日常做研究时按 `AGENTS.md` 走，不需要读 `docs/development.md`。
- **Skill 位置**：Claude Code 只读 `.claude/skills/<name>/SKILL.md`，不读 `.agents/skills/`（那是其他工具的约定）。官方源在 `skills/`，用 `npx skills add ./skills` 装或更新；不要直接改 `.claude/skills/` 里的副本，改了会在下次安装时被覆盖。自己的 Skill 放 `my-skills/`。
- **读文件方式**：使用文件读取工具和绝对路径，不依赖 `@` 语法预加载；需要看某个文档时直接读该文件。
- **不在本文件维护规则正文**。规则要补充时改 `AGENTS.md`，不要两边同时改。
- **架构与开发流程**：维护仓库、修改 Skill 时再读 [docs/architecture.md](docs/architecture.md) 与 [docs/development.md](docs/development.md)。
