---
id: "a457e9fe-c499-4b11-a4d2-1b697e76e7ca"
title: "SharpCompress 能否剔除：SDK 压缩面实测与 zlib/LZMA/bzip2/IMGDIFF2 替换裁决"
description: "对 .NET 11 SDK 压缩能力面的反射实测与探针比对，裁定 SharpCompress 各用途（zlib、TotalIn、LZMA、bzip2、归档层、IMGDIFF2 type-2 字节保真）的可替换性；确认 type-2 仅来自厂商补丁、BCL 无法字节复现，列出 A/B/C/C′ 四方案与两个未决业务问题。"
status: "active"
created_at: "2026-12-09T19:41:34.603Z"
updated_at: "2026-12-09T19:41:34.603Z"
content_hash: "2d613844e78def95733816207ce775de09e9a614b8b428a0713b16ac2bcb8bae"
source_paths:
  - "UotanStudio.Firmware/Formats/Diff/ImageDeltaPatch.cs"
  - "UotanStudio.Firmware/Formats/Diff/ImageDeltaBuilder.cs"
  - "UotanStudio.Firmware/Formats/Dat/DatReader.cs"
  - "UotanStudio.Tests/Firmware/ContainerFormatConformanceTests.cs"
session_ids:
  - "mnemon-review-v1-1b06f068-b880-4946-89fd-28c590f34da8"
memory_body_ids:
  []
---

# SharpCompress 能否剔除：SDK 26 压缩面实测与四个替换方案裁决

## 背景与目标

仓库中存在对 SharpCompress（0.50.12，MIT，纯托管，dll 2436 KB，nupkg 6.7 MB）的依赖，放弃/替换它的诉求是压缩依赖体积与维护面。本调查回答一个可判定的问题：**只用 .NET 11 SDK 的 `System.IO.Compression` / `System.Formats.Tar`，加上少量轻量包，能否覆盖 SharpCompress 的实际用途？** 结论是"不能完全覆盖"，且阻塞点与常被假设的位置不同。

## 实测环境

- 本机 `.NET 11.0.1` 运行时、SDK `11.0.101`；`ref` 程序集反射枚举 + 四组独立探针程序实跑（探针目录为 `%TEMP%\zlibprobe`，跑完已删除）。
- 参与比对的包版本：SharpCompress 0.50.12、SharpZipLib 1.4.2、Altemiq 2.0.0（**已是现有依赖**）。

## SDK 26 实际提供的压缩面（反射枚举 `System.IO.Compression.dll`）

`DeflateStream`、`GZipStream`、`ZLibStream`（含 `ZLibCompressionOptions`、`ZLibCompressionStrategy`）、`ZLibEncoder`/`ZLibDecoder`、`DeflateEncoder`/`DeflateDecoder`、`ZstandardStream`（含 `ZstandardEncoder`/`ZstandardDecoder`/`ZstandardDictionary`）、`BrotliStream`、`ZipArchive`；`System.Formats.Tar` 提供 tar。

**缺席**：bzip2、LZMA/XZ，以及 RAR/7z/ARJ/ACE/LZW 容器。

## 逐用途实测结论

| SharpCompress 用途 | SDK 覆盖 | 实测依据 |
| --- | --- | --- |
| zlib（`ZlibCompressor`） | ✅ | `ZLibStream` + `ZLibCompressionOptions`；级别 0/1/6/9 的 zlib 头分别为 `78 01`、`78 5E`、`78 9C`、`78 DA`，层级映射完整 |
| 成员边界 `TotalIn`（`DeflateReadStream`、zlib 串联遍历） | ✅ | 串联两个成员后 `ZLibDecoder.Decompress` 返回 `bytesConsumed=22`，恰等于首成员长度；`ZLibStream` 只解首成员 |
| LZMA（`Codecs/Lzma/*`，NTPi 使用） | ❌ SDK 侧 | 用 **Altemiq**（现有包，零新增）：三组样本输出与 SharpCompress **逐字节相同** |
| bzip2（`Bzip2Compressor`、`BinaryDeltaPatch` 的 BSDIFF40/BSDF2 三元组流） | ❌ SDK 侧 | 用 **SharpZipLib**：三组样本（7.5 KB / 16 KB / 4 KB 输入）输出 **逐字节相同**，160 / 52 / 678 B，sha 全等 |
| 归档层（`ArchiveBrowser`：RAR/7z/ARJ/ACE/LZW） | ❌ **无任何替代** | SDK 只有 `ZipArchive` 与 `TarFile` |

