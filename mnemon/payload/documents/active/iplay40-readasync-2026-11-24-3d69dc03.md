---
id: "3d69dc03-980f-41bf-b9be-cd2ac90cf774"
title: "紫光 iPlay40 端口不稳定：串口优先 + ReadAsync 超时契约根因（2026-11-24）"
description: "承接 unisoc-mtk-check-baud 文档：iPlay40 在 CDC 串口上无应答/掉线的进一步根因（原生接口先开导致重枚举、串口 ReadAsync 超时抛异常违反零字节契约），串口优先与超时返回零修复、稳定退避，以及仍未真机闭环的边界。"
status: "active"
created_at: "2026-11-24T10:29:11.914Z"
updated_at: "2026-11-24T10:29:11.914Z"
content_hash: "17d313ed66b22de61153a77399a123e9b22d87b2164a53fe3f39fe9f1e1ead02"
source_paths:
  - "UotanStudio.Comm/Devices/Services/CommDeviceTransportOpener.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocFrames.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Unisoc/UnisocSerialPortFallback.cs"
  - "tools/unisoc-probe/Program.cs"
  - "reference/flash/unisoc/SPD_Flash_Tool_Source_Code/Include/Global.h"
session_ids:
  - "mnemon-review-v1-36565da4-e25f-49ac-9065-724a6c2e10ab"
memory_body_ids:
  []
---

# 紫光 iPlay40 端口不稳定：串口优先 + ReadAsync 超时契约根因（2026-11-24）

关联文档：`5912e625-6382-462d-a969-d0d3e67c65a6`（紫光握手失败修复：移植 MTK 串口回退 + CHECK_BAUD 官方语义）。本文记录其后用户反馈「端口依旧未能稳定」时的进一步真机日志分析与两处新根因/修复；不替换关联文档，作为其后续章节。

## 1. 触发与真机现象

用户反馈端口仍不稳定。探针日志关键证据：

- 设备路径从上次 `7&36eeb143&0&4` 变为 `9&20f94215&0&1`，COM 口 COM17→COM18→消失，说明每次尝试都在重新枚举。
- 旧顺序：先 4 次打开原生 `FF/00/00`（`backend error 5` / `error 2`），失败后才回退串口；反复的 WinUSB 原生打开惊扰了已被 `usbser` 绑定为 CDC 串口的 gadget，导致其重枚举、COM 口掉线。
- 串口优先生效后（前两次只有串口读超时、无原生接口报错），日志仍显示 `Serial read timed out after 999ms.`，设备在 1000ms 内未应答；第三次回落到原生接口后再次 `no longer connected`。
- 官方源码 `reference/flash/unisoc/SPD_Flash_Tool_Source_Code/Include/Global.h` 确认默认波特率 `DEFAULT_BAUDRATE 115200`，与回退一致。

## 2. 更根本的协议层根因：ReadAsync 超时契约被违反

`IUnisocTransport.ReadAsync` 的契约明确写着「超时返回零字节」（实际收到的字节数；超时后可能为零），这正是官方 `_CheckBaud` 靠「静默→重试」工作的基础。但紫光串口适配器 `UnisocFrames.cs` 中直接把调用转交给 `SerialTransport.ReadAsync`，后者超时抛 `TimeoutException`。该异常让整个会话 `Fault`，官方式静默重试根本没有机会执行——这才是「串口打开成功却握手失败/会话失效」的真正原因，比端口重枚举更根本。

## 3. 本轮改动（均在 UotanStudio.Comm，另有探针）

1. **串口优先（关键）** `Devices/Services/CommDeviceTransportOpener.cs`：紫光端点先用 `UnisocSerialPortFallback.TryResolvePortName(usb.Path)` 解析 PnP 绑定，若存在串口则 `TryOpenConnected` 直接打开 CDC/VCOM 并返回 `OwnedDeviceTransport<SerialTransport>`，**完全跳过原生 WinUSB 打开**；仅 WinUSB 绑定（无串口）才回落到原生路径。原生打开仍保留 4 次重试 + 250ms（处理发现层刚释放句柄的竞争）。
2. **超时契约修复** `Protocols/Unisoc/UnisocFrames.cs`：`UnisocSerialTransport.ReadAsync` 捕获 `TimeoutException` 并返回 0，遵守「零字节表示静默」契约；真正的断连 `IOException` 与取消仍上抛、按设计 Fault 会话。
3. **稳定退避** `tools/unisoc-probe/Program.cs`：打开失败后渐进等待 500→1000→1500…→3000ms（`consecutiveFailures * 500ms`，上限 3000ms），让 PnP 树稳定后再重试；失败计数只在失败分支递增、成功建立租约时重置（曾出现「计数立即被重置」的逻辑 bug，已修复）。

关联文档第 3 节的既有修复仍成立：`UnisocSerialPortFallback.cs`（MTK 式 4 次打开重试 + 150ms + `Handshake.None`，从精确 PnP 节点解析串口）、`UnisocDeviceEngine.cs`（`EntryProbeTimeoutMs` 500→1000ms、CHECK_BAUD 有界重试）。

## 4. 验证结果（实测，来自本轮日志）

| 项 | 结果 |
| --- | --- |
| 全量 `UotanStudio.slnx` 构建 | 通过，0 警告 0 错误 |
| UnisocProtocolTests | 27/27 通过 |
| UnisocFlashTests | 25/25 通过 |
| UnisocDiscoveryTests | 6/6 通过 |
| 探针重建 | 通过（BUILD: 0） |
| 真机阶段识别 / 握手闭环 | **未验证**（探测时 1782:4D00 设备已不在位，仅剩 COM12） |

重建时再次出现陈旧 `UnisocProbe.exe` / `dotnet.exe` 进程锁定程序集，停掉本任务自己的探针进程后干净重建成功。

## 5. 未验证边界与下一步

- 本轮所有结论基于两次真机日志的推断 + 静态/单元测试验证；设备不在位，不能称「端口已稳定」或「握手已闭环」。
- 探针已用全部修复在后台重启，处于「waiting for device」。设备接入下载模式后需观察阶段识别；若仍超时，下一步判据：确认是否需要在 CDC 串口上发送下载模式控制、或改用明确 COM 口直连路径。
- 探测默认只读（no FDL、metadata only）；全量备份（含 NV）与任何写/擦除操作仍需用户确认后执行。
