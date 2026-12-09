---
id: "29f41f5e-5b03-4a8d-8c7f-cbcf7b7998ea"
title: "UotanStudio 测试集第二轮精简（2026-11-30）：守墓门/重复/恒真断言剔除与验证基线"
description: "2026-11-30 有界精简：删除守墓式架构门/零引用夹具/Net11 历史批次与旧 Regression，剔除重复/恒真/冻结基线断言，保留唯一覆盖并重命名的用例；实测 7024→6926、构建/format/全测/NativeAOT 证据与并行会话干扰边界。"
status: "active"
created_at: "2026-11-30T14:15:12.373Z"
updated_at: "2026-11-30T14:15:12.373Z"
content_hash: "ffbe12ad910dc1a350fadc744644ec143113c1b6c63af8dec5bbb5a51c3ed09e"
source_paths:
  - "VERIFICATION.md"
  - "UotanStudio.Tests/AGENTS.md"
  - "UotanStudio.Tests/Firmware/Adler32VectorTests.cs"
  - "UotanStudio.Tests/Services/LogFileServiceTests.cs"
  - "UotanStudio.Tests/Services/McpSearchIndexTests.cs"
  - "UotanStudio.Tests/Scripting/ScriptJsonBridgeTests.cs"
  - "UotanStudio.Tests/Architecture/RepositoryLayout.cs"
session_ids:
  - "mnemon-review-v1-a0c7e34e-9907-4d26-b87e-a437aa8df170"
memory_body_ids:
  []
---

# UotanStudio 测试集第二轮精简（2026-11-30）

承接 `12785db6-b815-41e6-b98d-e5c337ce7e52`（提交 `b795e0ca` 一次删除 311 个测试文件之后的 AGENTS.md 失效引用修复）。本轮是又一次**独立的有界精简**：在不削弱当前不变量门禁的前提下，剔除守墓式、重复、恒真与冻结基线的测试代码，并把实测基线写回仓库 `VERIFICATION.md`。CI 门禁与 AOT 裁剪警告基线见 `8f0f9aa4-fdbe-4528-80db-f059c76e3fed`。本文记录删减类别、保留理由与验证证据，供后续维护者复用，避免误删仍有效的覆盖或重复上一轮工作。

## 1. 报告结果

- 测试文件 596 → 585，用例 7024 → **6926**（−98）。
- 删除 12 个整文件、移除 16 处方法/断言/字段；4 个仍有唯一覆盖的历史批次用例按行为重命名。
- 上述为执行会话报告的汇总数字；逐文件精确清单以仓库 diff 与 `VERIFICATION.md` 为准。

## 2. 删除类别（代表路径）

- **Apple 协议移除后的守墓式门**：`UotanStudio.Tests/Protocols/ApplePlistTests.cs`、`LockdownClientTests.cs`、`UsbmuxdClientTests.cs` 等。协议已移除，这些门只守护已不存在的引用。
- **零引用夹具**：`UotanStudio.Tests/Firmware/SyntheticElfBuilder.cs`，无消费者。
- **Net11 历史批次文件**：`Net11ImageProbeTests.cs`、`Net11RecoveryToolTests.cs`、`Net11MetadataTests.cs`、`Net11AgcClientTests.cs`、`Net11DebugBridgeRouteTests.cs` 等；`Net11CompressTests.cs` 的独有路径输入并入 `ZipContainerTests.cs`。
- **旧 Regression 回归文件**：`ErofsInodeAdviseAcceptanceRegressionTests.cs`、`ErofsOptionDefaultRegressionTests.cs`、`FileSystemLayoutRegressionTests.cs`、`FirmwarePipelineRegressionTests.cs`。

## 3. 移除的断言/字段类别

退役键与退役选项断言、`IconVerification_IsRemoved`、冗余的解决方案成员断言、冻结的依赖基线自检、恒真的时间归一化用例、Payload/Zucchini 逐字重复用例、死 helper。原则：只删确认的守墓/重复/恒真断言，**保留当前有效的不变量门**；并行改动（如 `APPSigningWindow` 重命名）未被覆盖。

## 4. 按行为重命名（保留唯一覆盖）

- `Net11HashTests` → `UotanStudio.Tests/Firmware/Adler32VectorTests.cs`
- `Net11LogFileTests` → `UotanStudio.Tests/Services/LogFileServiceTests.cs`
- `Net11McpSearchTests` → `UotanStudio.Tests/Services/McpSearchIndexTests.cs`
- `Net11ScriptJsonTests` → `UotanStudio.Tests/Scripting/ScriptJsonBridgeTests.cs`
- 另：`UsbDriverInstallWiringTests` → `UsbTreeDriverActionTests`（非 Net11 批次）。

刻意保留的自动化覆盖：日志服务、MCP 检索、脚本 JSON 桥与 Adler32 向量。

## 5. 文档同步

7 份 `AGENTS.md` 与 `VERIFICATION.md`：删除「已随测试精简删除」等历史叙述、失效环境门控/跳过清单、指向已删测试类的命令与旧基线行；写入本轮实测基线（`VERIFICATION.md` 的 Windows x64 Debug 精简行）。

## 6. 验证证据（实测）

- Debug 全量构建：0 警告 0 错误。
- 本任务改动文件的 `dotnet format` whitespace/style 双门：均零退出码（`TASK FILE FORMAT GATES PASSED`）。
- 全量测试：6926 通过、0 失败、0 跳过（约 1m28s）。
- NativeAOT `win-x64` self-contained 发布：exit 0；未引入新的裁剪/AOT 警告类别（基线见 `8f0f9aa4-fdbe-4528-80db-f059c76e3fed`）。

## 7. 验证边界与并行会话干扰（非产品回归）

- 精简前基线 7024 用例的 2 次复跑出现 2/1 失败，均由并行会话在仓库内遗留的 `undefined/temp/simd-probe-*/probe.csproj` 触发解决方案成员门（`SolutionMembershipGuardTests`），非产品回归。
- 全仓库 `dotnet format` 仍被并行会话新增的未跟踪文件 `UotanStudio.Tests/Firmware/Adler32ContinuationRegressionTests.cs`（`FINALNEWLINE`，21:58 创建）阻挡；该文件不属于本任务，未改动。因此「全仓 format 通过」在本轮**未验证**，只有本任务改动文件的双门通过。
