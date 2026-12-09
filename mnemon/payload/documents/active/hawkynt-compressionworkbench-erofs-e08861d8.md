---
id: "e08861d8-51ce-4afa-ac7e-39a0b0114b14"
title: "Hawkynt/CompressionWorkbench 替换自实现文件系统/压缩的可行性评估（EROFS 否决）"
description: "上游 Hawkynt/CompressionWorkbench 与 Hawkynt.FileFormats.FileSystems 替换 UotanStudio 自实现的深度评估：仓库画像（8 star/单人/LGPL-3.0/net10.0/105MB）、上游自述 54.9% 覆盖率、EROFS 无压缩簇的裁决性否决、逐模块（Ext4/F2fs/SquashFS/Fat/Romfs/ISO/UDF）可行性与四个阻断项、仅保留 Fat oracle 与文档参考两条窄路径。"
status: "active"
created_at: "2026-12-08T16:04:19.116Z"
updated_at: "2026-12-08T16:04:19.116Z"
content_hash: "4b81003f676ec181f3edc831c2960f78603d5e28c790be03339c219bc2604e18"
source_paths:
  - "UotanStudio.FileSystem/AGENTS.md"
  - "UotanStudio.Compress/AGENTS.md"
session_ids:
  - "mnemon-review-v1-cafef2d7-ef62-432d-8b22-2ccf2ee20394"
memory_body_ids:
  []
---

# Hawkynt/CompressionWorkbench 替换 UotanStudio 自实现文件系统/压缩的可行性评估（2026-12-09）

评估问题（用户原话）：**"重点分析评估 https://github.com/Hawkynt/CompressionWorkbench，以及 https://www.nuget.org/packages/Hawkynt.FileFormats.FileSystems 替换自实现的可行性"**

结论：**不替换**。EROFS 无压缩簇支持这一项即裁决性否决；LGPL-3.0 与 NativeAOT 单文件自包含分发结构性冲突；另有覆盖率缺口与单点维护风险。可借鉴的是其"诚实能力矩阵"方法论与只读测试 oracle 价值，而非代码。

全部结论基于上游 README、Package README、源码与 GitHub API 实测（临时下载目录已清理），未改动本仓库任何文件。

## 1. 上游项目画像（实测）

| 维度 | 实测值 | 判断 |
| --- | --- | --- |
| 仓库 | `Hawkynt/CompressionWorkbench` | — |
| 星标 / fork / watcher | **8 / 0 / 0** | 几乎无社区验证 |
| 贡献者 | 单人（Hawkynt） | 单点故障 |
| 创建 / 最近推送 | 2026-03-09 / 2026-12-07 | 约 9 个月历史，持续活跃 |
| PR 编号 | 已到 #1100+ | 开发节奏极快，API 不稳定 |
| 体积 / 路径 / 项目数 | **105 MB**，12,655 个路径，24 个 csproj | 单体式超大工程 |
| 目标框架 | 仅 `net10.0` | 与本仓库 `net11.0` 不匹配 |
| 许可证 | **LGPL-3.0-or-later**，`requireLicenseAcceptance=true` | 与本仓库 MIT/0BSD/Apache 生态冲突 |
| 自述定位 | clean-room 重写，**连 `System.IO.Compression` 都不用** | 追求字节确定性，与本仓库策略相反 |

### 上游自述覆盖率（README 原文，docs/catalogue/GAPS.md 快照 2026-10-19）

| 指标 | 数值 |
| --- | --- |
| 各来源列出的格式/编解码/文件系统总数 | 525 |
| 已映射到 descriptor 或 building block | 288（54.9%） |
| 至少三个来源列出且已映射 | 66 / 67 |
| 已映射但 reader 只覆盖部分格式 | **43** |
| 此处可读、只能由其他工具写入 | 23 |
| 来源列出但此处缺失 | **237** |
| 无来源列出的 registry id | 458 |

