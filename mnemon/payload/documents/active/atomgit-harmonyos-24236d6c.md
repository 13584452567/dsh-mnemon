---
id: "24236d6c-0bd4-42e3-b5dd-7706a2f056fb"
title: "AtomGit HarmonyOS 客户端：分层结构与分组提交流程"
description: "AtomGit HarmonyOS ArkTS 客户端的分层目录映射、按层分组提交的撰写约定，以及本机签名配置不入库的处理方式。"
status: "active"
created_at: "2026-10-23T17:12:03.856Z"
updated_at: "2026-10-23T17:12:03.856Z"
content_hash: "ef13a086e4ab9e3c7000c2601d799dc7390223d6cdc11a9b38bbe09b270cf186"
source_paths:
  - "build-profile.json5"
  - ".dsh-commit-split.sh"
  - "entry/src/main/ets/common/ApiError.ets"
  - "entry/src/main/ets/network/HttpClient.ets"
  - "entry/src/main/ets/model/Dtos.ets"
  - "entry/src/main/ets/security/CredentialStore.ets"
  - "entry/src/main/ets/storage/CacheStore.ets"
  - "entry/src/main/ets/repository/AtomGitRepository.ets"
  - "entry/src/main/ets/viewmodel/SessionStore.ets"
  - "entry/src/main/ets/common/AppContainer.ets"
  - "entry/src/main/ets/components/DesignTokens.ets"
  - "entry/src/main/ets/pages/repo/RepoDetailPage.ets"
  - "entry/src/test/ApiContract.test.ets"
  - "entry/src/ohosTest/ets/testability/TestAbility.ets"
session_ids:
  - "302bd365-0628-4282-81cd-22ca0b81b292"
memory_body_ids:
  []
---

# AtomGit HarmonyOS 客户端：分层结构与分组提交流程

工程根目录 `E:\AtomGit-mobile4Harmony`，Stage 模型 ArkTS 应用。本文记录一次把大块未提交改动整理为 17 个主题提交时确定的分层映射与撰写约定，供后续同类整理或新增功能时沿用。

## 分层目录映射

自底向上，依赖方向单向：

1. `entry/src/main/ets/common/` — 纯工具：`ApiError`（错误类别与重试语义）、`Codec`、`Json`、`Redact`、`Pager`、`DisplayMetrics`、`ThemeStore`、`Toast`；`AppContainer`/`ContainerHolder`/`Probe` 负责装配，属最上层，单独提交。
2. `entry/src/main/ets/network/` — `HttpClient`（可取消 + 重试）、`HttpPort`、`NetworkPolicy`（令牌桶式限额，如 400/分、4000/时）、`RequestSpec`。
3. `entry/src/main/ets/model/` — `Dtos`、`Entities`、`Mappers`、`CheckStatusDisplay`（VCS 状态展示映射）。
4. `entry/src/main/ets/security/` — `CredentialStore`（系统资产库保存 access token）、`TokenCipher`、`TokenEnvelope`。
5. `entry/src/main/ets/storage/` — `CacheStore`（分区键如 `acc:<id>:<key>`）、`SettingsStore`、`StoragePorts`。
6. `entry/src/main/ets/repository/` — `AtomGitRepository`（v5 数据源，`file_list` 为扁平数组，`{ total_count, workflow_runs }` 包装）、`Ports`。
7. `entry/src/main/ets/viewmodel/` — `SessionStore`、`RepoBrowseStore`，以及 `Empty*` 端口默认实现。
8. `entry/src/main/ets/components/` 与 `pages/` — `DesignTokens`、`GlassCard`、`Materials`、`StatusViews` 等共享视图；登录、我的、仓库详情、四个 Tab（动态 / 待办 / 通知 / 我的）页面。
9. 测试：`entry/src/test/`（纯逻辑单元测试，含 `fakes/`）与 `entry/src/ohosTest/`（仪器化测试宿主：`TestAbility`、`pages/Index`、资源与 `module.json5`）。

配置层：根 `build-profile.json5`、`entry/src/main/module.json5`（网络权限、沉浸式材质元数据）、`.gitignore`（hvigor 日志与缓存 SDK）。

## 分组提交约定

- 一个提交只含一个主题，顺序为：配置/构建 → 纯逻辑层 → 数据层 → 装配层 → UI 层 → 测试。
- 标题为英文祈使句，必要时加模块前缀（`feat(network):`、`chore:`、`test:`、`build:`）；标题后空行，正文用段落加 `-` 列表，列表行控制在 75 列内折行。
- 正文按实际代码写清行为与契约（如缓存分区键、分页包装结构、限额数值），不复述文件名清单。
- 只保留 `Signed-off-by: Killy Jack <zicai@openatom.club>`，不添加 `Co-authored-by`；用 `git log --format='%(trailers)'` 逐条核对。
- 整理完成后不推送，交由用户决定（当时的 `origin/main` 落后 17 个提交）。

## 本机签名配置的处理

`build-profile.json5` 中含本机签名段（`signingConfigs`，含本机路径与加密口令）。约定是**不入库**：提交历史中该文件仅保留 SDK 升级改动（`targetSdkVersion` / `compatibleSdkVersion` 提到 HarmonyOS 26.0.0，因 UIDesignKit(HDS) 组件与沉浸式材质从 API 26 起可用）；签名段原样还原到工作区，作为唯一未提交改动保留在本地。推送前若需干净工作区，执行 `git checkout -- build-profile.json5`，构建时再重新生成签名。历史上曾用 `git log -p -- build-profile.json5 | grep storePassword` 确认无泄漏。

## 已知限制

- 提交内容为工作区文件原样拆分，未改动代码；逐提交验证编译需要 DevEco/hvigor 工具链与签名环境，整理时未构建。
- Windows 上直接写 `.git` 可能被沙箱拒绝，需要一次显式授权的分组提交脚本（本次为临时脚本 `.dsh-commit-split.sh`，用后应清理）。
