---
id: "cb30998d-8c7a-49e5-92dd-f1cf6aabf21f"
title: "硬件加速下拉框：可靠 SIMD 实现枚举与即时生效（UotanStudio）"
description: "设置页硬件加速第 4 轮：为何用 SimdCapabilities.SupportedIsas 而非 SimdOps.IsIsaUsable 过滤后端、自动项与 SimdIsa.None 持久化、ProcessIsaCeiling 即时切换、重启提示的删除范围，以及构建/测试/NativeAOT 39 条基线警告与未验证边界。"
status: "active"
created_at: "2026-11-27T05:10:52.037Z"
updated_at: "2026-11-27T05:10:52.037Z"
content_hash: "8796ebf5a8f5df59c0b686ad3e6c710d4f2694b594726032dd1a23c7471f58da"
source_paths:
  - "UotanStudio/Services/HardwareAcceleration/HardwareAccelerationService.cs"
  - "UotanStudio/ViewModels/Shell/SettingsViewModel.Toolbox.cs"
  - "UotanStudio/Views/Shell/SettingsView.axaml"
  - "UotanStudio/Locale/LocaleKeySets.cs"
session_ids:
  - "mnemon-review-v1-126c74f6-54e3-4f6e-bf68-bb74aaf3a39b"
memory_body_ids:
  []
---

# 硬件加速下拉框：只用设备真实具备的 SIMD 实现，切换即时生效（UotanStudio）

设置页「硬件加速」一行的第 4 轮收敛。目标：下拉框只列出当前平台真正可用的内核实现，自动项实时反映生效内核，选择立即生效（不再提示「下次启动生效」）。本文记录结论与原因，便于后续修改该行时不重蹈覆辙。

## 1. 关键判定：用 SupportedIsas，不要用 IsIsaUsable

`HardwareAccelerationService` 新增 `IsReportedByProcessor`，判定式为：

```csharp
(SimdCapabilities.SupportedIsas & isa) == isa
```

原因：`SimdCapabilities.ToIsa` 会把 `SimdKernel.Vector128` 折叠映射成 `Sse2.IsSupported ? Sse2 : AdvSimd`，因此在 x64 上会让 `AdvSimd`、`ArmCrc`、`ArmCrypto` 通过 `SimdOps.IsIsaUsable` 的检查，下拉框出现跨架构的假条目。`SupportedIsas` 由 `DetectSupported()` 依据 `AdvSimd.IsSupported`、`ArmCrc.IsSupported`、`Sse2`、`Avx2`、`Avx512F`、`Avx10` 的真实探测位或运算构建，才是「设备实际具备」的准确集合。

结论：凡是「展示给用户的可选后端」必须过 `SupportedIsas`；`IsIsaUsable` 回答的是「内核能否在本机执行」，两者不等价，不要互换。

## 2. 自动项与即时生效

- 索引 0 为自动项，`LocalizedOption.FromFactory(() => HardwareAccelerationAutoLabel)` 渲染，语言切换后自动刷新，不需要重建集合。
- `HardwareAccelerationAutoLabel` 用 `TitleKeyOf(SimdCapabilities.ActiveIsa)` 解析当前生效内核族，资源格式为 `自动（{0}）` / `Automatic ({0})`；新增键 `Settings_HardwareAccelerationPathAuto`（两份 resx + `LocaleKeySets.cs`），未复用其他模块的近似键。
- 切换立即可用：`SimdOps.DispatchingKernel` 每次调用都重新解析 `ProcessIsaCeiling`，setter 直接写 `SimdOps.ProcessIsaCeiling` 与 `SimdOps.ProcessSoftwareFallback`。自动项持久化为 `SimdIsa.None`，语义是「取最宽可用内核」。
- 因为已经即时生效，「下次启动生效」的文案与相关控件全部删除：`Settings_HardwareAccelerationRestartHint`、`RestartTitle`、`RestartMessage` 三个键（两份 resx + `LocaleKeySets.cs`）、`ShowHardwareAccelerationRestartPrompt()` 及其调用点、XAML 中的提示行。

布局：`ComboBox` 加 `HorizontalAlignment="Right"`，宽度沿用 `settings-choice` 样式的 280；`LacksHardwareAcceleration` 的「无向量实现」提示条保留。

## 3. 涉及文件

- `UotanStudio/Services/HardwareAcceleration/HardwareAccelerationService.cs`
- `UotanStudio/ViewModels/Shell/SettingsViewModel.Toolbox.cs`
- `UotanStudio/Views/Shell/SettingsView.axaml`
- `UotanStudio/Locale/*.resx`、`UotanStudio/Locale/LocaleKeySets.cs`

## 4. 验证结果

| 检查 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.slnx --no-restore -c Debug` | 0 警告 0 错误，exit 0 |
| `dotnet format` whitespace / style（6 个改动文件 + 全量） | 通过 |
| `SimdOpsEquivalenceTests` | 173 通过 |
| `UotanStudio.Tests.Architecture` | 30 通过 |
| `UotanStudio.Tests.Usb` | 45 通过 |
| `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained` | 成功，`PUB_EXIT=0` |
| AOT/裁剪警告 | 39 条，与基线一致：IL2026×27、IL2104×7、IL3053×4、SATORI002×1；指向改动文件的警告为 0 |

警告全部来自第三方程序集（Ursa、Ursa.Themes.Semi、Dock.Avalonia、YamlDotNet、LTRData.Extensions、Avalonia.Controls.DataGrid、Semi.Avalonia.Dock、Common.Logging）与 Avalonia 生成的 XAML 绑定/命令蹦床代码；`ilc` 另有 `Makaretu.Dns.LinuxHelper.ReuseAddresss` 因缺少 `Tmds.LibC` 的「总是抛出」提示，属既有噪声。

## 5. 未验证边界

- **未做人工界面验证**：按 `UotanStudio/AGENTS.md`，XAML 渲染改动必须人工查看。下拉框在真实窗口中的右对齐、`自动（AVX-512）` 实际文字、切换后当前会话是否立即换内核，均需启动程序确认。
- 未在 ARM64 或 LoongArch 实机验证；那些平台只出现对应家族实现是由 `SupportedIsas` 逻辑保证的推断，不是实测。
- 未跑整个 `UotanStudio.Tests.Services` 命名空间：按 `UotanStudio/AGENTS.md` 记录，该命名空间并行运行时稳定失败 2–3 项，不作为门禁。
- 工作区中 `MtkLegacyPartitionTable*`、`MtkBromLayoutHeader` 等文件的 `dotnet format whitespace` 报错是先前就存在的无关改动，未触碰。
