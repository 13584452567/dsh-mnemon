---
id: "58ae70b2-0aab-47e0-8bc5-234c29bd07bf"
title: "Fastboot 刷写占用重试与 sparse 分片流式上传修复（日志根因分析 2026-11-24）"
description: "两份日志根因：启动详情读取持有 USB 租约导致秒级 Endpoint busy；/tmp tmpfs 配额被一次性切出的 super 分片撑爆。修复为 AcquireWithBusyRetry + ResparseImageStreaming 逐片写/传/删 + 精确字节规划；AVB boot 禁重打包属预期。含改动文件、验证数字与未验证边界。"
status: "active"
created_at: "2026-11-24T11:34:39.581Z"
updated_at: "2026-11-24T11:34:39.581Z"
content_hash: "d34b2fdb0cd278c29d4c768f6ac25454e2dec431581dc85993ed802c82dde171"
source_paths:
  - "UotanStudio/Services/Devices/DeviceMonitorService.ControlledSessions.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Transactions.cs"
  - "UotanStudio.Firmware/BlockImage/Sparse/SparseImageConverter.cs"
  - "UotanStudio/Services/Flash/FlashService.cs"
  - "UotanStudio.Tests/Firmware/SparseRoundTripTests.cs"
  - "UotanStudio.Firmware/BlockImage/Sparse/IO/ChunkHelper.cs"
  - "UotanStudio.Firmware/BlockImage/Sparse/SparseFormat.cs"
session_ids:
  - "mnemon-review-v1-d6442cde-b8fc-4c03-98a0-2ad2934c8b01"
memory_body_ids:
  []
---

# Fastboot 刷写占用重试与 sparse 分片流式上传修复（日志根因分析 2026-11-24）

本记录来自一次针对两份真机日志的根因分析与修复。结论分三类：两个真实 bug（USB 端点占用秒败、tmpfs 配额被分片撑爆）、一个预期安全行为（AVB boot 禁止重打包）与若干无害噪音。相关既有记录：端点占用历史与投屏有界等待见 `13d2945f-9a23-4bc7-8aa9-ac82e702b5c8`；Fastboot 分块刷写进度日志去重见 `c3555c30-e7bd-4ffd-bca6-a53373b2244d`；AVB 全链签名/页脚能力见 `e4227efe-8c13-4001-a3a6-a01ec226c99d`。

## 根因分析

### 日志 A（185918）—— 两个真实 bug

1. **`Flash super failed: Endpoint is already leased`（18:56:31、18:56:34，连续秒败）**：启动时 `FastbootReadInfoAsync` 在无取消令牌的后台 `Task.Run` 里持有 USB 独占租约，逐条执行 `getvar:product/unlocked/current-slot/variant…`。用户在这批读取尚未释放端点时点击刷写，`RunFastboot` 遇到占用立即抛 `DeviceEndpointBusyException`，没有等待，两次重试毫秒级失败。
2. **`Disk quota exceeded : /tmp/uotan-flash-bXCqsT/chunk_8.sparse`（18:59:05）**：`FlashImageChunked` 先用 `ResparseImage` 一次性把整个 super 镜像切成所有分片写入 `/tmp`，再逐片上传。Linux 上 `/tmp` 是受大小限制的 tmpfs，所有分片同时落盘必然超出配额；`chunk_8` 写到第 9 片才失败，栈为 `SparseImageConverter.ResparseImage → FlashImageChunked`。

### 日志 B（190852）—— 预期安全行为，非 bug

`cannot rebuild this extraction directory … AVB footer` 是设计如此：`boot.img` 带 AVB footer，重打包会丢弃 verified-boot 数据，代码刻意禁止（`BootImageFormatHandler`/`BootRepackConfiguration`），需走 AVB 感知的重新签名流程，不应放宽。其余为无害噪音：DNS `Name or service not known`、GitHub 403、`uevent netlink errno 98`（已回退轮询）、SSL `Operation canceled`；`getvar:has-slot:super/is-logical:super` 返回 FAIL 是 odin bootloader 变体不支持逻辑分区变量，属设备能力问题。

