---
id: "3c2d8195-e3a9-49e2-a3a9-7c2ea438a942"
title: "UotanStudio 文档自动打开回退与 APK→APP 统一改名（实现交接）"
description: "EditorOpenMode.Auto 失败时记录日志并回退到十六进制视图的契约；APK→APP 完整标识符改名的范围、文件/接线、保留 Apk 的向后兼容边界，以及构建/测试/NativeAOT 验证数字与并行编辑导致的编译边界。"
status: "active"
created_at: "2026-11-30T13:15:48.130Z"
updated_at: "2026-11-30T13:15:48.130Z"
content_hash: "cfbd84fc0327a9e9f8373bf4e239d2f5b038b6eedeae763dade3fe083ded71cb"
source_paths:
  - "UotanStudio/ViewModels/Workspace/WorkspaceViewModel.cs"
  - "UotanStudio/Services/Ui/Workspace/Documents/DocumentOpenRegistry.cs"
  - "UotanStudio.Tests/Services/WorkspaceAutoOpenFallbackTests.cs"
  - "UotanStudio/Views/Editors/APPEditorView.axaml"
  - "UotanStudio/ViewModels/Editors/APPEditorViewModel.cs"
  - "UotanStudio/ViewModels/Editors/APPEditorViewModel.Signing.cs"
  - "UotanStudio/Views/Shell/APPSigningWindow.axaml"
  - "UotanStudio/UiAbstractions/EditorOpenMode.cs"
  - "UotanStudio/UiAbstractions/IWindowService.cs"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio/Composition/ServiceRegistration.cs"
  - "UotanStudio/Messages/ActiveDocumentChangedMessage.cs"
  - "UotanStudio.Tests/Architecture/HostLayeringGuardTests.cs"
session_ids:
  - "mnemon-review-v1-72300258-5686-4a01-997c-cac0156413b3"
memory_body_ids:
  []
---

# UotanStudio 文档自动打开回退与 APK→APP 统一改名（实现交接）

本轮完成两部分互相独立的改动，代码留在工作树、未提交。以下为实现口径与边界，具体契约以代码为准。工具窗口/子窗体持久化的既有背景见文档 `98d253d8-8f3c-4dfc-b71d-a7f2902eeaee`；「术语统一只改显示文案、不动标识符」的相反口径见文档 `72d79d48-cb3c-4b1e-b2a5-25b605a81808`（本轮恰好相反，是完整的标识符改名）。

## 1. 自动打开回退（仅 EditorOpenMode.Auto）

- 仅当用户以 `EditorOpenMode.Auto` 打开文档时触发回退。三类失败会回退：格式探测异常、专用编辑器加载异常、编辑器报告 `CompileError`。
- 回退顺序：先把失败详情写入全局日志（`LogService`，来源 `Workspace`）→ 关闭失败的专用编辑器标签 → 打开同一路径的十六进制视图。
- **不回退**的情况：用户显式选择的打开方式（保持原错误提示）；已有文档的陈旧错误；`Firmware` 编辑器原有的回退逻辑（保持不变，未并入本机制）。
- 实现位于 `UotanStudio/ViewModels/Workspace/WorkspaceViewModel.cs` 与 `UotanStudio/Services/Ui/Workspace/Documents/DocumentOpenRegistry.cs`；回归测试 `UotanStudio.Tests/Services/WorkspaceAutoOpenFallbackTests.cs`。

## 2. APK → APP 统一改名

按用户更正采用大写 `APP` 前缀——不是 `Application`（过长），也不是旧名 `Apk`。

- 文件重命名（含配套 `.cs` / `.Signing.cs`）：`APPEditorView.axaml(.cs)`、`APPEditorViewModel.cs`、`APPEditorViewModel.Signing.cs`、`APPSigningWindow.axaml(.cs)`。
- 类型与接线同步：`APPEditorView`、`APPEditorViewModel`、`APPSigningWindow`、`EditorOpenMode.APP`、`HostWindowKind.APPSigning`、`APPDocument`、`OpenAPPAsync`、`Menu_APPSigner`；涉及 DI 注册、文档打开注册表、消息类型、属性面板、菜单、XAML 的 `x:Class`/`x:DataType`、本地化键（Menu/Dock 的 `.resx` 与 `.zh-CN.resx` 及 `LocaleKeySets.cs`）与架构门禁清单。全仓旧名引用已清零。
- **保留不改名（向后兼容边界）**：
  - 会话快照的 `Kind` 仍写 `"Apk"`，避免已有保存的会话失效。
  - Firmware 层的 `ApkSigning*` 格式/签名类型不改名——它们属于固件格式/签名域，不是 UI 层。

## 3. 验证结果

| 检查 | 结果 |
| --- | --- |
| Debug 编译（宿主+测试，`BuildProjectReferences=false` 复用缓存依赖） | 0 警告 0 错误 |
| `dotnet format` whitespace/style（仅本次改动文件） | 通过 |
| 定向测试：回退、路由、宿主分层门禁 | 14/14 通过 |
| 全量测试 | 7024/7024 通过，0 失败 0 跳过 |
| NativeAOT `win-x64` publish（缓存依赖） | 成功；无新裁剪/AOT 警告，仅既有 Satori002 实验性提示 |

边界：全量 `dotnet build UotanStudio.slnx` 期间被并行会话正在编辑的 `UotanStudio.Comm/Protocols/Adb/AdbServerShellChannel.cs`（`AsTask` 扩展缺失）阻断，该文件非本轮修改；故编译与发布均复用已构建的依赖 DLL。GUI 交互未做人工验证。
