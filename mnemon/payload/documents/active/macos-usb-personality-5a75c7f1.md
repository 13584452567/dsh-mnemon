---
id: "5a75c7f1-4843-4826-b448-712d4186a77f"
title: "macOS USB 热插拔修复与「无 personality」设备调查（真机证据）"
description: "回答无 personality USB 设备能否解决：真机 IOKit 实测、四文件热插拔修复、构建/测试结果与未验证边界。"
status: "active"
created_at: "2026-12-01T04:12:29.426Z"
updated_at: "2026-12-01T04:12:29.426Z"
content_hash: "c1ddc2e93000f45c5c3154a3e333e2365049d3eb3564aca0ac5ca0cfb47aacd5"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Core/UsbCommunicationLayer.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/MacOS/IOKitUsbHotplugMonitor.cs"
  - "UotanStudio.Comm/Transports/Usb/Core/UsbIncrementalEnumerator.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/MacOS/IOKitUsbFinder.cs"
session_ids:
  - "mnemon-review-v1-c61e753a-957a-4a47-ae45-32fea18379f1"
memory_body_ids:
  []
---

# macOS USB 热插拔修复与「无 personality」设备调查（真机证据）

> 范围：用户问「无 personality 设备能否解决」。本文件保存真机 IOKit 实测结论、重新补回的 macOS 热插拔修复、验证结果与未验证边界。工作区为 E:\UotanStudio，改动**未提交**，且工作树含多个并行改动，只触碰本任务相关文件。

## 1. 真机实测结论：本机未复现「真正无 personality」

用 Swift/IOKit 对 macOS 27.3 / arm64 上的设备实测：

- 一加 13 ADB 形态 `0x22D9:0x2769`：在 `IOUSBHostDevice`、`IOUSBDevice`、`AppleUSBHostPort` 端口遍历、全局 `IOUSBInterface` 表中**全部可见**；接口 `FF/42/01`，按仓库规则分类为 `adb`。
- EDL 后的 `QUSB_BULK` 设备实测 PID 为 `0x900E`（不是早先说的 `0x9008`；两者均在 EDL 表中）：同样出现在上述四种 IOKit 视图中，接口 `FF/FF/10`，按 VID/PID 短路分类为 `edl`。
- 退出 EDL 后设备恢复为「一加 13」正常 ADB 形态，现场已还原；临时调试转储 / 探针文件已清理。

因此「这台设备在当前 macOS 上因无 personality 而完全看不见」**未被证实**。此前把类匹配失败当成已验证根因的说法不准确，已明确纠正。

## 2. 会话间隔导致补丁丢失并补回

会话间隔约 10 小时后核对工作树发现：只剩「刷新缓存废弃」相关改动和一个**空的** `CompositeUsbDeviceMonitor.cs`；`UsbCommunicationLayer` 回到只用 IOKit monitor，`UsbIncrementalEnumerator` / `IOKitUsbFinder` 回到原样。即当时补丁并不生效。已按真机结论把三处 + 一处防御性增强补回（保留其它并行改动不动）：

1. `UotanStudio.Comm/Transports/Usb/Core/UsbCommunicationLayer.cs`（约 L240）：macOS 下 `IOKitUsbHotplugMonitor` + 低频轮询 `UsbDeviceMonitor` 并存，用 `new CompositeUsbDeviceMonitor(eventMonitor, polling)` 组合；IOKit 创建失败仍回退轮询。
2. `UotanStudio.Comm/Transports/Usb/Backend/MacOS/IOKitUsbHotplugMonitor.cs`（约 L110）：注册 `IOUSBHostDevice` / `IOUSBDevice` 的 Matched/Terminated 通知时，单个类失败不再让整个监视器失效（累计 registered 计数，0 个成功才报错）。
3. `UotanStudio.Comm/Transports/Usb/Core/UsbIncrementalEnumerator.cs`（约 L59）：`OperatingSystem.IsMacOS()` 时事件到达强制全量重扫，避免 hint 对不上缓存时保留旧条目。
4. `UotanStudio.Comm/Transports/Usb/Backend/MacOS/IOKitUsbFinder.cs`（约 L338、L587）：全局接口表缺失时通过 `ReadOwnInterfaceChildren` 从设备自身接口子节点补读 class/subclass/protocol，避免设备因拿不到三元组而无法分类。

## 3. 机制上能否覆盖「无 personality 设备」

- **出现**：原代码已有的 `AppleUSBHostPort` 端口遍历负责让设备进入枚举结果；接口子项补读在全局接口表缺失时仍拿到三元组。
- **消失**：轮询兜底不依赖 IOKit 类事件，直接按设备集合 diff；真机已证明设备离总线后约 2 秒内产生 `REMOVED`（人为清空 IOKit 通知队列，只让轮询路径看到离开，仍被检出）。
- **事件失效**：类事件不产生时轮询仍能捕获；事件产生但 hint 不够具体时强制全量重扫纠正缓存。
- 结论：代码路径组合可覆盖「无 personality 设备不出现 / 拔掉不消失」，但真正「类匹配完全看不到」的场景本轮真机未复现，相关分支属基于代码与 IOKit 语义的推理，**未在真机验证**。

## 4. 验证状态（实测数字）

- 宿主与测试项目 Debug 构建（`dotnet build ... -c Debug`）：0 警告 / 0 错误。
- 定向测试：`DevicePropertyCacheTests` 2/2、`UsbEnumerationSnapshotTests` 5/5（共 7 项通过，0 失败）。
- 本次改动文件 `dotnet format` whitespace / style：通过。
- 设备已恢复为正常 ADB 形态；无临时探针 / 转储文件残留。
- 未做：NativeAOT publish、无 personality 设备的真机端到端验证（本机无此形态设备）。

## 5. 相关文档

- macOS 独占接管（不同子系统，不重复）：`98ce695e-40b9-446b-9fbc-691b0a8a0db6`。
