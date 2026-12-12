---
id: "5953ad1a-f412-4749-b729-ca54cdd85f04"
title: "UotanStudio.Compress 门面缺口排查：魔数三份副本、zstd 字典未暴露、EROFS 裸 DEFLATE"
description: "反查生产侧直连 Compress.Processor 的调用点后得出的三项内部缺口（CompressionFormatInfo.Magic 死数据/魔数三份副本、CompressionOptions 缺字典字段导致 Payload 绕开门面、EROFS 仍用裸 DeflateStream），附已核实为「不是缺口」的排除表与建议实施顺序。"
status: "active"
created_at: "2026-12-10T18:33:01.312Z"
updated_at: "2026-12-10T18:33:01.312Z"
content_hash: "231ab0e6b016da86e4fa600217199ffb7bb0f5931252f4aee60417d34aafb5a1"
source_paths:
  - "UotanStudio.Compress/AGENTS.md"
  - "UotanStudio.Compress/README.md"
  - "UotanStudio.Compress/Formats/Detection/CompressionDetector.cs"
  - "UotanStudio.Compress/Models/Definitions/CompressionFormats.cs"
  - "UotanStudio.Compress/Models/Definitions/CompressionOptions.cs"
  - "UotanStudio.Compress/Processor/Zstd/ZstdCompressor.cs"
  - "UotanStudio.Compress/Processor/Zlib/ZlibCompressor.cs"
  - "UotanStudio/Services/Flash/FlashCompressedImage.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsCompression.cs"
  - "UotanStudio.Firmware/Formats/Payload/Builder/PayloadBuilder.Compression.cs"
  - "UotanStudio.Firmware/Formats/Payload/ZstdReplaceDecoder.cs"
session_ids:
  - "mnemon-review-v1-19c78196-5adc-4f15-b926-e5dc547bd713"
memory_body_ids:
  []
---

# UotanStudio.Compress 门面缺口排查：魔数三份副本、字典能力未暴露、EROFS 裸 DEFLATE

本轮问题是"还有没有更多本项目需要但库里没有的（压缩能力缺口）"。做法：先从生产项目里反查所有直接 `using UotanStudio.Compress.Processor.*` 的调用点，再逐个核实是"库缺能力"还是"格式域有意例外"。最终结论是**没有第三个值得向第三方库提 issue 的缺口**，剩下的是本仓库内部三处收敛工作。

## 1. 生产侧直连 `Compress.Processor` 的调用点（反查范围）

`UotanStudio.Compress` 门面（`CompressionService`/`CompressionFile`）之外的直接引用共 20+ 处，主要集中在：

- `UotanStudio.FileSystem`：`Squashfs/SquashfsDecompression.cs`、`F2fs/F2fsCompression.cs`、`Erofs/ErofsCompression.cs`、`Erofs/ErofsCodecStatePool.cs`
- `UotanStudio.Firmware`：`Formats/Payload/Builder/PayloadBuilder.{Compression,Parallel}.cs`、`Formats/Payload/ZstdReplaceDecoder.cs`、`Formats/BootImage/Components/BootCompressor.cs`、`Formats/Dat/DatWriter.cs`、`Formats/Diff/{PuffDiffApplier,Lz4DiffApplier}.cs`、`Formats/Cpio/CpioFormatHandler.Compressed.cs`、`Formats/NTPi/Lzma2Compressor.cs`
- 其它：`UotanStudio.CommProtocolsHdcHdcTransferCodec.cs`、`UotanStudio.PipelineDeliveryBuildOutput.cs`、`UotanStudio/Services/Flash/FlashCompressedImage.cs`、`UotanStudio.Firmware.MagicGenProgram.cs`

这些属于 AGENTS.md 明文划定的"格式域压缩留在所属固件上下文"，不算缺口。

## 2. 三项内部缺口

### B1（建议先做）`CompressionFormatInfo.Magic` 是死数据，魔数存在三份副本

- `CompressionFormats` 里的 `CompressionFormatInfo.Magic`：全仓除 `HasMagic` 自引用外**零个消费者**。
- `Formats/Detection/CompressionDetector.cs`：自己内联魔数表（`MagicGzip` 等数组 + LZ4/LZ4Legacy 手写比较 + 私有 `IsLzmaFormat`/`IsZlibFormat`）。
- 各 `Processor/*` 的静态谓词：`IsGzipFormat`、`IsZstdFormat`、`IsZlibFormat`、`IsXzFormat`、`IsLzopFormat`、`IsLz4Format`、`IsLz4LegacyFormat`、`IsBzip2Format`。

这与 `UotanStudio.Compress/AGENTS.md` 的"唯一来源、不在调用方复制魔数探测"要求冲突；典型越界用例是 `UotanStudio/Services/Flash/FlashCompressedImage.cs:26` 直接用 `ZstdCompressor.IsZstdFormat` 而非 `CompressionDetector`。已核对 `ZstdCompressor.IsZstdFormat` 与 `ZlibCompressor.IsZlibFormat` 的具体实现，当前**字节判定结果与 `CompressionDetector` 一致**（尚未产生实际不一致），所以这是结构性问题而非即时缺陷。修法：把三份收敛到 `CompressionFormats`，纯重构、不改字节行为、风险最低。

### B2 `CompressionOptions` 缺字典字段，Payload 绕开门面

- `Processor/Zstd` 底层的 `ZstdEncoder`/`ZstdDecoder` **已支持外部原始内容字典 + 内容校验和**，`PayloadBuilder.Compression.cs` 的 `CreateZstdFrameContext(dictionary, level)` 与 `ZstdReplaceDecoder` 正是靠它实现 `max_zstd_dict_raw_size` 语义。
- 但门面 `ZstdCompressor`/`ZstdDecoder`（BCL `ZstandardStream` 封装）**不支持字典**，`Models/Definitions/CompressionOptions.cs` 只有 `Level`、`DictionarySize`、`MaxParallelism` 一类字段，没有字典字段。
- 结论：能力已在底层具备，只差门面暴露；这是本仓库内部缺口，不应对外提 issue。

### B3 EROFS 仍用裸 BCL `DeflateStream`

`UotanStudio.FileSystem/Erofs/ErofsCompression.cs` 的 `:970`（压缩）与 `:1039`（解压）直接 `new DeflateStream(...)`，原因是需要 `windowBits` 与压缩策略，门面表达不了。这是全仓最后两处未收编的 BCL 压缩流；README 已登记为例外。收编需给门面加 `windowBits`/策略参数，改动面最大。

## 3. 已核实为"不是缺口"的项（避免误报）

| 检查项 | 结论 |
| --- | --- |
| `ZstdBlockCodec` 无字典参数 | 该原语服务文件系统簇，簇格式无字典语义 |
| `ZstdCompressor` 无字典 | 见 B2，需门面补齐而非新增底层能力 |
| Firmware 直连 `Processor.Zstd` 等 6 处 | `UotanStudio.Compress/README.md` 例外一节已逐条登记理由 |
| `LzopCompressor` 无增量流 API | lzop 容器需要整块头部，设计如此 |
| `Bzip2` 无 `decompressConcatenated` 控制 | 已按串接语义打开，符合门面契约 |
| Squashfs/F2fs 用 `Lz4BlockCodec`、`XzCompressor` 等原语 | 格式域例外，符合 AGENTS.md |

## 4. 未做的事

本轮只做只读排查，**未修改任何文件**，也未运行构建或测试。B1/B2/B3 均待用户选定后再实施；B2 涉及二进制等价性需重跑 Payload 测试，B3 需扩展门面参数面。
