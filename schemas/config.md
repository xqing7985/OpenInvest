# schemas/config.md — 项目配置字段规范

配置只有一处：研究项目根目录下的 `.openinvest/config.yaml`。它同时充当项目的身份标识——**有这个文件，目录就是 OpenInvest 项目**。

全局没有配置文件。工作区级的约定只有 `memory/` 一个目录，不需要额外声明。

## 1. 完整示例

```yaml
project:
  name: my-research
  title: <一句话描述>
  created: 2026-01-01

defaults:
  timezone: Asia/Shanghai

memory:
  global: ../../memory
```

## 2. 字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `project.name` | string | 是 | 项目 slug，小写连字符，等于或接近目录名 |
| `project.title` | string | 否 | 一句话描述，给人看 |
| `project.created` | date | 否 | 建项日期 |
| `defaults.timezone` | string | 否 | 写记忆 `date` 时用的时区，默认 `Asia/Shanghai` |
| `memory.global` | string | 否 | 全局记忆目录，相对项目根或绝对路径；默认 `../../memory` |

v0.1 不设 `defaults.project`。默认项目会让 AI 把本该属于新项目的任务归到旧项目下，代价大于省下的一句询问。

## 3. 三个约束

**不存动态状态。** 进度、下一步写 `memory/next-steps.md`，不在配置里维护 `status` 字段。两处记同一件事，早晚不一致。

**不存凭据。** 需要 API key 的接口用环境变量，配置里只写变量名。

**路径不用 `~`。** 不同工具展开规则不一致，写相对路径或绝对路径。

## 4. 迁移

字段结构变化时递增一个 `version` 字段并在 `docs/memory.md` 记录迁移方式。v0.1 尚无 `version`，因为结构还没稳定到需要版本化——加之前先确认真的会变。

## 5. 隐私

`.openinvest/` 属于使用者私有数据。在自己的副本里提交没问题；向上游提 PR 前确认它不含真实路径与项目信息。
