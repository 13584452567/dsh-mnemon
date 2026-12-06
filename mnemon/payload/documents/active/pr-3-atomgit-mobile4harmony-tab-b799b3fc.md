---
id: "b799b3fc-257f-46c0-b722-0e8b48c37d60"
title: "PR #3 审查结论与修复清单（AtomGit-mobile4Harmony 四 Tab 外壳）"
description: "PR #3 CHANGES_REQUESTED 的 10 条行内缺陷根因（含文件行号）、3 条非代码要求、修复顺序，以及分支/提交风格冲突背景。"
status: "active"
created_at: "2026-10-29T05:04:17.454Z"
updated_at: "2026-10-29T05:04:17.454Z"
content_hash: "c72fe1d9896aaf77a9fee23eb3429aa3bcab05d61d30a4286acd3ec278726296"
source_paths:
  - "entry/src/main/ets/network/HttpClient.ets"
  - "entry/src/main/ets/viewmodel/SessionStore.ets"
  - "entry/src/main/ets/viewmodel/RepoBrowseStore.ets"
  - "entry/src/main/ets/model/Mappers.ets"
  - "entry/src/main/ets/entryability/EntryAbility.ets"
  - "entry/src/test/Repository.test.ets"
  - "build-profile.json5"
  - "README.md"
session_ids:
  - "daafc51d-89ce-4337-932e-49779077b3d1"
memory_body_ids:
  []
---

# PR #3 审查结论与修复清单（AtomGit-mobile4Harmony / MainView 四 Tab 外壳）

记录对 `hust-open-atom-club/AtomGit-mobile4Harmony` PR #3「MainView: add the four-tab application shell」的审查结论、逐条缺陷根因与修复顺序，供后续按层提交修复时直接对照。相关工作区为 `E:\AtomGit-mobile4Harmony`。

## PR 事实

- 状态：open、非草稿、mergeable；base `main@8db1375`，head `7edbfb9`（**本地 HEAD 即该提交**）；17 commits / 81 files / +7197 −62。
- 审查者 yydawx，结论 **CHANGES_REQUESTED**：1×P0 + 6×P1 + 2×P2 行内意见，另加 3 条非代码要求。
- 审查环境 DevEco Studio 26.0.0 / SDK 26.0.0.105：`entry@default` 与 `entry@ohosTest` 的 `assembleHap` 均通过，现有单测 131/131 通过，审查回归用例 8 failed / 0 error（共 139）。
- `gh`、`jq` 在本机不存在；GitHub REST API 直连超时（curl exit 35），但 `git ls-remote` 取 `refs/pull/3/head` 可用，是获取 PR 元数据的可行通道。

## 缺陷与根因（行号为 `7edbfb9`）