README 明确以 "honest capability ledgers as the present truth" 为原则：根 README 只保留产品级表格，逐格式/逐编解码矩阵由各包 README 权威维护；archives 与 filesystems 用 **R / WORM / R/W** 加维护动词，images 用 Read/Write/Info/Multi/Optimizer，video 拆 Demux/Mux 与 Decode/Encode。

## 2. EROFS：明确不可替换（本次关键目标）

`Hawkynt.FileFormats.FileSystems` README 的 EROFS 行自述为 **"Compact inodes, FLAT_PLAIN; edits rebuild the image"** —— "Compact" 指紧凑 inode，不是压缩簇。源码证据：

- `FileSystems/FileSystem.Erofs/ErofsReader.cs`（第 10–13 行注释）：只处理 **未压缩** inode 布局（FLAT_PLAIN / FLAT_INLINE），*"LZ4 / LZMA compressed clusters and fragments are deferred"*，压缩 datalayout 的 inode 表现为零长度/不支持载荷。
- 同文件第 196 行：`_ => [], // compressed layouts not yet supported`；第 295 行：`throw new InvalidDataException(... uses compressed datalayout {meta.Layout}; decompression not yet implemented.)`
- `ErofsWriter` 头注释：*"Builds a valid, **uncompressed** EROFS image"*；只写 `BlockSize=4096`、FLAT_INLINE、64 字节 extended inode，`raw_blkaddr` 用 `0xFFFFFFFF` 作"无整块"哨兵。

### 能力落差

| 能力 | UotanStudio（EROFS 子系统 21,288 行） | Hawkynt |
| --- | --- | --- |
| MicroLZMA 簇解压 | ✅ 完整 | ❌ 未实现 |
| MicroLZMA 簇压缩（含字典/等级） | ✅ | ❌ 无 |
| LZ4 / LZ4HC 簇 | ✅ | ❌ deferred |
| Zstd 簇 | ✅ | ❌ 无 |
| FLAT_PLAIN / FLAT_INLINE | ✅ | ✅ |
| Compressed Compact（压缩索引） | ✅ | ❌ 无 |
| 交叉/隔行 pcluster | ✅（读，fail-loud） | ❌ 无 |
| chunk 索引 / 大文件多设备 | ✅ | ❌ 无 |
| 保留原布局重打包 | ✅ | ❌ 只能重建未压缩镜像（edits rebuild） |
| GKI 内核互操作验证 | ✅ 已通过（tools/gki-fs-lab） | 未验证 |

**判定：Android 出厂 `system.img` 多带 `-zlzma` 或 `-zlz4hc` 压缩簇，用上游会直接解不出内容。它不仅不能替换，连作为 fallback 都不成立。**

## 3. 逐模块可行性

| 本仓库模块 | 行数 | 上游对应 | 上游状态 | 可替换？ |
| --- | ---: | --- | --- | --- |
| Erofs | 21,288 | `FileSystem.Erofs` | R/W 但无压缩 | ❌ 否决 |
| Ext4 | 6,251 | `FileSystem.Ext` | R/W，`e2fsck`/`debugfs`/`dumpe2fs` 实证，支持原地 add/remove 与除 interleave 外全部 defrag 模式 | ⚠️ 技术上可行 |
| F2fs | 5,648 | `FileSystem.F2fs` | R/W，主机内核 `f2fs` 挂载 + `fsck.f2fs` 实证 | ⚠️ 技术上可行 |
| Squashfs | 1,961 | `FileSystem.SquashFs` | **WORM（只读设计）**；可读 1.0–3.1（含大端、zlib、sqlzma、3.0 LZMA/hsqt）但从不编辑 | ⚠️ 部分可行 |
| Fat | 2,780 | `FileSystem.Fat` | R/W，内核挂载 + `fsck.fat` + mtools 三重实证，上游最强项 | ✅ 最优候选 |
| Ntfs | 67 | `FileSystem.Ntfs` | R/W，ntfs-3g 实证 | — 本仓库仅转发 DiscUtils |
| Romfs | 643 | `FileSystem.RomFs` | R/W，内核 `romfs` 挂载 + 7-Zip 读取实证 | ✅ 候选 |
| Metadata / Rebuilding | 5,318 | 部分覆盖 | — | ⚠️ 需重构 |
| Compress 全套 | ~13,800 | `Compression.Core` | 部分 | ❌ 见下 |

