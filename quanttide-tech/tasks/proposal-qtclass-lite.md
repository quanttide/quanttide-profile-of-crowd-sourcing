---
business: 量潮课堂
category: 提案
status: 待认领
published: true
requirement: semi
acceptance: semi
summary: 走一遍 lite.class.quanttide.com，在 qtclass 仓提一个不重复的 Issue 并拿到受理。
---

# 给量潮课堂 Lite 提一个 Issue

## 任务背景

量潮课堂 Lite（lite.class.quanttide.com）是学员面，现在处在静态探针阶段：实践侧货架已清空，19 篇旧任务书下线后待回填，课堂侧 v0.3.5 已发布。仓里已有两条 Lite 的 Issue（#1 数据模型讨论、#2 UI 细节），说明这条线已经开始收账，但还缺从「用」这边提出来的问题。

本单只做第一段：以用户身份提一个 Issue，并被维护者受理。改动代码是[贡献](../../categories/contribution.md)那一段的事。

## 任务内容

1. 打开 lite.class.quanttide.com 走一遍：理论页（四段课程主页）→ 实践页 → 反馈页 → 返回，记下在哪一步看出问题或缺东西。
2. 在 `quanttide/qtclass` 开一个 Issue，标题带 scope 前缀（`feat(lite):` 或 `bug(lite):`），正文写清三件：现象（在哪一步、看到什么）、期望（要改成什么）、验收（怎么判断改好了）。
3. 去重：先列出仓里全部 Issue（含已关闭的 #3），说明为什么不重复。特别注意 —— #1 已在讨论数据模型，#2 已列了卡片骨架、列表间距、字号下限与无障碍适配三处，这些点不要再提一遍。
4. 对照 `src/lite/ROADMAP.md`，不提已写明等契约的部分：登录、提交通道、任务列表、状态机投影、AI 即时判定。

## 任务输入

- 站点：lite.class.quanttide.com（公开可访问，无需账号）
- 仓库：github.com/quanttide/qtclass
- 对照材料：`src/lite/ROADMAP.md`、仓内全部 Issue 列表
- 自理：浏览器、截图工具、窄屏与 200% 字体放大的走查

## 交付物

一个 Issue 链接，开在 `quanttide/qtclass`，且已被维护者评审通过。

## 验收

- [ ] Issue 开在 `quanttide/qtclass`，标题带 `(lite)` scope 前缀
- [ ] 正文含三件：现象、期望、验收，各自落到具体页面与步骤
- [ ] 写明检索过的关键词与对照过的已有 Issue 编号（含已关闭的），并说明与 #1、#2 已列内容不重合
- [ ] 维护者在 Issue 下明确回复认可，或加上 `enhancement`、`good first issue` 一类标签
- [ ] 未被标记 `duplicate`、`invalid`、`wontfix`，且未被关闭

## 其他

- 一条 Issue 只提一件事；把三件事写进一条等于没提。
- 货架清空是当前现状，不是 bug——「实践页没任务可做」不算问题，别提。
- 收「我在哪一步想干什么、它没让我干成」，不收「建议优化体验」这类无据表述。
- 本单只到 Issue 被受理为止；开 PR 与合并后拿到 commit 是贡献那一段。
