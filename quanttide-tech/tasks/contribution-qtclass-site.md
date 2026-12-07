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

提案那一段只到 Issue 被受理为止：留下一条被维护者认了的问题，没有改动，没有 commit。本单接着走后半段——在受理的那条 Issue 上改代码，过评审，合进主分支，让 commit 上出现你的名字。

Site（class.quanttide.com）是招生门面，v0.2.0 已上线，代码在 `src/site`。仓里现存两条已受理 Issue（#1 数据模型、#2 lite UI）都在 Lite 侧，Site 一条都没有——所以本单的前提是先有一条 Site 的 Issue：自己从「给量潮课堂 Site 提一个 Issue」那本提出来并被受理，或承接别人提的那条。

## 任务内容

1. 承接一条已受理的 Site Issue：标题带 `feat(site):` 或 `bug(site):` 前缀，且维护者在下面明确认可或加过标签。仓里还没有 Site 的 Issue，就先走提案那本，别跳过去直接改代码。
2. 在 Issue 里回帖写清你要改的范围与完成判据；写得含糊就继续在 Issue 里问，不先动手。
3. 开 PR：从 `main` 切分支，PR 标题带 Issue 号，描述写清改了什么、动了 `src/site` 下哪些路径、怎么自测；一次只做一件事，范围外的文件不动（尤其不要顺手动 `src/lite`）。
4. 过评审：评审意见在同一个 PR 内改完再合，不另开新 PR；本地先跑过 `npx tsc -b`、`npm run lint`、`npm test`，与 CI 一致。
5. 合入并留痕：PR 合并后在 Issue 里回帖合并后的 commit 号，并把 Issue 关闭。

## 任务输入

- 仓库：github.com/quanttide/qtclass
- 前置：一条已受理的 Site Issue（没有就先用提案那本提）
- 本地：Node 20 以上，在 `src/site` 下 `npm ci` 装依赖，`npm run dev` 起本地预览走查改动页面
- 对照材料：`src/site/ROADMAP.md`、`src/site/TODO.md`、`src/site/CHANGELOG.md`
- 自理：GitHub 账号，提交署名与任务认领的账号一致

## 交付物

一条被关闭的 Issue、一个已合并的 PR、一个带你署名的 commit 号。三者缺一不算完成。

## 验收

- [ ] PR 标题带 Issue 号，描述写清改动范围、动了 `src/site` 下哪些路径与自测方式
- [ ] 改动只落在 Issue 范围内，没有动 `src/lite`、`src/studio`、`src/provider` 等范围外路径
- [ ] 本地跑过 `npx tsc -b`、`npm run lint`、`npm test`，CI 也是绿的
- [ ] 评审意见在同一个 PR 内改完，PR 经评审合并（不是自己合自己）
- [ ] 合并后的 Issue 里有 commit 号回帖，且 Issue 已关闭
- [ ] commit 署名是本人 GitHub 账号，与任务认领时的账号一致

## 其他

- Issue 没受理就动手是抢跑；只提 PR 不指 Issue 是无据；合了但 commit 上没有你的名字是没成。
- 只改静态范围内的东西：登录后功能、报名与询价在线化、B/G 线索表单都已写明等定型，碰了会被打回。
- `src/site/TODO.md` 现在写的是「当前无待办」，别把已经做完的事当新活提；有价值的改动多半来自 ROADMAP 里那三条静态收尾（卡片口径同步、旧副本归属、内容同步自动化）。
- 不代别人提交，也不要在一个 PR 里塞多件事；想扩大范围，先回 Issue 里说，改完一轮再动。
