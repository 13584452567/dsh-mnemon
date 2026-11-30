---
id: "862f0a5f-51f5-4d90-9920-fae360f2bb99"
title: "UotanStudio 节点流应用计划实施交接：五批次节点语义、桥接节点、模板与向导（已实现并验证）"
description: "五批次节点流改造的交付清单与设计口径（风险分级、错误分支、7 个模板）、验证数字，以及全量 format 失败与 NativeAOT 裁剪告警的归因边界；代码已实现。"
status: "active"
created_at: "2026-11-29T13:37:05.811Z"
updated_at: "2026-11-29T13:37:05.811Z"
content_hash: "a39a6b26f9e80aa8c1d0e4083e676606e2c940cb2ae838ccd0d15bcd2d012777"
source_paths:
  - "UotanStudio/Workflow/Registry/NodeFactoryRegistrar.cs"
  - "UotanStudio/Workflow/Registry/NodeCatalogSeed.cs"
  - "UotanStudio/Workflow/Execution/NodeExecutionEngine.cs"
  - "UotanStudio/Workflow/Nodes/CardBase/NodeFlowRole.cs"
  - "UotanStudio/Workflow/Nodes/CardFlow/RetryNodeViewModel.cs"
  - "UotanStudio/Workflow/Nodes/CardData/RecordCollectNodeViewModel.cs"
  - "UotanStudio/Workflow/Nodes/CardData/DirectoryListNodeViewModel.cs"
  - "UotanStudio/Workflow/Nodes/CardFlash/DeviceMatchNodeViewModel.cs"
  - "UotanStudio/Workflow/Templates/WorkflowTemplates.cs"
  - "UotanStudio/Workflow/Templates/WorkflowTemplateCatalog.cs"
  - "UotanStudio/ViewModels/Nodes/NodeEditorViewModel.Toolbox.cs"
  - "UotanStudio/ViewModels/Nodes/NodeEditorViewModel.Templates.cs"
  - "UotanStudio/Views/Nodes/NodeEditorView.axaml"
  - "UotanStudio/Locale/Node.resx"
  - "UotanStudio/Locale/Node.zh-CN.resx"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio.Tests/Workflow/NodeMetadataTests.cs"
  - "UotanStudio.Tests/Workflow/WorkflowTemplateCatalogTests.cs"
session_ids:
  - "mnemon-review-v1-e0de587f-6580-4586-82fb-de7a834f13bc"
memory_body_ids:
  []
---

# UotanStudio 节点流应用计划实施交接（五批次，已实现并验证）

按五批次完成「节点流应用计划」，并保留工作区中其它会话的并行改动。目标是在统一节点语义与工具箱的基础上补齐桥接/错误处理节点、提供官方组合模板、完善向导式交互，并完成本地化、测试与构建验收。以下为实现交接口径；具体契约以代码为准。

## 第 1 批 · 节点语义与工具箱

- 新增 `NodeRiskLevel` 风险分级，在 `UotanStudio/Workflow/Registry/NodeFactoryRegistrar.cs` 中按节点能力自动推导（非手工逐节点标注）。
- 工具箱显示用户化说明、风险标签、设备要求提示，并把描述纳入搜索：`UotanStudio/ViewModels/Nodes/NodeEditorViewModel.Toolbox.cs`、`UotanStudio/Views/Nodes/NodeEditorView.axaml`。
- 中英双语资源键与顺序同步到 `UotanStudio/Locale/Node.resx`、`UotanStudio/Locale/Node.zh-CN.resx`、`UotanStudio/Locale/LocaleKeySets.cs`。注意曾把描述键误当作名称键注册，已补正式名称资源并修正。

## 第 2 批 · 桥接与错误处理

- 新增 4 个节点，全部经 `UotanStudio/Workflow/Registry/NodeCatalogSeed.cs` 注册：
  - `Flow.Execution.Retry` —— 复用引擎 Loop 语义（`UotanStudio/Workflow/Nodes/CardFlow/RetryNodeViewModel.cs`）。
  - `Data.Record.Collect`（`.../CardData/RecordCollectNodeViewModel.cs`）。
  - `Data.List.FromDirectory`（`.../CardData/DirectoryListNodeViewModel.cs`）。
  - `Device.Match.Select`（`.../CardFlash/DeviceMatchNodeViewModel.cs`）。
- `UotanStudio/Workflow/Execution/NodeExecutionEngine.cs` 支持可选 `DelayMs`，并通过 `NodeFlowRole.Failed` 实现真实错误分支：成功时跳过该分支，失败时激活并抑制其它分支。危险节点统一带 `Failed` 输出端口（`UotanStudio/Workflow/Nodes/CardBase/NodeFlowRole.cs`）。

## 第 3、4 批 · 官方模板与向导

- 共 7 个可实例化模板（`UotanStudio/Workflow/Templates/WorkflowTemplates.cs`）：镜像重打包、boot 命令行、配置编辑、分区备份、安全刷写、OTA 提取、Boot 修补向导。第 7 个向导模板由并行代理新增，测试断言已从「6 个」更新为 7 个。
- 模板可构建为 `WorkflowTemplate` 包：`UotanStudio/Workflow/Templates/WorkflowTemplateCatalog.cs`。
- 节点编辑器新增模板折叠面板、可一键导入：`UotanStudio/ViewModels/Nodes/NodeEditorViewModel.Templates.cs`。

## 第 5 批 · 验证

新增 `UotanStudio.Tests/Workflow/NodeMetadataTests.cs` 与 `UotanStudio.Tests/Workflow/WorkflowTemplateCatalogTests.cs`；集成时修掉了 `NodeMetadataTests` 的 2 个 xUnit2031 警告以保持 0 警告。

| 检查 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.slnx -c Debug` | 成功，0 警告 0 错误 |
| 节点/模板测试（Workflow 命名空间） | 62 项全通过 |
| 架构门测试（Architecture 命名空间） | 30 项全通过 |
| 限定范围 whitespace + style 格式校验 | exit 0 |
| NativeAOT `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained` | 成功，exit 0 |

## 归因边界与未验证项（勿重复排查）

- **全量 `dotnet format` 会失败**，失败文件全部属于其它会话的并行改动（`HapSigningService.cs`、`DeviceFileTransferNodeViewModel.cs`、`DeviceShellNodeViewModel.cs`），本批未修改它们；本批文件单独校验通过。不要把这类失败记到本批头上，也不要越界修改他人文件。
- **NativeAOT 的 `SATORI002` 与 Dock/Avalonia 的 `IL2026` 裁剪警告属第三方/既有告警**，本次改动未引入新的反射式 API。
- 曾有一次构建因共享工作区中其它会话/MSBuild 进程占用 `UotanStudio.Comm`、`UotanStudio.Pipeline` 的 `obj/.../*.sourcelink.json` 而失败（文件锁，非代码错误）；未终止他人进程，重试后 0 警告 0 错误通过。该共享工作区存在并发 MSBuild/dotnet 进程，遇到此类锁应重试而非杀进程。
- 工具箱视觉呈现、模板面板逐项点击后的画布结果未经人工界面验证；设备刷写等真实硬件操作未执行。

## 关联

- 文档 `74d8ddd4-359e-440b-ac85-406ab8364d99` 排查过 UotanStudio 编辑器 ViewModel 的 UI 线程掉帧，其中记录 `NodeEditorViewModel.LoadFromAsync` 当时未改动；本批改动的是同一 ViewModel 的 `.Toolbox.cs` 部分并新增 `.Templates.cs`，调查节点编辑器时两者可并看。
