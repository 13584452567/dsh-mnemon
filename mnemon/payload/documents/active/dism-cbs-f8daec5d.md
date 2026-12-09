---
id: "f8daec5d-86bc-4128-a340-dcbd51999e8f"
title: "跨平台 DISM/CBS 等价能力：迁移规划、依赖约束与阶段验收（待确认）"
description: "在 UotanStudio 实现跨平台 DISM/CBS 等价能力（Windows ISO/WIM/ESD、驱动注入）的规划：纯托管硬约束、FileSystem/WindowsImage 新项目切分、Core 下移以消除循环依赖的架构依据、四阶段实施路径与验收基准、风险与待确认决策 Q1–Q5。"
status: "active"
created_at: "2026-12-05T11:55:11.393Z"
updated_at: "2026-12-05T11:55:11.393Z"
content_hash: "e3e2c987744f893ee21b9096a1170eac9fae36dbdb6c8da5a407c94f48cf6b25"
source_paths:
  - "UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs"
  - "UotanStudio.Firmware/FileSystem"
  - "UotanStudio.Firmware/Core"
  - "UotanStudio.Compress/CompressionFormats.cs"
  - "UotanStudio.Tests/FirmwareArchitectureGuardTests.cs"
  - "UotanStudio.Tests/FirmwareContextDependencyScannerTests.cs"
  - "UotanStudio.Tests/CompressionImplementationBoundaryTests.cs"
session_ids:
  - "mnemon-review-v1-78756caf-3f23-491c-98e5-08cadc45a30f"
memory_body_ids:
  []
---

# 跨平台 DISM/CBS 等价能力：实施规划与架构依据（待用户确认）

为在 UotanStudio 中实现跨平台 DISM/CBS 等价能力（Windows ISO/WIM/ESD 处理、驱动注入）而做的规划。全部结论来自仓库内实测扫描，不是外部推测。**状态：已提交用户确认 Q1–Q5，尚未获批，未开始实施。**

## 1. 用户设定的硬约束

- **不引入外部二进制依赖**：禁止 wimlib、7z.dll、libntfs、任何 P/Invoke 到系统 DLL、任何随包原生库。
- **全部托管实现**，引入的 NuGet 包本身也必须是纯托管实现。
- 新建 `filesystem` 子项目存放文件系统读写器，并把现有 `UotanStudio.Firmware` 内部的文件系统实现迁入；另建 `WindowsImage` 子项目存放 Windows 映像逻辑。

## 2. 实测事实基础

| 事实 | 证据来源 |
| --- | --- |
| `FileSystem/` 135 文件，仅依赖 `Core`(73 处 using) + `Diagnostics`(27 处) | 全量 using 扫描；命名空间计数 `UotanStudio.Firmware.FileSystem` 101 处 |
| `Core` 零反向依赖任何上下文 | `Core→FileSystem` 扫描结果为空 |
| `Core` 是 31 个文件的通用基础设施：`Streams/`、`IO/`、`Magic/`、`Repacking/`、`Bridges/` | 目录枚举 |
| `Core/Bridges` 3 个桥接文件（`ISparseContainerBridge`、`ISparsePreservationBridge`、`SparsePreservationAccess`）被 7 处引用 | 桥接使用者扫描 |
| 46 个格式处理器，注册入口唯一 | `Application/Formats/FirmwareFormatRegistry.cs` |
| 压缩层无 XPRESS/LZX/LZMS | `UotanStudio.Compress/CompressionFormats.cs` |
| 全仓零 WIM/ESD/ISO9660/UDF/NTFS 实现 | 全仓 grep |
| 架构门 5 个文件硬编码 `Firmware/FileSystem` 路径 | `FirmwareArchitectureGuardTests.cs`、`FirmwareContextDependencyScannerTests.cs`、`CompressionImplementationBoundaryTests.cs` |
| 文件系统测试不在独立目录 | 测试枚举：`fsTestFiles: 0` |

## 3. 核心架构判断：Core 必须一并下移

迁移 `FileSystem` 会形成真实循环依赖：迁出后 `FileSystem` 仍需 `Core`，而 `Core` 留在 `Firmware` 内，`Firmware` 又必须引用新的 `FileSystem`。

结论：新建 `UotanStudio.Core` 收敛 `Firmware/Core/*` 31 个文件，形成 `Core ← {FileSystem, Firmware} ← WindowsImage` 的单向依赖。备选中"FileSystem 自带内核副本"违反 DRY（仓库 README 明确反对两侧不共享），"Core 留在 Firmware"不可行。代价是触碰 Firmware 全部 20 个上下文的 `using`，必须一次性原子提交。

规划的目标依赖方向（需同步 `ProjectReferenceDirectionGuardTests`）：

