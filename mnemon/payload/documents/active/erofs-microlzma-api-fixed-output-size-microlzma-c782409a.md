---
id: "c782409a-dbdd-4bfb-b23c-0fa2c872630e"
title: "EROFS MicroLZMA API 契约评估：fixed-output-size 缺口与维护者 MicroLzma 提案"
description: "评估 Lzma.Net issue #68 维护者评论：核实 erofs-utils 固定输出大小契约与上游常量（pcluster 1MiB/dict 8MiB/best_level=109），确认 MicroLzma API 足够但需补 extreme 表达、状态复用与返回语义；含英文回复要点。未改动代码。"
status: "active"
created_at: "2026-12-10T21:43:59.579Z"
updated_at: "2026-12-10T21:43:59.579Z"
content_hash: "c337a5493ffbdbdf027ccd0f9715da478e119b9c34dbcc9cd6fbeee4c1b1d780"
source_paths:
  - "reference/format/erofs/erofs-upstream/erofs-utils-master/lib/compressor_liblzma.c"
  - "reference/format/erofs/erofs-upstream/erofs-utils-master/include/erofs_fs.h"
  - "reference/format/erofs/erofs-upstream/erofs-utils-master/lib/decompress.c"
  - "UotanStudio.FileSystem/Erofs/ErofsPlannerCompression.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsCompression.cs"
  - "UotanStudio.FileSystem/Erofs/Builder/ErofsBuilder.Compression.cs"
  - "VERIFICATION.md"
session_ids:
  - "mnemon-review-v1-2cdf7cc3-d230-428d-9410-060fa1751909"
memory_body_ids:
  []
---

# EROFS MicroLZMA API 契约评估：fixed-output-size 缺口与维护者 MicroLzma 提案（2026-12-11）

评估问题：分析 Lzma.Net issue #68 维护者评论（comment 7599885438），判断其是否合理，并在"忽略仓库现有形态、只考虑一个 EROFS 构建器是否足够"的前提下给出回复文本。

结论：维护者的技术判断基本准确且高质量。其提出的 `MicroLzma` API 形状足够支撑一个严肃的 EROFS 构建器，前提是补上 extreme preset 表达、状态复用与返回语义文档；它比本仓库现有封装更贴合格式契约。未改动任何代码。

## 决定性事实：fixed-output-size 是真实需求

参考树 `reference/format/erofs/erofs-upstream/erofs-utils-master/lib/compressor_liblzma.c:20-42` 的 `compress_destsize` 明确：`strm->avail_out = dstsize`、调用 `LZMA_FINISH`、返回 `total_out`，并通过 `total_in` 报告消耗的输入。本仓库规划器有同一需求（`UotanStudio.FileSystem/Erofs/ErofsPlannerCompression.cs:6-13` 的"填满目标容量"探测路径；`ErofsBuilder.Compression.cs:743`），但原 issue 未说清。

关键缺口：现有 `AlgorithmCompress` 把整段输入编码进目标缓冲，靠 `BoundedWriteStream` 在超限时失败，**不返回 `bytesConsumed`**。规划器靠"多少输入装得进一个 pcluster"二分，因此 `bytesConsumed` 出参是核心、不可缺。

解压侧：`UotanStudio.FileSystem/Erofs/ErofsCompression.cs:398` 写明对 LZMA 总是 exact expected size；但内核 `z_erofs_decompress_lzma` 存在 `partial_decoding`（`lib/decompress.c:403-409`），故保留 `exactSize: false` 对未来读取低可信度镜像有价值。

## 上游 EROFS 常量（决定 API 覆盖范围）

- `include/erofs_fs.h:305` 定义 `Z_EROFS_PCLUSTER_MAX_SIZE = 1024 * 1024`（1 MiB）。
- `include/erofs_fs.h:334` 定义 `Z_EROFS_LZMA_MAX_DICT_SIZE = 8 * Z_EROFS_PCLUSTER_MAX_SIZE = 8 MiB`。字典合法范围 4096..8 MiB；`MicroLzmaOptions` 默认值 `1<<23` 恰好等于上限。
- `compressor_liblzma.c:83-85`：`best_level = 109`，即 `preset 9 | LZMA_PRESET_EXTREME`（`preset = (level - 100) | LZMA_PRESET_EXTREME`）——`int Preset` 单独无法表达 extreme。
- `compressor_liblzma.c:88,95-114`：`lzma_lzma_preset(preset)` 设基础属性，`dict_size = min(8MiB, ...)` 下限 4096；上游只暴露这些旋钮，不暴露 streaming/调参。

