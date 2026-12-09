---
id: "7bbede06-f6f5-4009-a262-57b501740fa8"
title: "压缩门面解压吞吐差异根因：MemoryStream 增长与 ToArray 的分配放大（2026-12-09）"
description: "LZ4 门面 413 MB/s 与直连 K4os 2130 MB/s 差距的定量根因：MemoryStream 翻倍扩容 + ToArray 复制造成 4.5 倍分配放大与每调用 0.5 次 gen2 GC；含排除项、审计方法与适用边界。"
status: "active"
created_at: "2026-12-08T19:39:30.027Z"
updated_at: "2026-12-08T19:39:30.027Z"
content_hash: "f292a2adca16517fa0af64d4ba20f9513ad3322ff0dfc78086d4a573e682f3c9"
source_paths:
  - "UotanStudio.Compress/CompressionService.cs"
  - "UotanStudio.Compress/Compressors/Lz4Compressor.cs"
  - "UotanStudio.Compress/Internal/ExactCopy.cs"
  - "UotanStudio.Compress/Packs/AssetPack.cs"
  - "UotanStudio.Compress/Codecs/Zstd/ZstdLimits.cs"
session_ids:
  - "mnemon-review-v1-d47cb0b9-053d-465d-8244-90edda249066"
memory_body_ids:
  []
---

# 压缩门面解压吞吐差异根因：目标缓冲分配放大（2026-12-09）

用户提问：为什么 `CompressionService` 门面的 LZ4 解压只有 413 MB/s，而直连 K4os 可达 2130 MB/s。结论：**差距全部来自门面对目标缓冲的处理方式，与 LZ4 算法或 K4os 解码器无关**。本文保留测量方法、定量证据与适用边界，供后续审计其余字节数组解压入口复用。

## 根因结论

| 输出策略 | 吞吐 | 每次调用 gen2 GC | 每次分配 |
| --- | ---: | ---: | ---: |
| 预分配目标数组 | 1852 MB/s | 0.000 | 0.06 MiB |
| 增长 `MemoryStream` + `ToArray()`（旧门面形态） | 690–748 MB/s | 0.51 | 40.81 MiB |

语料为真实程序集 9,368,576 B（8.93 MiB），压缩帧 4,694,352 B，帧头 `FLG=0x40`（K4os 流式写入器不写内容长度）、`BD=0x40`（64 KiB 块）。

三层放大：

1. **无容量提示的增长**：`new MemoryStream()` 从 0 起按翻倍扩容，实测阶梯 0 → 80 → 160 → 320 → 640 → 1280 → 2560 → 5120 → 10240 KiB，共 9 次扩容；增长过程重新拷贝约 9.92 MiB，超过有效载荷本身；从 1280 KiB 起中间缓冲进入 LOH，每次扩容都留下一个大数组。
2. **`ToArray()` 末尾整份复制**：把 16 MiB 容量缓冲复制成精确 8.93 MiB 新数组，纯额外开销。
3. **gen2 阻塞式回收**：被丢弃的大数组推动代际升级，实测每解压 8.93 MiB 触发约 0.5 次 gen2 GC，时间花在 GC 而非解码。

分配放大倍数约 4.5×（40.81 MiB 产出 8.93 MiB）。

## 被实测排除的干扰项

- 解码器构造：0.00 MiB 分配，耗时可忽略。
- 解码器自有缓冲：解码到预分配数组仅 0.06 MiB，K4os 解码侧几乎零分配。
- 目标读取块大小：64 KiB / 256 KiB / 1 MiB / 无上限 = 1867 / 1848 / 1863 / 1876 MB/s，无差别。
- 帧块大小：编码器默认 64 KiB，不影响解码侧。

因此 413 与 2130 不可比：413 是旧门面形态 + 单次计时未排除 GC 抖动，2130 是直连写进预分配 `byte[]`，同代码换成预分配数组即 1852 MB/s。

## 已落地的契约变更

- 新增 `CompressionService.Decompress(byte[], CompressionFormat, int expectedLength)` 与 `Lz4Compressor.Decompress(byte[], int)`：调用方已知明文长度时直接预分配目标数组，交替 A/B（30 轮中位数）实测 677 → 1457 MB/s，2.15 倍。
- 超出声明长度的帧被拒绝；未知长度时仍走原增长路径，行为不变。
- 曾尝试"编码时写内容长度、解码时预分配"，但 K4os 流式写入器的 ContentSize 未实现（`NotImplementedException`），该路径不成立，相关死代码已删除。
- 所有调用仍必须经 `CompressionService` 门面，不允许直连底层库（见根 AGENTS.md 全局不变量）。

## 适用边界

- **zstd 不受影响**：走 `ZstandardStream` 直通，没有 MemoryStream+ToArray 这层，稳定在 1200–1900 MB/s。
- **gzip / zlib / deflate / brotli / bzip2 很可能命中同一模式，但未逐一测量。**
- 通用审计方法：先看每调用 gen2 GC 次数，再看分配放大倍数（分配字节 / 有效载荷字节），最后用交替 A/B 验证吞吐；只看秒表数字不可靠。
- LZ4 的 2.15 倍收益有前提：只有调用方显式传入已知长度才成立；现有 EROFS/Payload 路径各用自身块编解码器，未改造其调用点。

## 相关源码位置

- `UotanStudio.Compress/CompressionService.cs`（门面重载）
- `UotanStudio.Compress/Compressors/Lz4Compressor.cs`（预分配解压路径）
- `UotanStudio.Compress/Internal/ExactCopy.cs`（池化缓冲复制辅助）
- `UotanStudio.Compress/Packs/AssetPack.cs`、`UotanStudio.Compress/Codecs/Zstd/ZstdLimits.cs`（同轮 zstd 等级/窗口收敛）

相关既有文档：`ccc1063c-92f3-4a7b-98cf-bc921c0c4b23`（内嵌资源 zstd 可行性评估，已记录 `ZstdBlockCodec.Decompress(source, expectedSize)` 预分配 span 为零分配）。
