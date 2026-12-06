---
id: "332fc0e6-8cc6-49bb-80f2-f95d02e85d17"
title: "API 24 模拟器闭环：maxRedirects=0 与 2300047 的实测证据"
description: "在 HarmonyOS 6.1.1(API 24) 本机模拟器上验证：可安装未签名 HAP、10.0.2.2 访问宿主机、锁屏阻塞与唤醒、SDK 抛出 2300047 而非发出跳转请求、explicit authenticated 标志接线与 ArkTS 探针约束。"
status: "active"
created_at: "2026-11-19T04:04:28.680Z"
updated_at: "2026-11-19T04:04:28.680Z"
content_hash: "7f086ff4dc6692e8c5cd9f2dc49c41cf20a18b67e152d8a442d4b7f51e7e4959"
source_paths:
  - "entry/src/main/ets/network/HttpClient.ets"
  - "entry/src/main/ets/network/NetworkPolicy.ets"
  - "entry/src/main/ets/network/RequestSpec.ets"
  - "entry/src/test/Regression.test.ets"
session_ids:
  - "mnemon-review-v1-c9cf4336-0a90-4c0b-8c99-23eb77f58876"
memory_body_ids:
  []
---

# API 24 模拟器闭环：`maxRedirects = 0` 与 `2300047` 的实测证据

承接 `fed28b3d-1e46-48f7-9a8d-8d5ecdd7f819`（真机验证边界与签名阻碍）。该文档中"API 24 行为无法证明""探针需用户手动安装"两项未闭合点，已在本地 API 24 模拟器上闭合。仓库 `E:\AtomGit-mobile4Harmony`。

## 模拟器解锁了两个阻塞

- 实例「Mate 90 Pro」，HarmonyOS 6.1.1(24)，`127.0.0.1:5555`，配置位于 `C:\Users\28319\AppData\Local\Huawei\Emulator6.1`（`Emulator26.0` 是另一套，勿混用）。
- **模拟器可直接安装未签名 HAP**：`hdc install entry-default-unsigned.hap` 返回 `install bundle successfully`，绕开了 p12 口令导致的签名阻塞，命令行即可完成"改代码→构建→安装→抓日志"闭环。
- 模拟器内访问宿主机固定走 `10.0.2.2`（`ping 10.0.2.2` 通），因此临时探针的服务地址不能写 PC 的 `192.168.31.76`。
- 启动应用前会报 `10106102 The device screen is locked`；先 `hdc shell power-shell wakeup`（必要时再发 keyevent 2017），之后 `aa start` 才成功。

## SDK 层行为（API 24 实测）

本地 302 服务（`:18080`，`/redirect` → `/final`）配合应用内 `RedirectProbe.ets`，hilog 结果：

```
PROBE maxRedirects=0        ERR code=2300047 msg=The number of redirections reaches the maximum allowed
PROBE default-maxRedirects  OK  status=200 body=final-ok
PROBE no-redirect-200       OK  status=200 body=final-ok
```

服务端日志显示 `maxRedirects=0` 那次只有 `GET /redirect`，**没有后续 `GET /final`**：SDK 在拿到 `Location` 之前就抛出 `2300047`。这是"手动在应用层跟随鉴权跳转不可行"的硬证据，也推翻了早先"可以手动处理同源重定向"的方案。

## 守卫接线行为（同一台 API 24）

```
WIRING authenticated=true        maxRedirects=0
WIRING anonymous                 maxRedirects=-1   （未设置该字段）
WIRING lowercase-header          maxRedirects=0    （`authorization` 小写无法绕过）
MAPPING isRedirectBlockedError=true
MAPPING other=false  apiErr=false
ENDTOEND kind=Unauthorized errorCode=0 message=401 Unauthorized,...
```

即 `maxRedirects = 0` 由 `RequestSpec` 派生的显式 `authenticated` 标志驱动，而非探测 `Authorization` 头；`2300047` 映射为 `UnsafeRequest`。

## 仍存在的限制

AtomGit 真实接口（`/api/v5/user`、`/api/v5/user/repos`、`/api/v8/user`、`/api/v5/repos/<owner>/<repo>`）直接返回 `401`/`404`，从不发出 `Location`，所以"真实鉴权 3xx"无法自然复现，跳转路径只能用本地 302 触发；且 `isTrustedUrl` 只认 `api.atomgit.com`+`https`，本地端点进不了鉴权分支。PR 描述中已如实标注该限制。

## 探针卫生

`RedirectProbe.ets`、`EntryAbility.onCreate` 的调用点、本地 302 服务与日志文件在验证后全部移除，`git status` 干净，探针不进入提交。ArkTS 限制：`BusinessError` 是接口不能 `new`，且禁止 `any`/`unknown`，探针里需用显式类型的对象字面量构造。
