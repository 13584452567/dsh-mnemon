---
id: "feb52510-a7d3-463b-8785-0bbf10fae11b"
title: "LibUsb UsbContext 终结器崩溃调查与修复（macOS 热插拔，2026-11-30）"
description: "LibUsbDotNet 3.0.224 UsbContext 终结器虚调用 Dispose(false) 在构造失败后半构造对象上抛 NRE，逃出终结器线程导致 abort；根因证据、FinalizerSafeUsbContext 修复与验证边界。"
status: "active"
created_at: "2026-11-30T06:56:05.423Z"
updated_at: "2026-11-30T06:56:05.423Z"
content_hash: "86cc3c069aac211ad3352f72e7a5effb4c625d1f72f9e9ac5b594cf569321828"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/LibUsb/LibUsbContextFactory.cs"
  - "UotanStudio.Tests/Usb/LibUsbContextFinalizerTests.cs"
session_ids:
  - "mnemon-review-v1-e33e9d09-f494-43cc-bfe0-b0523846a9bc"
memory_body_ids:
  []
---

# LibUsb UsbContext 终结器崩溃调查与修复（2026-11-30，macOS）

> 范围：UotanStudio 在 macOS 上插两台设备后拔掉一台时闪退（SIGABRT）的根因调查与修复交接。已完成定位、修复、构建与定向测试；**物理拔线复现未在 macOS 真机验证**。
> 相关调查：`b0eeb198-86a8-45fa-8c54-0ddf73d7a390`（Tegra RCM/APX 握手调查，同涉 macOS 上的 libusb/LibUsbDotNet，属不同问题）。

## 1. 直接根因

- LibUsbDotNet 3.0.224 的 `UsbContext` 终结器为 `~UsbContext() { Dispose(false); }`，IL 中是**虚调用**（`callvirt Dispose(bool)`），无任何异常保护。
- 其构造函数第一条语句是 `NativeMethods.Init(...).ThrowOnError()`；一旦这里抛异常，`OpenDevices` 尚未赋值，`GC.SuppressFinalize` 也不会执行。
- GC 随后终结这个半构造对象，`Dispose(false)` 遍历 `OpenDevices` 抛出 `NullReferenceException`；异常逃出终结器线程，CoreCLR 直接 `abort()`（macOS 表现为 SIGABRT）。
- 库中只有一处 `UsbContext` 构造，且无内部再创建（反编译源码 `LibUsbDotNet.decompiled.cs` 已确认）。

## 2. 触发链（为何拔线时才暴露）

- 即使配置的是原生后端（`usbBackend: 1`），`DeviceController.AvailableTopologyBackends` 的静态初始化仍会探测所有拓扑后端，其中包含 libusb，因此启动后进程内本就会创建 libusb 上下文。
- 拔线引发并发枚举与 GC，把潜伏的终结器路径暴露出来。
- macOS 真机上 14:29–14:34 生成 7 份 `.ips` 崩溃日志，故障线程正是 `FinalizerThread::FinalizeAllObjects → abort()`，与用户提供的托管栈一致。
- 原有三道构造前门禁只能覆盖库解析，无法消除检查与使用之间的竞态；每次创建还额外做一次 `libusb_init`/`libusb_exit`，反而增加原生状态扰动。

## 3. 修复

- 新增 `FinalizerSafeUsbContext : UsbContext`：重写 `Dispose(bool)`，`try/catch` 包住 `base.Dispose(...)`，并用嵌套 `try/catch` 记录日志。由于基类终结器是虚调用，即使构造中途失败、派生字段未初始化，异常也不会逃到终结器线程；重写不访问任何派生状态，故对半构造对象同样安全。
- `LibUsbContextFactory.cs`（约 L72）改为创建该子类；保留原生库解析前置检查，删除有竞态的 `libusb_init`/`libusb_exit` 预检。构造失败仍抛同一类型异常，调用方行为不变。
- 新增 `LibUsbContextFinalizerTests.cs`：用未初始化对象直接走终结器路径，验证异常被拦截；测试日志中确实捕获到被拦下的 `NullReferenceException`（`LibUsb context disposal ignored: NullReferenceException: ...`）。
- 注意：`UotanStudio/Services/Devices/DeviceMonitorService.SharedAdb.cs` 在本次任务期间被并行修改，本修复未触碰该文件。

## 4. 验证结果

- `dotnet build UotanStudio.slnx --no-restore --nologo -c Debug`：0 警告、0 错误。
- `dotnet format` whitespace 与 style `--verify-no-changes`：两退出码均 0（曾报两处 FINALNEWLINE，已去除末尾多余换行）。
- 定向测试：新增回归 2/2、Devices 801/801、Protocols 801/801、DI 边界门 4/4 全部通过。

## 5. 未验证边界 / 下一步

- 无法远程在 macOS 真机上执行物理拔线复现。需在该机同步 `LibUsbContextFactory.cs` 与 `LibUsbContextFinalizerTests.cs` 后重新构建，按原步骤插两台设备再拔一台，确认不再闪退。
