---
id: "e5070390-4ad5-44e6-ba9d-16a75cae3ee4"
title: "UotanStudio SIMD 加速审计：Adler32 续算负数取模缺陷、AVX10 零使用与验证缺口"
description: "只读 SIMD 审计结论：Adler32 续算 a1=0 时负数取模写坏 DEX/ART/DTBO 校验和（实测确认）、AVX10 仅登记零运算调用、PCLMULQDQ/GFNI/VNNI 本机支持但零用、SimdOps 调用面窄且 ProcessIsaCeiling 管不到算法级 SIMD、NV12 零测试与无进程级 ISA 回退脚本。"
status: "active"
created_at: "2026-11-30T13:50:29.036Z"
updated_at: "2026-11-30T13:50:29.036Z"
content_hash: "1f1239dd1f9db8dff9618944cfeaa20f7fd4436809e7f80b7a095f8a2b2cff89"
source_paths:
  - "UotanStudio.Hash/Adler32/Adler32.cs"
  - "UotanStudio.Hash/Simd/SimdOps.cs"
  - "UotanStudio.Hash/README.md"
  - "UotanStudio.Hash/AGENTS.md"
  - "UotanStudio.Tests/Firmware/Net11HashTests.cs"
  - "UotanStudio.Tests/Firmware/SimdOpsEquivalenceTests.cs"
  - "UotanStudio.Media/Decoding/Nv12ToBgraConverter.cs"
  - "UotanStudio.Firmware/BootSecurity/Avb/AvbFecCodec.cs"
  - "VERIFICATION.md"
session_ids:
  - "mnemon-review-v1-2a46ecf1-79a8-4dfc-b313-f62ade55fe2a"
memory_body_ids:
  []
---

# UotanStudio SIMD 加速审计（只读审计结论）

本轮是一次**只读审计**：精读 12 个 SIMD/相关文件、2 个 SIMD 测试、相关 AGENTS.md 与 VERIFICATION.md，并在本机 .NET 11（X64，AVX-512 机器）实跑 intrinsic API 面探针与 Adler32 边界探针。审计者未修改任何项目文件（工作区里的大量改动来自并行会话，原样保留）；临时探针已清理。本文记录可复用的审计结论与证据，供后续 SIMD / 校验和优化参考。

相关文档：`cb30998d-8c7a-49e5-92dd-f1cf6aabf21f`（硬件加速下拉框枚举与即时生效）、`e585ad7e-a681-4e0a-aead-6847a7c1fbc4`（显式 x86 intrinsic 内核的新增）。那两篇记录「怎么实现」，本篇记录「现状审计与缺口」。

## 1. 总体结论

| 维度 | 评价 |
| --- | --- |
| 实现正确性 | 架构设计扎实，但发现 1 个实测确认的正确性缺陷（Adler32 续算取模为负） |
| 应用充分性 | 门面本身完整，但实际调用面很窄；多个热点算法各自为政、不受统一上限控制 |
| AVX10 | 已登记但零实际使用；算力实际来自 `Vector512<T>` 的 JIT 降级 |
| 可新增指令 | 本机具备 GFNI / VPCLMULQDQ / AVX-VNNI 等硬件能力，项目一条都没用 |
| 验证覆盖 | 逐内核等价测试较好；但无进程级 ISA 强制回退测试、NV12 零测试 |

## 2. AVX10：登记完整、使用为零、逻辑自洽但无专属指令

已登记位置：`SimdIsa.cs:42`（`Avx10 = 1 << 5`）、`SimdCapabilities.cs:182`（检测 `Avx10v1/v2` / `.V512`）、`SimdCapabilities.cs:110`（Vector512 内核映射为 Avx10）、`SimdOps.cs:189,289,318,556`（DispatchOrder / KernelOf / IsKernelUsable / SelectKernel）、`HardwareAccelerationService.cs:118,195,222` 与 `LocaleKeySets.cs:3602`（设置页条目与中英资源）、`SimdOpsProcessCeilingTests.cs:61`（宽度断言）。

但全仓库对 `Avx10v1.*` / `Avx10v2.*` 的调用**只有 `IsSupported` 检测，没有任何运算 intrinsic**。`KernelOf(Avx10)` 返回 `SimdKernel.Vector512`（`SimdOps.cs:289`），所以所谓 AVX10 支持实际是「把 AVX10 CPU 当作可运行 512 位向量的机器，让 JIT 用 `Vector512<T>` 降级」。设计合理（AVX10 是融合 ISA，`Vector512<T>` 在 AVX10 机器上自然发射 AVX10 编码），但：

