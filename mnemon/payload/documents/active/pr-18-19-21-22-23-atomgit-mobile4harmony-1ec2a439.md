---
id: "1ec2a439-d10f-4d81-b693-194ab81a716c"
title: "PR #18/#19/#21/#22/#23 审查结论与行内定位（AtomGit-mobile4Harmony 协作栈）"
description: "Activity 适配器/UI、Issue 详情、PR 审批、Todo 工作台五个 PR 的审查结论、逐条 finding 的 file:line 定位与可贴的英文评论文本。"
status: "active"
created_at: "2026-11-18T20:00:00.964Z"
updated_at: "2026-11-18T20:00:00.964Z"
content_hash: "7a4ddbb1bafc34acafbf76fc4c90054fdde4efc9071300e352fa40f2a6dac27e"
source_paths:
  - "entry/src/main/ets/model/CollaborationDtos.ets"
  - "entry/src/main/ets/repository/ActivityRepository.ets"
  - "entry/src/main/ets/repository/IssueRepository.ets"
  - "entry/src/main/ets/repository/PullRequestRepository.ets"
  - "entry/src/main/ets/repository/TodoRepository.ets"
  - "entry/src/main/ets/viewmodel/IssueDetailStore.ets"
  - "entry/src/main/ets/viewmodel/PullRequestDetailStore.ets"
  - "entry/src/main/ets/viewmodel/TodoStore.ets"
  - "entry/src/main/ets/common/AppContainer.ets"
  - "entry/src/main/ets/pages/activity/ActivityPage.ets"
  - "entry/src/ohosTest/ets/test/LoginActivityE2E.test.ets"
  - "entry/src/ohosTest/ets/testrunner/OpenHarmonyTestRunner.ets"
session_ids:
  - "mnemon-review-v1-eab7e03f-81ff-45dd-ab26-2bff1ab0c742"
memory_body_ids:
  []
---

# PR #18/#19/#21/#22/#23 审查结论与行内定位

记录对 `hust-open-atom-club/AtomGit-mobile4Harmony` 协作栈五个 PR 的审查结论与逐条 finding 的代码位置，评论文本为可直接粘贴到 GitHub review 的英文终稿。工作区 `E:\AtomGit-mobile4Harmony`。相关文档：b799b3fc-257f-46c0-b722-0e8b48c37d60（PR #3 审查结论）。

**重要**：下述行号均为各 PR 分支上**新文件侧**行号（PR 未检出为工作树，无法用仓库现有文件行号核对）；GitHub 上对该 PR diff 发行内评论时这些行号直接有效。

## 审查结论总览

| PR | 主题 | 结论 |
|---|---|---|
| #18 | Activity API adapter | COMMENT（接近 APPROVE），无阻塞，4 条 P1/P2 |
| #19 | Activity home UI | APPROVE（3 条 P2） |
| #21 | Issue details and comments | APPROVE（1 条设计建议 + 2 条 nit） |
| #22 | Pull request review | APPROVE（栈中最强：preflight → head-guard → readback 三重防护） |
| #23 | Todo workbench and refresh flow | APPROVE（1 条性能建议 + 2 条 nit） |

## 逐条 finding 位置

**PR #18**
- F18-1 游标终止守卫仅在 `request instanceof CursorPageRequest` 时生效：ActivityRepository.ets:326-327（`personalActivity`；建议统一用 `cursor === parsed.next` 判终止）
- F18-2 去重键可能碰撞（同一秒完全相同事件）：ActivityRepository.ets:50（`activityId()` key 拼接；验证文档已记为取舍）
- F18-3 `parseObject` 拒绝顶层数组：ActivityRepository.ets:282（合理，建议在 PR 描述注明防"顺手清理"）

**PR #19**
- F19-1 恒真断言 `expect(true).assertTrue()`：LoginActivityE2E.test.ets:30
- F19-2 `@Monitor('session.repos.length')` 只监视长度、等长替换不触发：ActivityPage.ets:43（建议改看 `session.repos` 引用）
- F19-3 `args.parameters['-m']` 可能 undefined：OpenHarmonyTestRunner.ets:27（建议 `?? ''`）

