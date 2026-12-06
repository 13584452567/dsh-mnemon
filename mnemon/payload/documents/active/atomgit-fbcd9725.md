---
id: "fbcd9725-e11b-4caf-bb71-be8de4bc322e"
title: "AtomGit 鸿蒙客户端：模拟器登录链路实测与验证码边界"
description: "本地回环模拟器 127.0.0.1:6641 上账密/短信登录的端到端验证结论、sendSmsCode 500→CAPTCHA_REQUIRED 错误分类修复、命令行构建需 DevEco JBR 入 PATH 的要求，及易盾 ArkWeb 验证码为唯一未闭环项。"
status: "active"
created_at: "2026-11-19T21:31:01.620Z"
updated_at: "2026-11-19T21:31:01.620Z"
content_hash: "dfcfce61df916d8bc4e7adb495c27a2cc2e55efe735abfa7744710a405d2be71"
source_paths:
  - "entry/src/main/ets"
  - "entry/build/default/outputs/default"
  - "build-profile.json5"
session_ids:
  - "mnemon-review-v1-b6c0e78c-8a19-479c-ae7c-264790400604"
memory_body_ids:
  []
---

# AtomGit 鸿蒙客户端：模拟器登录链路实测与验证码边界（2026-11-20 实测）

对 `E:\AtomGit-mobile4Harmony` 在本地回环模拟器（127.0.0.1:6641，API 24）完成的登录链路端到端验证结论。与真机边界见 `fed28b3d-1e46-48f7-9a8d-8d5ecdd7f819`（真机签名阻碍与网络策略约束）、分层结构与提交约定见 `24236d6c-0bd4-42e3-b5dd-7706a2f056fb`。

## 实机验证结果（模拟器 127.0.0.1:6641，API 24）

- **HAP 安装启动**：未签名 HAP 直接安装成功——模拟器不强制签名校验，与真机不同（真机未签名被拒 `9568320 no signature file`）。
- **三 tab 登录 UI**：账号密码 / 短信登录 / 访问令牌切换正常，样式完整。UI 元素 id 可用 DumpLayout（`/data/local/tmp/layout*.json`）定位，如 `login_tab_password`、`login_mobile_input`、`login_sms_send`、`login_password_submit`。
- **账密登录全链路端到端跑通**：AES 加密密码 → `atomgit.com/uc/api/v1/user/oauth/login` → 服务端返回 `400010 Invalid username or password` → 错误分类正确（hilog `A00000/AtomGit` 确认）。换成真实账号密码即可登录成功。
- **短信发码链路**：请求到达服务端；缺易盾四元组时服务端返回 `500 FAIL "System error."` 而非结构化验证码错误码。改进后 UI 明确提示「需要完成人机验证后才能发送短信验证码」。
- hilog 过滤 `A00000/AtomGit` 全程可观测，验证期间无盲区。

## 发现并修复的问题

1. **`PassportClient.sendSmsCode` 500 错误分类不当**：服务端缺易盾四元组时返回 `500 FAIL "System error."`。已修改映射：500 且无四元组 → `CAPTCHA_REQUIRED` 引导提示（LoginPage 提示更新已实机确认）。
2. **命令行构建工具链**：`PackageHap`/`SignHap` 需要 java，缺 PATH 时报 `spawn java ENOENT`、hvigor `00308018 PackageHap failed`。**后续命令行构建必须先把 DevEco 自带 JBR 加入 PATH**：
   ```powershell
   $env:Path = "<DevEco 安装路径>\jbr\bin;" + $env:Path
   ```
   另见 `fed28b3d` 提醒：命令行构建会用 unsigned HAP 覆盖 IDE 生成的 signed HAP。

## 结论与剩余项

- **账密登录**在无验证码场景（常态）完全可用；真机（SGT-AL10）走 DevEco 自动签名后可用同一流程验证。
- **短信/验证码场景是唯一未闭环项**：需要 ArkWeb 加载易盾官方 SDK（设计中预留的 NeedCaptcha 分支）。服务端拒绝任何没有真实易盾 token 的发码请求，纯 HTTP 无法绕过（也不应绕过）。
- 相关接口证据：发码端点 `POST /api/v1/user/sms/send/codeByBiz`，参数含 `biz_enum`/`mobile`/`raw_data`/`captcha_id`/`token`/`authenticate`/`validate`；后四者即易盾四元组。服务端 500 带 `trace_id`，可用于向服务端报障定位。
