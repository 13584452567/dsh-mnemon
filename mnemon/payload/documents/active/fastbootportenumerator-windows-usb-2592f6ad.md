---
id: "2592f6ad-9a43-4d1b-b32c-3c292d8d23c8"
title: "FastBootPortEnumerator 非 Windows 回退：跨平台 USB 清单派生快速端口"
description: "为 Linux/macOS 补充快速到达端口回退：复用 EnumerateDevices + UsbProtocolClassifier + 平台串口节点解析，不新增 P/Invoke；含降级矩阵、协议感知握手接线、验证结果与真机未验证边界。"
status: "active"
created_at: "2026-11-24T11:33:51.382Z"
updated_at: "2026-11-24T11:33:51.382Z"
content_hash: "6ec98f032adbb05f284ea2e038222591c8a9a232e8ca86a6f128e2368a8a61a4"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/FastBootPortEnumerator.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs"
session_ids:
  - "mnemon-review-v1-d543f811-b1f4-4ea4-bec8-4de49f97a2be"
memory_body_ids:
  []
---

# FastBootPortEnumerator 非 Windows 回退：跨平台 USB 清单派生快速端口

关联文档：
- `be6c228e-bc59-4cd0-85c3-4ee7d641942f`（MTK 串口回退：Windows COM 与 macOS IOKit 分支）
- `3c39f000-ba06-4e14-bbca-573edcec1836`（MTK 3 秒握手窗口 COM 口轮询）
- `10a6335c-bd40-40c9-ab7f-12ea0a3be688`（自动握手探测与暂存租约）
- `dfd23d02-e99b-4958-8b22-9b95ef42b50e`（串口分支丢失 USB 身份）

## 1. 问题

此前 `FastBootPortEnumerator.cs` 在非 Windows 平台直接 `return []`，Linux/macOS 上：
- 启动前已插入的 MTK / 紫光 / EDL 设备没有快速到达路径；
- 设备上电窗口内只能依赖较慢的常规清单轮询（见 `10a6335c`、`3c39f000`）。

## 2. 回退设计（核心原则）

**不新增 P/Invoke、不写死厂商**。平台差异只体现在"如何拿到 VID/PID 与端口名"，协议判定的唯一入口始终是 `UsbProtocolClassifier`。

`FastBootPortEnumerator.cs` 现在分两条路径：

### Windows（原路径，保留）

只读 PnP 树，按硬件 ID + `Class=Ports` 枚举，由 `UsbProtocolClassifier` 判定协议。

### Linux / macOS（新增回退）

1. 调用 `CommKit.EnumerateDevices()` —— 各平台 USB 后端本来就上报 VID/PID；
2. 对每台设备调用 `UsbProtocolClassifier.Classify(device)` —— 与 Windows 共用同一分类器；
3. 解析串口节点：
   - macOS：复用 `MacIoRegistryNative.TryFindSerialDeviceNode()`（IORegistry 查 `IOSerialBSDClient`）；
   - Linux：读 `/sys/bus/usb/devices` + `/sys/class/tty`，按 bus/dev 号定位该 USB 设备拥有的 tty 节点（以内核 class tty 的 `device` 链接归属与 `uevent` 的 `DEVNAME` 为准）；
   - 无串口节点时记录 `device.DevicePath`，调用方按精确路径走原生后端；
4. 输出相同的 `FastBootPort(PortName, VID, PID, Protocol)`。

辅助方法 `ClassifyPort(port)` 走同一逻辑，使 COM 口监视器在非 Windows 上也能识别新出现的 `/dev/ttyUSB*` / `/dev/cu.*`。

### 协议感知握手（避免把裸端口误判为单一协议）

`DeviceMonitorService.Arrivals.cs`：
- `LooksLikeComPort()` 补充 `/dev/cu.*`（macOS dial-in 节点），并覆盖 `/dev/tty*`；
- arrival work 对"裸端口/路径"信号按端口携带的协议分派握手，而不是一律走 MTK。Comm 层已有各协议 path 握手入口（如 `HandshakeMtkArrivalPathAsync`、`HandshakeUnisocArrivalPathAsync`）；EDL arrival work 仍经 `ProbeEdlProtocolAsync` 分类 Sahara/Firehose。

## 3. 降级行为

| 场景 | 行为 |
|---|---|
| 平台 USB 清单可用 | 派生快速端口，按真实协议分派握手 |
| 无串口节点（WinUSB 绑定） | 用 `DevicePath` 标识，按精确路径握手 |
| USB 清单抛异常 | 返回空列表，优雅降级到常规发现 |
| Linux sysfs 不可读 | 串口名为空，仍保留 VID/PID 分类结果 |
| macOS IORegistry 不可用 | 同上，按设备路径处理 |
| 未知 VID/PID | 分类器返回 null，不提交、不探测 |

## 4. 验证结果

- 全量 `dotnet build UotanStudio.slnx -c Debug`：0 错误（期间一条 PDB 锁警告来自并行会话，重试后成功）。
- `dotnet format` whitespace / style：均通过。
- 定向测试：`FastBootPortEnumeratorTests` 6/6、`UsbProtocolClassifierPathTests` 6/6、`DeviceArrivalPipelineTests` 6/6。

## 5. 未验证边界

- 宿主为 Windows，非 Windows 回退代码路径无法端到端实测；其依赖的 `CommKit.EnumerateDevices()` 与各平台串口解析均为项目中已验证的既有实现。
- 真机未插入（PnP/USB boot ports=0），快速路径本身未在有设备时验证。
- 会话期间其它并行会话在编辑 `SparseImageConverter.cs`、`FlashViewModel.Unisoc.cs`、`UnisocFlasher.cs` 等；期间出现的临时编译错误与 DLL/PDB 锁定非本次改动所致，未触碰这些文件。

## 6. 主要文件

- `UotanStudio.Comm/Transports/Usb/Backend/Windows/FastBootPortEnumerator.cs`（Windows 路径 + 非 Windows 回退）
- `UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs`（跨平台串口识别 + 协议感知握手）
- 复用：`CommKit.EnumerateDevices()`、`UsbProtocolClassifier`、`EdlSerialPortFallback`、`MacIoRegistryNative`
