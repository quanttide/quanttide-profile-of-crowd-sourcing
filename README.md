# 量潮众包管理档案

任务书的事实源。

> 旧任务书（20 篇，按 8 个来源分组）已于 2026-11-28 整体平移至
> [quanttide-archive-of-learning-management](https://github.com/quanttide/quanttide-archive-of-learning-management)
> 的 `profile/crowd/`，随 qtclass lite 实践侧下架一并归档。

## 目录约定

一级目录按来源划分，每个来源目录下统一放 `categories/` 与 `tasks/`：

```
data/profile/
├── README.md              # 本文件
├── AGENTS.md              # 维护规则
└── quanttide-tech/        # 量潮科技
    ├── categories/        # 类别模板：一类任务只定一次方法
    │   └── trial-website.md
    └── tasks/             # 任务书：引用类别模板
        └── trial-*.md
```

- `categories/` 放类别模板，`tasks/` 放任务书；任务书元数据的「类别」字段对应模板名
- 业务显示名以档案元数据「业务」为准，目录只承担来源归类职责

qtcrowd 站点任务清单与本仓解耦（已下线）。

## 当前状态

来源 `quanttide-tech`：五个类别模板——网站测评（`trial-website.md`）、作品发行
（`novel-distribution.md`）、提案（`proposal.md`）、从用户到贡献者（`contribution.md`）、
收集外部反馈（`feedback.md`），对应十一本任务书：量潮数据 / 量潮课堂 / 量潮云 / 量潮咨询的
Lite 站试用四本，小说发行一本（标记不上架），量潮课堂 Site 与 Lite 各提一个提案两本，
Site 与 Lite 各提一个 PR 两本，课堂 Site / 课堂 Lite / 众包 Lite 的外部反馈三本。
