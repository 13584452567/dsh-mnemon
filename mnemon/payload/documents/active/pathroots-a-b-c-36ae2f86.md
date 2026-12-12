---
id: "36ae2f86-5676-4721-881d-cf2366c95524"
title: "路径根契约 PathRoots 收敛：依赖方向证据、迁移实测与 A/B/C 落点"
description: "UotanStudio 路径根抽象（IPathRoots/PathRoots）收敛到 Core 的架构依据与实测证据：真实 ProjectReference 依赖链、为何契约与 Compress/Assets 临时目录不能进 Pipeline、已完成的 FileSystem 11 处与 Firmware 14 处迁移数据、TempRoot 目录保证缺口修复、宿主 31 处待办与 A/B/C 待裁决选项。"
status: "active"
created_at: "2026-12-12T05:52:38.550Z"
updated_at: "2026-12-12T05:52:38.550Z"
content_hash: "a094d35562e631f09570f2e9f53df2c3128ec31123f79bd11bcde5db5f2ade2e"
source_paths:
  - "UotanStudio.Core/Core/Paths/PathRoots.cs"
  - "UotanStudio.Compress/Shared/IO/ScratchFile.cs"
  - "UotanStudio.Pipeline/Projects/Schemes/SchemeAssetStore.cs"
  - "UotanStudio.Assets/AssetStore.cs"
  - "UotanStudio.Assets/HttpAssetSourceTransport.cs"
  - "UotanStudio.FileSystem/Erofs/Builder/ErofsBuilder.cs"
  - "UotanStudio.Firmware/Formats/Payload/PayloadTool.cs"
session_ids:
  - "mnemon-review-v1-dc345048-2199-4428-8a2a-66959e44f554"
memory_body_ids:
  []
---

# 路径根契约（PathRoots）收敛：依赖方向证据与迁移现状

状态：**迁移部分完成，架构落点待用户裁决（A/B/C）**。本文记录已完成的事实与实测证据，避免后续代理重复推导。

## 1. 为什么契约必须留在 Core，而不能进 Pipeline

用户提出"所有文件路径相关抽象与门面都要收入 Pipeline 子项目"。实测各 `.csproj` 的 ProjectReference 显示的真实依赖链：

```text
UotanStudio（宿主）
  └─ Pipeline
       └─ Firmware
            └─ FileSystem
                 └─ Core
                      └─ Assets ─ Compress ─ Hash / Net / Diagnostics
```

关键证据：

- `UotanStudio.FileSystem` 引用 `Core`、`Compress`、`Diagnostics`、`Hash`（不引用 `Pipeline`）。
- `UotanStudio.Firmware` 引用 `Core`、`FileSystem`、`Assets`、`Compress`、`Diagnostics`、`Hash`。
- `UotanStudio.Core` 引用 `Assets`、`Diagnostics`、`Hash`。
- `UotanStudio.Compress` 引用 `Diagnostics`、`Hash`（`Assets` 只引用 `Compress`/`Hash`/`Net`）。

结论：路径根是最底层概念，而 `Pipeline` 位于倒数第二层。若把 `IPathRoots`/`PathRoots` 放进 `Pipeline`，`Firmware`/`FileSystem` 中受影响的 **25 处**临时目录写入就变成"下层引用上层"，直接形成程序集环、编译立即失败。这不是风格问题。

同理，**`Compress` 与 `Assets` 中的临时目录调用不能迁移**：二者位于 `Core` 之下（`Core` 依赖 `Assets`），无法引用 `PathRoots`。`UotanStudio.Compress\Shared\IO\ScratchFile.cs` 保持原样，其 XML 注释已说明"该工厂存在的原因是 Compress 位于固件共享内核之下，无法调用内核自身的临时文件辅助方法"。**刮擦位置由上层决定**是这些叶子库的正确边界。

## 2. 已完成的改动

### 契约本体
`UotanStudio.Core/Core/Paths/PathRoots.cs`：`IPathRoots`、`PathRoots`（`Register`/`Current`/`Root`/`DefaultProjectsRoot`/`TempRoot`）、`PlatformPathRoots`（平台默认值：Windows `%APPDATA%\UotanStudio`、macOS `~/Library/Application Support/UotanStudio`、Linux XDG `~/.local/share/UotanStudio`；刮擦数据用系统临时目录）。构建 0 警告 0 错误。

