---
id: "50739be4-9a71-4a05-9804-bcfa5d78c064"
title: "LzmaNet 承担 EROFS MicroLZMA / LZMA-alone：API 契约实测与替换风险核查"
description: "反射实测 LzmaNet 的 span 整块编解码契约、区间编码器前导零字节验证、与 EROFS MicroLZMA 帧形状的契合度，以及字节兼容/非 2 的幂字典/流式退化三项风险与待决取舍；未改动代码。"
status: "active"
created_at: "2026-12-10T06:04:57.064Z"
updated_at: "2026-12-10T06:04:57.064Z"
content_hash: "fc207ae583099998844e4d18f3aae0e72e80d4c6f7da92d2621acd9de9bb4057"
source_paths:
  - "UotanStudio.Compress/Processor/Lzma/LzmaEncoder.cs"
  - "UotanStudio.Compress/Processor/Lzma/LzmaDecoder.cs"
  - "UotanStudio.Compress/Processor/Lzma/LzmaCompressor.cs"
  - "UotanStudio.Compress/Processor/Lz4/Lz4BlockCodec.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsCompression.cs"
  - "UotanStudio.Tests/Firmware/ErofsBuildGoldenHashTests.cs"
  - "VERIFICATION.md"
session_ids:
  - "mnemon-review-v1-a64885e6-46cc-4472-8831-6ada859d4593"
memory_body_ids:
  []
---

# LzmaNet 承担 EROFS MicroLZMA / LZMA-alone 的可行性核查

## 背景与问题

用户提问：能否用该库（LzmaNet）实现 EROFS 文件系统所需的 lzma 压缩，而不是依靠现有的流式接口？

本次核查以反射读取 LzmaNet 公开签名 + 阅读现有 EROFS/Compress 实现的方式完成，**尚未做任何代码改动**，方向选择仍待用户确认。

## 实测得到的 API 契约（LzmaNet）

反射结果（`LzmaNet.Lzma.LzmaEncoder` / `LzmaDecoder` / `LzmaAloneCompressStream` / `LzmaAloneDecompressStream` / `LzmaEncoderProperties` / `RangeDecoder`）：

- 编码：`long Encode(ReadOnlySpan<byte> input, Stream output)`，另有 `Append(ReadOnlySpan<byte>)` / `EncodeChunk(ReadOnlySpan<byte>, int, int, Stream, long)`。
- 解码：`void Decode(ReadOnlyMemory<byte> input, int inputOffset, Span<byte> output, ref int outPos, long uncompressedSize)`，**输出缓冲区本身即字典窗口**；`DecodeWithEndMarker(...)` 是独立方法。
- 属性：`SetProperties(int lc, int lp, int pb)`；字典通过 `LzmaEncoderProperties.DictionarySize`（int，文档限到 512 MB）。
- `LzmaEncoderProperties` 轴：`Lc / Lp / Pb / DictionarySize / MatchMaxLen / CutValue / NiceLength / UseBinaryTree / OptimalParse`（与 Altemiq 的 `dictionarySize/posStateBits/litContextBits/litPosBits/algorithm/numFastBytes/endMarker` 不同形）。
- `LzmaAloneCompressStream` 会把全部输入缓冲进一个数组再编码（`MaxInputSize` 文档明说）；`LzmaAloneDecompressStream` 先解码再吐出。

结论：LzmaNet 的编解码是**非流式整块 span API**，与 MicroLZMA 的帧形状天然吻合，反而与当前 `Code(Stream, Stream, long, long)` 的流式适配层不吻合。

## 关键实测：区间编码器初始化字节

对 `Encode` 做小样本实测：输出 `written=33`，首 8 字节 `00 34 19 49 DB 85 5C 63` —— 首字节 `0x00` 即 LZMA 区间编码器初始化字节，与 EROFS MicroLZMA 要求的前导零字节一致。