```text
UotanStudio.Core         = { Diagnostics, Hash }
UotanStudio.FileSystem   = { Core, Compress, Diagnostics, Hash }
UotanStudio.WindowsImage = { Core, FileSystem, Compress, Diagnostics, Hash }
UotanStudio.Firmware     = { Assets, Compress, Core, Diagnostics, FileSystem, Hash }
```

## 4. 目标项目结构

```text
UotanStudio.Core         共享内核：Streams/ IO/ Magic/ Repacking/ Bridges/
UotanStudio.FileSystem   从 Firmware 迁出 135 文件 + 新增 Ntfs/
UotanStudio.WindowsImage Wim/（XPRESS/LZX/LZMS）+ Iso/（ISO9660+Joliet+El Torito+UDF）
                         + Drivers/（INF、DriverStore、注入）+ Offline/（离线注册表）+ Cbs/（.mum/.cat）
UotanStudio.Firmware     保留，改为引用 Core + FileSystem
```

NTFS 读写放在 `FileSystem/Ntfs/` 与其他文件系统同层，复用 `Extraction`/`Rebuilding` 基础设施。

## 5. 分阶段实施路径与验收

**阶段 0（先决条件，先决于任何新功能）**：新建 Core 并迁移 31 文件 → 全局替换命名空间 → 新建 FileSystem 并迁移 135 文件 → 替换 `Firmware.FileSystem` 命名空间 → 更新 `UotanStudio.slnx` 与 4 个架构门 → 迁移约 90 个相关测试。验收：编译通过、全仓零残留、测试全绿。

**阶段 1 WIM 只读 + ISO（约 3 周）**：自研 WIM 头/资源表/XML 元数据解析（刻意不用 DiscUtils.Wim，它整块读入内存），XPRESS Huffman 解码器，ISO9660+Joliet+El Torito+UDF，全程流式。验收：真实 Windows 11 ISO → 列出全部文件、识别 UEFI 引导、提取文件 SHA-256 与原盘一致。

**阶段 2 WIM 写入（约 3–4 周）**：XPRESS Huffman 编码器、目录树重打包语义、支持 None/XPRESS/LZX。验收：往返字节一致，产物可被真实 Windows 读取。

**阶段 3 NTFS + 驱动注入（约 3 周）**：工作在 `Stream` 上，支持 512e 与 4Kn；INF 解析、DriverStore 布局、注册表注入。验收：`mkntfs` 造 512e/4Kn 镜像 → 注入 → 回读校验。

**阶段 4 ESD + CBS**：LZMS 编解码与 `.mum`/`.cat` 清单解析，取决于 Q1 决策。

## 6. 风险清单

| 风险 | 等级 | 说明 |
| --- | --- | --- |
| LZMS 无托管实现 | 高 | 决定 ESD 可用性；自研需 4–6 周且易错 |
| Core 下移波及 20 个上下文 | 高 | 约 300+ 文件改动，含约 90 个测试 |
| WIM 产物不被 Windows 接受 | 高 | 需真实样本验证 |
| DiscUtils.Wim 整块读入内存 | 中 | 已识别，自研规避 |
| 4Kn 簇对齐读改写 | 中 | 已实测存在 |
| NTFS 写非事务性 | 中 | 需在文档声明边界 |

## 7. 待用户决策（Q1–Q5，均已给推荐项）

- **Q1 LZMS**：A 推荐——ESD 只支持解密 + 提取 XPRESS/LZX 段，遇 LZMS 明确 fail-loud 报不支持；B 自研；C 放宽约束用 wimlib（违反硬约束，不建议）。
- **Q2 Core 是否下移**：A 推荐下移为 `UotanStudio.Core`；B 复制副本（违反 DRY）；C 不可行（必然循环）。
- **Q3 迁移节奏**：A 推荐先完成迁移并全量测试通过再做新功能；B 并行。
- **Q4 WindowsImage 是否依赖 FileSystem**：A 推荐依赖（复用 NTFS/Extraction/Rebuilding）；B 独立（重复实现基础设施）。
- **Q5 验收基准**：A 推荐以真实 Windows 11 ISO/安装为准（需用户提供样本）；B 仅与 wimlib 产物字节比对（wimlib 只作测试工具，不作运行时依赖）。

## 8. 建议执行顺序

按 Q1-A / Q2-A / Q3-A / Q4-A / Q5-A：先做阶段 0 恢复全量测试绿色，再做阶段 1（WIM 只读 + ISO，零风险且立刻可用），ESD 按受限支持处理。

## 相关文档

- `b0461dab-d646-49c6-8a0a-fcd8544f0ecd`：UotanStudio 格式支持总览（46 个处理器、扩展名声明位置与能力空白），提供本规划所依据的格式现状与 WIM/ESD/ISO/UDF/NTFS 能力空白证据。
