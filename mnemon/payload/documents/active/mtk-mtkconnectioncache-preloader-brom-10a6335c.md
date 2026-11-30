---
id: "10a6335c-bd40-40c9-ab7f-12ea0a3be688"
title: "MTK 自动握手探测与 MtkConnectionCache 暂存租约设计（preloader/BROM 短握手窗口）"
description: "扫描期自动对 MTK brom/preloader 端点后台握手并暂存租约的设计：MtkConnectionCache 的 park/reclaim/幂等语义、RunMtkAsync 优先消费暂存握手、MtkSession.InitializeAsync 幂等化、只在 Bootloader 阶段暂存的收紧理由与验证数字。"
status: "active"
created_at: "2026-11-19T22:09:07.478Z"
updated_at: "2026-11-19T22:09:07.478Z"
content_hash: "2beecbadc23675e7cb4e9689a2cae4c438a7c4ffaf357a6af36d25fcb3155e55"
source_paths:
  - "UotanStudio/Services/Devices/MtkConnectionCache.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Discovery.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Monitor.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Transactions.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.cs"
  - "UotanStudio/Workflow/Nodes/CardFlash/MtkDeviceOperationNodeViewModel.cs"
  - "UotanStudio/Workflow/Nodes/CardFlash/MtkNodeSupport.cs"
  - "UotanStudio.Tests/Services/MtkConnectionCacheTests.cs"
  - "UotanStudio.Tests/Protocols/MtkBootHandshakeTests.cs"
session_ids:
  - "mnemon-review-v1-a1a38ec6-7a4c-4aec-b007-9de4fc3cb2ee"
memory_body_ids:
  []
---

# MTK 自动握手探测与 MtkConnectionCache 暂存租约设计

关联文档：`dfd23d02-e99b-4958-8b22-9b95ef42b50e`（串口分支丢失 USB 身份）、`2b62d358-9ad2-4295-887d-23cb88308311`（重复握手闭环）、`13d2945f-9a23-4bc7-8aa9-ac82e702b5c8`（端点占用与有界等待）。

## 动机

preloader/BROM 端口在枚举后只有数秒的握手窗口；用户操作到达时再握手常常已错过。本任务把握手前移到设备扫描期：发现 MTK 端点即后台完成握手并暂存租约，操作路径优先消费暂存会话。

## 设计

- **`MtkConnectionCache`**（`UotanStudio/Services/Devices/MtkConnectionCache.cs`，新文件，仿 `EdlConnectionCache`）：key 为 device key；`RunAsync(device, operation, ct)` 复用暂存租约，未命中则现开租约并由操作委托内会话自行握手。握手进行中的端点有并发去重（幂等握手）；超时握手放弃等待、开新租约。失效（Removed/Faulted）或空闲暂存租约在维护路径自动回收（`ReclaimIdleParkedLease`、`ParkedLeaseIdleLimitMilliseconds`）。Dispose 与 `ReleaseUsbOccupancy`/`Dispose` 路径均已接线。
- **自动探测调度**（`DeviceMonitorService.Discovery.cs`/`DeviceMonitorService.Monitor.cs`/`DeviceMonitorService.Mtk.cs`）：扫描发现 MTK 设备即调度后台握手（预算 8 s，`AutomaticMtkHandshakeTimeoutSeconds`），经 `_mtkConnections` 缓存 open 委托复用 `LeaseEndpoint(sessionKind: Mtk)`；设备移除时 `RetainDevices` + `ForgetRemovedMtkHandshakes`。
- **`RunMtkAsync`**（`DeviceMonitorService.Transactions.cs`）：改为 `_mtkConnections.RunAsync`，优先消费暂存握手；调用前 `EnsureMtkLivenessProbe()`。
- **`MtkSession.InitializeOwnedAsync` 幂等化**（`UotanStudio.Comm/Protocols/Mtk/MtkSession.cs`）：Bootloader 状态且已有 `DeviceInfo` 时直接返回已记录身份——对处于命令阶段的目标重跑握手交换会导致失步。
- **并行化**（`MtkDeviceOperationNodeViewModel.cs`/`MtkNodeSupport.cs`）：loader（DA 文件）解析与租约+握手并发执行，窗口期内完成握手。

## 关键收紧（复查发现的真实缺陷）

初版 `RunAsync` 在任何成功操作后都暂存会话。若操作已把会话推进到 `AgentStarted` 等后续阶段，下一次会因 `RequireState(Created)` 失败。收紧为**仅在 Bootloader 阶段暂存**——保留"纯握手暂存"语义，避免依赖端口重枚举的旧行为差异。

## 测试与验证

- 新增 `UotanStudio.Tests/Services/MtkConnectionCacheTests.cs`（3 用例，含"死暂存租约被新握手替换"用例——注意用 `Created`+脚本已连接的会话构造"死会话"其实是活的，须真正做成 Faulted 才触发替换）与 `MtkBootHandshakeTests.cs` 新增 2 个幂等用例。
- 定向：缓存 3/3、握手 10/10、节点 20/20、`UotanStudio.Devices` 命名空间 561 通过/2 环境跳过。
- 全量构建 0 警告 0 错误；`dotnet format` whitespace/style 通过（仅剩仓库既有 `PartitionValueFormatTests.cs` 末行问题，属他人提交 89f6b650）。
- NativeAOT publish 在检查点末尾仍在后台运行（作业 `pwsh-7c36e1334bd44787`），结果未包含在本检查点内，视为未验证边界。

## 注意事项

- 测试编写时易犯的类型错误：`DetectedDevice` 不能直接传给需要 `DeviceEndpoint` 的 API；测试宿主无 `TResult<>` 类型。
- 工作区含无关的 DD 光驱并行改动（`Imapi2Interop.cs` 等），验证 format 时用 `--include` 只修自己的文件。