因此换用后，编码侧"先写属性字节再写 `rawBytes[1..]`"、解码侧 `MicroLzmaInputStream` 合成前导零字节这两层胶水可以去掉：
- `UotanStudio.FileSystem/Erofs/ErofsCompression.cs`（`CompressLzma`，约第 747 行；`MicroLzmaInputStream`，约第 1227 行）
- `UotanStudio.Compress/Processor/Lzma/LzmaEncoder.cs`（`Code`，第 193 行；`WriteCoderProperties`，第 156 行；非 2 的幂字典特判，约第 162–176 行）
- `UotanStudio.Compress/Processor/Lzma/LzmaDecoder.cs`（`Code`，第 74 行附近）

## 三个待决风险

1. **字节兼容**：EROFS 镜像要被 Linux 内核解析，换编码器可能改变压缩字节。`UotanStudio.Tests/Firmware/ErofsBuildGoldenHashTests.cs` 等黄金哈希/重放测试（ErofsBuilderReplayTests、ErofsCaptureFidelityTests、ErofsPreservedRebuildReplayTests）会立刻暴露差异。
2. **非 2 的幂字典**：现有 `LzmaEncoder.Configure` 对非 2 的幂字典有特判（写回精确属性字节、编码器用向上取整窗口）。LzmaNet 的 `DictionarySize` 是否接受非 2 的幂**仍需实测**，否则 EROFS 重打包含非 2 的幂字典时会写错属性字节。EROFS 侧的封顶逻辑在 `ResolveLzmaDictionarySize`（`ErofsCompression.cs` 约第 896 行，4096–8 MiB）。
3. **流式退化**：`LzmaAloneCompressStream` 整块缓冲会破坏当前"边读边编码、有界内存"特性；若要保留，可继续用 `Append`/`EncodeChunk` 自行拼 13 字节 LZMA-alone 头（5 字节属性 + 8 字节大小）。

## 顺带发现的现有缺陷

`UotanStudio.Compress/Processor/Lzma/LzmaCompressor.cs`：`Compress(byte[])` 走 `encoder.Code(input, output, data.Length, -1)` 且 `endMarker: false`，而 `Compress(Stream)` 用 `endMarker: true`。两条重载产出不同字节形状。改用 `LzmaAloneCompressStream` 可由容器统一决定。

## 相关裁决（不在本次范围但需一起看）

- **LZ4 legacy 已经是 `LZ4.Managed`**：`UotanStudio.Compress/Processor/Lz4/Lz4BlockCodec.cs` 的 `CompressLegacy`/`DecompressLegacy` 调用 `LZ4Codec.Compress`/`CompressHC`/`Decompress`；自研的只剩外层 legacy 帧壳（魔数 `02 21 4C 18` + 小端 4 字节长度前缀），该包本身不提供 legacy 形态。无可改之处。
- 与 `a457e9fe-c499-4b11-a4d2-1b697e76e7ca`（SharpCompress 剔除与 LZMA 替换面）结论一致：LZMA 替换受字节保真约束。
- 与 `e08861d8-51ce-4afa-ac7e-39a0b0114b14`（Hawkynt 替换否决）的分歧点：那个文档否决的是**整体替换 EROFS 子系统**，本文只替换 LZMA 编解码后端，EROFS 主体保留。

## 验收要求（未执行）

若动 EROFS，按 `UotanStudio.FileSystem/AGENTS.md` 与 `VERIFICATION.md`，必须包含 GKI 内核互操作（`wsl -d Alpine bash erofs-verify.sh --producer dotnet`），不能只靠仓库内往返测试；另需全量 slnx 构建、`dotnet format` 两项、NativeAOT 发布零新增裁剪警告。

## 待用户确认的取舍

1. 替换范围：只换 `.lzma` 容器（低风险），还是同时换 EROFS MicroLZMA（需重跑黄金哈希 + GKI 互操作）。
2. 字节兼容：允许改变压缩字节并重标定黄金哈希，还是必须逐字节一致（后者基本等于不换）。
3. 流式退化：接受整块缓冲，还是保留 `Append`/`EncodeChunk` 自拼容器以维持有界内存。
