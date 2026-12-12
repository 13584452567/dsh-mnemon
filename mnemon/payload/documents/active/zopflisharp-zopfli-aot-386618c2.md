---
id: "386618c2-fa7a-4c70-91f0-59ca13a2eee2"
title: "ZopfliSharp 包替换评估：仓库无自实现 Zopfli，仅为兼容解压枚举（AOT/确定性/压缩率实测）"
description: "ZopfliSharp 0.1.0 针对本仓库的实测结论：NativeAOT 零警告通过、net11.0 可消费、三格式往返确定、压缩率优于 BCL 约 7%、默认 Iterations=15 在 1 MB 约 1.6 s；同时证明仓库中 CompressionFormat.Zopfli 只是 canCompress=false 的 gzip 解压兼容枚举，无可替换的自实现，并列出待用户裁决的 A/B/C 改造范围与实施前必须同步的仓库规则。"
status: "active"
created_at: "2026-12-10T18:24:30.328Z"
updated_at: "2026-12-10T18:24:30.328Z"
content_hash: "8083e0102cf570137195075b6033b9a7120e782404fab45c7c11780cbe191404"
source_paths:
  - "UotanStudio.Compress/Models/Definitions/CompressionFormats.cs"
  - "UotanStudio.Compress/Processor/Registry.cs"
  - "UotanStudio.Compress/CompressionService.cs"
  - "UotanStudio.Compress/README.md"
  - "UotanStudio.Firmware/Formats/BootImage/Components/BootCompressor.cs"
  - "UotanStudio.Firmware/Formats/BootImage/Components/RamdiskArchive.cs"
  - "UotanStudio.Mcp/Tools/CompressionToolFactory.cs"
session_ids:
  - "mnemon-review-v1-8ecdff93-c9e4-4ef5-b051-9e6487bb24ae"
memory_body_ids:
  []
---

# ZopfliSharp 替换"自实现"Zopfli 的可行性实测（2026-12-11）

调研问题（用户原话）：**"将目前自实现替换为 https://www.nuget.org/packages/ZopfliSharp 包体提供实现"**

## 结论

包本身可用，但**替换前提不成立**：仓库里没有任何 Zopfli 编码器的自实现可被替换。`CompressionFormat.Zopfli` 只是一个"仅解压、经 gzip 读取器解码"的兼容枚举值，`CanCompress=false`，压缩路径直接抛异常。因此正确动作是**新增编码能力**（并把 `CanCompress` 由 `false` 改为 `true`），不是替换。是否需要改造已提交给用户决策（A/B/C 见末节），本次未改动仓库任何文件。

## 1. 包画像（nuget.org 元数据实测）

| 维度 | 实测值 |
| --- | --- |
| 包 | `ZopfliSharp` 0.1.0，发布 2026-11-06 |
| 作者 / 仓库 | fderenty / `fderenty/ZopfliSharp` |
| 许可证 | Apache-2.0（与本仓库 MIT/0BSD/Apache 生态兼容） |
| 目标框架 | **仅 `net10.0`**，无依赖 |
| 自述 | 纯托管、Google Zopfli 的忠实移植、无原生依赖、线程安全、trimming/NativeAOT safe |

公开 API（对 DLL 反射实测，非文档推测）：

```csharp
namespace ZopfliSharp;
public enum ZopfliFormat { Deflate = 0, Zlib = 1, Gzip = 2 }
public sealed class ZopfliOptions {
    int  Iterations;            // 默认 15
    bool BlockSplitting;        // 默认 true
    int  BlockSplittingMax;     // 默认 15
    int  MaxDegreeOfParallelism;// 默认 1
}
public static class Zopfli {
    static byte[] Compress(ReadOnlySpan<byte> data, ZopfliFormat format, ZopfliOptions options, CancellationToken ct);
    static void   Compress(ReadOnlySpan<byte> data, Stream destination, ZopfliFormat format, ZopfliOptions options, CancellationToken ct);
}
```

## 2. 四条硬性条件实测（临时探针项目，已在 `%TEMP%` 下清理）