1. **P0 `entry/src/main/ets/network/HttpClient.ets:120`（`asApiError` 约 192 行）**：catch 把已分类的 `ApiError` 再走一遍 `asApiError()`，而后者以 `BusinessError.code` 判断；`ApiError` 只有 `status`/`errorCode`，于是 401/403/404/429/5xx 全塌陷为 `ApiErrorKind.Network`。后果连锁：4xx GET 被重试、登录页误报网络错误、`requiresReLogin()` 永不返回 true、`Retry-After` 分支不可达。修复：`asApiError` 开头 `if (err instanceof ApiError) return err;`，并补 `ApiError(401)` 直通单测。
2. **P1 `SessionStore.ets:132` restore 过度清理**：`currentUser()` 的任何失败都 `cipher.remove()` + `guard.clear()`，一次离线/5xx/解析错误就永久登出。应仅在 `Unauthorized` 清理，其余保留 token 并置 `LoadState.Error` + 可重试状态。**依赖第 1 条**，否则无法区分错误类型。
3. **P1 `Index.ets:91` 启动态缺失**：`readContainer()` 中 `this.session = c.session` 早于 `await c.bootstrap()`，`build()` 见 `loggedIn=false` 即渲染 `LoginPage`，冷启动出现登录页且可与恢复竞争。修复：显式 `booting` 标志，bootstrap 结束前渲染 `bootView`，登录按钮在启动完成前禁用。
4. **P1 `SessionStore.ets:203` logout 缓存清理空转**：`guard.clear()` 先于 `cache.clearCurrentAccount()`，而 `CacheStore` 用 `guard.current()` 拼前缀（`acc:<id>:<key>`），清理落到空前缀。修复首选给 `clearCurrentAccount(accountId?)` 传显式账号 id，不依赖调用顺序。
5. **P1 `model/Mappers.ets:135` `toCheckRun` 契约错误**：v8 `actions/runs` 实为 `workflow_run_id`/`title`/`start_time`，无 `id`/`conclusion`/`html_url`/`created_at`；`count(d.id)` 使每个 run 都是 0，`ForEach` key `c.id.toString()` 冲突导致行丢失或复用。修复：标识改 `workflow_run_id`，状态用 `status`，其余不存在的字段从 DTO 删除，DTO/mapper/fixture 同步改。
6. **P1 `SessionStore.ets:149` 分页无单飞**：`loadRepos()` 仅在 `!hasMoreRepos` 早退，重复 `onReachEnd` 会以同一 `this.page` 并发请求、双次追加、页码双增（回归表现：3 行仅 2 个唯一仓库）。修复：`loadingRepos` 单飞标志 + `await` 前把页码读入局部变量。
7. **P1 `RepoBrowseStore.ets:24` 切换仓库不清状态**：`open()` 未重置 `repo`/`entries`/`checks`，路由已 push 而 `repoDetail` 失败时新路由下显示上一仓库；成功的 `enterDir`/`openFile`/`loadChecks` 也未清 `errorMessage`。修复：`open()` 开头整体重置，成功路径清 `errorMessage`，并把路由 push 移到加载成功之后。
8. **P2 `EntryAbility.ets:166` 2in1 不支持 API**：模块声明 `2in1`，`win.setWindowSystemBarProperties()` 在该设备类型不可用，构建告警；返回值只被 `.catch()` 记日志，故仅状态栏配色失效。修复：按 `deviceInfo.deviceType` 跳过并为 2in1 走受支持路径。
9. **P1/P2 文档一致性 `build-profile.json5:22-23` vs `README.md:11`**：`targetSdkVersion`/`compatibleSdkVersion` 均为 26.0.0，README 仍写 `HarmonyOS SDK 6.1.1 (API 24)`。升级是 `45ae152` 的有意决定（HDS 组件与沉浸式材质自 API 26 起可用），因此**不回退兼容性，只改文档**，且审查者要求在本 PR 内完成；`AGENTS.md` 草案同样提到 API 24，合并时需同步。
10. **P2 `Repository.test.ets:86` fixture 固化错误契约**：fixture 使用 `id`/`conclusion`，等于为错误契约背书。改 `workflow_run_id`/`status`/`title` 并断言两个 run 标识互异，可直接锁死第 5 条。

## 非代码要求

- **CI 测试闸门**：`hvigorw test` 在 `test_result.txt` 报告失败时仍打印 `BUILD SUCCESSFUL` 并退出 0，CI 必须解析结果文件（如 grep 到失败即非零退出），否则绿灯无意义。
- **README 更新**：在本 PR 内改为 HarmonyOS 26.0.0 (API 26)。
- **PR 规模**：81 文件 / ~7200 行跨多层的改动过宽，后续工作按层拆分为独立 PR，本 PR 只保留阻塞修复 + README。

## 建议修复顺序

1. 第 1 条（P0）先行，它是第 2 条能区分错误类型的前提。
2. 本 PR 内：第 2/3/4/5 条 + README。
3. 再修分页单飞（第 6 条）、`RepoBrowseStore` 重置（第 7 条）、fixture（第 10 条）。
4. 2in1 判断（第 8 条）收尾；CI 闸门单独一个提交。
5. 收尾时本地复现审查者的 8 个回归场景，要求 139/139 通过，并把 `test_result.txt` 解析结果贴进 PR 回复——审查者每条都给了"期望 X，实际 Y"，不自行复现容易出现"改了但没真改对"（尤其 P0 与 logout 顺序）。

## 分支与流程

- PR #3 的 head 分支就是 fork 的 `main`，后续 PR 必须等其合入，也无法并列开分支；后续改用 `feature/xxx` 分支（本 PR 不改分支名以免重开）。
- PR #2（`Add AGENTS.md with project background and contribution conventions`）截至本次审查**仍是 open、未合并**，`upstream/main` 上不存在 `AGENTS.md`；其正文规则为"imperative subject, no type prefix"（祈使句、不带类型前缀），与本仓库已用的 `feat(network):`/`chore:`/`build:` 风格冲突。倾向方案：采纳 Conventional Commits，把 AGENTS.md 规则改为 `<type>(<scope>): imperative subject` 并保留"一 PR 一主题 + rebase-and-merge + fork 工作流"，本 PR 17 个提交不改写。