1. AVX10 引入的新指令一条都没用：`Reciprocal14`、`Reduce`、`V512.Compress/Expand`、`LeadingZeroCount`、`MinMax` 等（.NET 11 已暴露）。
2. 本机无法验证：`Avx10v1.IsSupported=False`、`Avx10v2.IsSupported=False`、`Avx10v1.V512=False`（本机为 AVX-512F/BW/DQ/VBMI/VBMI2 机器），本机跑的是 AVX-512 路径。
3. 文档措辞（`Hash/README.md:36`、`SimdOps.cs:11` 类注释）把「AVX10 内核」说成独立内核，易让维护者误以为存在专属实现；实际只是准入条件。更准确的说法是「Vector512 在 AVX10 机器上由 JIT 降级发射」。

## 3. 正确性缺陷（实测确认）：Adler32 续算 C# 负号取模 —— 高优先级

**位置**：`UotanStudio.Hash/Adler32/Adler32.cs:183-186`

```csharp
var carry = (long)(previousResult & 0xFFFF) - 1;   // a1 == 0 时 carry == -1
var low  = ((added & 0xFFFF) + carry) % Mod;       // a2 == 0 时 (-1) % 65521 == -1（C# 保留符号）
var high = ((added >> 16) + (previousResult >> 16) + (long)data.Length * carry) % Mod;  // 可能为负
return (uint)((high << 16) | low);                 // -1 的低位全 1 污染整个返回值
```

Adler32 的 `a` 是模 65521 的数，`a == 0` 是完全合法的状态。`a1=0` 时 `carry=-1`；若本段 `a2` 也落在 0，`low=-1`，OR 后结果为 `0xFFFFFFFF`；即使 `a2!=0`，长数据下 `data.Length * (-1)` 也会让 `high` 变负，产生错误高半部。

独立标量参考实测（构造 prefix/suffix 使 `a1=a2=0`）：

| 场景 | 期望 | 实际 |
| --- | --- | --- |
| a1=0, a2=0, 257 B | `0x0EFFFFF0` | `0xFFFFFFFF`（错） |
| a1=0, 70000 B 后缀 | `0x68A5347D` | `0x68B4347D`（错） |
| 普通值 | 一致 | 一致 |

**影响面**：续算重载被真实落盘路径使用 —— `AndroidMeta/Art/ArtData.cs:160,200`（ART 校验）、`Dex/DexWriter.cs:511`（DEX 分块 checksum）、`DeviceTree/Dt/DtboFiles.cs:461`（DTBO zlib 块）。触发概率约 1/65521 每续算点，分块多时累积风险上升，且会静默写坏校验和。

**现有测试为何漏掉**：`UotanStudio.Tests/Firmware/Net11HashTests.cs:57` 的 seed 用 37 字节固定数据，`a1` 远离 0；未覆盖 `a1=0` 的合法打包值。

**修复方向**：把 `carry` 改为非负模值 `carry = a1 == 0 ? Mod - 1 : a1 - 1`（值域 `[0, 65520]`），后续 `% Mod` 全部在正数域进行；`data.Length * carry` 用 `long` 承载安全（< 2^48）。同时补 `a1=0 / a2=0 / 长数据` 三组已知答案向量。

## 4. 其余内核静态审查：未发现等价性缺陷

- `SimdOps` 的 Xor / SumBytes / XorFoldWords 各内核尾部统一走标量循环，位等价设计正确；`Vector512.Widen` 链无溢出。
- Adler32 各宽度内核的 `pmaddubsw` 饱和界论证正确（32 B 块最大对和 16065，64 B 块 32385，均 < 32767）。
- AVB FEC 的 nibble-split GF 乘（`AvbFecCodec.cs:78-117`）在 SSSE3/AVX2/AVX512BW/AdvSIMD 上等价，`AvbFecVectorMultiplicationTests` 逐系数逐长度钉住标量参考。
- NV12 的 AVX2/Vector128/标量三级循环边界（`width-8`、`width-4`）正确；色度插值有 `rowStride` 界限保护（`Nv12ToBgraConverter.cs:327-343`）。
- 原生内核设计完善：W^X 双别名映射（`ExecutableCodePage.cs:122-155`）、发射后自检+失败回退、LoongArch 对齐头剥离均有真机验证记录（`VERIFICATION.md:21-22`）；但 `/proc/cpuinfo` 回退解析缺少长度校验，RISC-V 自测只跑 1024 字节（整数倍），而生产会把任意长度直接传给内核（小缺口）。

