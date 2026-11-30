---
id: "5912e625-6382-462d-a969-d0d3e67c65a6"
title: "紫光（Unisoc）握手失败修复：移植 MTK 串口回退 + CHECK_BAUD 官方语义"
description: "针对 iPlay40 紫光设备握手失败，将 MTK 端点串口回退逻辑移植到紫光，并按官方语义修正 CHECK_BAUD 超时与重试；含根因、改动清单、验证结果与真机未闭环边界。"
status: "active"
created_at: "2026-11-24T10:21:40.197Z"
updated_at: "2026-11-24T10:21:40.197Z"
content_hash: "b173acd3abe9e601a6ced4ff4119828c20b50b036b5a44ff42fab307e1abc695"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Unisoc/UnisocSerial_portFallback.cs"
session_ids:
  - "mnemon-review-v1-16b4cace-432d-4b0b-ad80-a7126fc8edb8"
memory_body_ids:
  []
---

# 紫光握手失败修复：移植 MTK 串口回退 + CHECK_BAUD 官方语义

关联文档：`be6c228e-bc59-4cd0-85c3-4ee7d641942f`（MTK 串口回退：Windows COM 与 macOS IOKit 分支）。本轮把该文档中 MTK 的端点打开回退思路移植到紫光协议。

## 1. 触发与现象

用户报告「设备未能完成握手，修复代码重新启动探针」。目标设备 iPlay40（T1020S），日志中 COM17 出现写超时（约 499 ms）与读超时（约 499 ms）。修复期间设备重新枚举（COM17 → COM12），到本轮结束时现场已不在位（检测不到 VID/PID 1782:4D00），因此**无法当场做真机复验**。用户明确决定：参照 MTK 的端点打开回退路径，把其逻辑移植到紫光协议。

## 2. 官方语义确认（本轮依据）

- 官方 `_CheckBaud`：默认重试 **3 次**，超时默认 **1000 ms**，BootROM 任何失败都重试、不 Fault。
- 旧实现只发一次 0x7E、超时仅 500 ms，且静默后不再重发——这是握手失败的主因，也直接对应日志里的 499 ms 读/写超时。
- MTK 回退路径的差异点：`MtkSerialPortFallback.TryOpenConnected` 用 **4 次有界重试 + 150 ms 间隔**，`Handshake.None` 打开，且跳过 WinUSB/USB 清单直接在串口上握手；紫光原先复用的 EDL `EdlSerialPortFallback` 只有单次打开。两边端口打开参数（115200 / 8N1 / 无流控）本身一致。

## 3. 改动清单（均在 UotanStudio.Comm）

1. **新增** `Transports/Usb/Backend/Unisoc/UnisocSerialPortFallback.cs`：镜像 MTK 回退——从端点精确 PnP 节点解析串口（不猜 COM 号），`Handshake.None` 打开，**4 次有界重试 + 150 ms 间隔**，避免刚释放的句柄导致误判。
2. **改** `Devices/Services/CommDeviceTransportOpener.cs`：紫光端点不再复用 EDL 的单次打开，改用上面的 MTK 式紫光回退（新增 using 并切换回退分支）。
3. **改** `Protocols/Unisoc/UnisocDeviceEngine.cs`：
   - `EntryProbeTimeoutMs` 由 500 → **1000 ms**（官方 BMTimeout 默认）；
   - 首次 CHECK_BAUD 加入有界重试循环：每次重新发送裸头，按 `CheckBaudRetries` 尝试，CRC 与 SUM 两种校验都重解析，使设备重枚举后第二/三次才应答也能识别阶段。

## 4. 过程问题（已解决）

重建探针时陈旧 `UnisocProbe.exe` 进程（PID 8288、15148 等）锁定 `UotanStudio.Comm.dll`，导致 MSB3026/MSB3027/MSB3021 复制失败。停掉相关后台任务并仅结束本任务自己的探针进程后，干净重建成功（BUILD: 0，0 警告 0 错误）。

## 5. 验证结果（实测）

| 项 | 结果 |
| --- | --- |
| 全量 `UotanStudio.slnx` 构建 | 通过，0 警告 0 错误 |
| UnisocProtocolTests | 27/27 通过 |
| UnisocFlashTests | 25/25 通过 |
| UnisocDiscoveryTests | 6/6 通过 |
| 探针重建 | 通过（BUILD: 0） |
| 真机阶段识别 / 握手 | **未验证**（设备重新枚举后不在位） |

重试循环兼容既有 FakeTransport 测试：CRC 应答首次即成功；SUM 应答在第一次 CRC 校验失败后从缓冲字节解析，测试均通过。

## 6. 未验证边界与下一步

- 探针已用修复后代码在后台重启，处于「waiting for device」状态；设备接入下载模式后需先观察是否完成阶段识别。
- 本轮探测为只读（no FDL、metadata only）；全量备份（含 NV）与任何写操作仍需用户确认后才执行。
- 真机握手是否因此闭环尚未验证。若失败，需结合设备重新枚举时序继续排查。