其他实测行：ISO 9660 / UDF / NRG / CDI / MDF / High Sierra 均为 R/W 或 WORM，编辑时的实现路径是**重建镜像**（UDF 的 sparable/VAT/metadata 分区只读不编辑），与本仓库"保留原布局"的要求不同。

## 4. Compress 库：同样不建议替换

上游 `Compression.Core` 是刻意不用 `System.IO.Compression` 的 clean-room 重写，而本仓库大量依赖 BCL（gzip/brotli/deflate）与成熟第三方（K4os、SharpCompress、LZMA-SDK）。替换代价：

1. **字节不一致**：上游追求"跨平台同字节"，与 BCL 输出不同；本仓库的重打包往返测试依赖字节保真，且有 `CompressionImplementationBoundaryTests` 门面边界。
2. **NativeAOT 风险**：上游重度使用 `Span<T>`/`stackalloc`/硬件 intrinsics，24 个 csproj 的巨型依赖图对裁剪是负担；本仓库硬性要求发布零新增裁剪/AOT 警告。
3. **无收益**：现有实现已通过 CI 与实机（GKI 客户机）验证。

## 5. 四个阻断项（升级为否决）

1. **LGPL-3.0（最硬的阻断）**：动态链接场景需允许用户替换该库，与 **NativeAOT 单文件自包含发布**（项目硬性要求）在技术上难以干净满足；`requireLicenseAcceptance=true` 还会把分发时的许可声明与合规成本永久推高。
2. **目标框架不匹配**：上游仅 `net10.0`（本仓库 `net11.0`）；整包会拖入大量无关格式（APFS、ZFS、QCOW2、DoubleSpace、C64 T64 等），约 95 个 DLL，体积与裁剪成本显著。
3. **单点风险**：8 星、0 fork、单人、9 个月、PR 已到 #1100+（迭代极快 → API 不稳定）；本仓库是长期固件工具项目，绑定此类上游风险高。
4. **关键能力缺口命中核心场景**：EROFS 无压缩（裁决性）、SquashFS 仅 WORM、43 个 reader 属部分覆盖，其中就可能包含本仓库用到的边角。

## 6. 建议（若确实想引入，仅限两条窄路径）

| 场景 | 建议 |
| --- | --- |
| `Fat` 模块 | 上游最强项（内核挂载 + `fsck.fat` + mtools 三重实证、支持原地编辑）。若本仓库 FAT 存在边角缺陷，可优先单独评估该模块（仍需先解决许可证与 AOT 问题） |
| 只读交叉验证 / 文档 | 上游干净的 clean-room 实现可作为**测试 oracle**（尤其 EROFS superblock/dirent 布局）；LGPL 下只能读思路、不能复制代码。其 `docs/` 下的 on-disk 笔记（LFS、High Sierra、Netgear CHK）与 `docs/catalogue/GAPS.md` 的对照方法论可作为格式文档与能力矩阵的参考 |

## 7. 方法论沉淀

上游值得学习的不是代码而是**能力记账方式**：每个格式显式区分 R/WORM/R-W 与维护动词、把"部分覆盖"的 reader 逐条列出限制、并用一致性测试（`CatalogueConsistencyTests`）保证 CSV 引用与 descriptor 不漂移。若本仓库需要对外声明文件系统/格式支持面，可借用这一"诚实矩阵 + 一致性测试"的形态。
