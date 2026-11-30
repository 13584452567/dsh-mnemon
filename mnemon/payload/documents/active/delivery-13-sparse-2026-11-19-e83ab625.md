---
id: "e83ab625-ab23-4607-bdfc-1d83d0357265"
title: "Delivery 交付面板审查 13 项修复：sparse 校验进契约层、状态恢复补全、交互语义与验证（2026-11-19）"
description: "Delivery 面板审查全量修复交接：SPARSE×卡刷包互斥 fail-loud 校验进 Pipeline Validate.cs、宿主恢复链路(压缩包名/脚本读回/签名密钥失效清理)、设备类型与 sparse 记忆、AutoZero 关闭确认、侧栏分组解锁、日志降噪、重新打开脚本按钮、6 个新 locale key;含实测构建/测试/format 结果与未验证边界。"
status: "active"
created_at: "2026-11-18T18:17:43.118Z"
updated_at: "2026-11-18T18:17:43.118Z"
content_hash: "c6a1137f755e9c42745589ee40ae09533502aafee808d43c32c4e06173c7b3cb"
source_paths:
  - "UotanStudio.Pipeline/Delivery/Build/Validate.cs"
  - "UotanStudio/Views/Shell/DeliveryView.axaml.cs"
  - "UotanStudio/Views/Shell/DeliveryView.Operations.cs"
  - "UotanStudio/Views/Shell/DeliveryView.SigningKeys.cs"
  - "UotanStudio/Views/Controls/DeliveryCompositionView.axaml.cs"
  - "UotanStudio/Views/Controls/DeliveryOutputView.axaml.cs"
  - "UotanStudio/Views/Shell/DeliveryView.axaml"
  - "UotanStudio/Assets/Locales/Common.resx"
  - "UotanStudio/Assets/Locales/Common.zh-CN.resx"
  - "UotanStudio.Tests (Delivery 194 tests, LocaleDictionaryTests 6 tests)"
session_ids:
  - "mnemon-review-v1-de05ed27-6ca8-4ff4-ac81-e232dab65fc6"
memory_body_ids:
  []
---

# Delivery 交付面板审查 13 项修复（实现交接，2026-11-19）

范围：`UotanStudio.Pipeline` 交付契约层 + `UotanStudio` 宿主 Delivery 面板。改动未提交；工作区含并行功能改动（whitespace 门存在既有违规 `DeviceMonitorService.Tegra.cs:99` FINALNEWLINE，非本轮文件，按纪律未动）。

## 一、修复清单（13 项）

**Pipeline（契约层）**
1. **SPARSE × 卡刷包互斥进入校验路径**：`UotanStudio.Pipeline/Delivery/Build/Validate.cs`（约 L107）新增 `PackSuper && Sparse && OrganizeDirectory && Recovery` 的 fail-loud 拒绝。理由：dd 安装器不识别 sparse 头，此前该组合被构建期静默改写，MCP 无头消费者无从得知。非 Recovery 的组织式 sparse 保持既有 RAW 改写契约（有测试冻结）；`ForOutput`/`Output.cs` 未动。

**宿主 P0（状态丢失）**
2. **压缩包名恢复**：`DeliveryView.Operations.cs` 的 `RestoreDelivery` 回填 `ZipArchiveNameBox.Text = plan.ArchiveName`。
3. **脚本编辑读回**：`DeliveryOutputView.axaml.cs` 的 `Restore`（约 L278）按 `plan.Scripts` 重建文档、`GeneratedScripts` 恢复基线（可判 Modified）、`OpenScripts` 决定打开集合、`ScriptCarets` 恢复光标、`_fingerprint` 保留——重载后已编辑脚本不再被强制重生成。宿主对 `plan.Scripts` 不再重复 `DeliveryValidation.IsScriptName` 校验（该 API 是 Pipeline internal，宿主访问不到；持久化数据由校验后的捕获写入，信任持久化层——第三方篡改状态 JSON 的非法键名会在 Capture/发布链路被 `DeliveryValidation` 拒绝）。
4. **签名密钥失效**：`DeliveryView.SigningKeys.cs`（L60/L109）匹配落空时清空身份路径/证书/指纹并提示 `Delivery_SigningKeyMissing`，不再把死路径写进计划。

