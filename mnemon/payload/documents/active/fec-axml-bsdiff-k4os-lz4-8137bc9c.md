---
id: "8137bc9c-cbe0-4b11-9f51-188064d6906d"
title: "压缩/FEC/AXML/bsdiff 替换候选原型实测裁决：四个候选全部保留现有实现（纠正 K4os LZ4 字节差异误判）"
description: "承接 c5d33ce7 的 SPIKE 排序做原型实测收口：LZ4.Managed 与 K4os 非空块 231/231 字节一致（仅空输入差 1 字节，纠正此前 HC 等级差异误判）、仓库从无 K4os 引用；STH1123.ReedSolomon parity 一致但慢 20–100×；QuestPatcher.Axml 破坏字节级重打包；BsDiff 丢不可信输入防护。全部 KEEP，仅作 oracle。"
status: "active"
created_at: "2026-12-09T01:01:29.232Z"
updated_at: "2026-12-09T01:01:29.232Z"
content_hash: "d7f75bbcd758da3336f64b329dc47ea5eefc5b58b456b5387319d6702106e00c"
source_paths:
  - "UotanStudio.Compress/Codecs/Lz4/Lz4BlockCodec.cs"
  - "UotanStudio.Compress/Compressors/Lz4Compressor.cs"
  - "UotanStudio.Compress/UotanStudio.Compress.csproj"
  - "UotanStudio.Tests/UotanStudio.Tests.csproj"
  - "Directory.Packages.props"
session_ids:
  - "mnemon-review-v1-c3971323-8645-40b8-ae4d-44bd1cacc7f0"
memory_body_ids:
  []
---

# 压缩/FEC/AXML/bsdiff 替换候选原型实测裁决（承接 c5d33ce7）

本记录是文档 c5d33ce7-5057-409b-b61f-21c37b240fc8（仅按 README/API 质量排序、建议 SPIKE）的原型验证收口：把四个候选放进 %TEMP% 独立工程做字节级与性能实测，全部判定**保留仓库现有实现**。承接并修正 c5d33ce7 中被实测推翻的结论。

## 裁决总表

| 候选 | 实测结论 | 判定 |
|---|---|---|
| LZ4.Managed vs K4os.Compression.LZ4（块层） | 非空块 231/231 字节完全相同；唯一差异是空输入 | 保留 LZ4.Managed；K4os 块层无价值 |
| STH1123.ReedSolomon（AVB FEC） | parity 数学完全一致，但慢 20–100×、API 形态不匹配 | KEEP 仓库标量实现；仅作差分 oracle |
| QuestPatcher.Axml 等（AXML） | 真实样本无法字节复现，破坏字符串池顺序 | KEEP 仓库 AXmlWriter/Parser；仅借鉴错误信息 |
| BsDiff 等（bsdiff） | BSDIFF40 格式兼容，但丢失不可信输入防护 | KEEP apply/create；仅作互操作 oracle |

## 1. LZ4：纠正 c5d33ce7 的错误结论

c5d33ce7 记载「K4os 核心块 HC 块字节与 LZ4.Managed 在 3/6/9/12 级不同」——**实测证明这是错的**，根源是参数映射/调用条件不一致，并非真实字节差异。用 LZ4.Managed 1.11.2.1 与 K4os.Compression.LZ4 1.3.9 的 net11 程序集直接对比：

- 非空块 **231/231 全部字节完全相同**，覆盖等级 0,3,4,5,6,7,8,9,10,11,12，长度 1/15/255/1024/4096/65536/262144，以及重复/全零/伪随机三类数据。
- 唯一差异：**空输入**——LZ4.Managed 输出 1 字节（token），K4os 输出 0 字节。
- 帧级字节等价与 PartialDecode 跨库行为**未验证**（worker 未完成）；块路径结论确定。

「能否移除 K4os / 仅保留一个」的核实结论：仓库**从来没有 K4os 引用**——全仓 grep K4os 零匹配（.cs/.csproj/.props/.targets/.json/.md/.slnx），Directory.Packages.props 只声明 LZ4.Managed 1.11.2.1，PackageReference Include="LZ4.Managed" 仅 UotanStudio.Compress/UotanStudio.Compress.csproj 与 UotanStudio.Tests/UotanStudio.Tests.csproj 两处。K4os 只存在于本次 %TEMP% 原型工程（已清理）。「仅保留一个」的目标本就满足，无需改任何文件。分情形判定：替换 K4os 承担的块压缩→可以；严格 drop-in（含空输入）→不行，会多 1 字节；帧封装替换→帧头字段可能因选项不同，需单独钉测试。

## 2. AVB FEC（STH1123.ReedSolomon 2.1.0）

9/9 用例 parity 字节与仓库标量参考完全一致：roots=2,3,4 × 4096/8192/24576，含 1 MiB 多轮交错；擦除恢复也一致。但慢 20–100×（0.8–2.1s vs 8–71ms），API 是 int[255] 码字而非 Span<byte> 4096 字节块，交错需手工重组。

## 3. AXML（QuestPatcher.Axml 1.0.2 等）

5 个真实 AXML 上 QuestPatcher load/save 均无法字节复现：长度相同但首个差异在 offset 40 的字符串池偏移表，池顺序被遍历顺序重写。AxmlNet/AndroidXml/AlphaOmega 只能读不能写，丢失池顺序、typed value 原字节与资源 ID。

## 4. bsdiff（BsDiff 1.1.0 等）

BSDIFF40 往返通过（16384B 精确还原），头格式与仓库 ReadNumber 布局兼容。但三个库的异常处理都是裸 EndOfStreamException/BZip2Exception，没有仓库的 maximumOutputBytes 预检、控制项上限、CT、原子输出、BSDF2/Brotli 变体。

## 综合判定

四个候选的共同特征：数学/格式层面正确，但工程契约层面不合格（FEC 慢且形态不匹配、AXML 破坏字节级重打包、bsdiff 丢不可信输入防护、LZ4 空输入差 1 字节）。没有任何包值得替换现有实现。唯一明确行动项：确认 LZ4.Managed 是块层唯一实现（仓库已满足）；若 K4os 还承担帧/legacy 路径则逐路径验证，不一刀切。

## 验证边界与环境

- 本机 SDK 10.0.404 的 NuGet.Protocol.dll 损坏（PE 无元数据），普通 dotnet restore/build 不可用；原型用直接 csc 编译或复制修复的 SDK 副本完成。
- 仓库最终构建与 NativeAOT publish 未执行：global.json 要求 11.0.100 而系统未装对应 SDK。
- 原型工程在 %TEMP%（UotanProtoLz4/Axml/Fec/Bsdiff 等）独立运行；五个原型目录已删除，残留一个被进程占用的 %TEMP%/dotnet-local-root SDK 副本（不在仓库内）。
- 仓库未被本次验证修改：git status 始终为先前存在的 M Directory.Packages.props 与 ?? UotanStudio.Desktop/Properties/。