## 修复设计（5 个文件）

- `UotanStudio/Services/Devices/DeviceMonitorService.ControlledSessions.cs`：把 `AcquireForMirror` 的占用重试逻辑抽成通用 `AcquireWithBusyRetry`，保留原镜像语义。
- `UotanStudio/Services/Devices/DeviceMonitorService.Transactions.cs`：`RunFastboot` 改走该重试（5 秒退避预算）；短读取释放端点后即可成功刷写，持续占用则给出可操作中英文错误。
- `UotanStudio.Firmware/BlockImage/Sparse/SparseImageConverter.cs`（注意实际路径在 `UotanStudio.Firmware/BlockImage/Sparse/`，非 `.../Sparse/IO/` 或 `.../Sparse/Models/`）：新增 `ResparseImageStreaming`，写一个分片→交调用方上传→立即删除，磁盘占用恒定为单个下载分片；`onPlan` 回调预先给出精确分片数与稀疏总字节数。原 `ResparseImage` 复用同一 planner，行为不变。
- `UotanStudio/Services/Flash/FlashService.cs`：`FlashImageChunked` 改为流式逐片上传，`/tmp` 不再容纳整个镜像；进度按实际稀疏字节上报，`上传第 X/N 块` 文案恢复准确。
- `UotanStudio.Tests/Firmware/SparseRoundTripTests.cs`：新增回归测试，验证分片上传后立即删除、规划字节数与实际一致、字节级重组无损。

## 关键实现细节与决策

- 精确字节规划必须与 writer 的字节几何一致：`SparseFormat.SparseHeaderSize=28`、`ChunkHeaderSize=12`（源文件 `UotanStudio.Firmware/BlockImage/Sparse/SparseFormat.cs`），chunk 类型数据大小由 `ChunkHelper.GetDiskSize/GetExpectedTotalSize`（`UotanStudio.Firmware/BlockImage/Sparse/IO/ChunkHelper.cs`）给出。planner 用 `AddPlanBytes`/`FlushPlan` 按 `usable` 预算切分，累加每片 `SparseHeaderSize + 各 WorkItem 开销 + trailingSkip`。
- 调试轨迹（供后续排错）：先用 `usable` 做预算导致总字节偏低约 28 字节/片（漏算文件头）；改用 `GetDiskSize` 后测试仍差 24 字节（`Expected 28856 / Actual 28832`），根因是 writer 给未覆盖完整逻辑长度的分片追加 12 字节 trailing DONT_CARE chunk header；最终在 `FlushPlan` 中用 `trailingSkip = planEnd < TotalBlocks ? ChunkHeaderSize : 0` 修正后对齐。
- 取舍：未复制 writer 复杂几何，而是让 planner 复用同一 `ChunkHelper` 规则与常量，避免维护两套口径。

## 验证（Windows x64，Debug，主树工作区）

- 生产代码与测试项目 Debug 构建：**0 警告 0 错误**。
- `SparseRoundTripTests`：**14/14 通过**（含新增流式用例）；`DeviceEndpointBusyTests`：**10/10 通过**。
- 5 个改动文件 `dotnet format whitespace --verify-no-changes` 全部通过。
- 未提交任何 commit；未触碰其它并行改动（Unisoc/MTK/Net11 优化等）。

## 未验证边界

- 全量 `dotnet build UotanStudio.slnx` 仍失败，原因是其它会话正在编辑的 `UotanStudio.Benchmarks` 未跟踪文件（`StartupBenchmarks.cs`、`Net11OptimizationBenchmarks.cs` 等）引用了不存在的类型，与本次改动无关；宿主+Firmware+Tests 三个项目单独构建均干净。
- 真实设备刷写未执行（需硬件）；tmpfs 配额场景通过流式字节契约与单分片删除测试间接验证，未在受限 `/tmp` 的真机上实测。
- AVB boot 重打包按设计保持禁用，未改动。