## 关键事实：IMGDIFF2 的 type-2 块不由本仓库生成

- [ImageDeltaBuilder.cs](UotanStudio.Firmware/Formats/Diff/ImageDeltaBuilder.cs) 的 XML 注释明确写着 *"this builder never emits DEFLATE-aware chunks"*：构建器**只发射 NORMAL（BSDIFF1）与 RAW 块**，默认 4096 块对齐，默认 `SelfVerify` 会把生成的容器回放到源镜像并与目标逐字节比较后才允许发布。
- 因此 **DEFLATE(type-2) 块只来自外部厂商增量 OTA 的 `.patch.dat`**。是否支持厂商 type-2 增量包是**业务决策**，不是压缩库的技术选择。
- [DatReader.cs](UotanStudio.Firmware/Formats/Dat/DatReader.cs) 的 `TargetHash` 校验覆盖的是**压缩后的字节**，这正是应用侧要求字节保真的依据：IMGDIFF2 的 DEFLATE 块把 `level`/`strategy` 存进补丁，应用端必须以相同参数产出相同字节流，组装镜像才能通过目标哈希校验。
- 相关 conformance 用例见 [ContainerFormatConformanceTests.cs](UotanStudio.Tests/Firmware/ContainerFormatConformanceTests.cs)（约第 169 行处的 type 2 夹具）。

## 硬缺口：BCL 无法复现 DEFLATE 字节

[ImageDeltaPatch.cs](UotanStudio.Firmware/Formats/Diff/ImageDeltaPatch.cs)（约 189 行）处的需求不是"能压缩"，而是"复现完全相同的字节"：

- 稀疏 8 KB 样本：SharpCompress 输出 **264 B**，BCL `DeflateStream` 的 `Optimal` 与 `SmallestSize` 均为 **259 B**，**字节不同**。代码注释同样记录"内置 level 6 输出 160 B，而补丁记录 87 B"。
- 该格式还需要 `CompressionStrategy.Filtered`/`HuffmanOnly`，而 SDK `DeflateStream` 只有 4 个 `CompressionLevel`，**没有 strategy 轴**。
- 结论：这个缺口无法通过换 API 绕过；要处理厂商 type-2 就必须保留能逐字节复现 zlib 的实现。

## 四个方案

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| **A：保留 SharpCompress** | 维持现状，仅补上 `UotanStudio.Compress/README.md` 例外一节缺失的边界门禁 | 成本最低，无功能变化 |
| **B：换轻量包** | zlib/`TotalIn` → SDK `ZLibStream`/`ZLibDecoder`；LZMA → Altemiq（零新增）；bzip2 → SharpZipLib；归档层与 IMGDIFF2 type-2 仍是取舍点 | 功能全保、包数净增 1（SharpZipLib） |
| **C：纯 SDK 剔除** | 需**显式拒绝** type-2 增量包与 RAR/7z/ARJ/ACE/LZW 归档（fail-loud，不得静默错解） | 丢 2 类能力；若再补 SharpZipLib 则"净收益为负" |
| **C′：vendor 源码** | 只把 SharpCompress 的 **zlib / bzip2 / LZMA 三个移植（MIT）** 复制进仓库，归档层不要 | 真正"剔除包"，字节保真天然满足（同一份代码），不引入新包 |

补充：SharpCompress 是 **MIT、纯托管**，且在当前 .NET 生态里几乎是 **NativeAOT 唯一可用**的多格式压缩实现（bzip2 与 LZMA 无 BCL 对应物），这与仓库"AOT 发布零新增裁剪警告"的硬性要求直接相关。

## 未决问题（决定方案走向）

1. **厂商 type-2 压缩感知增量 OTA 还要不要支持？** 需要 → 方案 C 出局（A/B/C′ 可行）；不需要 → 走 C 的显式拒绝路径。
2. **RAR/7z/ARJ/ACE/LZW 归档浏览还要不要？** 这决定归档层是否必须保留。
3. 与此决策无关的零风险清理：`DeflateReadStream` 已被确认为**死代码**，可直接删除。

## 验证边界（未执行）

- **未执行**仓库构建与现有测试套件、真实固件补丁样本上的端到端回归、NativeAOT 发布下的体积与裁剪验证。
- 结论仅基于反射枚举、四组探针实跑与三个包的实际调用；厂商 type-2 增量包在真实固件中的普遍性**未证实**。
