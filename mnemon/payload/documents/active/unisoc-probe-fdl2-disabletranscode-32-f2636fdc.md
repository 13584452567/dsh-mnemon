---
id: "f2636fdc-a194-4a82-9e0e-e1a6bf12843b"
title: "unisoc-probe FDL2 备份三处真机修复：DisableTranscode / 边写边哈希 / 32 位分块读"
description: "承接 f7ba115c 的单进程 watch --backup 线程；从真机 manifest 暴露并修复 malformed frame、file in use、super 4.1GB 超 32 位三处问题，构建与测试通过，最终备份待回读。"
status: "active"
created_at: "2026-11-26T01:31:16.162Z"
updated_at: "2026-11-26T01:31:16.162Z"
content_hash: "5c855aa131e0c958222c220b4cc2edb28310788a7388de63b886c55ce838bbd3"
source_paths:
  - "tools/unisoc-probe/Program.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocStorageSession.cs"
  - "UotanStudio.Tests/Protocols/UnisocProtocolTests.cs"
session_ids:
  - "mnemon-review-v1-07893912-363c-45e1-9e65-c98c57e8eb9e"
memory_body_ids:
  []
---

# unisoc-probe FDL2 备份三处真机修复：DisableTranscode / 边写边哈希 / 分块读

关联文档：`f7ba115c-5954-4efc-9129-28fe5db4fa1f`（单进程 watch --backup 流程，结尾留下「最终备份结果待回读」边界）。本文承接该线程，记录从真机 manifest 暴露并修复的三处问题；擦除/写入仍不在自动范围。

## 背景
上一轮备份已到达 FDL2 并尝试读取所有分区，但 manifest 暴露三类失败：前三分区 `file in use`、`trustos` 报 `malformed frame` 并污染会话（其后分区连锁失败）、`super`（约 4.1GB）超出单读会话 32 位范围。

## 根因与修复

### 1. malformed frame —— 二进制分区读取前必须关闭转义
- 参考要点明确：读取二进制分区数据时，若 host 与 FDL2 转码（transcode）状态不一致，数据中的裸 `0x7E` 会被误判为帧边界，导致 `malformed frame`。每个新下载会话在读分区前必须发送一次 `disable_transcode`。原 watch 路径从未发送。
- 修复：`BringUpFdl2Async` 中 FDL1/FDL2 上传完成、stage 到 FDL2 后调用 `session.DisableTranscodeAsync(...)`。

### 2. file in use —— 边写边算 SHA-256，不重开临时文件
- 原实现写完临时文件后重新打开计算 SHA-256，造成文件占用，前三分区失败。
- 修复：新增 `DigestSink` 流包装器（`tools/unisoc-probe/Program.cs`），写入时经 `tee` 把字节喂入 `DigestAccumulator`；其 `Dispose` 刻意不关闭底层输出流，以便分块写循环继续；循环结束后取累计摘要再原子发布临时文件。

### 3. super 4.1GB —— 超 32 位单会话范围需分块
- 单次 BSL 读会话最多覆盖 32 位范围；`super`（约 4.1GB）超限。
- 修复：按 `chunkLength = (int)Math.Min(remaining, 0x7FFF_F000L)` 拆成多个读会话，`at`/`remaining` 逐块推进，短读抛 `IOException`（expected/got）。

### 4. 42 个原生分区按 PAC 声明字节大小按名读取
- 从 PAC 收集每分区声明大小（`partition.id` → `partition.size`），按分区名读取，不再因缺 GPT 范围而跳过。

## 验证与边界
- 探针与相关库构建 0 警告 0 错误；Unisoc 协议测试 29/29 通过。
- 曾尝试新增 `DisableTranscode_SendsCommandAndSwitchesParserToPlainFrames` 测试，因 FakeTransport 回复顺序脚手架问题（ReadStart 先消费裸帧、ACK 次序错位）多次失败，最终移除；生产修复改由真机运行验证。
- 已知边界（超出本任务范围）：重复调用 `DisableTranscode` 会触发 `UnisocProtocolException` 等待回复超时；探针路径只调用一次，不受影响。
- 最终备份以后台作业 `pwsh-5abe7122d6684288` 启动，已验证 `D:\uotan-backup` 可写（建目录/写/删均 OK），等待设备拔出后重插触发 0→1 边沿；备份结果在本 checkpoint 内尚未回读。

## 主要文件
- `tools/unisoc-probe/Program.cs`：`DigestSink`、分块读、PAC 大小读取、`BringUpFdl2Async` 内新增 `DisableTranscodeAsync`。
- `UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs`：`DisableTranscodeAsync`（命令发送与 plain-frame 解析切换）。
- `UotanStudio.Tests/Protocols/UnisocProtocolTests.cs`：临时测试增删（已移除，测试集恢复 29/29）。
