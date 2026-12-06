---
id: "f9c80206-9b0d-45bf-aad7-1acfc162aec9"
title: "PR #24 拆分与上游 main 自带的 addIssueComment 编译破损"
description: "PR #24 重基拆分为仅 Index.ets 的证据链、origin/upstream 同指 fork 的远端陷阱，以及 club main 452b6d9 上已存在的 Ports.ets/IssueDetailStore.ets 签名不匹配（干净构建复现）。"
status: "active"
created_at: "2026-11-19T20:28:42.114Z"
updated_at: "2026-11-19T20:28:42.114Z"
content_hash: "df51f3218eef6d2fbe64673fe23ba0576099690a3e02bfa077e9761efa5c2d49"
source_paths:
  - "entry/src/main/ets/repository/Ports.ets"
  - "entry/src/main/ets/viewmodel/IssueDetailStore.ets"
  - "entry/src/main/ets/pages/Index.ets"
session_ids:
  - "mnemon-review-v1-c1f34ad1-0a80-4657-8f84-97f9cf1a5d47"
memory_body_ids:
  []
---

# PR #24 拆分与上游 main 自带的 `addIssueComment` 编译破损

仓库 `E:\AtomGit-mobile4Harmony`（fork: 13584452567/AtomGit-mobile4Harmony，上游: hust-open-atom-club/AtomGit-mobile4Harmony）。2026-11-20 完成的评审整改记录，供后续开修复 PR 与处理同基座 PR 时复用。

## PR #24 最终状态

- 拆分后：1 个提交 `04009ea`，仅改 `entry/src/main/ets/pages/Index.ets`，基于真正的 club main `452b6d9`（"Disable redirects for authenticated API requests"），`mergeable_state: clean`。
- 重定向相关提交（ecb6fc9、16546c2）不再混入本 PR——该能力的验证证据见文档 `332fc0e6-8cc6-49bb-80f2-f95d02e85d17`。
- 单元测试在新基座上通过：Tests run: 152, Failure: 0, Error: 0。
- 评审回复（英文）：PR #24 issuecomment-7021298706。

## 远端配置陷阱

- 本仓库 `origin` 和 `upstream` 都指向 fork（13584452567）；基于 "upstream/main" 重建分支时实际拿到的是 fork 的 main，不是 club main。
- 可靠做法：直接 `git fetch https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony.git main`（FETCH_HEAD = `452b6d9`），以此为基座 cherry-pick，再强推 topic 分支。

## cherry-pick 冲突处理

club main 新合入的 Issue/Todo/PR review 功能也改了 `Index.ets` 导入区。处理：保留 main 新增的 `common, Want` 导入（合并后代码有使用），删除 Tab 改动淘汰的 `curves`（缩放动画已移除）；遵守"不新增行内注释"的项目约定。

## 上游 main 自带的编译破损（与本 PR 无关，待单独修复）

`assembleHap` 失败，COMPILE RESULT:FAIL {ERROR:3 WARN:27}，错误全部不在 `Index.ets`：

- `entry/src/main/ets/repository/Ports.ets:90`：`addIssueComment(ref: RepositoryItemRef, body: string, cancel?: CancellationSignal): Promise<string>`
- `entry/src/main/ets/viewmodel/IssueDetailStore.ets:25`：空实现 `async addIssueComment(ref: RepositoryItemRef, body: string): Promise<void>`
- 报错两条（错误码 10505001）：1) `EmptyIssueRepository.addIssueComment` 与基类 `IssueRepository` 同名属性类型不匹配（`Promise<void>` vs `Promise<string>`，IssueDetailStore.ets:25:9）；2) `EmptyIssueRepository` 实参不能赋给 `IssueRepository` 形参（IssueDetailStore.ets:473:11，调用点 319 行传入了 `token` 并把返回值当 comment id 使用）。

**证据**：在临时 worktree 对纯 club main（`452b6d9`，无任何本地改动）跑同样的构建，失败于完全相同的两条 10505001 错误（BUILD FAILED in 34s，MAIN_BUILD_EXIT=1）；且 FETCH_HEAD 与工作区该文件逐行一致。结论：这是上游合入 Issue 评论功能时 Ports 与 Empty 实现签名不一致造成的主干破损。

## 环境备注（构建排障）

- hvigor 构建日志 `E:\AtomGit-mobile4Harmony\.hvigor\outputs\build.log` 含多轮历史（旧时间戳 11-19 的报错可能是陈旧日志），定位真实错误必须按最新时间戳取末段。
- 日志中反复出现但非致命的噪音：`spawn java ENOENT`（PackageHap 旧轮）、`Cannot find module '@ohos/cangjie-build-support/index'`、hvigor daemon ECONNREFUSED。
- 27 条 WARN 主要为 SDK 26 API（`uiMaterial`/`ImmersiveStyle`/`fill`/`systemMaterial`）在 compatibleSdkVersion 6.1.1(24) 下的兼容告警，另有 EntryAbility.ets:169 "unavailable to 2in1"。
- `gh` CLI 位于 `C:\Program Files\GitHub CLI\gh.exe`，已认证为 13584452567。
