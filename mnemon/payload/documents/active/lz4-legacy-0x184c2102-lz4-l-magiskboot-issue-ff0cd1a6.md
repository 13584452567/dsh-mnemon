---
id: "ff0cd1a6-4718-4649-9a19-4c15346528e6"
title: "LZ4 legacy 帧（0x184C2102）：格式事实、lz4 -l 实测、magiskboot 编码器与上游 issue 范围"
description: "实证汇总 legacy LZ4 帧格式、官方 lz4 -l v1.10.0 行为、magiskboot 无独立 legacy 编码器（is_lg 只加尾长）、本仓库 CompressLegacy 归属与对 LZ4.Managed 提编解码 issue 的取舍要点。"
status: "active"
created_at: "2026-12-10T18:44:58.537Z"
updated_at: "2026-12-10T18:44:58.537Z"
content_hash: "48d293480e5362ed3f29241bb27b926309e134faa0cc9ba477bc6e6d1a778f9a"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-d296cff5-7d72-4902-94df-8ab57194041f"
memory_body_ids:
  []
---

# LZ4 legacy 帧（`0x184C2102`）：格式事实、产出工具与上游支持边界

本文件汇总一轮围绕「Android boot.img 里的 lz4_legacy 该怎么读、能不能写」的实证调查：格式本身、官方 `lz4` CLI 的行为、magiskboot 的编码实现，以及据此对 `LZ4.Managed` 上游提 issue 的范围取舍。结论用于指导本仓库 `CompressLegacy`/`DecompressLegacy` 容器壳的去留。

## 1. 格式本体（三方一致）

```
[02 21 4C 18]                       magic
[le32 compressedLength][block]      重复，块内是标准 LZ4 block
```

- 无帧描述符、无 flags、无块大小字段；无块校验和、无内容校验和、无 end marker、无未压缩长度——最后一块之后流立即结束。
- 块大小不由格式规定，长度前缀才是权威；参考实现与 magiskboot 都取 8 MiB 上限。
- 变体 `lz4_lg`：与 legacy 完全相同，仅在最后一块之后多一个 `le32` 总未压缩长度。三者（`lz4` / `lz4_legacy` / `lz4_lg`）可用「一个 writer + 一个 flag」覆盖。
- 标准块编解码完全复用现有 LZ4 block 编解码器；缺的只是这层约百行的容器壳。

## 2. 官方 `lz4` CLI 实测（v1.10.0，WSL Alpine 内 `apk add lz4`）

| 检查 | 结果 |
| --- | --- |
| 默认输出 | `04 22 4D 18`（标准帧），**legacy 不是默认** |
| `-l` | 存在，`--help` 标注 “compress using Legacy format (Linux kernel compression)”，产出 `02 21 4C 18` |
| `--format=legacy` | **不存在**，报 `Incorrect parameters` |
| `-l` + `-T2` 多线程 | 可用，仍产出 legacy 魔数 |
| `-l` + `-12`（LZ4HC 最高级） | 可用，仍产出 legacy 魔数 |
| byte walk | 320 KB / 800 KB 输入均只有 1 块，`consumed == 文件长度`、`trailing == 0`，确认无结尾字段 |
| `lz4 -d` | 靠魔数自动识别 legacy，无需附加 flag |
| 不可压缩数据 | 会轻微膨胀（800000 → 800019）；legacy 无「存原始块」转义 |

因此 `lz4 -l` 是产出 legacy 流的可用兜底与**交叉验证参考实现**，但作为生产路径需要外部进程调用，与本仓库纯托管/NativeAOT 约束冲突，只适合做测试夹具。

## 3. magiskboot 侧（Rust 重写后的 `native/src/boot/`）

- `format.rs`：`FileFormat` 枚举暴露 `LZ4` / `LZ4_LEGACY` / `LZ4_LG`，字符串名 `lz4` / `lz4_legacy` / `lz4_lg`；探测常量为 `LZ41_MAGIC = 03 21 4C 18`、`LZ42_MAGIC = 04 22 4D 18`（二者都映射到 `LZ4`）、`LZ4_LEG_MAGIC = 02 21 4C 18`。
- `compress.rs`：**没有 legacy 专用编码器**。只有一个 `LZ4BlockEncoder`，`is_lg: bool` 仅控制 `finish()` 是否在最后一块后追加 `le32 total`；`LZ4_BLOCK_SIZE = 0x800000`、`LZ4_MAGIC = 0x184c2102`，每块写 `[u32 压缩长度][压缩块]`。`FileFormat::LZ4_LEGACY => LZ4BlockEncoder::new(w, false)`。解压侧 `LZ4_LG | LZ4_LEGACY` 共用同一个 `LZ4BlockDecoder`。
- `cpio.rs`：ramdisk 内部文件备份走 `get_encoder_bcj_detection(FileFormat::XZ, ...)`，即硬编码 XZ。magiskboot 的 `--format=lz4_legacy` 只作用于整块 boot 组件重压缩。

推论：magiskboot 的 legacy 输出与本仓库 `CompressLegacy` 是同一套 `[len][block]` 循环 + liblz4 块压缩，**格式一致、只有分块大小不同**（本仓库 64 KiB，官方 8 MiB）。两者都是合法帧。

## 4. 对本仓库的落地结论

- 读取：唯一当前生产需求；沿用自研 `CompressLegacy`/`DecompressLegacy`。
- 编码：boot.img 重建路径（`BootImagePacker`）**原样透传** kernel/ramdisk 字节，不重压缩，所以现有产物不会出现 legacy 编码；`BootCompressor.Compress` 具备产出 legacy 的能力但生产调用方为 0（仅测试）。自研壳只写容器、底层块压缩仍调 `LZ4.Managed` 的 `LZ4Codec.CompressHC`，**没有重复实现算法**，归属合理，符合 AGENTS.md「格式域压缩留在所属固件上下文」。
- 分块 64 KiB vs 8 MiB 的差异是有意为之（小 ramdisk 压缩率更好），应写进 XML 注释/README 避免被当成 bug；但会导致字节不同，替换上游实现前须先确认其块大小可配。
- 值得补的一条测试：用 `lz4 -l` 生成参考帧，断言自研解码器能读——比只测自身往返更有说服力；环境无 `lz4` 时跳过。

## 5. 上游 `LZ4.Managed`（azhmur/lz4managed，1.11.2.1）issue 的范围取舍

- 现状：`LZ4Frame.TryGetFrameInfo` 返回 `false`，`TryDecompress`/`Decompress` 抛 `InvalidDataException: Unknown frame type : not an LZ4 frame.`；魔数在公共面上完全不可识别。这容易被误读成文件损坏。
- 用户最终决定：**编码与解码都要向上游请求**（不只是只读）。
- 提 issue 的三条要点：① 必须一并提 `lz4_lg`（magiskboot 实际产出的变体，只多 4 字节），用一个 flag 覆盖三态；② 块大小要求**可配置**而非固定 8 MiB，否则替换上游会改变已产出镜像字节；③ 编码侧必须明确「无 end marker」，多写 4 字节会让后续数据被当成新块；并要求确定性输出以支持可复现镜像。
- 风险提示：把写入路径绑进请求会显著降低维护者接受概率（「legacy 已弃用」通常针对写入）；若只想先解锁读取，应拆成 decode-only 的最小请求。

## 未验证边界

- 未在真实 Android boot.img / GKI 客户机上验证 legacy 帧的读写往返；`lz4` 实测仅在 WSL Alpine 容器内的 v1.10.0 完成。
- magiskboot 结论来自源码阅读，未执行其 `compress lz4_legacy` 命令取得实际产物做字节比对。
