---
id: "e0e0e248-92d6-4c83-85f0-3b0bb3d6a2c3"
title: "Cilica.OptimizerTask 全局 NativeAOT 评估与跨架构结论（2026-12-02）"
description: "Cilica 0.20.8-preview 在 .NET 11 NativeAOT 上的 A/B 实测数据、IL 与 CoreLib 不兼容的运行时崩溃根因，以及对 x64/arm64/riscv64/loongarch64 各 RID 的覆盖判断；结论为不建议采用。"
status: "active"
created_at: "2026-12-01T17:53:09.544Z"
updated_at: "2026-12-01T17:53:09.544Z"
content_hash: "0d28ee3e1c97bbd87bd029e973dc39ef3c80b5fc6ab6b963e113e5465bcf25c7"
source_paths:
  - "Directory.Build.props"
  - "VERIFICATION.md"
  - ".github/workflows/package.yml"
  - "global.json"
session_ids:
  - "mnemon-review-v1-f2fe81ff-5410-4a84-9722-31e74d39216e"
memory_body_ids:
  []
---

# Cilica.OptimizerTask 0.20.8-preview 全局 NativeAOT 评估与跨架构结论（2026-12-02）

> 范围：在 UotanStudio（.NET 11 / SDK 11.0.100，Desktop `PublishAot=true`）上，对 `Cilica.OptimizerTask` 做全局接入的 A/B 实测，以及"能否覆盖 x64 / arm64 / riscv64 / loongarch64"的机制性判断。
> 结论：**不建议采用**。当前版本对 .NET 11 NativeAOT 的产物有功能性破坏，且每个发布 RID 都会被同一根因击穿。
> 实验方式：所有改动在 `%TEMP%\cilica-eval\src` 的独立副本中完成（基线与 Cilica 两套发布产物均可复现）；原仓库 `E:\UotanStudio` 全程未修改（358 个改动为用户原有，三个实验配置文件无 diff）。

## 1. A/B 实测数据（同机、同一份工作区副本、win-x64 self-contained）

| 指标 | 基线 | Cilica 全局 | 变化 |
| --- | --- | --- | --- |
| `UotanStudio.Desktop.exe` | 173,377,024 B | 178,242,048 B | +4.9 MB（变大） |
| 发布目录总量 | 351,949,373 B | 356,193,311 B | +4.2 MB |
| Release build 耗时 | 42 s | 196 s | 4.7× |
| NativeAOT publish 耗时 | 247 s | ~390 s | ~1.6× |
| 裁剪 / AOT 警告 | 39 | 5235 | +5196 |
| ├ IL2117 | 0 | 5193 | 新增 |
| ├ IL2026 | 27 | 28 | +1 |
| └ IL2104 / IL3053 / SATORI002 | 7 / 4 / 1 | 7 / 4 / 1 | 不变 |
| ILC "will always throw" | 0 | 99 | 新增 |
| `--mcp-headless --help` 冒烟 | exit 0 | exit 0xC0000409 崩溃 | 功能破坏 |

基线 39 条警告与 `VERIFICATION.md` 记录的既有集合完全一致，说明对照可信（基线体积数字与发布体积归因文档 `d850e9e9-62b1-41c4-b910-6e9e6a5f51c4` 中不同时期/配置的数字不同，属版本差异，不作直接比较）。

## 2. 致命问题：重写后的 IL 引用 .NET 11 CoreLib 中不存在的类型

ILC 对 Cilica 产物报 99 处 "will always throw"，典型缺失引用：
- `System.Runtime.CompilerServices.MethodTable`
- `System.GC.<AllocateUninitializedArray>g__AllocateNewArrayWorker|77_0`
- `System.Math.<CopySign>g__SoftwareFallback|51_0`

运行验证（两个 exe、同一命令）：
- 基线：`--mcp-headless --help` → exit 0，无输出。
- Cilica：exit `-1073740791` = `0xC0000409`（STATUS_STACK_BUFFER_OVERRUN / fail-fast），`System.TypeLoadException: Could not load type 'System.Runtime.CompilerServices.MethodTable' from assembly 'System.Private.CoreLib'`，栈为 `McpActionRegistry..ctor` → `McpServerHost.BuildTools()` → `McpLauncher.RunHeadlessAsync`。
- 对照：`--managed-device-shell` 两者都因无 adb server 返回 1（OUT 232 / ERR 52 字节），行为一致——崩溃集中在走 MCP/反射相关代码的路径，与 ILC 报的 MethodTable 缺失吻合。

IL2117 覆盖 Comm 的 USB P/Invoke、Avalonia 的 lambda、System.Text.Json 源生成上下文等，是 Cilica 内联/标量替换改变 lambda 结构的系统性副作用。**直接违反项目"不得出现新的裁剪/AOT 警告"的硬约束。**

## 3. 接入范围与失败原因边界

