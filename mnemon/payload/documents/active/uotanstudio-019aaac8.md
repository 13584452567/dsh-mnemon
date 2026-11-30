---
id: "019aaac8-1475-42a8-b3e8-8483abfaa626"
title: "顶栏设备标识改为仅型号与危险操作确认标识（UotanStudio）"
description: "DeviceInfo.DisplayIdentity 新优先级（型号 → 序列号 → 地址/缩短实例名）、新增 ConfirmationIdentity 供 Sunxi/SpacemiT 危险操作确认框保留序列号，以及本轮测试/构建/format/NativeAOT 验证结果与未验证边界。"
status: "active"
created_at: "2026-11-09T13:29:38.084Z"
updated_at: "2026-11-09T13:29:38.084Z"
content_hash: "86107225913cb1d6cb826c818734f46b51184f683bbee07ac0b43af460c036c1"
source_paths:
  - "UotanStudio/ViewModels/Devices/DeviceInfo.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.SpacemiT.cs"
  - "UotanStudio.Tests/Devices/DeviceLinkDisplayTests.cs"
session_ids:
  - "mnemon-run-v1-18772121-a69e-468d-8669-ad81cec8b7eb"
memory_body_ids:
  []
---

# 顶栏设备标识改为「仅型号」与危险操作确认标识（UotanStudio）

本轮把顶部选择框/设备管理器的设备标识从「序列号 - 型号」改为只显示型号，并新增一个仍带序列号的确认框标识，避免同型号多台设备在危险操作确认时无法区分。显示名组装与槽位通知链路见既有文档 `ef58c9e1-8522-4442-a366-c48602055d04`；本文只记录本轮对 `DisplayIdentity` 优先级与确认标识的改动，其中第 2 节的优先级表**取代**该文档第 3 节的旧优先级表。

## 1. 症状

普通端点（USB/adb 硬件序列号）的标识为 `{序列号} - {型号}`，例如 `23E0223830013261 - ALN-AL80 (HarmonyOS Slot A)`，在顶栏与选择器里过宽且序列号占掉了型号的视觉位置。

## 2. 新优先级（`DeviceInfo.DisplayIdentity`）

| 顺序 | 来源 | 说明 |
| --- | --- | --- |
| 1 | 目标上报的型号 | 所有协议的首选标识 |
| 2 | 硬件序列号 | **仅型号未知时**回退，保证设备仍可辨认 |
| 3 | 网络可拨号地址 / 缩短实例名 | 型号与序列号都不可用时 |

`DisplayIdentity` 是所有协议共用的单点属性，因此 adb、fastboot、rkdl、进迭时空（SpacemiT）、EDL、MTK、Sunxi 的顶栏、选择器下拉与设备管理器详情头会同时变短。

型号来源保持不变：ADB 取 `ro.product.model`，HDC 取 `const.product.model`，fastboot 取 `product`，Rockchip 取 `READ_CHIP_INFO` 的 SoC 名。

## 3. 序列号没有丢失（职责拆分）

- 设备管理器详情卡「序列号」行 `SerialDisplay`
- 列表副标题 `ListSubtitle`（序列号 · 状态）
- 危险操作确认框：新增 `DeviceInfo.ConfirmationIdentity`（`显示名 · 序列号`），把 Sunxi 三处（`FlashViewModel.Sunxi.cs:236`、`:334`、`:607`）与 SpacemiT 一处（`FlashViewModel.SpacemiT.cs:133`）的绑定从 `DisplayName` 换成它

结论：展示用标识可以按视觉需要裁短，但破坏性操作的确认文案必须保留能区分同型号设备的序列号；两者是不同契约，不要为了统一而合并。

## 4. 验证

| 项目 | 结果 |
| --- | --- |
| `DeviceLinkDisplayTests` 新增用例（`DeviceLinkDisplayTests.cs:264`） | `SM_G9730 (Android)` 不含序列号；`ALN-AL80 (HarmonyOS Slot A)`；无型号时保留序列号；`ConfirmationIdentity` 仍带序列号；45/45 |
| `UotanStudio.Tests.Devices` 命名空间 | 511 用例通过 |
| 全量 `dotnet test --solution` | 9116 总计 / 0 失败 / 44 跳过（跳过全为环境门控）；首轮出现 1 个 adb-sync 拉取偶发失败（`sync pull failed ... gone!`），重跑即过 |
| 全量 slnx Debug 构建 | 0 警告 0 错误 |
| `dotnet format` whitespace + style verify | 均 0 |
| NativeAOT win-x64 发布 | 成功，exe 176,523,776 B；38 条警告全部来自第三方程序集与 SDK（含 `Makaretu.Dns.LinuxHelper.ReuseAddresss` 因缺 `Tmds.LibC` 而 will always throw 的平台分支），本仓库程序集 0 条 |

## 5. 未验证边界

真实设备上的顶栏观感未实测（当时无连接中的 HarmonyOS/adb 设备），界面效果只由单元测试与绑定路径确认；顶栏条目变短带来的宽度变化需要人工看一眼。工作树中 `FlashControlGate`、`FlashView.axaml`、`VERIFICATION.md` 属于并行会话改动，本轮未触碰。
