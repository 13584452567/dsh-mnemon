---
id: "c4694557-20f9-4e43-be73-d0682994ffa9"
title: "bzip2 编解码性能基准与 SIMD 可行性裁定（探针实测）"
description: "bzip2 跨实现性能基线（SharpZipLib/SharpCompress/libbz2）、插桩失真教训、编解码阶段分解与 SIMD 探针的负结果裁定。"
status: "active"
created_at: "2026-12-10T21:14:16.051Z"
updated_at: "2026-12-10T21:14:16.051Z"
content_hash: "625b585035f34b2a3eddb0f8b01937542b99838ac0e7a9bd399df1ee2fc86401"
source_paths:
  - "UotanStudio.Compress/AGENTS.md"
  - "UotanStudio.Compress/README.md"
  - "UotanStudio.Benchmarks/AGENTS.md"
session_ids:
  - "mnemon-review-v1-0aecb73e-64b5-43b7-9167-61025eb62746"
memory_body_ids:
  []
---

# bzip2 编解码性能基准与 SIMD 可行性裁定（探针实测，2026-12-11）

## 目标

判断 `UotanStudio.Compress` 体系内 bzip2 编解码是否有值得做的 SIMD/快路径优化，并建立可信的跨实现性能基线（SharpZipLib 1.4.2 / SharpCompress 0.50.12 / 官方 bzip2 1.0.8 libbz2）。

## 基准环境

- 探针目录：`%TEMP%\uotan-bzip2-bench`（`harness` 宿主 + `sharpziplib-vendored` 插桩副本 + `sharpziplib-clean` 干净副本 + `corpus`），符合"夹具放 %TEMP% 用后删除"的仓库纪律。
- .NET SDK 11.0.101（本机 SDK 目录 `C:\Program Files\dotnet\sdk\11.0.101`），语料 8 MiB 与 4 MiB 两种规模（text / executable / source / random / zerofill），每项多轮取样 + 预热。
- 关键文件：`sharpziplib-clean/BZip2/BZip2OutputStream.cs`、`BZip2InputStream.cs`、`Checksum/BZip2Crc.cs`；harness 侧 `Phases.cs`、`DecodePhases.cs`、`EndToEnd.cs`、`SortProbes.cs`、`SimdPrototypes.cs`、`Codecs.cs`。

## 方法论教训（最重要的一条）

**在待测源码树里直接插计时探针会同时破坏性能与输出等价性。**

- 插桩副本在 text 语料上压缩输出 235060 B，而官方 libbz2 与 CLI 均为 **352224 B**；decode 侧还把 `Read` 路径改成了逐字节 `ReadByte()` 循环。
- 换成未改动的 `sharpziplib-clean` 后，5 个语料的输出大小与官方**逐个完全一致**：text 352224 / executable 46195 / source 318828 / random 8425771 / zerofill 48。
- 同一语料 text 的压缩速度从插桩树的 3.92 MiB/s 变回 7.21 MiB/s —— 插桩数据必须整体作废，不得进入结论。

**结论**：性能探针必须观测外部（包装器/进程内聚合计时），或至少在独立干净副本上复测；任何"压缩比异常"都应先怀疑被测副本已被改坏，而不是先相信性能结论。

## 测量口径：进程级 CLI 与常驻 libbz2 都要保留

- 官方 `bzip2` CLI 以独立进程调用，含进程启动与临时文件 I/O；常驻进程内 libbz2 剔除了这部分开销。
- 实测二者并不单调：text 上 CLI 压缩 **12.43 MiB/s** 高于常驻 libbz2 的 **9.76 MiB/s**，而解压侧相反（CLI 56.61 vs 常驻 76.72 MiB/s）。
- 因此单一口径不可作为"官方基线"，对比必须两套口径并列。

## 干净源码树实测（已确认部分）

8 MiB 语料，text：

| 实现 | 压缩 MiB/s | 解压 MiB/s | 输出字节 |
| --- | --- | --- | --- |
| SharpZipLib 1.4.2（clean） | 7.21 | **64.88** | 352224 |
| SharpCompress 0.50.12 | 6.55 | 55.17 | 352224 |
| 官方 bzip2 1.0.8（进程级 CLI） | **12.43** | 56.61 | 352224 |
| 官方 libbz2（常驻进程） | 9.76 | 76.72 | 352224 |

