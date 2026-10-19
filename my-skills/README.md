# my-skills — 你自己建的 Skill

`skills/` 放的是官方 Skill，随上游更新，不要往里加自己的东西。你自己写的放这里。

## 建一个

让 AI 用 `skill-builder` 生成，或者手工：

```bash
npx skills init my-skills/<skill-name>
```

生成的 `SKILL.md` 必须包含五节：用途、何时使用、步骤、权限边界、失败条件。格式要求见 [docs/development.md](../docs/development.md)。

注意：`init` 生成的 `name` 会带路径前缀（`my-skills/foo`），要改成纯目录名 `foo`，否则宿主认不出这个 Skill。

## 装进宿主

```bash
npx skills add ./my-skills
```

新建或改动之后重跑这条即可。它不会影响 `skills/` 里官方的三个。

## 想提回上游

先确认这个 Skill 不含你的数据、账号、个人路径，然后：

```bash
git mv my-skills/<skill-name> skills/<skill-name>
```

提交 PR。评审看的是"它声称能做到的事，是否真的验证过"——标 `status: draft` 的会被要求补验证记录。

## 命名

目录名小写连字符，与 `name` 字段完全一致。不叫 `openinvest-*`——那个前缀留给官方 Skill。