### 撤销的重复根推导
- `AppPaths` 原有 `ComputeRoot`/`ComputeDefaultProjectsRoot` 删除，改为每次从契约读取。`AppPaths` 有约 27 处宿主调用，且带一个 `LogService` 依赖（`LogService.Instance.Write(LogLevel.Warn, "AppPaths", ...)`）——这是它迁入 `Pipeline` 时必须解除的耦合。
- `DeliveryService.DefaultUserDataRoot()` 删除，改为 `Path.Combine(PathRoots.Root, "delivery-tools")`。
- `UotanStudio.Pipeline\Projects\Schemes\SchemeAssetStore.cs` 的 `CreateRunDirectory` 默认父目录改用契约。

### 库层迁移（实测，非声明）
| 项目 | 迁移处数 | 剩余 `Path.GetTempPath()` | `PathRoots.TempRoot` 出现数 | 构建 |
| --- | --- | --- | --- | --- |
| `UotanStudio.FileSystem` | 11 | 0 | 11 | 0 警告 0 错误 |
| `UotanStudio.Firmware` | 14 | 0 | 14 | 0 警告 0 错误 |

FileSystem 涉及 7 个文件：`Erofs/Builder/ErofsBuilder.cs`、`Erofs/Builder/ErofsBuilder.Layout.cs`、`Erofs/Parser/ErofsParser.cs`、`Ext4/Builder/Ext4Builder.cs`、`Ext4/Builder/Ext4Builder.SharedBlocks.cs`、`F2fs/F2fsBuilder.cs`、`Rebuilding/FileSystemPreservation.Unpack.cs`。

### 契约缺口修复（由迁移代理发现）
`PathRoots.TempRoot` 的 getter 现在在目录缺失时调用 `Directory.CreateDirectory`，并吞掉 `IOException`/`UnauthorizedAccessException`。原因：消费方用本值拼接路径后常以"仅新建"（create-new）模式打开，宿主若公布尚不存在的目录，第一次写入即失败；创建失败不在访问器抛出，由调用方针对自己拿到的路径报告 I/O 错误。

## 3. 待处理

- **宿主侧 31 处 `Path.GetTempPath()`**（`UotanStudio/` 下，已由 `host-temp-migrator` 接手），用例清单见 `Services/**`、`ViewModels/**`、`Views/**`、`Workflow/Nodes/**`；`Services/Flash/FlashCompressedImage.cs`、`Services/Flash/FlashRootImage.cs`、`Services/Patching/PatchRun.cs` 等为短文件型调用点。
- 其余统计：宿主 `GetTempPath()`=33、`Pipeline`=1、`Core`=4（`Core` 中为契约自身的默认值实现，属预期）。
- 契约单测、`Architecture` 架构门、全量 slnx 构建与 `dotnet format`。
- `UotanStudio/AGENTS.md` 中"可写持久化位置统一经 `AppPaths`"段落需随落点决定更新路径说明。

## 4. 待用户裁决的落点选项

- **A（代理推荐）**：契约留 `Core`，`AppPaths` 门面迁入 `Pipeline`（解除 `LogService` 直接依赖，改由宿主注入日志回调）。满足"门面进 Pipeline"，25 处不受影响。
- **B**：契约也进 `Pipeline`。则 `Firmware`/`FileSystem` 的 25 处必须改为显式参数注入（改构建器签名与所有调用方），已完成的迁移需重做。
- **C**：新建 `UotanStudio.Paths` 叶子项目，层次最干净，所有层都能引用，门面仍进 `Pipeline`；需改解决方案与架构门。

用户未回答前，契约暂留 `Core`，两个库层迁移保持现状（已编译通过）。按规则，无回答不等于许可。

## 5. 方法论备注

并行迁移的划分方式是"按项目切成互不重叠的写入范围"：`fw-temp-migrator`（Firmware）、`fs-temp-migrator`（FileSystem）、`host-temp-migrator`（宿主），主代理自留 `Pipeline`/`Assets`/`Compress` 判定。对代理报告不盲信：用 `git diff --stat` 与剩余调用点计数复核了实际改动。
