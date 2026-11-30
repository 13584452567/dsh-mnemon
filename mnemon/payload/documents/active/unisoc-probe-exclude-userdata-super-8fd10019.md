---
id: "8fd10019-cf3a-4a23-95ff-2292853e5cb6"
title: "unisoc-probe 两段式提速顺序修正与 --exclude userdata 定点补备 super"
description: "承接 f2636fdc：FDL1 CHANGE_BAUD 必须在版本探测与 CONNECT 之后；新增 --exclude 只补备剩余 super、跳过 userdata/NV/已完成分区；测试 30/30，最终备份仍待回读。"
status: "active"
created_at: "2026-11-26T05:00:25.481Z"
updated_at: "2026-11-26T05:00:25.481Z"
content_hash: "97f15812bfb0c5115dde554cd07f8e75a5b4d2712b16c3c8e2c226c21b2e9e25"
source_paths:
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs"
  - "UotanStudio.Tests/Protocols/UnisocProtocolTests.cs"
  - "tools/unisoc-probe/Program.cs"
session_ids:
  - "mnemon-review-v1-e2c9ff22-94b2-467f-a4a6-ad2090e70f95"
memory_body_ids:
  []
---

# unisoc-probe 两段式提速顺序修正与 `--exclude userdata` 定点补备

关联文档（按时间）：`f7ba115c-5954-4efc-9129-28fe5db4fa1f`（单进程 watch --backup / 跨进程 attach 失败）→ `f2636fdc-a194-4a82-9e0e-e1a6bf12843b`（DisableTranscode / 边写边哈希 / 32 位分块读，结尾留下「最终备份待回读」）。本文承接 f2636fdc，记录两段式提速的**顺序修正**与「只补备剩余分区、跳过 userdata」的实现。

## 1. 背景 / 用户意图
- 用户要求：**只回读 userdata 以外、尚未备份的剩余分区**。
- 现场状态：`D:\uotan-backup` 已有 **34/42 分区、479 MB**，均带 SHA-256；未备份的是 `super`（约 4.1 GB）、6 个 NV/fixnv 家族分区（按策略跳过）与 `userdata`（占满剩余空间，明确排除）。因此本轮实际只需新增读取 `super`。

## 2. 两段式提速的正确顺序（关键修正）
- 目标：BootROM 握手保持 115200，FDL1 加载/CONNECT 后切到官方 921600 提速。
- **错误实现**：初版把 `CHANGE_BAUD` 放在 FDL1 版本探测（CHECK_BAUD/version probe）之前。真机结果：FDL1 上传阶段即 `link timed out waiting for a reply`（作业 pwsh-dde9e51d8d8a4da0，COM16 握手 36 ms 成功后 FDL1 上传超时）。
- **正确顺序**（与官方参考一致）：`上传 FDL1（EXEC_DATA）` → `版本探测 CHECK_BAUD` → `CONNECT ACK` → **`CHANGE_BAUD` → 设备/主机切 921600** → 注册 FDL1 version / Stage=Fdl1。
- 实现：`UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs` 的 `UploadFdl1Async` 中，把 `CHANGE_BAUD` 块从 `SetChecksumKind(Sum)` 之后、版本探测之前，移到 `ConnectAsync(...)` 之后、写 `Identity` 之前。仅当 `Transport.CanSetBaudRate` 且目标地址命中官方规则（`0x5500`/`0x65000800`/`0x65008000`，`TransferBaudRate=0` 用默认）或显式 `TransferBaudRate` 在 (0,4e6] 时发送；ACK 后 `Transport.SetBaudRate` 并短暂延时，设备拒绝则 `DiscardBuffered` 继续按原速。
- 测试同步：`UotanStudio.Tests/Protocols/UnisocProtocolTests.cs` 中相应断言改为 CHANGE_BAUD 在 CONNECT 之后；全套 **30/30 通过**。

## 3. `--exclude` 定点补备
- `tools/unisoc-probe/Program.cs` 新增 `ExcludedPartitions(string[] args)`（读 `--exclude`，逗号/空格分隔，大小写不敏感）。
- 把 `excluded` 集合沿调用链贯穿：`RunWatchAsync` → `HandleArrivalAsync` → `BackupWithLeaseAsync`；在备份循环内对命中集合的分区直接 `continue`。
- 观察：manifest 曾被上一轮被 kill 的探针在 `super` 中途重写并为 0 分区（残留一个从未发布的 2135 MB 临时文件，已清理）；因此 `--exclude userdata` 与「已完成分区自动跳过（resume）」共同保证只对 `super` 发起新读取。
- NV 家族按既有策略默认跳过（`IsHugePartition` 排序延后 + 非显式 `--nv` 不读），userdata 由 `--exclude` 显式跳过。

## 4. 构建/验证/边界
- 每次改 DLL 前须先停掉持有 `unisoc-probe.dll`/`UotanStudio.Comm.dll` 的后台 watcher 作业，否则 MSB3026/3027「文件被 .NET Host 锁定」构建失败。先后停掉 `pwsh-6eee…`(PID 36108)、`pwsh-dde9…`(PID 20772) 后重建均 **0 警告 0 错误**。
- 最终探针以 `pwsh-5f5acff30ea04a29` 启动，`--exclude userdata`，等待设备拔插触发 0→1 边沿。末次边沿握手被取消（设备已在位、边沿时序错位），作业按设计未退出，继续等待下一次重插。
- **未验证边界**：修正后的 921600 提速下 `super` 实际回读是否成功、耗时与 SHA-256 结果，在本 checkpoint 内**尚未回读**；这是本线程留下的待办。
- 擦除/写入仍不在自动范围（沿用 f2636fdc 约束）。

## 5. 主要文件
- `UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs`：`UploadFdl1Async` 中 CHANGE_BAUD 块移到 CONNECT 之后。
- `UotanStudio.Tests/Protocols/UnisocProtocolTests.cs`：测试顺序同步，30/30。
- `tools/unisoc-probe/Program.cs`：`ExcludedPartitions`、exclude 贯穿 watcher/backup 调用链、备份循环 skip 检查。