## 需求覆盖核对（纯 EROFS 构建器视角）

| 需求 | erofs-utils 对应 | 提议 API | 结论 |
|---|---|---|---|
| 编码填满固定输出并报告消耗输入 | `compress_destsize`：`avail_out=dstsize`/`LZMA_FINISH`/`total_in` | `Encode(input, output, options, out bytesConsumed)` | 精确对应 |
| 解码精确大小 | `lzma_microlzma_decoder(..., decodedlength, exact=true, maxDict)` | `Decode(..., exactSize: true)` | 对应 |
| 解码部分解压 | `exact=false`（内核 `partial_decoding`） | `exactSize: false` | 对应 |
| lc/lp/pb | `setextraopts` 可覆盖 | `MicroLzmaOptions.Lc/Lp/Pb` | 对应（构建器实际用 3/0/2） |
| 字典 | `min(8MiB, ...)`，4096..8MiB | `DictionarySize` | 对应 |
| preset/extreme | `lzma_lzma_preset` + `best_level=109` | `Preset`（extreme 待补） | 部分覆盖 |
| streaming input | one frame per call 足够 | 不需要 | 非需求 |

无需暴露：`nice_len`/`mf`/`cut` 等调参（preset 已隐含）、解码侧 lc/lp/pb（帧内属性字节自带）、字典精确等于帧实际值（只需覆盖最大匹配距离——维护者此点说明正确）。

## 需补的三点（非核心能力缺失）

1. **Extreme preset 表达**：`int Preset` 不够，需 `bool Extreme` 或沿用 erofs `>=100` 编码。这是 EROFS 真实需求。
2. **状态复用/探测开销**：规划器对同一 pcluster 试探多个 preset × dict 组合，纯静态 API 每次重建编码器成本高；建议实例形态或内部池化（非正确性要求）。
3. **有界输出语义文档**："输出填满、输入部分消耗"与"输入全编码完、输出未填满"都是正常路径而非错误；需说明输出小到放不下一个完整符号时的报错。

建议：库内校验 `DictionarySize ∈ [4096, 8 MiB]` 以避免写出内核拒绝的帧；解码侧保留按帧封顶的字典参数以压低工作区内存（不影响正确性）。

## 评估与回复要点

维护者拒绝公开内部类型的理由正当：`DecodeChunk`/`DecodeWithEndMarker` 接收 `ref RangeDecoder`（internal ref struct），公开等于公开不稳定契约；`LzmaEncoderProperties` 的 `CutValue`/`NiceLength`/`UseBinaryTree`/`OptimalParse` 是性能调参旋钮，公开会让每次调优成为 breaking change。专门 `MicroLzma` facade 优于暴露内部类型。

最终回复（英文、无多余空行）要点：承认 fixed-output-size 需求漏写；one frame per call 足够但 `bytesConsumed` 必须精确；`exactSize: true` 是当前调用方式但欢迎保留 false；给出具体参数范围（lc/lp/pb=3/0/2、dict 4096..8MiB 且默认 1<<23 对齐上限、pcluster 上限用 `Z_EROFS_PCLUSTER_MAX_SIZE`、extreme 无法用 int Preset 表达）；单列状态复用与有界输出语义两点；主动提出用 erofs-utils 帧与 GKI 5.10 内核做互操作验证。

## 验收边界（未执行）

若动 EROFS，按 `UotanStudio.FileSystem/AGENTS.md` 与 `VERIFICATION.md`，必须含 GKI 内核互操作，不能只靠仓库内往返；另需全量 slnx 构建、`dotnet format` 两项、NativeAOT 发布零新增裁剪警告。仓库内无内核验收环境，需在仓库外单独搭建并标注未验证边界。
