---
id: "c0205fb9-fffd-4b3d-bac0-50ae63bceeea"
title: "SpacemiT 分片与 super_empty 物理刷写零临时文件流式改造（2026-11-24）"
description: "SpacemiT FlashResparseChunks 与 FlashSuperEmptyService.ApplyBootloader 改为纯内存稀疏模型流式推送，取消 %TEMP% 分片/整镜像落盘；含 BuildModel、SparseContainerReadStream 公开 Length、字节等价回归测试与验证数字。"
status: "active"
created_at: "2026-11-24T13:57:20.507Z"
updated_at: "2026-11-24T13:57:20.507Z"
content_hash: "b84ebd6bdf3d60cf204843972014815cb65631ac40aae935e207d5caf51965d1"
source_paths:
  - "UotanStudio.Comm/Protocols/SpacemiT/SpacemiTFlasher.cs"
  - "UotanStudio/Services/Flash/FlashSuperEmptyService.cs"
  - "UotanStudio/Services/Flash/FlashSuperEmptySparse.cs"
  - "UotanStudio.Firmware/BlockImage/Sparse/IO/SparseContainerReadStream.cs"
  - "UotanStudio.Firmware/BlockImage/Sparse/SparseImageConverter.cs"
  - "UotanStudio.Tests/Services/FlashSuperEmptySparseTests.cs"
  - "UotanStudio.Tests/Firmware/LpFormatHandlerTests.cs"
session_ids:
  - "mnemon-review-v1-fe047596-74f4-45de-9982-e0a5d5711103"
memory_body_ids:
  []
---

# SpacemiT 分片与 super_empty 物理刷写零临时文件流式改造（2026-11-24）

## 背景与范围

两项高优先级刷写链路的“去临时文件”改造。相关前序工作见文档 `58ae70b2-0aab-47e0-8bc5-234c29bd07bf`（Fastboot `ResparseImageStreaming`，当时仍逐片写/传/删）；本轮进一步做到**完全不落盘**。两者的共同点是复用稀疏模型 + `ResparseModelToStreams` 规划器，避免维护两套字节几何口径。

## 改动内容（6 个文件）

### 1. SpacemiT 分片刷写
- `UotanStudio.Comm/Protocols/SpacemiT/SpacemiTFlasher.cs` — `FlashResparseChunks`：原来 `ResparseImage` 把所有分片写进 `%TEMP%\uotan-spacemit-sparse-*`，逐片读回上传后删目录。现在 `SparseReader.FromImageFile` 建惰性模型 → `ResparseModelToStreams` 逐片生成 `Stream` → 直接 `session.DownloadData` + `flash:`。零临时文件；进度用 `onPlan` 给出的精确总字节/总片数。

### 2. super_empty 物理刷写
- `UotanStudio/Services/Flash/FlashSuperEmptySparse.cs` — 新增 `BuildModel`：把整份物理空 super 镜像表示为内存稀疏模型（元数据段为 RAW 块，其余为零 FILL 块）；`Build` 复用它保持原行为。
- `UotanStudio/Services/Flash/FlashSuperEmptyService.cs` — `ApplyBootloader`：小镜像直接用 `SparseContainerReadStream` 推送；超限走 `ResparseModelToStreams` 逐片推送。彻底移除 `uotan-super-empty-` 临时目录与整份 `.sparse`、全部分片落盘。

### 配套改动
- `UotanStudio.Firmware/BlockImage/Sparse/IO/SparseContainerReadStream.cs` — 改为 public 并提供精确 `Length`（供调用方作为下载长度），构造函数同步公开（保留 `<summary>`；Firmware 项目 `TreatWarningsAsErrors`，构建通过说明注释满足双语 XML 要求）。
- `UotanStudio.Firmware/BlockImage/Sparse/SparseImageConverter.cs` — `ResparseModelToStreams` 用 `stream.Length` 取代二次规划，删除不再使用的 `MeasureContainer`。
- `UotanStudio.Tests/Services/FlashSuperEmptySparseTests.cs` — 新增回归测试 `BuildModel_SerializesIdenticalToBuild_AndStreamsWithinMaxDownload`，验证 `BuildModel` 流式字节与旧 `Build` 落盘产物**逐字节一致**。

## 测试夹具排错记录（可复用）

构造 LP 元数据夹具时踩过的坑，修正方式取自 `UotanStudio.Tests/Firmware/LpFormatHandlerTests.cs`（`StandaloneEmptyImage_LiblpLayoutIsHandledAndReadable`，约 199–230 行）的已验证写法：
1. 类型名是 `LpMetadataPartitionGroup`（不是 `LpMetadataGroup`）；`LpMetadataBlockDevice` 无 `LogicalBlockSize` 字段。
2. block device 必须设置 `FirstLogicalSector`（如 536 扇区）、`Alignment`、`Size`、`PartitionName`，否则 `MetadataReader` 拒绝。
3. `FirstLogicalSector=536` 扇区偏移要求镜像足够大：64 块（256 KiB）会触发 `InvalidDataException: LP super device data area overlaps metadata or exceeds the device size`；测试镜像加大到 16 MiB 后通过。

## 验证（Windows x64，Debug，主树工作区）

- 宿主、Firmware、Tests 三个项目 Debug 构建均 **0 警告 0 错误**（Debug 必须显式 `-c Debug` / 还原带 `-p:Configuration=Debug`，否则 App 覆盖层调用 CS1061）。
- `SparseRoundTripTests` **16/16**、`SpacemiTFlashTests` **93/93**、新增 `FlashSuperEmptySparseTests` **1/1** 全部通过。
- 6 个改动文件 `dotnet format whitespace --verify-no-changes` 全部通过（曾报 `FINALNEWLINE` 缺末尾换行，已按仓库 `insert_final_newline = false` 约定修正）。

## 未验证边界

- 未做真实设备刷写（需硬件）；字节等价由 `FlashSuperEmptySparseTests` 覆盖。
- 全量 `dotnet build UotanStudio.slnx` 与 Release NativeAOT `dotnet publish` 未在本轮运行。
- 其余中/低优先级候选（zst 解压暂存、vbmeta/root 修补、各类原子发布临时文件）按上轮评估保持不动。

## 源码入口

- `UotanStudio.Comm/Protocols/SpacemiT/SpacemiTFlasher.cs`、`UotanStudio/Services/Flash/FlashSuperEmptyService.cs`、`UotanStudio/Services/Flash/FlashSuperEmptySparse.cs`
- `UotanStudio.Firmware/BlockImage/Sparse/IO/SparseContainerReadStream.cs`、`UotanStudio.Firmware/BlockImage/Sparse/SparseImageConverter.cs`
- `UotanStudio.Tests/Services/FlashSuperEmptySparseTests.cs`、`UotanStudio.Tests/Firmware/LpFormatHandlerTests.cs`（夹具参考）
