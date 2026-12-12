---
id: "6bc578f3-b0d4-4108-9d2a-8598221ad1a2"
title: "LZ4 转发结论：LZ4.Managed 缺 destSize/fillOutput，Lz4DestinationCodec 必须保留 vendored"
description: "回答“能否把 LZ4 全部转发到 LZ4.Managed”：1.11.2.1 的 IOutputDirective 只有 NotLimited/LimitedOutput，README 明列 destSize 未移植，无 *srcSizePtr 出参；EROFS/Payload LZ4DIFF 依赖单趟内联回退，二分模拟会改变字节导致索引失配与 SHA-256 校验失败。"
status: "active"
created_at: "2026-12-09T19:45:13.115Z"
updated_at: "2026-12-09T19:45:13.115Z"
content_hash: "3b4e5480eca7edd1cebb8d25855acc797163590aa53632c9c7961c194436505b"
source_paths:
  - "UotanStudio.Compress/Codecs/Lz4/Lz4DestinationCodec.Fast.cs"
  - "UotanStudio.Compress/Codecs/Lz4/Lz4DestinationCodec.High.cs"
  - "UotanStudio.Compress/Codecs/Lz4/Lz4BlockCodec.cs"
  - "UotanStudio.Firmware/Formats/Diff/Lz4DiffApplier.cs"
session_ids:
  - "mnemon-review-v1-3e0ba764-0ccc-4219-bb42-e299934df878"
memory_body_ids:
  []
---

# LZ4 全部转发到 LZ4.Managed 的可行性裁决（结论：不可行）

承接文档 8137bc9c-cbe0-4b11-9f51-188064d6906d（该文档处理的是 K4os vs LZ4.Managed 的**块层字节等价**）。本记录处理另一个问题：用户问“能否全部转发到 LZ4.Managed 库”。结论是**不能**，转发边界恰好卡在 `destSize`/`fillOutput` 语义上。

## 判定

| liblz4 C API | LZ4.Managed 1.11.2.1 | 仓库 vendored 实现 |
|---|---|---|
| `LZ4_compress_default`/`_fast` | `LZ4Codec.Compress(src, dst, acceleration)` | 已转发（`Lz4BlockCodec`） |
| `LZ4_compress_HC` | `LZ4Codec.CompressHC(src, dst, level, favorDecSpeed)` | 已转发（`Lz4BlockCodec`） |
| **`LZ4_compress_destSize`** | **无** | `Lz4DestinationCodec.Encode(..., algorithm:1)` |
| **`LZ4_compress_HC_destSize`** | **无** | `Lz4DestinationCodec.Encode(..., algorithm:2)` |

## 决定性证据

1. 包 README 第 206–211 行 `Not ported (yet)` 明确列出：“`destSize` / fill-output modes, and partial decompression”。
2. 反射 `LZ4.Managed.Internal.LZ4Fast+IOutputDirective`：只有两个实现 `NotLimited`、`LimitedOutput`，**没有 FillOutput**。二进制扫描 `destSize`/`fillOutput`/`limitedOutput` 字符串同名成员均为 0（内部枚举实际叫 `IOutputDirective`）。
3. HC 侧 `LZ4HC.Compress(..., bool favorDecSpeed)`、`LZ4HC.CompressWithStrategy(..., bool limit)` 的最后一个参数只是 limited/notLimited 二选一，**没有 `*srcSizePtr` 出参**——destSize 的“消费到哪停”语义无处表达。

## 为什么不能用二分逼近 `CompressBound` 模拟

destSize 的关键行为是“不超容量的前提下尽量多消费输入”，靠编码器内部单趟内联回退实现：

- Fast：`Lz4DestinationCodec.Fast.cs` 在字面量段超限时回退已写 token（`op--; goto _last_literals`），并在 `_last_literals` 里按 `lastRun = (olimit - op) - 1` 截断尾部（约 L219-225、L413-452）。
- High：`Lz4DestinationCodec.High.cs` 在 fill 模式先 `oend -= LASTLITERALS` 预留（约 L493-494），fill 时回写 `*srcSizePtr`。

用 `LZ4Codec.Compress` 对前缀二分，每轮都是全量重压，输出字节与真实 destSize 的单趟回退**不同**。同类差异已在 `Lz4BlockCodec.cs` 的 remarks 中记录（“it emits different bytes from the standard block encoder for the same input”）。后果：

- EROFS 的 pcluster 索引记录“该帧解码出的跨度”，字节不一致会让镜像索引与数据脱钩；
- Payload LZ4DIFF 的 SHA-256 校验会失败（`UotanStudio.Firmware/Formats/Diff/Lz4DiffApplier.cs` 约 L87-88）。

## 现状与规模

转发不是没做，而是按格式分流：

- `Lz4BlockCodec`（F2FS、SquashFS）早就直接调 `LZ4Codec.Compress`/`CompressHC`。
- 只有 EROFS（`ErofsCompression`/`ErofsBuilder`）与 Payload LZ4DIFF（`Lz4DiffApplier`）走 `Lz4DestinationCodec`，因为这两个格式必须“填满目标”编码。
- vendored 规模：`Lz4DestinationCodec*.cs` + `Primitives` 约 3051 行（High 1121 行、Primitives 600 行）。

## 可选路径与代价

| 方案 | 可行性 | 代价 |
|---|---|---|
| 上游 LZ4.Managed 增加 `FillOutput` 实现并透出 `*srcSizePtr` | 唯一干净方案 | 仓库现有 vendored 移植（5 个文件）正好是该移植的现成参考 |
| 用 `LZ4Codec.Compress` 二分逼近 | 不可行 | 字节与标准编码器不同 → EROFS 索引失配、LZ4DIFF SHA-256 必败 |
| 放弃 fill 语义，改“放不下就存原始块” | 语义退化 | EROFS 压缩率与 pcluster 跨度行为改变，需重跑 GKI 5.10.107 QEMU 互操作验收；`ErofsBuilder` 的 `FillEncoded`/`TryFill` 分支要重写 |

## 已知空白

`UotanStudio.Tests` 对 `Lz4DestinationCodec` 的引用数为 0 —— fill 分支没有直接单元测试覆盖，这是明显的验证空白（若后续动这部分代码，应先补测试）。
