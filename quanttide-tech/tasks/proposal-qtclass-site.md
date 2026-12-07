---
business: 量潮课堂
category: 提案
status: 待认领
published: true
requirement: semi
acceptance: semi
summary: 走一遍 class.quanttide.com，在 qtclass 仓提一个不重复的 Issue 并拿到受理。
---

# 给量潮课堂 Site 提一个 Issue

## 任务背景

量潮课堂 Site（class.quanttide.com）是招生门面，v0.2.0 已上线：首页、课堂页三个班招生卡片、班级详情、实践页介绍。但 `quanttide/qtclass` 仓里目前没有一条 Site 的 issue——这条线还没有人从「用」走到「提」。

本单只做第一段：以用户身份提一个 Issue，并被维护者受理。改动代码是[贡献](../../categories/contribution.md)那一段的事。

## 任务内容

1. 打开 class.quanttide.com 走一遍：首页 → 课堂 `/classroom` → 任选一个班级详情 → 实践 `/practice` → 返回，记下在哪一步看出问题或缺东西。
2. 在 `quanttide/qtclass` 开一个 Issue，标题带 scope 前缀（`feat(site):` 或 `bug(site):`），正文写清三件：现象（在哪一步、看到什么）、期望（要改成什么）、验收（怎么判断改好了）。
3. 去重：先列出仓里全部 Issue（含已关闭的 #3），说明为什么不重复；再对照 `src/site/ROADMAP.md` 与 `src/site/TODO.md`，不提已写明等定型的部分（报名与询价在线化、B/G 线索表单）。

## 任务输入

- 站点：class.quanttide.com（公开可访问，无需账号）
- 仓库：github.com/quanttide/qtclass
- 对照材料：`src/site/ROADMAP.md`、`src/site/TODO.md`、仓内全部 Issue 列表
- 自理：浏览器与截图工具

## 交付物

一个 Issue 链接，开在 `quanttide/qtclass`，且已被维护者评审通过。

## 验收

- [ ] Issue 开在 `quanttide/qtclass`，标题带 `(site)` scope 前缀
- [ ] 正文含三件：现象、期望、验收，各自落到具体页面与步骤
- [ ] 写明检索过的关键词与对照过的已有 Issue 编号（含已关闭的），据此说明不重复
- [ ] 维护者在 Issue 下明确回复认可，或加上 `enhancement`、`good first issue` 一类标签
- [ ] 未被标记 `duplicate`、`invalid`、`wontfix`，且未被关闭

## 其他

- 一条 Issue 只提一件事；把三件事写进一条等于没提。
- 不提已写明等定型的：报名与询价的在线化、B/G 线索表单。
- 收「我在哪一步想干什么、它没让我干成」，不收「建议优化体验」这类无据表述。
- 本单只到 Issue 被受理为止；开 PR 与合并后拿到 commit 是贡献那一段。
