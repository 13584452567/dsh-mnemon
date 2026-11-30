---
id: "9ea494fd-28bb-486e-9f93-0716ffb91bf2"
title: "UsbDeviceSession 方向门闩 Dispose 掩盖真实传输错误：根因、横查与回归测试（2026-11-26）"
description: "UsbDeviceSession.Dispose 释放 SemaphoreSlim 门闩导致并发 I/O 抛 ObjectDisposedException 掩盖真实设备错误；含四处 Dispose 横查结论、四个回归用例与验证边界。"
status: "active"
created_at: "2026-11-25T22:45:30.246Z"
updated_at: "2026-11-25T22:45:30.246Z"
content_hash: "d1bbc033f30cf1e8f21446773b6e22b94029aa624e04ea772507aba321f9eb55"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Core/UsbDeviceSession.cs"
  - "UotanStudio.Tests/Usb/UsbDeviceSessionDisposalTests.cs"
session_ids:
  - "mnemon-review-v1-bb224d0c-d2cf-4692-a9d0-943179adc2b1"
memory_body_ids:
  []
---

# UsbDeviceSession 方向门闩 Dispose 掩盖真实传输错误（2026-11-26）

## 根因

`UsbDeviceSession.Dispose()` 原先在释放设备句柄后，还调用三个方向门闩的 `Dispose()`：
`_readGate` / `_writeGate` / `_controlGate`（均为 `SemaphoreSlim`）。

- 这三个门闩被约 40 个 I/O 方法并发使用：读/写/控制传输各用一把独立门闩，同向串行、异向可全双工；协议消息循环（例如失败的 ADB 握手之后仍在跑的 reader）会在会话释放之后才结束，与 `Dispose` 并发地 `Wait()`/`Release()`。
- 门闩从不暴露 `SemaphoreSlim.AvailableWaitHandle`，没有非托管资源。释放它们不会回收什么，反而只让并发 `Release()` 抛 `ObjectDisposedException: 'System.Threading.SemaphoreSlim'`。
- 后果：真正的传输错误（日志里的 `accepted 0 of 24 bytes`、设备关闭等）被掩盖成误导性的 `ObjectDisposedException`，进而被上层误报成「重启失败 / 设备错误」——正是 `44373da3-33a5-4818-8a9d-fa21d5bc2e75` 记录的 05C6:90DB 外来帧场景中观察到的现象。

## 修复

移除 `Dispose()` 中三处门闩的 `Dispose()` 调用；幂等标志 `Interlocked.Exchange(ref _disposed, 1)` 与「先取 `_readGate` 再释放设备」的顺序保持不变。补了中英双语 XML 注释说明为何不释放门闩是安全的（无非托管句柄、随会话被 GC 回收）以及为何释放反而有害。

文件：`UotanStudio.Comm/Transports/Usb/Core/UsbDeviceSession.cs`（Dispose 处）。

## 同类问题横查（生产代码共 4 处 `SemaphoreSlim.Dispose()`）

| 位置 | 结论 |
| --- | --- |
| `UsbDeviceSession`（本次修复） | 唯一有缺陷：门闩被约 40 个 I/O 方法并发使用，且门闩生命周期与会话释放重叠。 |
| `FirehoseProtocol` / `StreamingProtocol` | 已有防护：带补偿的 `ReleaseGate` + 有限等待取得门闩后才释放，不会在并发路径裸 `Release()`。 |
| `LibUsbDevice` | 已有防护：`TryEnterChunkGate` / `ExitChunkGate`，归还时捕获 `ObjectDisposedException`。 |
| `AdbStream._writePermit` / `PatchRun._gate` | 有 `_disposed` 标志或 `_writeGate` 串行化保护，无同类竞态。 |

原则：没有暴露 `AvailableWaitHandle` 的 `SemaphoreSlim` 本无需 `Dispose`；当它会被跨 `Dispose` 边界并发归还时，`Dispose` 只会把正常传输失败变成 `ObjectDisposedException`，掩盖真实 I/O 错误。

## 回归测试

新增 `UotanStudio.Tests/Usb/UsbDeviceSessionDisposalTests.cs`，4 个用例：

1. `Read_AfterSessionDisposal_SurfacesDeviceErrorInsteadOfDisposedGate`
2. `Write_AfterSessionDisposal_SurfacesDeviceErrorInsteadOfDisposedGate`
3. `ControlTransfer_AfterSessionDisposal_SurfacesDeviceErrorInsteadOfDisposedGate`
4. `Dispose_WhileReadIsInFlight_ReleasesGateWithoutDisposedException`（读在途时释放会话，门闩仍可用）

测试用 fake `UsbDevice` 抛自定义 `DeviceClosedException` 来代表真实设备异常；断言释放后调用上报的是设备异常而非 disposed 门闩。

- **负向验证（load-bearing）**：临时恢复旧代码后 3 个测试全部失败，异常正是 `ObjectDisposedException: 'System.Threading.SemaphoreSlim'`，随后恢复修复。
- 最初并发用例用阻塞式 `read.Result` 触发 xUnit1031 警告，改为 async `await` 后消除。

## 验证结果（Windows x64，Debug）

- `dotnet build UotanStudio.Comm/UotanStudio.Comm.csproj` 与 `dotnet build UotanStudio.Tests/UotanStudio.Tests.csproj`：0 错误（仅既存无关警告）。
- 定向测试 `--filter-class UotanStudio.Tests.Usb.UsbDeviceSessionDisposalTests`：4/4 通过。
- `dotnet format ... whitespace/style --verify-no-changes --include <两个改动文件>`：通过。
- 进程卫生：多个重叠构建曾残留 MSBuild/dotnet 进程锁住 PDB（CS2012），`dotnet build-server shutdown` 后单次干净重建解决。

## 未验证边界 / 并行改动说明

- 全量 `dotnet build UotanStudio.slnx` 当前失败于 `NewProjectWindow.axaml.cs:662` 的 `CS0103: ProjectCreationErrorText` —— 工作树里其他并行会话的改动造成，本次未触碰这些文件（工作树同时还有 `Ext4Parser.cs`、`ImageViewModel.*`、`UserFacingSummaryException.cs` 等无关改动）。
- 全量格式检查仅剩无关文件 `TempReproTests.cs` 的 FINALNEWLINE/IMPORTS 报错。
- `UotanStudio.Tests.Devices` 命名空间 592 用例中 2 个 `HdcServerTransferTests` 时序敏感用例超时/取消失败；`Protocols` 741 用例全部通过——均与本次改动无关。
- 未做真实设备验证；设备侧 ADB 握手写零字节的根因不在本次代码修复范围。

## 相关文档

- 相关 ADB 外来帧调查与方向门闩背景：`44373da3-33a5-4818-8a9d-fa21d5bc2e75`（本修复纠正了其中记录的旧 `Dispose` 行为）。