## 5. 应用充分性：门面调用面窄，热点算法绕过统一门面

`SimdOps` 门面在全仓库生产代码的调用只有：3 个字节校验和 `ByteSum8/16/32`（各 1 处）、`WordXor16LittleEndian`（1 处）、厂商流密码 `AesCfb128`（3 处）及 `OpsEntryStreamCipher`/`OpsDecryptor`/`OnePlusOpsFormatHandler` 的 XOR（各 1–2 处）。

`Adler32`、`Crc32c`、`Crc32Register`、`AvbFecCodec`、`Nv12ToBgraConverter`、`BinaryDeltaPatch`、`XzBlockFilters`、`WordSum32LittleEndian` 都各自写 `IsSupported` 分支。`Hash/README.md:40` 明确登记为例外，但带来三条实际后果：

1. `ProcessIsaCeiling` 管不到它们 —— 用户设置页选「降级到 SSE2」后这些算法仍跑 AVX2/AVX-512，UI 显示与真实行为不符。README 第 40 行承认此限制。
2. 业务项目自行写 `Vector.IsHardwareAccelerated` 分支（`BinaryDeltaPatch.cs:110`、`XzBlockFilters.cs:120+`、`WordSum32LittleEndian.cs:77`），与 `Hash/AGENTS.md:20`「新增字节块运算先扩展 Simd/，不要在业务项目里各自写分支」有张力；但 README 已把它们列为可移植 `Vector<T>` 例外，属已知豁免而非新违规。
3. `Vector<byte>.Count` 实测为 32，但 `VERIFICATION.md:16` 记录 ARM64 上 SVE 硬件存在却仍只有 128 位 —— SVE 路径没有真正拿到更宽吞吐。

## 6. 测试与验证缺口

- **逐内核等价测试良好**：`SimdOpsEquivalenceTests.cs:23-28` 覆盖 0/1/…/300000 共 33 个长度 × 全部 11 个枚举内核 × 4 个原语 + 两个回退开关；`SimdOpsProcessCeilingTests.cs` 覆盖上限语义。
- **不支持的内核静默回退标量**（测试 remarks 自认，`SimdOpsEquivalenceTests.cs:15-19`）—— 在 AVX2 缺失的机器上，AVX2 用例与标量用例跑同一条代码，属「假绿」。
- **仓库内无任何 `DOTNET_EnableAVX2=0` / `DOTNET_EnableHWIntrinsic=0` 实验脚本**（grep 0 结果）；`VERIFICATION.md:69` 声称做过「禁用 AVX2/AVX512、禁用全部硬件内建路径各 35/0/0」，只有文字记录，无法复现。（注：另一篇文档 `e585ad7e...` 记录过人工执行这两条开关各得 184/184，但未固化为脚本。）
- **NV12 零测试**：`UotanStudio.Tests` 中 `Nv12ToBgra` 命中 0；`Media/AGENTS.md:38` 明确承认测试已删除。该文件用裸指针 + `Unsafe.ReadUnaligned`，是风险最高的无守护 SIMD 代码。
- **Adler32 续算 `a=0` 边界未覆盖**（见第 3 节）。

## 7. 可新增的硬件加速指令（本机实跑 .NET 11 intrinsic 反射探针）