**宿主 P1（交互语义）**
5. **设备类型不再静默翻转**：显式选择记入 `_deviceTypeMemory`（DeliveryView.axaml.cs L39），被隐藏的类型再次可见时恢复（L149–150）；仅全新状态才默认 VAB。
6. **自动零分区关闭需确认**：`DeliveryCompositionView` 新增 `AutoZeroDisableConfirm` 委托（L28），宿主在 `DeliveryView.Operations.cs`（L43）弹 `Delivery_AutoZeroDisableConfirm` 确认框，取消则回滚勾选；恢复/重置路径（容器为空）不弹。
7. **侧栏分组解锁**：确认容器后仅锁定 `OutputOptions`/`ProjectSettingsSelector`/`SuperSettings`/`PayloadSettings`；输出目录、压缩包名、ZIP 签名保持可用，运行期仍全锁。
8. **日志降噪**：`ReadSourceSettings` 的探测失败仅在「使用工程设置」启用时记 Warn。

**宿主 P2（边界）**
9. RAW/SPARSE 单选钮加 ToolTip（`Delivery_SuperFormatRawHint/SparseHint`）；SPARSE 选择记忆 `_sparseBeforeZip`（L40，仿 `_txtScriptBeforeZstd`），ZIP 勾选时记 L169、恢复时按计划重置（L392）。
10. AutoZero 复选框加 ToolTip（`Delivery_AutoZeroHint`）说明行为与清空后果。
11. 覆盖确认完整清单写入统一日志（对话框仍列前 10 项 + `Delivery_OverwriteMore` 计数）。
12. 输出区新增「重新打开已关闭脚本」History 图标按钮（`DeliveryOutputView.axaml` L144–146），与 Ctrl+Shift+T 共用 `ReopenLastClosedDocument`（L316；L75/L80 事件接线）。
13. **Locale**：6 个新 key（`Delivery_SigningKeyMissing`、`Delivery_SuperFormatRawHint`、`Delivery_SuperFormatSparseHint`、`Delivery_AutoZeroHint`、`Delivery_ReopenScript`、`Delivery_AutoZeroDisableConfirm`）同步 `Common.resx` / `Common.zh-CN.resx` / `LocaleKeySets.cs`（anchor 约 L916，`Delivery_OverwriteMore` 之后）。

## 二、验证结果（实测）

- 全量 `dotnet build UotanStudio.slnx -c Debug`：宿主 **0 警告 0 错误**（首跑发现 1 处 `DeliveryValidation.IsScriptName` internal 误用 CS0117，已按上文第 3 项方式修复后重过）。
- Delivery 测试命名空间：**194 通过 / 0 失败**，含改写的 Sparse 拒绝测试与新增的 fastboot-sparse 契约测试（首次启动有旧 dll 写回竞态，重建后确认跑的是新字节）。
- LocaleDictionaryTests：**6 通过**（首跑失败系过期 dll 竞态，重建后通过）。
- `dotnet format style --verify-no-changes`：**通过**。
- `dotnet format whitespace`：唯一违规 `DeviceMonitorService.Tegra.cs:99`（FINALNEWLINE），非本轮改动文件，属工作区既有状态，未动。

## 三、未验证边界与遗留

- 确认/取消往返、密钥失效提示、SPARSE 记忆恢复等真实窗口行为无自动化覆盖，按 `UotanStudio/AGENTS.md` 需人工验证。
- 本轮未执行 NativeAOT `dotnet publish UotanStudio.Desktop` 最终验证门。
- 进阶修（纯 fastboot 组织式交付放行 sparse super）未实施——它改变 `DeliveryOutputEquivalenceTests` 语义，需单独评审。
- `UpdateProjectDefaults`（DeliveryView.axaml.cs L260 起）在方案切换时重置 `_deviceTypeMemory = "VAB"`、`_sparseBeforeZip = false`（L266–267），全新状态判定依赖 `_solutionPath` 与 `ProjectContextService.CurrentSolutionPath` 比较。
