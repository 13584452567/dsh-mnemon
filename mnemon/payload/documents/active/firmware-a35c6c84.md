---
id: "a35c6c84-0ec7-4383-8afc-3b04f1f1a438"
title: "Firmware 目录重构：整体规划与执行状态"
description: "UotanStudio.Firmware 从业务上下文分区重构为 Formats/Shared 平铺结构的规划、映射规则与团队执行状态"
status: "active"
created_at: "2026-12-07T21:13:15.179Z"
updated_at: "2026-12-07T21:13:15.179Z"
content_hash: "8c9c595c4c907b9f1a8e67f688e7746230526c07d2ac40c2bb6a1eee338fd2b4"
source_paths:
  - "UotanStudio.Firmware"
  - "AGENTS.md"
session_ids:
  - "session-b1b3cec7-7adf-492f-beb6-4f553721cca6"
memory_body_ids:
  []
---

# Firmware 目录重构：整体规划

## 目标（用户要求）
将 UotanStudio.Firmware 内部的文件处理方法按文件夹平铺，去除 HarmonyMeta 这类上下文包装（直接 Hap），同步命名空间；一个格式一个文件夹。平铺文件夹名按「厂商+格式后缀」或「通用名」决定。**结构对标 UotanStudio.Comm**：统一抽象 + 各格式实现平铺。

## 用户已确认的决策
1. **方案 A**：抽象契约（IReadonlyFormatHandler / IFormatHandler / IFormatProbeHints）**保留在 UotanStudio.Core**，不搬进 Firmware。
2. **引入 FormatHandlerBase 基类**：FormatHandlerBase + ReadonlyFormatHandlerBase / PackableFormatHandlerBase。
3. **组建智能体团队全量实施**。

## 目标结构
- Formats/：统一抽象层 + 42 个格式，一格式一目录（FormatRegistry.cs、FormatHandlerBase.cs）
- Shared/：跨格式共享原语（Archive/ CompoundFile/ Patching/ Executable/ AndroidMeta/ BootWorkflow/ VendorWorkflow/）
- Application/：组合层保持不动（Containers/ Equivalence/）

## 命名规则
- 通用格式：格式名（Gpt、Sparse、Avb、Payload、Cpio、Tar）
- 厂商唯一格式：厂商+格式后缀（AllwinnerCardImage、AllwinnerImageWty、MtkPreloader）
- 厂商多格式：厂商名 + 子目录（Mtk/、Oppo/{Crypto,Parsers,Models}）
- 跨格式能力：Shared/ 下语义名

## 现状基线
- 596 个 .cs，94 个目录，13 个顶层上下文
- 42 个格式处理器：16 个 IReadonlyFormatHandler + 19 个 IFormatHandler（含 12 个 IRepackMetadataProvider）
- 外部引用：461 个文件、1948 处（Tests 274 / UotanStudio 98 / Comm 41 / Benchmarks 11 / Pipeline 11 / Mcp 7 / tools 6 / MagicGen 5 / Core 2）

## 任务批次（team task board）
- task-1 批次0：骨架 + 注册表迁移 + FormatHandlerBase（无依赖）
- task-2 批次1：通用格式 Gpt/Sparse/Lp/Mbr（依赖 task-1）
- task-3 批次2：OTA 与启动安全格式（依赖 task-1）
- task-4 批次3：Android 与 Harmony 格式（依赖 task-1）
- task-5 批次4：厂商格式 20 个（依赖 task-1）
- task-6 批次5：归档与可执行格式（依赖 task-1）
- task-7 批次6：整树引用更新 461 文件（依赖 task-2..6）
- task-8 批次7：重建门禁 + 文档 + 最终验证（依赖 task-7）

## 硬性约束（既有门禁）
1. FirmwareNamespaceFolderTests：命名空间严格等于 "UotanStudio.Firmware." + 相对文件夹路径（/→.）。
2. FirmwareArchitectureGuardTests：AllowedCrossContextEdges 冻结跨上下文依赖，平铺后必须重建为按格式目录表述，不得删门禁或放宽断言。
3. 任何文件不得落到根命名空间 UotanStudio.Firmware（会让 using 自引用 CS0105、限定名引用 CS0234 崩溃）。
4. 替换顺序长者优先（子命名空间先于父）。
5. 批量命名空间替换只允许在 UotanStudio.Firmware/ 内。

## 前一次失败的教训
1. 一次性搬 596 个文件再改命名空间 → 错误爆炸无法定位。
2. 命名空间正则泄漏到全仓库，污染 1033 个文件（含根 AGENTS.md、README.md）。
3. 回退时代码把 to/from 写反，误报成功。
4. 5 个「上下文根有文件」的上下文（Archive/BlockImage/Patching/CompoundFile/Executable）直接平铺到项目根 → 落到根命名空间，编译崩溃。

## 并行工作隔离（不可触碰）
- UotanStudio.Comm/Transports/Usb/Backend/Android/ —— 他人正在开发，未跟踪
- 仓库根 %SystemDrive%/ —— 他人工具误产生的杂物
- UotanStudio.Desktop/Properties/
