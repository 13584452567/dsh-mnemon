---
id: "72d79d48-cb3c-4b1e-b2a5-25b605a81808"
title: "UotanStudio 自动化流术语统一、本地重命名、设备修改门禁与设备节点合并（实现交接）"
description: "术语改为「自动化流」的范围与不变量、本地显示名只持久化到本地 state、AllowDeviceModification 按 MutatesDevice 门禁工具箱、设备节点合并与 NodeTypeAlias 迁移别名及数据丢失边界；验证数字与共享 format/NativeAOT 归因引用 862f0a5f。"
status: "active"
created_at: "2026-11-29T14:54:18.481Z"
updated_at: "2026-11-29T14:54:18.481Z"
content_hash: "1f8968fde397992b503abc9c511f909bf67e7734ed0945d4b0065789991f9ae4"
source_paths:
  - "UotanStudio/Services/SettingsPersistenceService.cs"
  - "UotanStudio/Services/VisualPlugins/VisualPluginManager.cs"
  - "UotanStudio/ViewModels/Nodes/NodeEditorViewModel.Toolbox.cs"
  - "UotanStudio/Views/Shell/VisualPluginManagerWindow.axaml"
  - "UotanStudio/ViewModels/Shell/VisualPluginManagerViewModel.Flows.cs"
  - "UotanStudio/Views/Nodes/NodeEditorView.axaml"
  - "UotanStudio/Services/Projects/NodeTypeAlias.cs"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio.Tests/Workflow/NodeConsolidationTests.cs"
  - "UotanStudio.Tests/Workflow/NodeMetadataTests.cs"
session_ids:
  - "mnemon-review-v1-4e5dbaac-b5e9-4769-a726-8a2392a1c10a"
memory_body_ids:
  []
---

# UotanStudio 自动化流术语统一、本地重命名、设备修改门禁与设备节点合并（实现交接）

本轮在既有「节点流应用计划」（见 `862f0a5f-51f5-4d90-9920-fae360f2bb99`）基础上完成两部分改动，代码留在工作树、未提交。以下为实现口径与边界，具体契约以代码为准。与前一文档重复的 format / NativeAOT 归因边界见第 4 节交叉引用，不在此展开。

## 1. 术语统一：插件 → 自动化流

- 8 个本地化资源文件共 32 处界面文本改名：`插件管理器 → 自动化流管理器`、`工作区插件面板 → 自动化流`、`可视化插件 / 插件包 / 安装插件 → 自动化流` 相关表述；英文对应改为 `Automation Flow`。
- **不变量**：资源键（resource key）与代码标识符（如类名 `VisualPluginManager`、节点类型键）保持不变，只改显示文案。不要为统一术语去重命名资源键或 C# 标识符。

## 2. 管理器与节点页

### 2.1 本地重命名（不改动包文件）
- `VisualPluginManager.RenameAsync(id, displayName)`：仅把显示名写入本地 state（`VisualPluginManagerState.DisplayNames`，OrdinalIgnoreCase 字典），`SaveStateAsync` 持久化后 `RefreshCore()`；**不改写已安装包文件**。
- trim 后为空则移除本地名、恢复清单名；长度 > `MaximumDisplayNameLength = 120` 抛 `ArgumentException`；id 不存在抛 `InvalidOperationException`。
- `VisualPluginRegistration` 以 `_displayName` 覆盖 `Name`（回退 `Package.Manifest.Name`），并暴露 `DisplayName` / `HasLocalName`。加载 state 时逐项校验 id/name 非空且 trim 后长度 ≤ 120，否则忽略该项。

### 2.2 「允许修改设备」门禁
- `AppSettings.AllowDeviceModification`（`JsonPropertyName("allowDeviceModification")`，默认 false）写入 settings.json，全局持久生效。
- `NodeEditorViewModel.RefreshVisibleToolbox()` 用它过滤：为 false 时隐藏所有带 `NodeCapability.MutatesDevice` 的节点（favorites、普通列表、分组三处都过 `IsAllowed`）；切换后即时刷新。
- 复选框 UI 在 `VisualPluginManagerWindow.axaml`，目录/搜索/命令在 `VisualPluginManagerViewModel.Flows.cs`。

### 2.3 节点目录页与工具箱条目
- `VisualPluginManagerWindow.axaml` 新增「节点目录」页，展示内置节点名、权限/风险/端点、介绍与输入输出预期。
- 工具箱条目新增属性 `Description`、`RiskLabel`、`RiskLevel`、`IsDestructive`、`DeviceHint`、`ToolboxTooltip`；`ToolboxTooltip = TypeKey + DeviceHint + Description`（跳过空白项）。风险等级由 `NodeRiskLevel` 推导，不逐节点手工标注。

## 3. 设备节点合并与迁移
- 撤下 adb/hdc/fastboot 各自的推送、拉取、shell、读变量、安装、卸载、等待等重复节点，统一为 9 个：发送文件到设备、从设备拉取文件、设备 shell、执行命令、刷入分区、回读分区、擦除分区、获取分区表、等待设备。
- 通过 `DeviceRequiredState` 限制端点。
- `NodeTypeAlias.cs` 为 10 个旧类型键提供迁移别名，旧工程仍可加载。
- **迁移数据丢失边界**：旧节点的 Serial 输入与 Bytes 输出没有对应端口，迁移时会被丢弃，需向用户说明。
- `执行命令` 节点声明 Adb/Fastboot/Hdc 三种端点，以保留原 Fastboot 读变量能力；不要把它收窄成单一端点。

## 4. 验证

| 检查 | 结果 |
| --- | --- |
| 全量 slnx Debug 构建 | 0 警告 0 错误 |
| 定向测试（NodeConsolidation 30 + NodeMetadata 66 + Architecture 门 30） | 126 项全通过 |
| 改动文件 `dotnet format` whitespace/style | exit 0 |
| NativeAOT `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained` | exit 0 |

归因边界（全量 format 因 `HapSigningService.cs` 既有缩进失败属并行改动；NativeAOT 仅第三方裁剪/AOT 告警，无指向本次新增代码的告警；共享工作区 MSBuild 文件锁应重试；界面观感与真实设备未人工验证）已在 `862f0a5f-51f5-4d90-9920-fae360f2bb99` 记录，本轮复核一致，勿重复排查或越界修改他人文件。

## 未验证边界
- 窗口实际交互与视觉效果未人工验证。
- GetVariable / 安装 / 卸载的真实设备执行未做。
