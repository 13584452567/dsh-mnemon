---
id: "c719a6f7-e7bb-451c-8add-63f46f650a82"
title: "方案 D：EROFS LZ4 fill 语义用探测+二分实现，删除 vendored Lz4DestinationCodec"
description: "记录删除 2734 行 vendored Lz4DestinationCodec、用 MaximumOutputSize 暂存缓冲上的倍增探测+二分替代 fillOutput 的原因与做法、LZ4DIFF hash 校验的条件性、4885 测试/架构门禁/格式/12 用例功能验证证据，以及字节与压缩率会变、构建 O(log n) 变慢、未跑 GKI QEMU 等未验证边界。"
status: "active"
created_at: "2026-12-09T21:10:41.265Z"
updated_at: "2026-12-09T21:10:41.265Z"
content_hash: "8ff7042bb1624a87686b56b6f29f30111e805c8f713010a669c210d5f31d741e"
source_paths:
  - "UotanStudio.FileSystem/Erofs/ErofsCompression.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsPlannerCompression.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsCodecStatePool.cs"
  - "UotanStudio.Firmware/Formats/Diff/Lz4DiffApplier.cs"
  - "UotanStudio.Compress/Codecs/Lz4/Lz4BlockCodec.cs"
session_ids:
  - "mnemon-review-v1-6e3f4d0a-be2c-4522-98b4-15cff7b1d6de"
memory_body_ids:
  []
---

# EROFS/Payload LZ4 fill 语义改用"探测+二分"，并删除 vendored Lz4DestinationCodec

## 背景与结论

前一份结论见 `6bc578f3-b0d4-4108-9d2a-8598221ad1a2`（"LZ4.Managed 缺 destSize/fillOutput，Lz4DestinationCodec 必须保留 vendored"）。该结论对 **LZ4DIFF 生成端字节等价**仍然成立，但对 **EROFS 写入路径**被本次实现取代：

用户明确要求"确保解码器等效即可，不强求字节一致"，据此实施"方案 D"——删除 vendored 的 `Lz4DestinationCodec`（约 2734 行），改用 `Lz4BlockCodec` 的常规块编码，以**搜索**替代 fillOutput 语义。旧文档因此只在"补丁含 SHA-256 时仍会失败"这一点上继续有效。

## 关键实现

`UotanStudio.FileSystem/Erofs/ErofsCompression.cs` 的 `CompressLz4Fill`：

1. **倍增探测**：probe 从 1 起倍增，直到某前缀编码后放不进 `targetLength`（帧上限）。
2. **二分收敛**：在 `[acceptedLength, 2*acceptedLength]` 上二分，取"仍能装入"的最长前缀。
3. **重编码一次**写进目标，返回 `consumed = 最长前缀长度`。

决定正确性的细节：探测必须编码进**按 `Lz4BlockCodec.MaximumOutputSize` 分配的暂存缓冲**，而不是调用方的帧上限。若把目标截断到帧上限，编码器接受的序列会改变，测出的跨度失真——这正是原 `ErofsPlannerCompression` 注释警告的陷阱。`Probe` 因此是静态方法并显式传 `Span`（lambda 捕获 span 会触发 CS8175），`Probe` 只比较"块大小 vs frameLimit"，本身不写目标。

## 改动清单（源文件）

- 删除：`UotanStudio.Compress/Codecs/Lz4/Lz4DestinationCodec.cs`、`.Fast.cs`、`.High.cs`、`.Primitives.cs`、`.LICENSE`，以及 `UotanStudio.FileSystem/Erofs/ErofsLz4StatePool.cs`；同步清掉 `README.md`、`AGENTS.md`、`csproj` 中的引用。
- 新增：`UotanStudio.FileSystem/Erofs/ErofsPlannerCompression.cs`。该类原本定义在被删的 `ErofsLz4StatePool.cs` 里，必须保留，否则规划器编译失败。
- 修改：`ErofsCompression.cs`（二分 fill）、`ErofsCodecStatePool.cs`、`UotanStudio.Firmware/Formats/Diff/Lz4DiffApplier.cs`。
- `Lz4DiffApplier` 改用 `Lz4BlockCodec.EncodeFast/EncodeHigh`，并对 `encoded <= 0` 显式抛 `PayloadCorrupted`（原实现直接用 `consumed`，负值会静默产出错误数据）。

## LZ4DIFF 失效机制（纠正上一轮判断）

`Lz4DiffApplier.cs:92` 的 SHA-256 校验是**条件性**的：`block.Hash.Length > 0 && ...`。测试夹具 `UotanStudio.Tests/Firmware/PayloadDeltaTests.cs:153-161` 构造的块只有 offset/length/stored，没有 hash，所以字节不同不影响正确性，只要帧能解码出正确跨度。真实 OTA 补丁含 hash 时仍会失败——这是**生成端与本地编码器版本不一致**的固有问题，换不换库都不解决。另外 `UotanStudio.Firmware/Formats/Payload/Builder/PayloadBuilder.Imagediff.cs:13-14` 早已声明 LZ4DIFF 生成被刻意放弃（本地无 oracle），所以这不是一条有生成端的闭环路径。

## 验证证据

- 全解决方案 `dotnet build UotanStudio.slnx -c Debug`：0 错误。
- `UotanStudio.Tests` 全部 4885 项通过，0 失败（含 Firmware 与 EROFS 路径）。
- 架构门禁：命名空间是 `UotanStudio.Tests.Architecture`（**不是** `...Firmware.Architecture`，过滤写错会 0 匹配，按 AGENTS.md 不算通过），6 项通过。
- `dotnet format ... whitespace/style --verify-no-changes` 通过。
- 独立临时工程 12 个用例（%TEMP%，已删除）：每种都验证"发出的帧恰好解码出所报告的 consumed 字节"，覆盖 fast/HC9、帧上限 1024~16384（例：65536/4096 fast → wrote 4096, consumed 10333；32768/1024 HC9 → wrote 1024, consumed 4323），12/12 精确匹配。

## 未验证边界与代价

1. **压缩率与字节都会变**：发出的是"最长可装入前缀"，不再是 fill 编码器带内联回退的字节。`ErofsRebuildOptimizer` 只要求"最小完整重建"，不受影响。
2. **构建变慢**：每次 `CompressLz4Fill` 从 1 次编码变成 O(log n) 次完整编码。未做性能基准。
3. **真实含 hash 的 LZ4DIFF 补丁仍失败**（见上）。
4. **未跑 GKI QEMU 验收**：镜像字节变了，按仓库规范需要 `erofs-verify.sh` 在 GKI 5.10.107 上跑一次才能声称 EROFS 读侧兼容；当前环境未执行。
5. `ErofsBuilder.Compression.cs` 中 `false && ...` 的 fillDestination 死代码随 `TryFill` 一并消失，集群重启规划器只走 `TryTake` 二分搜索（原本生产实际使用的路径）。

## 踩过的坑

- 用 PowerShell 批量改写文档时误删了 `UotanStudio.Compress/README.md`（git status 显示 `D`）。修复方式：`git checkout` 恢复后再重新应用清理，**不要**在恢复后直接假设编辑还在。
- 临时验证工程里 lambda 捕获 `Span` 报 CS8175，反向印证生产代码改静态方法是必要的。
