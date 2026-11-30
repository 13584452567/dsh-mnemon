---
id: "975fd93b-3ece-40f0-92e2-817e48175f5b"
title: "展锐下载口被 MTK 监视器抢占：假成功修复与到达驱动全量备份探针"
description: "根因：MTK COM 口监视器无条件抢占展锐 COM18 导致展锐握手假成功；修复为端口归属过滤与失败上报；新增 --arrival 探针握手进 FDL2 后自动全量备份（含 NV），等待真机重插验证。"
status: "active"
created_at: "2026-11-24T11:11:23.635Z"
updated_at: "2026-11-24T11:11:23.635Z"
content_hash: "4b912d2b94eaafff395bd160ccd1d51fa76d5c97559186b6c04bb49d7b6f40d7"
source_paths:
  - "UotanStudio/Services/Devices/MtkComPortProbe.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkBootPortEnumerator.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs"
  - "tools/unisoc-probe/Program.cs"
session_ids:
  - "mnemon-review-v1-a6dbe955-aab9-4401-8ac1-d995e5399a38"
memory_body_ids:
  []
---

# 展锐下载口被 MTK 监视器抢占：根因、修复与备份探针

关联文档：`3c39f000-ba06-4e14-bbca-573edcec1836`（MTK 3 秒握手窗口 / `MtkComPortProbe` COM 口轮询方案）。本文档聚焦展锐（UNISOC）下载口与 MTK 监视器的端口竞争，是该轮询机制引入后的副作用与修复。

## 根因（来自用户启动日志）

MTK 的 COM 端口监视器**无条件抢占所有新 COM 端口**，包括展锐下载口 COM18：

- `19:02:27` 展锐到达路径触发，但 COM18 已被占用；
- `19:02:29` MTK 握手失败（5 次）后释放端口，日志：`Arrival 'COM18' (Mtk): handshake=no ... boot handshake did not synchronize`；
- 展锐路径报告的 `handshake=ok` 是**假成功**：串口尝试全部失败后回落返回 `null` 却未报错，导致流水线误判成功并跳过后续探测。

## 本轮代码修复

1. **MTK 监视器只接管自己的端口**：新增 `MtkBootPortEnumerator.IsMediaTekBootPort`，`MtkComPortProbe` 仅对 PnP 树确认属于 MTK 启动阶段的 COM 口发起握手；展锐/EDL 等端口原样留给各自路径处理。
   - `UotanStudio/Services/Devices/MtkComPortProbe.cs`
   - `UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkBootPortEnumerator.cs`
2. **消除假成功**：展锐到达路径若串口与 USB 两种形态都未能打开会话，抛 `IOException`，让流水线如实上报失败而非静默跳过。
   - `UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs`
3. **自动全量备份探针**：`tools/unisoc-probe/Program.cs` 新增 `--arrival` 模式，监听项目公开的 `UsbArrivalPathObserved` 事件（与应用同一条快速到达路径）→ 用精确设备路径握手 → 用 PAC 加载器（一级/二级 stage 与确认的 RAM 加载地址）推进到 FDL2 → 自动读取**每个分区（含 NV）**到 `tools/unisoc-probe/probe-out/full-backup/`，无需再次确认。写入/擦除不自动执行。

## 验证状态

- 全量 `dotnet build UotanStudio.slnx`：0 警告 0 错误；`dotnet format` 通过。
- 定向测试：UnisocProtocolTests 28、UnisocDiscoveryTests 6、DeviceArrivalPipelineTests 6，全部通过。
- 探针构建通过（曾因重写误删 `Sanitize` 报 CS0103，已恢复后再构建成功）。
- **真机行为未验证**：设备停在 COM18 下载模式但 5 秒握手窗口已过；用户明确选择“等重新拔插设备后再验证”，且选择“握手成功后自动全量备份”。探针已作为后台作业启动并处于等待到达事件状态，等待用户重新拔插设备后进 FDL2 完成备份。

## 待办 / 边界

- 用户重新拔插设备后，探针须在到达瞬间抓住设备，报告阶段识别结果与各分区字节数；未重插前不得宣称真机验证完成。
- 备份覆盖 NV 分区；任何擦除/写入仍需单独授权，不在自动备份范围内。
- 设备反复重枚举本身有风险，不主动重复折腾设备，按用户决定等其主动重插。
