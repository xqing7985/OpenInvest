# projects/ — 研究项目

你的研究项目放这里，或指向磁盘上任何已有目录——两种方式等价。

```text
projects/
└── my-research/
    ├── .openinvest/          ← 项目身份，有此目录即为 OpenInvest 项目
    ├── notebooks/            ← 按需创建
    └── data/                 ← 按需创建
```

新建：

```bash
cp -r templates/project projects/my-research
```

## 判断标准

**根目录下有 `.openinvest/`，就是 OpenInvest 项目。** 不看它在哪，不看它叫什么。所以你完全可以不改动已有项目的结构，只加一个 `.openinvest/`。

## 关于提交

- 提交到你自己的副本：可以，研究内容该版本化就版本化。
- 提交到上游（公共仓库）：**不接受**。上游是模板，带真实研究数据的 PR 会被拒绝。

提上游前先看 `git status`，确认 `projects/` 下没有真实内容。
