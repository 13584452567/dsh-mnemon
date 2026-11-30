---
id: "cefb53bb-d3f3-4969-a968-670d5e806d2b"
title: "紫光展锐识别与读取门控修复：VID 0x1782 厂商错标、状态显示、FDL2 门控"
description: "修复紫光设备被标为 MediaTek、状态列显示协议名，以及 InfoRead/PartitionTableRead 未按 FDL2 门控的问题；含根因、改动位置、测试与人工确认边界。"
status: "active"
created_at: "2026-11-26T10:32:28.755Z"
updated_at: "2026-11-26T10:32:28.755Z"
content_hash: "7a262c0d3a77e69122fc3b649990609804424ad197721f69372c319f6b5e54b7"
source_paths:
  - "UotanStudio/Models/UsbVendorTable.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Discovery.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Unisoc.cs"
  - "UotanStudio/ViewModels/Devices/DeviceInfo.cs"
  - "UotanStudio/ViewModels/Devices/DeviceViewModel.Details.cs"
  - "UotanStudio/ViewModels/Flash/FlashControlGate.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Unisoc.cs"
  - "UotanStudio.Tests/Devices/FlashControlGateUnisocTests.cs"
  - "UotanStudio.Tests/Devices/UnisocDiscoveryTests.cs"
session_ids:
  - "mnemon-review-v1-1597ef43-f5c1-4302-b56e-d7b9a8ba1b2a"
memory_body_ids:
  []
---

# 紫光展锐设备识别与读取门控修复：厂商表 VID 错标、状态显示与 FDL2 门控

关联文档：`5912e625-6382-462d-a969-d0d3e67c65a6`（紫光握手失败修复：MTK 串口回退 + CHECK_BAUD 官方语义）、`f7ba115c-5954-4efc-9129-28fe5db4fa1f`（unisoc-probe 真机 FDL2 验证）、`d1b170b5-641c-4205-a025-d7bee6bfe168`（设备到达流水线改造方案，未实现）。

本轮解决两个用户报告的问题：设备列表把紫光设备显示为 MediaTek 且状态列显示 `unisoc`；烧录页在加载引导器前就允许「读取设备信息 / 读取设备分区表」。

## 1. 问题一：厂商错标与状态列显示协议名

### 根因
- 内置 USB 厂商表把 `0x1782` 标为 `MediaTek`，**这是错的**。`0x1782` 是 Spreadtrum/Unisoc 的 VID；MediaTek 正确 VID 为 `0x0E8D`，表中另有条目。用户设备正是 `VID_1782&PID_4D00`。
- `DetectedDevice.State` 对紫光被硬编码为字符串 `"unisoc"`（协议名），而其他协议写的是连接状态（adapter 里的 `"device"`、`"connected"`、`"offline"` 等）。状态列因此显示协议名而非连接状态。

### 修复
- `UotanStudio/Models/UsbVendorTable.cs`：`0x1782` → `UNISOC`。
- `UotanStudio/Services/Devices/DeviceMonitorService.Discovery.cs`：紫光状态值改为 `"connected"`。
- `UotanStudio/ViewModels/Devices/DeviceInfo.cs`：状态标签分支改为「连接状态 · 加载阶段」（如 `connected · FDL2`）；徽章补 secure 后缀，形如 `Unisoc · FDL2 · Unsecure` / `· Secure`，新增 `IsUnisocSecureBoot` 属性与 `SetUnisocSecureBoot` 填充点。
- `UotanStudio/ViewModels/Devices/DeviceViewModel.Details.cs`：设备详情刷新时用 `QueryUnisocStatusAsync` 返回的 `UnisocDeviceStatus.SecureBoot` 设置 secure 状态。

### 事实来源
- 品牌来自 `VendorName`（现为 UNISOC）；型号仍取 ADB/fastboot 上报的 `Model`。
- secure 判定沿用握手身份：`SPRD3` 视为开放版，其他视为锁定版。

## 2. 问题二：InfoRead / PartitionTableRead 门控漏检 FDL2

### 根因
`UotanStudio/ViewModels/Flash/FlashControlGate.cs` 中 `InfoRead` 与 `PartitionTableRead` 两个门控对 Unisoc **无条件放行**，完全没有检查 `FlashGateContext.IsUnisocFdl2`。该字段一直存在，且 `Readback`/`SharedFlash` 都在使用，只是这两个门控漏了。

### 修复
```csharp
// InfoRead
!(context.Mode == FlashDeviceMode.Unisoc && !context.IsUnisocFdl2)

// PartitionTableRead
(context.Mode == FlashDeviceMode.Unisoc && context.IsUnisocFdl2)
```
结果：BootROM/FDL1 阶段这两个按钮与「发送引导程序」一样置灰，进入 FDL2 才可用。这与设备实际能力一致——BootROM 只应答握手探测，不应答任何存储查询。

## 3. 验证结果（实测）

| 项 | 结果 |
| --- | --- |
| 宿主与测试项目构建 | 0 warning / 0 error |
| Devices 测试命名空间 | 599/599 通过 |
| Protocols 测试命名空间 | 745/745 通过 |
| 新增 `FlashControlGateUnisocTests`（3 例） | 3/3 通过 |
| `dotnet format`（host + tests） | exit=0 |

新增/更新测试：
- `UotanStudio.Tests/Devices/FlashControlGateUnisocTests.cs`（新增）：FDL2 前信息读取与分区表读取关闭、FDL2 后开启；烧录需同时满足 FDL2 与已加载 PAC。
- `UotanStudio.Tests/Devices/UnisocDiscoveryTests.cs`：断言新徽章格式（`Unisoc · FDL2 · Unsecure`）与状态列 `connected · FDL2`。

## 4. 已知边界与遗留

- **界面效果未自动验证**：仓库规范下 XAML/渲染改动无自动化覆盖，设备列表厂商/状态列与烧录页按钮置灰需人工目视确认。
- `IsUnisocSecureBoot` 只在设备详情刷新路径填充；烧录页 `BuildUnisocStatusRows`（`FlashViewModel.Unisoc.cs`）用状态查询自身的 `SecureBoot`，两者独立。该状态行的 secure 项按原逻辑只在 BootRom 阶段显示，进入 FDL2 后会消失；如需所有阶段显示需另行调整。
- 仓库格式规则 `insert_final_newline = false`：新测试文件多一个末尾换行会以 `FINALNEWLINE` 让 `dotnet format` 失败。
