---
business: 量潮课堂
category: 贡献
status: 待认领
published: true
requirement: semi
acceptance: semi
summary: 在 qtclass 仓一条已受理的 Site Issue 上开 PR、过评审、合进主分支，拿到带你署名的 commit。
---

# 给量潮课堂 Site 提一个 PR

## 任务背景

Site（class.quanttide.com）是招生门面，代码在 `quanttide/qtclass` 的 `src/site`。仓里现在还没有一条 Site 的 Issue——这条线从「用」到「提」都还没走通，改代码这一步自然也没人走过。本单接在提案后面：起点是一条已被受理的 Site Issue，终点是一个带本人署名、已合进主分支的 commit。

Site 与 Lite 是两套页面两套测试，别拿 Lite 的经验直接套：改之前先读 `src/site` 的路由、页面与测试。

## 任务内容

1. 承接一条已受理的 Site Issue：先按提案那一本在 Site 上走一遍、提一条 Issue 并拿到受理（维护者回复认可，或加上 enhancement、good first issue 一类标签）；在 Issue 里回帖写清你要改的范围与完成判据，写得含糊就继续问，不先动手。
2. 开 PR：从 main 切分支，只改 `src/site` 下与 Issue 相关的文件，PR 标题带 Issue 号，描述写清改了什么、动了哪些路径、怎么自测；一次只做一件事。
3. 过评审：评审意见在同一个 PR 内改完再合，不另开新 PR；本地先跑过 `npx tsc --noEmit`、`npx eslint .`、`npm test`（在 `src/site` 里跑），与 CI 一致。
4. 合入并留痕：PR 合并后在 Issue 里回帖合并后的 commit 号，并把 Issue 关闭。

## 任务输入

- 站点：class.quanttide.com（公开可访问，无需账号）
- 仓库：github.com/quanttide/qtclass，代码在 `src/site`，验收脚本在 `src/site/package.json`
- 对照材料：`src/site/ROADMAP.md`、`src/site/TODO.md`、`src/site/CHANGELOG.md`
- 自理：GitHub 账号，提交署名与任务认领的账号一致

## 交付物

一条被关闭的 Site Issue、一个已合并的 PR、一个带你署名的 commit 号。三者缺一不算完成。

## 验收

- 起点是一条已被受理的 Site Issue，不是自说自话开的票
- PR 标题带 Issue 号，描述写清改动范围、动了哪些路径与自测方式
- 改动只落在 `src/site` 下 Issue 范围内，没有顺手改 Lite 或课时数据
- 改动带来或更新了对应测试，`npm test` 在 `src/site` 里跑过
- 评审意见在同一个 PR 内改完，PR 经评审合并（不是自己合自己）
- 合并后的 Issue 里有 commit 号回帖、且已关闭；commit 署名是本人账号

## 其他

- Issue 没受理就动手是抢跑；只提 PR 不指 Issue 是无据；合了但 commit 上没有你的名字是没成。
- 不代别人提交，也不要在一个 PR 里塞多件事。
- Site 是对外门面，改文案与改结构都算改动：涉及招生口径、价格、报名方式的措辞，先回 Issue 里确认，不在 PR 里自行定稿。
