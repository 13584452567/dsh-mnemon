---
id: "8bb1f411-8304-4e09-ae1f-81996bdc4ae0"
title: "macOS USB personality-less 设备：端口通知层补齐与设计取舍（提交 2a88afe5）"
description: "在既有调查文档基础上，补记将 AppleUSBHostPort 通知纳入事件机制的三层架构、为何类通知不足、端口对象非具体 hint → 全量重扫的设计取舍、无行内注释约定、提交 handoff 与验证。"
status: "active"
created_at: "2026-12-01T04:24:06.715Z"
updated_at: "2026-12-01T04:24:06.715Z"
content_hash: "aba4175d2ea910fee680aaff3609e657e8e4a4b502632168e7c42381a8723a36"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/MacOS/IOKitUsbHotplugMonitor.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/MacOS/UsbHostAPI.cs"
  - "UotanStudio.Comm/Transports/Usb/Core/UsbIncrementalEnumerator.cs"
  - "UotanStudio.Comm/Transports/Usb/Core/UsbCommunicationLayer.cs"
  - "UotanStudio.Comm/Transports/Usb/Core/CompositeUsbDeviceMonitor.cs"
session_ids:
  - "mnemon-review-v1-702197ae-cf9f-4706-b4fd-3482ca651a5e"
memory_body_ids:
  []
---

# macOS USB personality-less 设备：端口通知层补齐与设计取舍

> 本文是 `5a75c7f1-4843-4826-b448-712d4186a77f`（macOS USB 热插拔修复与无 personality 设备调查，真机证据）的后续补充，**不重复**其中的真机 IOKit 实测数据、三类修复清单、验证数字与未验证边界。那篇文档记录时改动尚未提交；本文记录端口通知层的补齐与最终提交 handoff。

## 1. 核心结论：类通知无法覆盖真正无 personality 设备

- `IOUSBHostDevice` / `IOUSBDevice` 的 matched/terminated 通知由 driver matching（personality 匹配）驱动，设备没有 personality 就不会产生 matched/terminated，类匹配也看不到它。
- 真正无 personality 的设备（枚举未完成、未选配置、无匹配 driver 的 bootrom）只存在于 `AppleUSBHostPort` 的子树里。要把它们纳入事件机制，必须把事件源扩展到端口层，并把端口事件转换为一次端口遍历重扫；同时保留低频轮询作为保底事件源。
- 本机（macOS 27.3 / arm64）的 ADB 与 EDL 设备本身**有** personality（类匹配可见且会发 TERMINATE），因此无法在本机复现“类匹配完全看不到”的场景；端口通知 + 端口遍历这条路径**未在真机验证**。详见 `5a75c7f1`。

## 2. 三层事件源（统一汇聚到同一回调）

1. **设备类通知（快路径）**：`IOKitUsbHotplugMonitor.cs` 注册 `IOUSBHostDevice` / `IOUSBDevice` 的 matched/terminated；单个类注册失败不再使整个监视器失效。
2. **端口类通知（本次新增，覆盖无 personality 设备）**：注册列表加入 `IOKitUsbAPI.AppleUsbHostPortClassName`（值 `"AppleUSBHostPort"`，常量已存在）的 matched/terminated。端口对象无法点名具体设备，因此用独立回调 `OnPortChanged` 只入队一个**非具体 hint**（不构造精确设备 hint），让 `UsbIncrementalEnumerator.Apply` 的 macOS 分支走已有的“强制全量重扫”路径；回调返回前排空并释放 IOKit iterator。全量重扫时 `UsbHostAPI.GetPortAttachedDeviceServices` 的递归端口遍历把无 personality 设备补进清单。
3. **低频轮询（保底）**：`UsbCommunicationLayer.cs` 的 `CompositeUsbDeviceMonitor` 让 IOKit 事件与 `UsbDeviceMonitor` 轮询并存；轮询按设备集合 diff 生成 `UsbDeviceChange`。真机已验证设备离开总线后约 2 秒产生 REMOVED（见 `5a75c7f1`）。

所有事件源汇聚到同一个 `onChanged(IReadOnlyList<UsbDeviceChange>)` 回调，下游 `DeviceController → DeviceMonitorService → UI` 无需感知事件来源。

## 3. 设计取舍

- 端口对象是常驻的，不会随设备插拔 matched/terminated，所以端口类通知**只作为“总线可能变化”的触发器**，不是设备级事件；真正的设备判定交给已有的端口遍历。
- 未采用对每个 port service 注册 `IOServiceAddInterestNotification`（`kIOGeneralInterest`）监听子节点属性变化：侵入性大（给常驻对象逐个订阅），且无 personality 设备是否发布足够属性变化尚需真机确认，当前代码结构下不划算。

## 4. 仓库约定与提交前插曲

- 近期提交 `45390dedd`（`chore: remove inline code comments`）确立当前风格：C# 生产源码去掉解释性行内 `//` 注释，只保留 XML 文档注释（`///`）。提交前据此清理了本次 macOS 改动中的行内注释。
- 清理时初次过滤误伤：`//`-前缀过滤删除了过多行；从 git 恢复五个文件后只重新应用预期改动，未影响其他并行改动。验证确认新增 `//` 全为 `///`，无行内代码注释。

## 5. 提交 handoff（已验证的仓库事实）

- Commit：`2a88afe5ea140199dedf582dc9e2d6c490322c55`（当前 HEAD）
- Message：`fix(comm): track macOS USB devices without personalities`
- `Signed-off-by: Zi_Cai <zicai@openatom.club>`
- 仅 5 个文件：`IOKitUsbFinder.cs`、`IOKitUsbHotplugMonitor.cs`、`UsbCommunicationLayer.cs`、`UsbIncrementalEnumerator.cs`、新增 `CompositeUsbDeviceMonitor.cs`。
- 未混入工作树中的并行改动（刷新缓存废弃、Firmware、Mirroring、Net、Harmony 等）。
- Git 提示新文件 LF→CRLF 归一化，属 Windows 仓库常规提醒，不影响提交内容。

## 6. 验证状态

- 宿主与测试项目 Debug 构建：0 警告 / 0 错误。
- `UsbEnumerationSnapshotTests`：5/5 通过。
- `dotnet format` whitespace / style：通过（WS=0 STYLE=0）。
- 未做：NativeAOT publish；端口通知路径在真正无 personality 设备上的真机端到端验证（本机无此形态设备）。

## 7. 相关文档

- 前序调查与真机证据：`5a75c7f1-4843-4826-b448-712d4186a77f`（本文不重复其内容）。
- macOS 独占接管（不同子系统）：`98ce695e-40b9-446b-9fbc-691b0a8a0db6`。