| 指令族 | .NET 11 API | 本机支持 | 项目现状 | 建议用途 |
| --- | --- | --- | --- | --- |
| PCLMULQDQ / VPCLMULQDQ | `Pclmulqdq` / `.V256` / `.V512` | 全部 True | 零使用 | CRC32/CRC32C 折叠：`Crc32c.cs:60-84` 当前逐 4 字节 crc32，可用 128/256-bit 无进位乘一次折叠数十字节 |
| GFNI | `Gfni` / `.V256` / `.V512` | 全部 True | 零使用 | AVB FEC GF(2^8) 乘：`AvbFecCodec.cs:78-117` 当前 2×shuffle+移位+mask，`GaloisFieldMultiply` 一条替代 |
| AVX-VNNI | `AvxVnni`（Int8/Int16） | True（V512 False） | 零使用 | NV12 YUV→RGB 的 pmaddubsw 模式可由 `vpdpbusd` 代替 |
| AVX-512 VBMI / VBMI2 | `Avx512Vbmi` / `Vbmi2` | True | 仅通过 `Vector512.Shuffle` 隐式使用 | AVB FEC 64 B 块 vpermb 已隐式受益，可显式化 |
| BMI1 / LZCNT / POPCNT | `BitOperations.TrailingZeroCount` 等 | True | 隐式使用（`Crc32Register.cs:191,285`） | 已由 JIT 降级到位，无需改动 |
| AVX10.1 / 10.2 | `Avx10v1` / `Avx10v2`（含 .V512） | False（本机） | 仅检测/枚举 | 见第 2 节 |
| SHA（x86） | 无（本机 `Sha` 类型不存在） | N/A | — | 摘要走 BCL，x86 无 SHA 扩展可用 |
| TensorPrimitives | `System.Numerics.TensorPrimitives` | 存在 | 零使用 | 面向浮点张量；本项目 SIMD 全在整数/校验和域，不适用，无需引入 |

两个 VERIFICATION.md 已登记但未实现的方向（`VERIFICATION.md:118-119`）：LoongArch `crcc.w.*.w` 与 crc32c_le 语义不匹配 → 维持查表；RISC-V Zbc `clmul` 折叠未推导 → 维持 slice-by-8。

## 8. 优先级建议（按价值/风险排序）

1. 修 Adler32 续算负数取模 bug（正确性，影响落盘 DEX/ART/DTBO 校验和）+ 补 `a1=0` 测试向量。
2. CRC32/CRC32C 引入 PCLMULQDQ/VPCLMULQDQ 折叠 —— 本机全支持、收益最大、有逐位参考测试可守护。
3. AVB FEC 引入 GFNI 乘法 —— 现有逐系数等价测试可直接守护替换。
4. 补进程级 ISA 强制回退实验脚本（`DOTNET_EnableAVX2=0` / `DOTNET_EnableHWIntrinsic=0`），让逐内核「假绿」变成真验证。
5. 恢复 NV12 测试（至少向量路径 vs 标量路径双实现对照），再用 VNNI 优化。
6. 让 `ProcessIsaCeiling` 覆盖算法级 SIMD，或至少在设置页 UI 明确标注「降级仅对字节块原语生效」。
7. 目标机器出现 AVX10 后再评估专属指令；当前把 README 措辞改为「Vector512 在 AVX10 机器上由 JIT 降级发射」更准确。

## 9. 未验证边界（不得写成「已通过」）

- AVX10 指令（本机不支持）。
- ARM SVE 实际吞吐（文档记录仍 128 位）。
- LoongArch/RISC-V 原生内核（仓库外真机验证，本次未重跑）。
- GFNI/VNNI 的实际加速比（只确认硬件与 API 可用性，未做 BenchmarkDotNet 实测）。

## 10. 主要来源路径

`UotanStudio.Hash/Adler32/Adler32.cs`、`UotanStudio.Hash/Simd/{SimdOps,SimdIsa,SimdCapabilities,ExecutableCodePage}.cs`、`UotanStudio.Hash/{README.md,AGENTS.md}`、`UotanStudio.Hash/{Crc32c,Crc32Register}/`、`UotanStudio.Hash/Sums/WordSum32LittleEndian.cs`、`UotanStudio.Firmware/BootSecurity/Avb/AvbFecCodec.cs`、`UotanStudio.Media/Decoding/Nv12ToBgraConverter.cs`、`UotanStudio.Firmware/OtaDelta/Diff/BinaryDeltaPatch.cs`、`UotanStudio.Compress/Codecs/Xz/XzBlockFilters.cs`、`UotanStudio.Compress/Compressors/LzopCompressor.cs`、`UotanStudio.Firmware/AndroidMeta/{Art/ArtData,Dex/DexWriter}.cs`、`UotanStudio.Firmware/DeviceTree/Dt/DtboFiles.cs`、`UotanStudio/Services/HardwareAcceleration/HardwareAccelerationService.cs`、`UotanStudio/Locale/LocaleKeySets.cs`、`UotanStudio.Tests/Firmware/{Net11HashTests,SimdOpsEquivalenceTests,SimdOpsProcessCeilingTests}.cs`、`UotanStudio.Tests/AGENTS.md`、`UotanStudio.Media/AGENTS.md`、`VERIFICATION.md`。