| 条件 | 结果 | 证据 |
| --- | --- | --- |
| NativeAOT | ✅ 通过 | `dotnet publish -c Release -r win-x64 --self-contained` 零裁剪/零 AOT 警告；原生 exe 实跑，20023 字节往返一致 |
| net11.0 引用 | ✅ 可行 | 包仅有 `net10.0` 资产，11.0 向下兼容可直接消费，编译与运行正常 |
| 功能正确 | ✅ | `Deflate`/`Zlib`/`Gzip` 三档产出均能被 BCL 标准解码器解开，往返逐字节一致 |
| 确定性 | ✅ | 相同输入多次输出逐字节一致（镜像构建可复现的前提） |

压缩率与耗时（20 KB 文本，BCL `SmallestSize` 为 5532 字节）：

```
Gzip     5134  (409 ms)   -7.2%
Zlib     5122  (169 ms)   -7.4%
Deflate  5116  (151 ms)   -7.5%
```

`Iterations` 对耗时的影响（`Iterations=15` 为包默认，压缩率最好）：

```
100 KB   1 MB
iters=1   229 ms   334 ms
iters=5   148 ms   705 ms
iters=15  247 ms  1592 ms
```

即默认档在 1 MB 上约 1.6 s，属于"能用但必须注意调用场景（UI 线程/批量任务）"的量级，并非传言中的"比 zlib 慢约 100 倍"。

## 3. 仓库现状：没有可替换的自实现

`Zopfli` 在本仓库当前只是"这段 gzip 数据是 Zopfli 产出的"这一兼容标签：

- `UotanStudio.Compress/Models/Definitions/CompressionFormats.cs:35` — 注册项带 `canCompress: false`
- `UotanStudio.Compress/Processor/Registry.cs:37` — `[CompressionFormat.Zopfli] = GzipCompressor.Instance`
- `UotanStudio.Compress/CompressionService.cs:388, :506-508` — 解压走 `GzipCompressor.Instance.CreateDecompressionStream`；压缩直接 `throw new NotSupportedException("Zopfli compression is not supported.")`
- `UotanStudio.Compress/README.md:69` — 明示"兼容枚举只支持解压路由，未实现 Zopfli 压缩"
- `UotanStudio.Firmware/Formats/BootImage/Components/BootCompressor.cs:115, :184` — `CompressionType.Zopfli` 解压按 gzip，编码时 `TryMapCompressibleFormat` 也映射回 `CompressionFormat.Gzip`（注释明确这是与解压侧对称的刻意设计）
- `UotanStudio.Firmware/Formats/BootImage/Components/RamdiskArchive.cs:96` — `CompressionType.Gzip or CompressionType.Zopfli => CompressionFormat.Gzip`
- `UotanStudio.Mcp/Tools/CompressionToolFactory.cs:126` — `Zopfli` 曾被计入"有增量入口"，因为其底层就是 gzip 流

## 4. 待用户决策的改造范围（未决，勿擅自实施）

1. **范围**：A 新增真正编码能力（`Compress`/`Compress(Stream)`/`CreateCompressionStream` 全走 ZopfliSharp，`CanCompress=true`，Zopfli 成为独立格式）；B 仅让 `CompressionService.Compress` 的 `Zopfli` 分支能产出，流式入口仍不支持；C 不改 `CompressionFormat.Zopfli` 语义，只在 `CompressionOptions` 加"用 Zopfli 算法压 gzip"开关。
2. **是否同步改 `BootCompressor`**：若 Zopfli 成为独立格式，boot 镜像中 `Zopfli` 标签是否应真正产出 Zopfli 字节（而非当前映射到 gzip）。
3. **默认 `Iterations`**：包默认 15；若担心卡顿可降为 5（1 MB：705 ms vs 1592 ms，体积差约 0.08%）。

## 5. 实施时必须同步的事项（据仓库规则）

- 新增包引用登记到 `Directory.Packages.props`（集中版本管理）。
- `UotanStudio.Compress/README.md` 的依赖清单与许可证一节需同步；例外一节若新增直连 BCL 压缩流也需登记。
- 公共类型与成员须补中英双语 XML 注释；不引入反射式 DI 或动态扫描（NativeAOT 约束）。
- 最终验证需含全量 slnx 构建、`dotnet format` 与一次 `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained`，且无新增裁剪/AOT 警告。
