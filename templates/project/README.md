# 项目模板

新建研究项目时复制整个目录：

```bash
cp -r templates/project projects/<name>
```

然后只改一处：`projects/<name>/.openinvest/config.yaml` 里的 `project.name` 与 `title`。

## 复制后得到什么

```text
<name>/
└── .openinvest/
    ├── config.yaml            项目身份与配置
    └── memory/
        └── next-steps.md      进度与下一步
```

**只有这些。** 不预建 `notebooks/`、`data/`、`results/`——空目录不携带信息，反而让人犹豫"这个目录必须填吗"。需要时再建，建完不用登记。

## 为什么只有两个文件

`.openinvest/config.yaml` 同时是项目身份：**根目录下有 `.openinvest/`，目录就是 OpenInvest 项目**，与它在哪、叫什么无关。

`next-steps.md` 是唯一建议建项即建的记忆文件，因为它决定"下次怎么接着干"。其余记忆文件（`decisions.md`、`experiments.md`、`failures.md`）在有第一条真实内容时再建。

## 接入已有项目

不需要复制本目录。在你原有项目的根目录下建同样的两处文件即可，原有内容一个都不动：

```text
<你的项目>/.openinvest/config.yaml
<你的项目>/.openinvest/memory/next-steps.md
```

## 不要做

- 不要为了"项目看起来完整"而预建十几个空目录。
- 不要把真实数据、项目名、个人路径写回本模板（这是公共文件）。
- 不要修改本目录后在已有项目里"升级模板"覆盖项目记忆。
