---
id: "91b83825-a3ca-4ceb-89ee-95df3a9e8d9f"
title: "AtomGit 认证链路实测契约：短信验证码登录、Passport JWT 换 PAT 与 v5 鉴权差异"
description: "线上实测的短信登录端点、impersonation_tokens 换 PAT 契约、v5 鉴权头差异与排错顺序；不含任何凭据值。"
status: "active"
created_at: "2026-11-27T03:38:52.950Z"
updated_at: "2026-11-27T03:38:52.950Z"
content_hash: "c12ed1efc5691bdc2d3c2b53553536bfc50c4291ea4a9483dac44e174415caca"
source_paths:
  - "entry/src/main/ets/network/PassportClient.ets"
  - "entry/src/main/ets/viewmodel/SessionStore.ets"
  - "entry/src/main/ets/common/AppContainer.ets"
session_ids:
  - "mnemon-review-v1-d266b2e5-8124-4395-b180-755dcb3d9674"
memory_body_ids:
  []
---

# AtomGit 认证链路实测契约：短信验证码登录 → Passport JWT → PAT

本文件记录一次对线上 AtomGit 接口的端到端实测，补齐已有文档未覆盖的「换取 PAT」环节。相关文档：9c151a02-9f78-4407-9058-39fa2df4e984（Passport 登录与令牌策略总览）、fbcd9725-e11b-4caf-bb71-be8de4bc322e（模拟器上账密/短信登录与验证码错误分类）。本文不记录任何令牌、PAT、手机号或邮箱等凭据值。

## 一、短信验证码登录

```
POST https://atomgit.com/uc/api/v1/user/oauth/login/mobile
Content-Type: application/x-www-form-urlencoded

mobile=<手机号>&code=<6 位验证码>
```

- 成功返回 200，body 含 `user_status_enum: "SUCCESS"`、`username`、`access_token`（三段式 JWT，实测有效期约 15 小时）、`refresh_token`（有效期更长，约 1 年）。
- 该 `access_token` 是 **Passport JWT**，不是 OpenAPI 令牌；`isPassportToken()` 按「三段 + 首段以 `eyJ` 开头」判定，与实现一致。
- 验证码 400017 / 400018 两条链路（无需验证码 / 验证码错误）均已确认会进入 `needsCaptcha()` 分支。

## 二、Passport JWT 换取 PAT（关键路径）

项目内 `createPersonalAccessToken`（`entry/src/main/ets/network/PassportClient.ets:277`）的实现即为该接口：

```
POST https://atomgit.com/uc/api/v1/user/{username}/impersonation_tokens
Authorization: Bearer <Passport JWT>
Content-Type: application/json

{"username":"<username>","name":"atomgit-harmony-mobile",
 "expires_at":"<yyyy-MM-dd，当前 +30 天>",
 "scopes":[<PAT_SCOPES 中的 24 项>],
 "description":"Created by AtomGit HarmonyOS mobile client"}
```

- 实测 200，返回 `token`、`expires_at`、`active`、`revoked`、`impersonation: true`、`id`。
- **PAT 明文只在创建响应里出现一次**，之后无法再取回；实现里 `parsePersonalAccessToken` 同时兼容 `root.token` 与 `data.token` 两种包装。
- `expires_at` 为纯日期字符串（`yyyy-MM-dd`），不是时间戳；`personalAccessTokenPayload` 用本地时间 +30 天生成。
- `impersonation: true` 表示这是「代持」令牌，创建者侧的令牌列表里可见该记录。

## 三、OpenAPI v5 的鉴权方式差异（易踩坑）

| 方式 | 结果 |
| --- | --- |
| `Authorization: Bearer <PAT>` | 200，`GET /api/v5/user`、`GET /api/v5/user/repos` 正常 |
| `?access_token=<PAT>` | 200，query 方式同样有效 |
| `PRIVATE-TOKEN: <PAT>` | 不适用（不要按 GitLab 习惯假设） |
| `Authorization: Bearer <Passport JWT>` 直连 v5 | 401 `token not found` —— JWT 必须先换 PAT |

其他实测结论：

- PAT 列表接口 `GET /api/v5/users/{username}/personal_access_tokens` 与 `GET /api/v5/user/personal_access_tokens` 均返回 404，v5 未暴露该路由。
- `/uc` 前缀不可省略（省略后 APISIX 直接 403）；换取 PAT 的请求必须带 JSON body，这两点与此前修复的两个 bug 相互印证。

## 四、排错顺序建议

1. 401 `token not found`：先确认用的是 PAT 而非登录拿到的 JWT。
2. 403：检查是否漏掉 `/uc` 前缀。
3. 400010 / 400017 / 400018：凭据错误 / 需要验证码 / 验证码错误，走 `needsCaptcha()` 分支。
4. PAT 过期：用于 v5 的令牌只有 30 天有效期，过期需重新用 Passport JWT 换取（`SessionStore` 在 `isPassportToken(tokens.accessToken)` 时调用 `patProvider.create` 完成这一步，见 `SessionStore.ets:178` 与 `:353`，provider 在 `AppContainer.ets:73` 注入）。

## 五、验证范围与限制

- 本次只对线上接口发请求验证，未跑 hvigor 构建、未上真机（本机缺 DevEco Studio 与 `DEVECO_SDK_HOME`）。
- 实测所得 PAT 带 24 项 scope（含 `all_key`、`all_repository` 等写权限），若出现在共享记录中应及时在 AtomGit 设置页按 id revoke。
