---
id: "37ff0e0d-1f99-4e34-96c1-e36bbb5998c4"
title: "8 个待推送主题分支拆分交接（AtomGit-mobile4Harmony）"
description: "把主工作区改动拆成 8 个单一职责分支的最终提交哈希、各分支内容、注释为 0 与登录代码排除的核验约束、测试文件取舍依据，以及未能编译验证的限制。"
status: "active"
created_at: "2026-11-27T04:11:20.365Z"
updated_at: "2026-11-27T04:11:20.365Z"
content_hash: "83b86f309837b07cfa35bd699b8d37c0beec85b22646b7fc296c87c247c31d2f"
source_paths:
  - "entry/src/test/List.test.ets"
  - "entry/src/test/ViewModel.test.ets"
  - "entry/src/test/Repository.test.ets"
  - "entry/src/main/ets/viewmodel/RepoBrowseStore.ets"
  - "entry/src/main/ets/common/AppContainer.ets"
  - "entry/src/main/ets/security/TokenCipher.ets"
  - "entry/src/main/ets/components/AppTopBar.ets"
  - "build-profile.json5"
session_ids:
  - "mnemon-review-v1-b7c0209e-6cfd-4eb7-9584-37bc0f3e766e"
memory_body_ids:
  []
---

# 8 个待推送主题分支拆分交接（AtomGit-mobile4Harmony）

承接 [PR #3 审查结论与修复清单](b799b3fc-257f-46c0-b722-0e8b48c37d60) 中“后续按层拆分为独立 PR”的要求：把主工作区里堆积的改动拆成 8 个单一职责分支，全部基于 `main`（`96ad93f`）各 1 个提交，**均未配置上游、未推送**。

工作区位置：每个分支一个独立 worktree，目录名 = 分支名（`/` 替换为 `-`），共存于 `E:\atomgit-prs\`。主工作区 `E:\AtomGit-mobile4Harmony` 保留登录相关未提交改动（39 个已跟踪文件）。

## 分支与最终提交

| 分支 | 提交 | 规模 | 内容 |
|---|---|---|---|
| `refactor/asset-secret-store` | `a3b6537` | 2 文件 +71/−50 | 新增 `security/AssetSecretStore.ets`，`TokenCipher` 只保留加解密 |
| `fix/v8-actions-token-header` | `a2e8df8` | 6 文件 +26/−6 | v8 Actions 改用 `x-auth-token`；v5 保持原头；含 `Redact` 脱敏与 `RequestSpec` 测试 |
| `chore/refresh-app-icons` | `76c642c` | 8 PNG | `AppScope`/`entry`/`ohosTest` 三处 background、foreground、startIcon 同步 |
| `refactor/top-bar-appearance` | `1857dc8` | 2 文件 +47/−44 | `AppTopBar` 磨砂面交由 `Materials`，高度与内边距在返回/标题状态下恒定 |
| `chore/bump-sdk-to-api-26` | `ba1e6ae` | `build-profile.json5` +4/−2 | compile/compatible/target 全部 26；`signingConfigs` 保持 `[]` |
| `refactor/localize-ui-strings` | `17fa6bc` | 6 文件 +869/−77 | 活动页/待办页文案迁到 `string.json` 并镜像 `zh_CN`，`ActivityDisplay` 走资源 id |
| `feature/notification-center` | `6350e53` | 10 文件 +1401/−134 | `NotificationRepository` + `NotificationStore` + 通知页，删除占位 `ComingSoonView` |
| `feature/repo-readme-preview` | `0df083e` | 8 文件 +1159/−52 | 自研 `MarkdownParser`/`MarkdownView`，仓库详情页支持目录下钻、单文件预览、返回栈 |

注：`feature/repo-readme-preview` 与 `feature/notification-center` 在清空注释后 amend 过，旧哈希 `8a16658`、`5e20f42` 已失效。

## 拆分时遵守的约束

- **登录代码不入任何分支**：密码/令牌存储、Passport 客户端与会话仓库、人机验证弹窗与 `yidun-captcha.html`、`LoginPage`、`MinePage`、`SessionStore` 及 3 个登录相关测试，逐分支按文件名核验均为 0。
- **新增注释行为 0**：逐分支对 `git show` 的新增行统计 `//`、`/* */`、`*` 行数，全部为 0（初始残留 6 行在 `RepoBrowseStore.ets`、2 行在 `AppContainer.ets`，已删并 amend）。`RepoBrowseStore` 在 `main` 上本就保留 1 行 `// 空串表示仓库根`，历史注释不动。
- **测试注册互不冲突**：`entry/src/test/List.test.ets` 只注册各分支自己的测试套件，因此任一分支单独合入都不会引用另一分支缺失的测试文件。

## 测试文件的取舍依据

- `ViewModel.test.ets` 的差异只有 3 个浏览/README 用例，可整份复制进 `feature/repo-readme-preview`。
- `Repository.test.ets` 的改动属于 v8 登录分支，**不纳入**本批。
- 编辑 `List.test.ets` 时务必注意该文件是 CRLF：按行号直接替换会插错位置（曾把注册插到第 1 行），需按行内容定位后再插入。

## 验证状态与限制

- **未编译、未跑测试**：仓库不内置 `hvigorw`，`DEVECO_SDK_HOME` 未设置，无法命令行构建；已在每份 PR 描述中写明“build and tests are verified in DevEco Studio”。
- 已验证的只有静态事实：`git show` 文件清单、行数、注释行数、登录文件名核验、无上游分支（即未推送）。
- 推送与开 PR 由用户自行完成（目标 fork `yydawx`）；分支 1–6 与 7–8 之间无依赖，按上表顺序合入可保持 `main` 线性（rebase and merge）。

## 后续待办（不在本批 PR 内）

- 通知中心：标记已读、按仓库订阅设置。
- README 预览：Markdown 语法高亮、图片渲染。
