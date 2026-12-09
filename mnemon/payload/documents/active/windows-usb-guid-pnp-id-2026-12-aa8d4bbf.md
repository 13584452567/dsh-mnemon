---
id: "aa8d4bbf-9e6c-40e5-b794-db507456c4a7"
title: "Windows USB 端点重复：类 GUID 多重枚举根因与 pnp 实例 ID 去重修复（2026-12）"
description: "WinUSBFinder 按接口类 GUID 各遍历一遍导致同一 PnP 接口产出两条端点；BuildPhysicalKey 因序列号段不同未能兜底；修复为 BuildInterfaceDedupeKey=pnp:<实例ID>，附 Linux/macOS/拓扑层对照、其它回退枚举器核查、遗留的序列号弱面与未验证边界。"
status: "active"
created_at: "2026-12-01T17:12:52.964Z"
updated_at: "2026-12-01T17:12:52.964Z"
content_hash: "6d6d464a085de00d9a14ef5b7627d05ff04f79fa7ea3179fa74b71d711e21797"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/WinUSBFinder.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/WinUSBFinder.Metadata.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/WindowsUsbTopologyProvider.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/FastBootPortEnumerator.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/EdlSerialPortFallback.cs"
  - "UotanStudio.Comm/Transports/Usb/Abstractions/UsbTopology.cs"
  - "UotanStudio.Comm/Transports/Usb/Abstractions/UsbTopologyNodes.cs"
  - "UotanStudio.Tests/Usb/UsbTopologyBackendCapabilityTests.cs"
session_ids:
  - "mnemon-review-v1-db2f4b7a-9a6b-4c00-b273-8cf56985f0e2"
memory_body_ids:
  []
---

# Windows USB 端点重复：类 GUID 多重枚举导致同一接口产出两次

2026-12 的一次排查与修复记录。现象：Windows 上同一台 Qualcomm EDL/ADB 复合设备在应用里出现两条端点行，上层物理去重没有兜住。

## 1. 根本原因

`WinUSBFinder` 用 `SetupDiGetClassDevs(ALLCLASSES)` 先收集该设备注册的接口类 GUID（`ReadDeviceInterfaceGuids`，见 `WinUSBFinder.Metadata.cs`），再**对每个 GUID 各遍历一遍接口**（`WinUSBFinder.cs` 中 `foreach (var guid in ReadDeviceInterfaceGuids(...))`）。当同一个 PnP 接口同时注册了 ADB 类 GUID 与通用 WinUSB 类 GUID 时，同一条接口会在两次遍历中各被产出一次，形成两条端点。

实测设备（VID_05C6&PID_90DB）的 MI_05 即 ADB Interface；该接口在 PnP 中同时具备 AndroidUsbDeviceClass 与 WinUSB 类注册，正是重复产出的触发条件。

## 2. 为什么上层物理去重失效

`UsbPhysicalIdentity.BuildPhysicalKey` 本可跨 GUID 合并，但键里**包含序列号**。两条端点中一条读到了序列号（`6b24c48f`），另一条没读到，序列号段不同 → 键不同 → 物理去重不生效。这解释了缺陷为何长期存在却未被上层兜住。

## 3. 修复

在枚举源头去重：新增 `BuildInterfaceDedupeKey`，以 `pnp:<实例ID>` 为键，替代原先按接口路径/GUID 区分的判据。实例 ID 由 `TryDeriveInstanceId(path)` 推导：路径形如 `\\?\USB#<硬件ID>#<实例尾部>#{guid}`，切掉前缀与结尾的 `#{guid}` 花括号、把 `#` 换成 `\` 即得 setup API 报告的实例 ID。因此两条只差 GUID 后缀的路径必然推导出同一个键，去重成立（已按源码确认 `TryDeriveInstanceId` 确实裁掉 GUID 后缀）。

## 4. 跨平台对照

| 平台 | 枚举方式 | 同类风险 | 结论 |
| --- | --- | --- | --- |
| Windows | 按每个接口类 GUID 各遍历一次 | 同一接口注册多个类 GUID 时重复产出 | 有此结构，已修复 |
| Linux | 直接遍历 `/dev/bus/usb/BBB/DDD` 设备节点，每节点唯一 | 内核不按类 GUID 重复暴露节点 | 无 |
| macOS | `IOUSBHostDevice` 迭代器一台一条；端口补漏 `AppendUnclaimedPortDevices` 按 `DevicePath` 显式跳过已发布项 | 无 | 无 |
| 拓扑层 | Windows 是唯一 `SupportsDeviceInterfaceGuids = true` 的后端 | `MacIoRegistryTopologyProvider`、`LinuxSysfsTopologyProvider` 均为 `false` | 该模式为 Windows 独有 |

## 5. 顺带核查的其它路径（均无跨类重复）

- `FastBootPortEnumerator`：按 PnP 实例或串口遍历，每设备一条，命中后 `break`。
- `EdlSerialPortFallback` / `MtkSerialPortFallback`：按串口名遍历，分类器为唯一判据，未知 VID/PID 保持未知。
- 宿主 `GroupPhysicalDevices` / `CoalesceSameEndpoint` / `OrderGroupLeader`：分组与组首排序逻辑正确，问题不在宿主侧。

## 6. 仍然存在的弱面（未改，待决策）

上层 `BuildPhysicalKey` 用序列号区分端点，因此"同一接口先后读到 / 没读到序列号"时仍会产生不同键，**任何后端**在序列号探测不稳定时都可能漏过物理去重。候选方案：在 Windows 路径上以去 GUID 后缀的实例 ID 作为锚点（与既有 `NormalizeInterfacePath` 思路一致）。未采纳的原因：会扩大到共享身份层，影响 reopen 与热插拔匹配语义。

## 7. 验证状态

- 全量构建：0 错误 0 警告；`DeviceProtocolMappingTests` 34 通过；`UsbTopologyBackendCapabilityTests` 覆盖各后端 `SupportsDeviceInterfaceGuids` 声明。
- 真实设备在插状态下用 `pnputil`/PnP 列表确认了 MI_00–MI_05 接口与类分布（含 AndroidUsbDeviceClass 的 MI_05 与 Error 状态的 MI_01）。
- **未验证**：真实设备重插后的端到端复核（枚举层需要运行完整应用，临时测试未能取得输出）。

## 参考

- 相关既有文档：`c3a791bf-76d2-4488-ae3e-654a09039298`（MTK 热插拔走 Dbcc_name 最短信号路径，同样涉及 WinUSBFinder 枚举成本与缓存失效）。
