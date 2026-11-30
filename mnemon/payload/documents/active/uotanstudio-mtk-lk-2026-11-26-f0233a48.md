---
id: "f0233a48-2cad-49a3-8809-f065d4ffb441"
title: "UotanStudio 全量验证归零：不稳定测试根因与 MTK LK 测试镜像契约（2026-11-26）"
description: "四类不稳定测试的真实根因（AirPlay 端口落在 Windows 保留段 7045–7144、WorkspacePanelService 静态污染与 ResetForTests 模式、缺失的 Workspace state 集合定义、MTK LK 测试镜像构造器与扩展头/FlagBlockTarget 约定不一致）、Hash 门面违规修复、格式门禁细节与可复用判据，附 6781/6781 全绿等实测数字与未验证边界。"
status: "active"
created_at: "2026-11-26T14:46:54.187Z"
updated_at: "2026-11-26T14:46:54.187Z"
content_hash: "30d3cdf9d907a9614a80f96f285441f3d2cc787501c2d7e1b196d32d2ac2458f"
source_paths:
  - "UotanStudio/Services/Workspace/WorkspacePanelService.cs"
  - "UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/LkImageReader.cs"
  - "UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/LkPatchService.cs"
  - "UotanStudio.Tests/TestInfrastructure/WorkspaceStateCollection.cs"
  - "UotanStudio.Tests/TestInfrastructure/WorkspacePanelStateCollection.cs"
  - "UotanStudio.Tests/Mirroring/AirPlayLoopbackCollection.cs"
  - "UotanStudio.Tests/Services/WorkspaceRestoreFocusTests.cs"
  - "UotanStudio.Tests/Firmware/ContainerStructureAnalyzerTests.cs"
session_ids:
  - "mnemon-review-v1-2396837e-9e1f-4afa-a78d-0f377940f610"
memory_body_ids:
  []
---

# UotanStudio 全量验证归零：不稳定测试根因与 MTK LK 测试镜像契约（2026-11-26）

任务：清除编译警告、测试失败与不稳定测试，使全量 slnx 构建 + 测试 + 格式门禁全部为绿。本文记录四类不稳定测试的真正根因、修复方式与验证数字，供后续新增测试避免重犯。

## 1. 结论文号（实测结果）

| 项 | 结果 |
| --- | --- |
| 全量 `dotnet build UotanStudio.slnx --no-restore -c Debug` | 通过，0 警告 0 错误 |
| 全量测试 | 6781/6781 通过，0 失败，0 跳过（EXIT 0） |
| `dotnet format whitespace --verify-no-changes` | 退出码 0 |
| `dotnet format style --verify-no-changes` | 退出码 0（修正 1 处 IMPORTS 倒序后） |

未验证边界：未执行 NativeAOT 发布（`dotnet publish ... -c Release -r win-x64`）与真机验证，这两项不在本次「警告/测试」范围内；工作区中其他并行会话的改动（Unisoc、MTK legacy、Tint 语法高亮等）未触碰。

## 2. 编译警告

`UotanStudio.Tests/Firmware/ContainerStructureAnalyzerTests.cs` 两处 `xUnit1051`：`PacBuilder.Build` 接受取消令牌，需传 `TestContext.Current.CancellationToken`。

## 3. 架构门违规（真实代码问题，非测试问题）

`HashBoundaryGuardTests` 判定 `UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/LkImageReader.cs` 与 `LkPatchService.cs` 直接使用 `IncrementalHash` / `SHA256.HashData`，违反仓库「摘要统一经 `UotanStudio.Hash`」硬约束。改为 `Sha256.CreateAccumulator()` 与 `Sha256.ComputeHash(span)`，语义与 BCL 契约一致。教训：Firmware 内新增摘要计算必须先走 Hash 门面，例外只能登记在 `HashBoundaryGuardTests` 允许列表。

## 4. 不稳定测试的四类根因

### 4.1 AirPlay 测试撞上 Windows 保留端口段

默认端口 7100 落在本机 Windows 保留段 `7045–7144` 内；即便用 `RtspPort=0` 让系统分配临时端口，临时端口区间也覆盖该保留段，触发 `WSAEACCES`。修复：用显式探测的空闲端口，并把相关测试登记为串行集合（`AirPlay loopback listener`）。

### 4.2 `WorkspacePanelService` 进程级状态跨测试污染

单例持有进程级 `_panels` 注册表、`_mainRoot`、`_terminals`，跨测试残留且原先无清理入口。按仓库既有的 `DebugBridgeRoute.ResetForTests` 模式补 `ResetForTests()`，并让相关测试类在构造/释放时显式登记清理。文件：`UotanStudio/Services/Workspace/WorkspacePanelService.cs`。

### 4.3 缺失的 `Workspace state` 集合定义

66 个测试类标注了 `[Collection("Workspace state")]`，但全仓只有 3 个 `CollectionDefinition`，串行语义实际从未生效。补齐定义（`UotanStudio.Tests/TestInfrastructure/`）后，原本间歇失败的 Dock 窗口生命周期与恢复焦点用例稳定。

现有集合定义共 6 个，全部 `DisableParallelization = true`：`Debug bridge route`、`Firmware concurrency`、`AirPlay loopback listener`、`Net11 debug bridge route`、`Workspace panel state`、`Workspace state`。

### 4.4 MTK LK 测试镜像构造器与实现约定不一致

症状：`LkPatchService_FastbootNeedle...` 断言 `Changes` 非空却为空。排查链（值得保留）：

1. needle `2DE9F04FADF5AC5D` 与测试数据 `2DE9F04FADF5AC5D0000` 确实匹配，匹配/替换逻辑（含歧义拒绝、needle 长度 >= 替换长度校验）本身正常；
2. `FindOccurrences` 按 `entry.DataOffset/DataSize` 搜索，命中为 0 说明解析出的条目尺寸不对；
3. 读取器在扩展头（`ExtendedMagicOffset = 0x30` 命中 `ExtendedMagic`）时，长度 = `0x48` 处高 32 位 << 32 | `0x04` 处 `declared`；构造器把 `entry.Data` 从 `offset + 512` 写入，若数据不足会侵入头部字段区；
4. 另一处不一致：`BuildPreloader` 把 `AND_ROMINFO_v` 块放在 `0x30000`，而补丁服务按 `FlagBlockTarget = 0x1000` 写出与清零。

修复：把构造器修正到实现的真实约定（flag 块位于 `0x1000`，头部扩展字段不被数据区覆盖），3 个 MTK 用例随之通过，MTK 相关 10 个用例全绿。新增的 `UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/` 为本次新增目录。

## 5. 格式门禁

修正 11 个文件的 `FINALNEWLINE`（含并行会话新增的未跟踪文件——只删末尾换行，不改代码逻辑）与 `UotanStudio.Tests/Services/WorkspaceRestoreFocusTests.cs` 的 `using` 排序。仓库 `.editorconfig` 为 `insert_final_newline = false`，新文件不要留末尾空行。

## 6. 可复用判据

- 测试要绑定端口时不得使用 Windows 可能保留的段（本机 `7045–7144`），用 `TcpListener` 探测 0 端口后再显式绑定，并登记串行集合。
- 单例/静态注册表的测试隔离必须显式提供 `ResetForTests()`，并要求测试类在 Dispose 中调用。
- `[Collection(...)]` 必须与 `CollectionDefinition` 成对存在，否则串行语义静默失效——新增集合后应全仓核对。
- 二进制格式测试构造器必须与读取器的字段偏移/扩展头语义逐项对齐，否则失败会伪装成「补丁规则不匹配」。
