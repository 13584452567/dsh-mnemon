---
id: "51ae5317-5337-456b-ab3a-86b135731dab"
title: "AtomGit HarmonyOS 客户端：账号密码登录失败排查与修复交接"
description: "账号密码登录只报 400010 的排查证据、人机验证白屏与响应解析两处修复、加密自检机制与待设备验证项。"
status: "active"
created_at: "2026-11-19T23:28:51.760Z"
updated_at: "2026-11-19T23:28:51.760Z"
content_hash: "00ad709de2a8def5c90c873ff2fcdd51eb1d33d9e483f90beed08ed27fadb519"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-0fb686e4-1149-4508-bbeb-593e18bfa16c"
memory_body_ids:
  []
---

# AtomGit HarmonyOS 客户端：账号密码登录失败排查与修复交接

现象：账号密码页面输入任意账号密码，只返回「账号密码不正确」。本文记录 2026-11-20 一轮排查得到的证据、根因、改动与待验证项，供后续接手的人不必重走弯路。工程分层与提交约定见 `24236d6c-0bd4-42e3-b5dd-7706a2f056fb`。

## 关键判定：服务端错误码不能用来判断加密是否正确

用真实接口逐个试了多种 `password` 形态，结果**完全相同**：

| 形态 | 结果 |
| --- | --- |
| 正确加密（参考向量） | 400 `400010 LOGIN_BAD_CREDENTIALS` |
| 明文 | 400 `400010` |
| 空串 | 400 `400010` |
| 乱码 | 400 `400010` |

另外把 `X-Source` 分别设为「空 / 网页主站值 / 其它值」三种取值，同样都是 `400010`。

结论：**只有凭据正确与否会改变返回，密码加密是否合法不会体现在错误码上**。因此「换一种加密写法看报错变不变」这类实验无法区分原因，必须用本机自检确认密文本身正确。

## 参考向量的权威性

网页端提交前会先用 AES-128-CBC 加密密码，padding 为 PKCS7，key/iv 由网页 bundle 中混淆常量 `Yt.parse(...)` 解析得到（均为 16 字节，具体常量见网页 bundle，不在此转录）。

为绕开反混淆的不确定性，做了对照实验：用网页实际使用的 `crypto-js` 与 Node 标准 AES-128-CBC/PKCS7 分别加密同一明文，结果**逐字节一致**，包括 16 字节整块边界（该边界是 CryptoJS 与标准 PKCS7 唯一可能分歧处）：

```
"test123"            -> s0UkynmEcq0G9qwhNT3DRg==   （CryptoJS 与 Node 一致）
"Abc123456"          -> z/YO/nCfOlHp598DHn8BZw==
"AAAAAAAAAAAAAAAA"   -> zaOq6V17KjZ6cPBqWz5kvPUMP6QXhXDWCvgNDIcYkTE=
```

同时核对 HarmonyOS 文档：`cryptoFramework.createCipher("AES128|CBC|PKCS7")` 写法合法，PKCS7 在 AES 下按 16 字节块填充。因此 ArkTS 侧写法本身不是可疑点，被验证的是运行时产物。

## 已修复的两个 bug

### 1. 人机验证弹窗白屏

HTML 里出现了 `window.HarmonyBridge = { startCaptcha ... }`，它会**覆盖** ArkTS 通过 `javaScriptProxy` 注入的同名桥接对象，导致 `onReady` 回调永远不触发，弹窗内容也永远不会启动。

修复方式：HTML 不再覆盖 `HarmonyBridge`，改为暴露 `window.__yidunStart()`；SDK 加载完成后才回调 `onReady`，ArkTS 拿到就绪反馈后再主动调用 `__yidunStart()`；加载失败、超时或 captchaId 缺失时在页面内显示错误文案而不是白屏；弹窗高度由固定 360 改为 `SheetSize.LARGE` 并支持拖拽。

### 2. 登录响应解析

服务端登录载荷位于 `body.data`。曾一度判断为「多读了一层 `data`」，但在逆向 `Hk` / `Gr` 包装时无法从压缩代码里取得确定结论（`Gr` 的实现未定位到，`catch -> {data,error}` 模式检索命中 0 次）。最终采用**容错解析**：`body.data` 与 `body` 两种结构都能正确读出 token，避免把未证实的猜测固化成唯一路径。

## 诊断手段：加密自检

`PasswordCipher` 已重写（约 87 行）并内置自检：登录前用固定明文加密，与本机参考向量 `s0UkynmEcq0G9qwhNT3DRg==` 比对；不一致则**阻断登录**并提示「本机加密自检未通过」，同时通过 hilog 输出实际密文。

设备端关键日志：

```
hdc shell "hilog -x | grep A00000/AtomGit"
```

- `cipher self-check PASS/FAIL actual=...` —— 决定后续方向的分水岭
- `login rejected: status=400 body={...}` —— 服务端原始响应

## 验证状态与下一步

- 构建：`hvigorw assembleHap` 多次 BUILD SUCCESSFUL，产物 `entry/build/default/outputs/default/entry-default-unsigned.hap`（约 0.82 MB）。
- **未在设备上验证**：自检是否 PASS、容错解析是否命中正确分支，都还没拿到真实运行结果。
- 若自检 FAIL：说明本机 `cryptoFramework` 的 `AES128|CBC|PKCS7` 产物与标准不同，改用纯 ArkTS 手写 AES 或另一套 CryptoArchitectureKit 调用方式。
- 若自检 PASS 但登录仍失败：加密不是原因，转向风控/设备指纹字段（如 `X-Device-ID`），或改用 ArkWeb 承载整个登录页。

## 排查方法上的教训

被 minify 消除的符号（如 `Yt`、`Kt`、`Gr`）不要靠「极可能是 CryptoJS 的 X」来推进——字符串表里 `Utf8`、`Pkcs7`、`Latin1` 命中均为 0 次，静态确认本就不可行。可行的是构造可判定的实验（对照实现、运行时自检），或退化为两种结构都兼容的容错实现。
