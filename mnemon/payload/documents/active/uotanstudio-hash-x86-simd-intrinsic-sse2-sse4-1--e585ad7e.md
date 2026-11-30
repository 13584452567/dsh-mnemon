---
id: "e585ad7e-a681-4e0a-aead-6847a7c1fbc4"
title: "UotanStudio.Hash 显式 x86 SIMD intrinsic 内核：SSE2/SSE4.1/SSE4.2/AVX2 分派与检测"
description: "新增四条显式 x86 intrinsic 内核、分派顺序与 pmovzxbd/vpmovzxbd 扩宽；Sse41/Sse42 枚举值追加兼容持久化设置；检测基于运行时 IsSupported 而非 lscpu；禁用 intrinsic 验证回退；构建/测试/NativeAOT 证据与未验证边界。"
status: "active"
created_at: "2026-11-29T15:54:29.201Z"
updated_at: "2026-11-29T15:54:29.201Z"
content_hash: "98290c0cce62d525e5891597f6151cbc5b925caa154e6520cb08b8fb9bde3132"
source_paths:
  - "UotanStudio.Hash/Simd/SimdOps.cs"
  - "UotanStudio.Hash/Simd/SimdIsa.cs"
  - "UotanStudio.Hash/Simd/SimdCapabilities.cs"
  - "UotanStudio.Tests/Firmware/SimdOpsEquivalenceTests.cs"
  - "UotanStudio/Services/HardwareAcceleration/HardwareAccelerationService.cs"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio/Locale/Settings.resx"
  - "UotanStudio/Locale/Settings.zh-CN.resx"
  - "UotanStudio.Hash/README.md"
  - "UotanStudio.Hash/AGENTS.md"
session_ids:
  - "mnemon-review-v1-d298bc7c-9ff2-4a19-b7f3-54b7d9126e73"
memory_body_ids:
  []
---

# UotanStudio.Hash 显式 x86 SIMD intrinsic 内核：SSE2 / SSE4.1 / SSE4.2 / AVX2

承接硬件加速能力线（相关文档 `cb30998d-8c7a-49e5-92dd-f1cf6aabf21f` 记录的是设置页下拉框逻辑）。本轮在 `UotanStudio.Hash.Simd` 新增四条显式 x86 intrinsic 内核，并把 SSE4.1、SSE4.2、AVX2 登记为可检测、可选择、可降级的指令族。本文记录架构决策、兼容性约束、检测/排障结论与验证证据，供后续改动 SIMD 分派或设置页时参考。

## 1. 新增内核与分派顺序

- `SimdKernel` 新增 `Sse2`、`Sse41`、`Sse42`、`Avx2`，各自实现 Xor、XorConstant、SumBytes、XorFoldWords 四个原语；尾部统一交回原有标量循环。
- 扩宽策略：SSE4.1 / SSE4.2 用 `pmovzxbd` 扩宽字节后累加；AVX2 用 `vpmovzxbd` 扩宽两个 128 位半块。
- `SelectKernel` 分派优先级（宽到窄）：Vector512(AVX512/AVX10) → Avx2 → Sse42 → Sse41 → Sse2 → Vector256 → Vector128 → PortableVectors → Software。显式 intrinsic 内核排在通用定宽向量之前。
- `IsKernelUsable` 分别绑定 `Sse2.IsSupported` / `Sse41.IsSupported` / `Sse42.IsSupported` / `Avx2.IsSupported`。
- `SimdCapabilities` 同步 Isa↔Kernel↔BlockWidth 映射、`DetectSupported()` 探测位和诊断名称（追加 Sse42、Sse41）。

## 2. 枚举值兼容性（不可插入、只能追加）

`SimdIsa.Sse41 = 1 << 14`、`Sse42 = 1 << 15` 追加在 `RiscVVector = 1 << 13` 之后，保留所有既有枚举值，以兼容已持久化的设置值。后续新增 ISA 同样只能取更高的空位。

## 3. 检测依据与「只报 SSE2」排障

- 检测依据是运行时 `Sse41.IsSupported` / `Sse42.IsSupported` / `Avx2.IsSupported`，不是 CPU 的 `lscpu` 标志。本机探测为 `...Sse2|Avx2|Sse42|Sse41|Avx512`。
- 若某机仍只报告 SSE2，说明运行环境通过 `DOTNET_EnableAVX2=0`、`DOTNET_EnableHWIntrinsic=0` 或 CPUID 屏蔽关闭了硬件 intrinsic，而非 CPU 不支持；此时这些内核按设计回退到标量路径。
- 仓库配置检索未发现任何运行时禁用 AVX2 的设置（0 匹配）。

## 4. 回退验证操作（可复用）

分别用 `DOTNET_EnableAVX2=0` 与 `DOTNET_EnableHWIntrinsic=0` 在独立进程跑 SIMD 等价性测试，两次均 184/184，用以证明显式内核之外的回退路径有效。设置页新增 SSE4.1 / SSE4.2 目标（两份 resx + `LocaleKeySets`），AVX2 目标沿用旧项但落到专用 intrinsic 内核。

## 5. 验证证据

| 检查 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.slnx -c Debug`（全量） | 0 警告 0 错误 |
| `dotnet format` whitespace / style | 通过 |
| SIMD 等价性测试 | 184/184 |
| 固件命名空间 | 4534/4534 |
| HashBoundaryGuard | 5/5 |
| 架构门 | 30/30 |
| 禁用 intrinsic 的两次 SIMD 跑 | 各 184/184 |
| `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained` | exit 0，exe 174,185,984 字节 |
| AOT/裁剪警告 | 既有 Avalonia/Dock XAML trampoline IL2026，与本次 Hash 改动无关 |

吞吐探针（1 MiB 缓冲，仅供参考，非正式基准）：AVX2 12.4、SSE4.1 10.4、SSE4.2 8.4、SSE2 7.5、标量 2.2 GB/s，各路径校验和一致。早期探针曾因源/目标长度不一致报错，已修正后重跑。

## 6. 未验证边界

- 设置页实际点击交互未做人工验证。
- 吞吐数据来自临时探针，未纳入正式基准。

## 7. 相关文档与来源

- 相关文档：`cb30998d-8c7a-49e5-92dd-f1cf6aabf21f`（硬件加速下拉框：可靠 SIMD 实现枚举与即时生效）。
- 来源：`UotanStudio.Hash/Simd/SimdOps.cs`、`UotanStudio.Hash/Simd/SimdIsa.cs`、`UotanStudio.Hash/Simd/SimdCapabilities.cs`、`UotanStudio.Tests/Firmware/SimdOpsEquivalenceTests.cs`、`UotanStudio/Services/HardwareAcceleration/HardwareAccelerationService.cs`、`UotanStudio/Locale/LocaleKeySets.cs`、`UotanStudio/Locale/Settings.resx`、`UotanStudio/Locale/Settings.zh-CN.resx`、`UotanStudio.Hash/README.md`、`UotanStudio.Hash/AGENTS.md`。