**PR #21**
- F21-1a `readBackComments` 最多 100 页×100 条、按 body 匹配可能误命中旧评论：IssueDetailStore.ets:360（建议 POST 响应直接解析新评论 id 回读）
- F21-1b `MAX_COMMENT_READBACK_PAGES = 100` 上限依据可注明：IssueDetailStore.ets:12
- F21-2 `load()`/`refresh()` 约 60 行近似重复：IssueDetailStore.ets:117 与 :180
- F21-3 状态检查冗余（store 总是 readback）：IssueRepository.ets:216

**PR #22**
- F22-1a store 层 `approve()` preflight：PullRequestDetailStore.ets:396
- F22-1b 仓库层二次 preflight（每次审批 3–4 次 GET）：PullRequestRepository.ets:196
- F22-2a 仓库层 `isApprovedBy`：PullRequestRepository.ets:322
- F22-2b store 层重复实现 `isApprovedByCurrentUser`：PullRequestDetailStore.ets:563

**PR #23**
- F23-1 每次 issue/PR 写入触发 6 请求全量 Todo 刷新：AppContainer.ets:107（`subscribeTodoRefresh`）→ TodoStore.ets:235（`refreshForAccount`）→ TodoStore.ets:210（`loadAll`；建议 RefreshCoordinator 防抖/按域过滤）
- F23-2 两个相同订阅 lambda：AppContainer.ets:117
- F23-3 `scopeValue()` 枚举映射到自身：TodoRepository.ets:273

## 值得保留/应补注释的位置（内部参考，未全部发出）

保留：ActivityRepository.ets:46-49（`activityId()` 确定性 key）、CollaborationDtos.ets:150（`has_next_page` 文档 integer/实测 boolean）、ActivityRepository.ets:196（`title` JSON payload 防御）、PullRequestRepository.ets:207-208（200 仅受理需 readback）、PullRequestRepository.ets:423-424（拒绝非 unified diff）、TodoStore.ets:234、AppContainer.ets:78（`syncCollaborationUser`）。
可补（未发出）：#18 `parseObject` 顶层数组取舍、#21 `MAX_COMMENT_READBACK_PAGES=100` 依据、#22 `PullRequestFilesOptions` 上限值依据。
可不保留：AppContainer 字段 JSDoc、PullRequestRepository.ets:106、:118-126（Evidence 清单宜放 docs/）、三个 store 重复的 host-callback 注释。

## 可贴英文评论文本（节选要点，终稿按 PR 分五段独立完整）

- **#18**：well structured，cursor guard（finding 1，non-blocking）、dedup key 确认 intentional（2）、parseObject 建议在 PR 描述注明（3）；"No blocking issues. LGTM once you have had a look at point 1."
- **#19**：dual-source paging / revision + cancel-token guards / E2E fakes 表现扎实；tautological assertion（1）、`@Monitor` 长度陷阱（2）、`-m` undefined（3）；"LGTM."
- **#21**：strict validation + confirmed-write/readback + deferred-fake tests 正确；建议 readback 改用 POST 响应返回的评论 id（1）、提取 load/refresh 共享路径（2）、状态检查冗余并入 1（3）；"Point 1 is not a blocker... happy with this landing as-is."
- **#22**：栈中最强 PR；双重 preflight 浪费 3–4 次 GET（1）、reviewer-status 扫描重复建议共享 helper（2）；"LGTM."
- **#23**：six-scope paging / generation guards / account-scoped refresh 正确；请求风暴建议防抖或按域刷新（1，follow-up）、合并两个订阅（2）、`scopeValue()` 简化（3）；"LGTM with that tracked."

完整英文文本保存在父会话输出中；如需重新粘贴可按上表 file:line 自行重建（各 finding 的措辞要点已列于上）。
