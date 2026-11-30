---
id: "3c39f000-ba06-4e14-bbca-573edcec1836"
title: "MTK 3 秒握手窗口：COM 口毫秒级轮询方案与设备非 Ports 类的未决卡点"
description: "为捕获 MTK preloader 的约 3 秒握手窗口新增 COM 口 100ms 轮询（MtkComPortProbe）与接线、扫描路径补 VCOM、串口回退子节点解析澄清；以及用户报告 MT65xx 出现在\"通用串行总线设备\"（Class=USB）导致的未决问题：可能无 COM 口需改走热插拔接口路径直开 USB，配套诊断脚本与验证状态。"
status: "active"
created_at: "2026-11-19T23:48:22.008Z"
updated_at: "2026-11-19T23:48:22.008Z"
content_hash: "43df7e9114d3f9d809db3117805af944bd7596a153303b8361e768ab7950fc9e"
source_paths:
  - "UotanStudio/Services/Devices/MtkComPortProbe.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs"
  - "UotanStudio.Comm/Transports/Serial/SerialTransport.cs"
  - "tools/mtk-diagnose.ps1"
session_ids:
  - "mnemon-review-v1-6522e498-0340-4b24-9b90-dcbc7d79bc51"
memory_body_ids:
  []
---

# MTK 3 秒握手窗口：COM 口快速轮询方案与"设备非 Ports 类"卡点

关联文档：`be6c228e-bc59-4cd0-85c3-4ee7d641942f`（串口回退 Windows/macOS 分支）、`10a6335c-bd40-40c9-ab7f-12ea0a3be688`（自动握手探测与暂存租约）、`dfd23d02-e99b-4958-8b22-9b95ef42b50e`（串口分支丢失 USB 身份）。

## 问题

MT65xx preloader 只在插入后约 3 秒内可握手。既有路径都赶不上这个窗口：

- `WinUSBFinder` 全量枚举一次需要 1–2 秒（本机 80+ 设备、38 轮接口 GUID 遍历），一次扫描就吃掉大半个窗口；且 `DIGCF_ALLCLASSES` 只保证节点被扫到，不保证在窗口内完成分类。
- 扫描期自动握手调度依赖去抖动后的全量扫描结果，对短命 preloader 无效（见 `10a6335c`）。

## 已实施（本轮，均通过构建）

1. **新增 `UotanStudio/Services/Devices/MtkComPortProbe.cs`** —— 100 ms 周期轮询 `SerialTransport.GetAvailablePorts()`（即 `SerialPort.GetPortNames()`，毫秒级），发现新 COM 口立即回调。这是唯一能在 3 秒窗口内稳定反应的机制。
2. **接线 `UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs`** —— `StartMtkComPortProbe()` 在服务启动时拉起（幂等、受 `_sync` 与 `_disposed` 保护），`Dispose` 释放；新端口到达走 `HandshakeComPortInBackgroundAsync`，以 115200、`AutomaticMtkHandshakeTimeoutSeconds` 预算调用 `MtkSession.OpenSerialAsync`。非 MTK 端口（本机存在多个蓝牙串口 COM3/4/5/6）只记 Debug "did not answer the boot handshake"，不算失败。
3. **扫描路径补 VCOM** —— 应用启动前已插入的设备不产生 `Added` 事件，只能靠扫描；该路径此前仍走 USB bulk 打开。
4. **`UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs`** —— `TryReadSerialPortName` 只认 `PortsClassGuid`；已有 `ReadChildSerialPortName` 会沿子节点/兄弟节点继续找 Ports 子节点，因此"USB 类功能 + 子节点 COM 口"的厂商 VCOM 形态可以由回退覆盖（某次改动曾把该分支当作已修复，实际行为在改动前即已如此，本轮只澄清注释）。

## 未解决的关键卡点

用户报告：设备插入后出现在**"通用串行总线设备"**条目下、名称 **MT65xx**，而不是 Ports 类的 COM 口。

- 该类别对应 `Class=USB`。若绑定 `WinUSB`，则**不存在 COM 口**，第 1–2 项 COM 轮询与第 4 项串口回退全部抓不到，必须改走"按热插拔事件携带的接口路径（Dbcc_name）直接打开 USB 端点"。
- 若绑定 `usbser`/厂商 VCOM 且有 COM 口，则第 1–2 项应当生效，需要看探针日志确认。
- 现有代码只用热插拔事件的接口路径做缓存失效，未用它直接打开设备——这条最快路径尚未实现。

区分方法是运行 `tools/mtk-diagnose.ps1`（新写入的诊断脚本，需在设备出现的那几秒内执行），一次列出：是否存在 `VID_0E8D` 设备、是否属于 Ports 类、当前是否有 COM 口、驱动服务名（`usbser`/`wch`/`WinUSB`）。**结论尚未获得**，因此上述修复的有效性未在真机上验证。

## 验证状态

- 全量构建 0 警告 0 错误；定向测试通过（到达判定 4/4、缓存 4/4）。
- 真机行为未验证：设备仅在数秒内出现，检查时系统内没有 MTK 设备在位（`VID_0489&PID_E0FA` 的 MediaTek 蓝牙适配器与 `VID_0E8D` 无关，不可作为证据）。
- 下一步不要在诊断结果出来前继续改协议层时序；先确定驱动服务名，再决定走 COM 轮询修复还是 USB 直开路径。
