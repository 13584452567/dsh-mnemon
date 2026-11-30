---
id: "8f0f9aa4-fdbe-4528-80db-f059c76e3fed"
title: "UotanStudio CI 门禁稳定性修复与 AOT 裁剪警告基线（2026-11-19）"
description: "DisplaySettingsTests Tegra 第6协议断言修复、AdbShellClient shell v2 CloseStdin 竞态产品级修复、AOT 发布裁剪警告基线对比方法与实测数字（27 trim + 11 库 IL2104），以及未提交改动、worktree 残留与人工验证边界。"
status: "active"
created_at: "2026-11-18T19:44:34.431Z"
updated_at: "2026-11-18T19:44:34.431Z"
content_hash: "62733ca38d885c3501cedc0ece7566369f9cd092dd44d6ebb63a60b7ed8eb190"
source_paths:
  - "UotanStudio.Tests/Services/DisplaySettingsTests.cs"
  - "UotanStudio.Comm/Protocols/Adb/AdbShellClient.cs"
  - "UotanStudio.Tests/Services/LocaleDictionaryTests.cs"
  - "UotanStudio.Desktop/UotanStudio.Desktop.csproj"
  - "AGENTS.md"
session_ids:
  - "mnemon-review-v1-c704a2ca-88e9-4e11-8607-a8a8c9d7c69d"
memory_body_ids:
  []
---

# UotanStudio CI 门禁稳定性修复与 AOT 裁剪警告基线（2026-11-19）

> 范围：全量测试稳定性修复 + NativeAOT 发布 CI 门禁复核（win-x64 本机）。工作区当时含多个并行功能改动，基线 HEAD 为 `d14b5087`。
> 关联文档：`b4c0eb13-4c71-4066-b8eb-d5e87d096ba1`（NativeAOT 发布瘦身与构建加速）。

## 1. 两类真问题及修复

### 1.1 确定性失败：DisplaySettingsTests 断言过时
并行功能给 `FlashProtocolCatalog.DefaultOrder` 新增第 6 个协议 `tegra`，测试仍断言 5 项。已在 `UotanStudio.Tests/Services/DisplaySettingsTests.cs` 三处（约 :23/:52/:78）补上 Tegra 断言。与负载无关，单跑也失败。

### 1.2 高负载竞态：AdbLegacyShellTests.ModernDevice（产品级修复）
真 flake：单跑 10/10 通过，全量负载下 2/3 失败。根因是产品代码的时序假设：shell v2 客户端发出的 `CloseStdin` 帧是尽力而为的提示，但快速对端（假传输一次性排队全部应答；高负载下线程池饥饿加剧）先回 `Clse` 关流后，`AdbStream.WriteAsync` 的两处守卫抛异常——首块前的 `InvalidOperationException("Stream is closed.")`（约 :391）与块间 `IOException`（约 :418）。

修复：`UotanStudio.Comm/Protocols/Adb/AdbShellClient.cs`（约 :340）新增 `WriteCloseStdinBestEffortAsync`，仅这两处提示性写入在"流已被远端关闭且非取消"时吞异常并记 trace；用户数据写入语义不变。教训：第一版过滤条件漏了 `InvalidOperationException` 路径，被 stress 抓出后拓宽——stress 验证对这类竞态修复是必要环节。

## 2. 过程教训（非代码问题）

- 同一输出目录上并行 build/test/publish 造成 MSB3027/3021 锁竞争：改为串行执行。
- `LocaleDictionaryTests.LocaleResourceKeys_MatchTheGeneratedManagerIndex` 在 round 2 的唯一失败是 VS 并行编辑导致：`Dock.resx`/`LocaleKeySets.cs`（Services/Locale 目录）03:12 被改动，断言的键序错位（Expected `Dock_DATSegments` / Actual `Dock_Dex_Deobfuscate`，ordinal 排序比较）。单跑复现证实与代码无关；用户编辑完成后测试自恢复。判断这类 resx/键集失败时先查文件 LastWriteTime 是否与测试运行窗口重叠。

## 3. AOT 裁剪警告基线（win-x64 Release 发布实测，2026-11-19）

方法：用 HEAD（`d14b5087`，不含工作区改动）建一次性 worktree `.agents/worktrees/aot-warning-baseline`，分别发布改动前后版本，按警告源分组对比判定"零新增"。

**基线数字（两侧逐项相同，共 27 trim + 11 库 IL2104）**，IL2104 按程序集计数：

| 程序集 | IL2104 数 |
| --- | --- |
| Avalonia.Controls.DataGrid 12.1.2 | 2 |
| Common.Logging 3.4.1 | 1 |
| Dock.Avalonia 12.1.5 | 1 |
| Ursa.Themes.Semi 2.3.1 | 2 |
| Ursa 2.3.1 | 1 |
| LTRData.Extensions 1.0.24 | 1 |
| Semi.Avalonia.Dock 12.0.0.2 | 1 |
| YamlDotNet 18.1.0 | 2 |

trim（IL2026/IL3050 类）主要来源：Avalonia XamlClosure ReflectionBinding（IL2026）、`Avalonia.Utilities.TypeUtilities.TryConvert`（RequiresUnreferencedCode）、Avalonia.Win32 DComposition VTable（UnmanagedCallersOnly 非 blittable，always-throw）、`Makaretu.Dns.LinuxHelper.ReuseAddresss`（Tmds.LibC 缺失，always-throw）。另有 SATORI002（Satori GC 实验性）警告。

后续复核"不得出现新裁剪/AOT 警告"门禁时，可按上述分组直接对比；新增来源即回归。

## 4. 门禁验证结果（2026-11-19）

| 门禁 | 结果 |
| --- | --- |
| Debug 全量构建 `dotnet build UotanStudio.slnx -c Debug` | 0 警告 0 错误 |
| `dotnet format` whitespace + style 双门 | exit 0（顺手修了 `DeviceMonitorService.Tegra.cs` 既有 FINALNEWLINE） |
| 全量测试 | 9745 总 / 0 失败 / 9712 通过 / 33 环境跳过，2m26s |
| ADB 修复类 stress ×3 | 无失败 |
| NativeAOT 发布 `-c Release -r win-x64 --self-contained` | exit 0，产物 168 MB exe，警告与 HEAD 基线完全一致 |

## 5. 遗留事项（截至检查点结束）

1. **14 个修改文件未提交**：用户未选择提交方式；按仓库纪律不主动 commit。
2. **worktree 物理目录残留**：`.agents/worktrees/aot-warning-baseline` 的 git 注册与分支已删，物理目录被 VS 等进程占句柄无法删除；关闭 VS 后手动删除即可，git 元数据已干净（`git worktree list` 只剩主工作区）。
3. **人工验证边界**：
   - ADB 修复影响真实 shell v2 设备交互（快速返回命令如 `getprop`），下次连真机时回归。
   - DisplaySettingsTests 的 Tegra 断言位置由并行功能 owner 复核是否符合产品意图。
   - 所有结论基于 Windows 本机；Linux/macOS/HarmonyOS 后端与真实设备行为未验证。