- 按选定范围：在 `Directory.Build.props` 的 AOT 条件块对全部业务库 + Desktop 设 `CilicaAllMethods=true` 并加包引用；未启用 `CilicaAllAssemblies`（避免改动框架程序集）。`PublishAot=true` 下 Cilica 自动加 `--nativeaot-compat --skip-module-initializers`。这是较保守的全局方案，仍然失败。
- 仓库实际只有 Desktop 是 `PublishAot=true`，其余项目是 `IsAotCompatible` + 编译期分析器。
- NuGet 报告包兼容 net11.0，Release 构建 0 错误；但 Cilica 优化器失败时只回退单次程序集并以 `IgnoreExitCode` 继续执行——**构建成功不代表产物正确**。
- BenchmarkDotNet 0.15.8 不识别 .NET 11 runtime moniker（`GetRuntimeVersion not implemented for NotRecognized`），拿不到运行时性能数字；运行时结论改用 NativeAOT 产物冒烟测试。

## 4. 跨架构覆盖结论（用户追问）

机制：Cilica 是**编译期 IL 重写器**，不参与 NativeAOT 原生代码生成。
- `Cilica.Cli.dll` 是 AnyCPU IL 程序集（PE machine=`0x014C`，ILOnly），net10.0 框架依赖，`rollForward=Major`；`tools/net10.0/Cilica.Cli.runtimeconfig.json` 实证。Cilica.dll / CommandLine.dll 同为 0x014C。
- 构建机：任何装有 .NET 10+ SDK/runtime 的架构都能跑（x64/arm64/riscv64/loongarch64 的 dotnet host 都可执行 IL）。目标产物架构仍由 `dotnet publish -r <rid>` 决定；优化后的 IL 与托管架构无关，同一份 IL 被 ILC 分别编译成各架构原生代码。Cilica 代码无 RID 条件分支或指令集特化（优化 pass 为 LINQ 展开、循环强度削减、去虚拟化、方法内联等纯 IL 变换）。
- 项目实际发布 RID（`.github/workflows/package.yml`）：`win-x64/arm64`、`linux-x64/arm64/riscv64/loongarch64`、`linux-musl-x64/arm64`、`osx-x64/arm64`。AGENTS.md 提及的 riscv64/loongarch 工作流已重命名，现为 ci.yml / package.yml / onig-native.yml。

但根因是 **IL 层元数据/引用错误，与 CPU 指令集无关**：ILC 对所有 RID 使用同一套 IL 解析与裁剪分析，因此每个架构都会出现 MethodTable 类型加载失败、`McpActionRegistry..ctor` 的 TypeLoadException，以及约 +5193 条 IL2117。跨架构额外风险：
1. 构建机与目标机 runtime 版本错配：CLI 按 .NET 10 CoreLib 假设做 IL 转换，而项目 `global.json` 固定 SDK 11.0.100；riscv64/loongarch64 用社区 .NET 11 SDK 同样中招。
2. `CilicaAllAssemblies` 会 `--strip-signatures --strip-readytorun` 重写所有自包含/框架程序集，跨 musl/arm64/loongarch 混合运行时包风险成倍放大；本次未启用，仅业务库已崩溃。

## 5. 建议

1. 不要全局启用：当前 0.20.8-preview（2026/11/12，下载约 1.5K）与 .NET 11 NativeAOT 组合不兼容，收益为负。
2. 若仍要探索：限定单个非 AOT 业务库，用 `[Optimize]` 精确标注热点方法并做逐方法 A/B；把警告数 / `TreatWarningsAsErrors` 纳入门禁，防止 IL2117 静默劣化。
3. 未来重评先做单一架构 smoke gate（win-x64）：`--mcp-headless` 不再抛 TypeLoadException、IL2117 零增长，再扩展其它 RID。
4. 跨架构稳妥路径仍是 .NET 11 SDK/ILC 原生 AOT 优化 + 项目已有的 SIMD 指令族分派与 Satori GC。

## 6. 资料来源与局限

- 结论以 NuGet 官方包页、Cilica targets 源文件与本地实测数据为准。本会话 `web_fetch` 因 provider 未注册失败，`advance_fetch` 对 raw.githubusercontent.com / Medium 抓取失败（NuGet 页面成功），外部二手资料未作为依据。
- 未验证：未对 arm64/riscv64/loongarch64 实际执行 Cilica 发布（结论由 IL 层根因与 ILC 架构无关性推导）；未对 musl 变体验证。

相关文档：'d850e9e9-62b1-41c4-b910-6e9e6a5f51c4'（NativeAOT win-x64 发布体积归因与瘦身实测）、'a1173c46-a257-429b-8e58-21a61107f61c'（loongarch64 真机 NativeAOT 发布与 GUI 冒烟）、'fd43303c-33b1-4b48-a3ed-3ba7d9f6fc38'（riscv64 原生资产覆盖评估）。
