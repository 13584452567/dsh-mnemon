---
id: "65898945-67fb-4ec6-827e-411304686e7a"
title: "展锐快速到达路径：串口打开即预发 0x7E 探测并由引擎消费应答（CheckBaudAlreadySent）"
description: "BootROM CHECK_BAUD 一次性语义驱动的快速到达修复：COM 口打开瞬间发送 0x7E、引擎新增 CheckBaudAlreadySent 选项消费应答避免二次探测；含新增回归测试、29/29 与 741 测试结果、源码路径与真机重插待验证边界。"
status: "active"
created_at: "2026-11-26T00:35:38.134Z"
updated_at: "2026-11-26T00:35:38.134Z"
content_hash: "537d5f876ba726b58e2ac491fe3b7e63586d7ac4c68a04f4d0d942101ca3e3d0"
source_paths:
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocSession.cs"
  - "tools/unisoc-probe/Program.cs"
  - "UotanStudio.Tests/Protocols/UnisocProtocolTests.cs"
session_ids:
  - "mnemon-review-v1-8a76c917-813a-4da0-ac46-f9162d158027"
memory_body_ids:
  []
---

# 展锐快速到达路径：打开串口即预发 `0x7E`，引擎消费应答

关联文档（不修改，仅引用）：
- `fa3e0269-b8f9-43de-be46-4e4e3ce13544`：unisoc-probe 2 秒 U2S 窗口握手调查（残留节点、到达路径 resolver bug、直开 COM 口接缝、edge-trigger watcher）。本文档是那条线程在「直开 COM 口握手仍失败」之后的后续修复。
- `7e020e9e-5014-470a-a6fb-29059665c6a9`：紧凑会话预算适配约 2 秒窗口。
- `5912e625-6382-462d-a969-d0d3e67c65a6`：移植 MTK 串口回退 + CHECK_BAUD 官方语义。

## 1. 问题与根因

直开 COM 口仍无法在设备约 2 秒下载口窗口内完成握手。根因在于 **BootROM 的 CHECK_BAUD 是一次性的**：设备上电进入下载模式后只有在极短窗口内应答一次 `0x7E` 探测，之后即便 USB 节点仍在也「聋」。前几次失败正是因为握手流水线在会话/端点登记/路由校验/会话构建之后才发探测，错过了这次一次性应答；对已在线且已聋的端口再发 `0x7E` 只会得到静默（也是当前 COM16 被记为基线、必须重插才能再触发的原因）。

## 2. 本轮修复设计

1. **快速到达路径提前发探测**：在识别为紫光设备、串口**打开的瞬间立即发送 `0x7E`**，早于任何端点登记 / 路由校验 / 会话构建。两条快速路径（OS 到达路径 `HandshakeUnisocArrivalPathAsync` + 按端口名直连 `HandshakeUnisocSerialPortAsync`）都经此逻辑。
2. **引擎新增 `CheckBaudAlreadySent` 选项**：`UnisocDeviceSession` 打开时若该选项为真，则直接消费这次预发的应答，不再写第二遍探测帧（因为 CHECK_BAUD 一次性，第二遍必然静默超时）。
3. **watcher 状态**：raw capture 路径已移除，edge-trigger（0→1 跳变）保持启用；只对「新出现的」COM 口发探测，已在线端口记入基线（本次为 COM16）不触发。

## 3. 验证结果

- 新增回归测试 `Open_PreSentCheckBaud_ConsumesReplyWithoutSecondProbe`：用真机抓到的 `SPRD3` 原始帧（`7E00810006535052443300570A7E`）经 `FakeTransport.EnqueueRaw` 驱动，断言预发探测后**只写 CONNECT、不写第二个 `0x7E`**。
- `UnisocProtocolTests` **29/29** 通过（含该新增用例）；此前全部协议测试 **741/741** 通过。
- Comm 与探针均 **0 警告 0 错误** 构建。测试宿主另有 2 条既存的 `xUnit1051` 警告，位于 `ContainerStructureAnalyzerTests.cs`，与本改动无关。

## 4. 主要文件

- `UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs`（两条快速路径在串口打开瞬间预发 `0x7E`）
- `UotanStudio.Comm/Protocols/Unisoc/UnisocSession.cs`（`UnisocSessionOptions.CheckBaudAlreadySent` 选项与打开时消费应答逻辑）
- `tools/unisoc-probe/Program.cs`（watcher：raw capture 移除、edge-trigger 保持）
- `UotanStudio.Tests/Protocols/UnisocProtocolTests.cs`（新增 `FakeTransport.EnqueueRaw` 辅助与 `Open_PreSentCheckBaud_ConsumesReplyWithoutSecondProbe` 回归测试）

## 5. 未验证边界

- **真机握手与全分区备份仍未闭环**：最后一次 watcher 已进入 edge-trigger 等待状态，但因 COM16 当前在线被记入基线而锁定，需用户先拔掉设备（等 COM16 消失约 1–2 秒）再按住音量键重插进入下载模式，观察 0→1 跳变瞬间的抓帧与握手结果。
- 尚未在真机验证预发 `0x7E` 能在约 2 秒窗口内成功到 FDL2；到 FDL2 后才继续全分区只读备份（NV/fixnv 类默认跳过）。
- 不主动反复重插折腾设备；按用户节奏接入后读取结果。擦除/写入不在自动范围内，仍需单独授权。
