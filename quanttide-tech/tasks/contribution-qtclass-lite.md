---
business: 量潮课堂
category: 贡献
status: 待认领
published: true
requirement: semi
acceptance: semi
summary: 在 qtclass 仓一条已受理的 Issue 上开 PR、过评审、合进主分支，拿到带你署名的 commit。
---

# 给量潮课堂 Lite 提一个 PR

## 任务背景

提案那一段只到 Issue 被受理为止：账号里留下一条被维护者认了的问题，没有改动，没有 commit。本单接着走后半段——在受理的那条 Issue 上改代码，过评审，合进主分支，让 commit 上出现你的名字。第一次合入之后这一段就算走通，之后的单按其他类别发。

## 任务内容

1. 承接一条已受理的 Issue：从 `quanttide/qtclass` 现有已受理的 #1（数据模型讨论）、#2（lite UI 细节）里挑一条，先在 Issue 里回帖写清你要改的范围与完成判据；写得含糊就继续在 Issue 里问，不先动手。
2. 开 PR：从 main 切分支，PR 标题带 Issue 号，描述写清改了什么、动了哪些路径、怎么自测；一次只做一件事，范围外的文件不动。
3. 过评审：评审意见在同一个 PR 内改完再合，不另开新 PR；本地先跑过 `npx tsc --noEmit`、`npx eslint .`、`npm test`，与 CI 一致。
4. 合入并留痕：PR 合并后在 Issue 里回帖合并后的 commit 号，并把 Issue 关闭。

## 任务输入

- 仓库：github.com/quanttide/qtclass（已受理的 Issue：#1、#2）
- 本地：Node 20 以上，`npm ci` 装依赖
- 对照材料：`src/lite/ROADMAP.md`、`src/lite/CHANGELOG.md`
- 自理：GitHub 账号，提交署名与任务认领的账号一致

## 交付物

一条被关闭的 Issue、一个已合并的 PR、一个带你署名的 commit 号。三者缺一不算完成。

## 验收

- PR 标题带 Issue 号，描述写清改动范围、动了哪些路径与自测方式
- 改动只落在 Issue 范围内，没有顺手动其他路径
- 评审意见在同一个 PR 内改完，PR 经评审合并（不是自己合自己）
- 合并后的 Issue 里有 commit 号回帖，且 Issue 已关闭
- commit 署名是本人 GitHub 账号，与任务认领时的账号一致

## 其他

- Issue 没受理就动手是抢跑；只提 PR 不指 Issue 是无据；合了但 commit 上没有你的名字是没成。
- 不代别人提交，也不要在一个 PR 里塞多件事。
- 改动范围以 Issue 里确认过的为准；想扩大范围，先回 Issue 里说，改完一轮再动。