- 压缩比无差异（四者字节全同）；差异只在速度。解压侧 SharpZipLib 领先两个官方口径中的 CLI，但与常驻 libbz2 仍有约 15% 差距。
- 常驻 libbz2 其余语料（8 MiB）：executable c=2.94 / d=73.65 / 46195 B；source c=10.31 / d=81.86 / 318828 B；random c=5.99 / d=14.08 / 8425771 B；zerofill c=123.62 / d=373.34 / 48 B。
- 8 MiB 规模下其余语料的托管实现矩阵在本次会话结束时**尚未跑完**，不可引用为已完成数据。

## 正确性交叉验证

4 MiB 语料上 SharpZipLib 1.4.2 / SharpCompress 0.50.12 / 官方 1.0.8 三向互解：`FAILURES=0`（含 random 与 zerofill）。
- 已知差异：zerofill 上官方输出 **48 B**，而 SharpZipLib / SharpCompress 均输出 **376 B**（互解通过，仅体积不同）；random 上三者均为 4213180 B。

## 阶段分解（决定优化优先级）

编码侧（8 MiB，插桩前的标量版本）：**块排序占 91–97%**，RLE 预扫描仅占 **1.6–4%**。因此把 RLE 预扫描向量化在结构上不可能带来端到端收益。

解压侧（阶段计时，`DecodePhases`）：

| corpus | total ms | MTF ms | MTF % | 逆 BWT ms | 逆 BWT % | other % |
| --- | --- | --- | --- | --- | --- | --- |
| text | 184.3 | 30.0 | 16.3% | 14.7 | 8.0% | 75.7% |
| executable | 189.2 | 9.7 | 5.1% | 12.1 | 6.4% | 88.5% |
| source | 153.7 | 24.2 | 15.7% | 11.6 | 7.6% | 76.7% |
| random | 655.6 | 326.5 | 49.8% | 18.0 | 2.7% | 47.5% |
| zerofill | 81.7 | 0.2 | 0.2% | 0.4 | 0.5% | 99.3% |

**逆 BWT 只占 2.7–8%** —— 这是对"SIMD 逆 BWT"最直接的否定依据。

"other" 的定位：`BZip2InputStream.Read` 是逐字节调用 `ReadByte()` 的循环，`ReadByte` 内部再做一次状态机 switch。这解释了 47–99% 的占比，也是解压侧最大的单点开销，优先级远高于逆 MTF 的向量化。

## SIMD / 快路径探针结果

| 探针 | 局部收益 | 裁定 |
| --- | --- | --- |
| 逆 MTF 搬移（Vector256） | 2.43× | 局部有效，但目标阶段仅占解压 2.7–8%，端到端不可感知 |
| CRC 批量喂入 | 7.49× | 局部有效，占比小 |
| 桶计数展开 | 1.38× | 有效，但属排序边缘开销，seq 91–97% 主体未动 |
| **向量化 RLE 快路径（端到端）** | **0.76–1.03×** | **负结果：更慢且输出不等价** |

负结果的两点根因（可复用）：
1. 该"快路径"的设计是"先向量扫描 run，再把每个 run 逐字节喂回原 `WriteByte`"，主循环开销并未消除，只增加了一次预扫描。
2. run 上限实现为 254 而格式为 255，导致输出字节不一致 —— 任何快路径都必须先通过"与原实现逐字节相同"的门禁，再谈速度。

## 平台细节（.NET 10 / Vector256 可移植面）

- `Avx2.ExtractMostSignificantBits` 只存在于 x86 专用类型；通用写法为 `Vector256.Equals(...).AsByte()` + `Avx2.MoveMask`。
- 本机 .NET 10 的 `Vector256<byte>` 缺少 `CopyTo`、`GetElement` 等可移植 API（编译期 CS1929 / CS1061）。安全策略：AVX2 可用时走 `MoveMask`，否则直接退回标量循环，不做可能不等价的降级。

## 后续建议

1. 先做解压 `Read` 的批量读取（一次填满目标 buffer，绕开逐字节 `ReadByte` 状态机），这是最大且低风险的单点收益。
2. 编码侧若继续投入，只能针对块排序主体，RLE 预扫描与桶计数的边际收益不值得。
3. 任何性能结论必须附"输出字节与 libbz2 一致"的等价性证据；基准禁止在待测源码树内插桩。
4. 完整 8 MiB 多语料托管实现矩阵与两套官方口径的全表仍未完成，需在干净树与常驻 libbz2 上补齐后再出报告。

## 相关文档

- bzip2 库选型与字节保真（SharpCompress 能否剔除）见文档 `a457e9fe-c499-4b11-a4d2-1b697e76e7ca`（"SharpCompress 能否剔除：SDK 压缩面实测与 zlib/LZMA/bzip2/IMGDIFF2 替换裁决"），本文只补性能与 SIMD 维度。
