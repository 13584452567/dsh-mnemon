---
id: "9c151a02-9f78-4407-9058-39fa2df4e984"
title: "AtomGit HarmonyOS 客户端：Passport 登录、会话令牌与通知中心实现"
description: "登录模块还原清单、令牌刷新策略、通知接口实测契约与页面行为、构建测试基线及已知坑。"
status: "active"
created_at: "2026-11-23T07:03:39.555Z"
updated_at: "2026-11-23T07:03:39.555Z"
content_hash: "8d5c7676cd5a44d73af46aadac64b8a73b6dba75685236c5f1ba91f9a8c3e0a5"
source_paths:
  - "entry/src/main/ets/network/PassportClient.ets"
  - "entry/src/main/ets/security/PasswordCipher.ets"
  - "entry/src/main/ets/security/TokenPairStore.ets"
  - "entry/src/main/ets/security/TokenPairRepository.ets"
  - "entry/src/main/ets/viewmodel/PassportLoginStore.ets"
  - "entry/src/main/ets/viewmodel/SessionStore.ets"
  - "entry/src/main/ets/viewmodel/NotificationStore.ets"
  - "entry/src/main/ets/repository/NotificationRepository.ets"
  - "entry/src/main/ets/pages/notification/NotificationPage.ets"
  - "entry/src/main/ets/pages/login/LoginPage.ets"
  - "entry/src/main/ets/common/AppContainer.ets"
  - "entry/src/main/ets/pages/Index.ets"
session_ids:
  - "mnemon-review-v1-aa6a4038-a76f-4a50-97ee-3d0fe9b64493"
memory_body_ids:
  []
---

# AtomGit HarmonyOS 客户端：Passport 登录与会话令牌、通知中心实现

工作区 `E:\AtomGit-mobile4Harmony`，Stage 模型 ArkTS 应用。本文记录一次「找回丢失登录代码 + 对照 atomcode 完善会话令牌 + 实现通知页」的实现要点与实测结论，供后续维护/评审沿用。相关文档：24236d6c-0bd4-42e3-b5dd-7706a2f056fb（分层结构与分组提交流程）。

## 一、登录模块（5 个文件，从构建缓存/覆盖率报告还原）

丢失的文件不在 `git stash` 里（唯一的 stash 是顶栏改动），而是构建产物与覆盖率报告中残留的源码。凭此还原：

- `entry/src/main/ets/network/PassportClient.ets` — 账号密码、短信、验证码、令牌刷新
- `entry/src/main/ets/security/PasswordCipher.ets` — AES-128-CBC/PKCS7 密码加密；自检向量 `s0UkynmEcq0G9qwhNT3DRg==` 用 Node 复算一致；密钥/IV 从 AtomGit 前端 bundle 逐项核对（值不入库、不写文档）
- `entry/src/main/ets/security/TokenPairStore.ets` + `TokenPairRepository.ets` — access/refresh/到期时间写系统 Asset Store
- `entry/src/main/ets/viewmodel/PassportLoginStore.ets` — 登录状态机与验证码倒计时
- `entry/src/main/ets/components/CaptchaDialog.ets` + `entry/src/main/resources/rawfile/yidun-captcha.html` — 易盾验证码（rawfile 丢失，按 SDK 的 `initNECaptcha` 接口重建）

`LoginPage.ets` 提供「账号 / 短信 / 令牌」三种方式，PAT 保留为备选。

## 二、会话令牌策略（SessionStore + AppContainer）

- access + refresh + 到期时间一并持久化在 Asset Store（系统加密、不上传同步）。
- 到期前 5 分钟主动刷新；收到 401 再兜底刷新；刷新单飞，避免并发重复刷新。
- 刷新成功才更新本地；网络抖动不清凭证，只有服务端明确拒绝才登出。
- 登出清空 access/refresh/到期时间与缓存分区。

## 三、通知中心

新增 `entry/src/main/ets/repository/NotificationRepository.ets` 与 `viewmodel/NotificationStore.ets`，`pages/notification/NotificationPage.ets` 替换原 `ComingSoonView` 占位（该组件随后已删除）。

接口实测（用账号 PAT 只读验证，标记已读用不存在的 id 以免改动真实数据）：

- `GET /api/v5/repos/{owner}/{repo}/notifications` → `{total, list}`；`unread=true`、`unread=false&type=all` 均接受。
- `PUT /api/v5/repos/{owner}/{repo}/notifications/{id}`（标记已读）→ 200 空响应；路由行为用 bogus id 验证。
- 实测账号在 100 个仓库内均无通知（total 0），因此真实数据下的展示未验证。

UI 行为：按已加载仓库聚合（上限 20 个仓库、并发 4），去重后按时间倒序；未读/全部 segment 筛选；仓库芯片带未读数；单条与「全部已读」都在服务端 PUT 成功后才更新本地，且「全部已读」只作用于当前筛选仓库；部分仓库失败显示告警而非整页报错；点击按 `html_url` 解析 Issue/PR 跳转。

## 四、易踩的坑

- `Blank` 不能直接放进 `ListItem`，需用 `Column` 包裹（ArkTS 编译期即报错）。
- `Index.ets` 有两个布局分支，通知 store 需注入两处；`NotificationPage()` 的无参调用要全部改为传 store。
- 本机命令行构建需补 JBR 路径：用 DevEco Studio 自带的 JBR 才能跑 hvigor，签名配置仍在本地 `build-profile.json5`。

## 五、验证基线

- 单元测试 `Tests run: 267, Failure: 0, Error: 0`；新增 PassportClient / LoginSession / NotificationRepository / NotificationStore 四个测试文件，并扩展 `test/fakes/FakeHttp.ets` 记录请求方法。
- `hvigorw assembleHap` BUILD SUCCESSFUL（含签名）。已知无害告警：2in1 不支持 API、`uiMaterial`/`fill` 需 API 26 而 compatibleSdk 24、`createSymKeyGenerator` 等系统能力非全设备支持。
- 未做真机/模拟器验证：登录页与验证码 WebView 渲染、有通知账号下的列表展示仍需设备过一遍。
- 该批改动未提交；按 AGENTS.md 建议拆为「登录移植 + 后端完善」「通知页」两个提交。
