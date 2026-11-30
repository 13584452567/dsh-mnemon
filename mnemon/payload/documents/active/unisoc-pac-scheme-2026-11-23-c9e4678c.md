---
id: "c9e4678c-bf2f-4c0c-84a9-4d8e33267068"
title: "Unisoc PAC 烧录网格五列与 scheme 布局元数据解析（2026-11-23）"
description: "紫光 PAC 烧录网格五列的取值来源与真实包实测、官方 MainPage.cpp 对照、ResolveLayout 解析、externalImages 外部文件通道、三个真实缺陷修复与 6490 项无失败验证及未验证边界。"
status: "active"
created_at: "2026-11-22T23:09:33.111Z"
updated_at: "2026-11-22T23:09:33.111Z"
content_hash: "b977c19004c91b8c97795d42029aa58b8368abc36c2828abd6003179e6813641"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/Pac/SprdPacLoaders.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocFlashPlan.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocFlasher.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Unisoc.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Operations.cs"
  - "UotanStudio.Tests/Protocols/UnisocFlashTests.cs"
  - "VERIFICATION.md"
session_ids:
  - "mnemon-review-v1-290a7754-465e-4232-ae97-cf66f4ed4950"
memory_body_ids:
  []
---

# Unisoc PAC 烧录网格五列与 scheme 布局元数据解析（2026-11-23）

## 范围与用户约束
本轮把紫光展锐 PAC 烧录网格的空缺列补成五列（存储介质 / 文件 / 命令 / 偏移 / 大小），数据全部取自包内明文 scheme XML，而不是 PAC 目录条目。用户明确提出两条约束：**不解压**（PAC 仍原地流式读取，不得为解析先解包），以及文件列显示 `PAC:包内文件名` 并允许手动改选外部文件。

相关工作：上一轮 scheme/擦除语义见 `4d16bec4-620d-4ded-ba2a-e57ef8c68671`；更早的加密 XML 判读（当时认为 XML 不可解析）见 `df359003-f4c4-4456-aa92-0fb425b36e31`，本轮以"scheme 可解析"结论为准。

## 列的取值来源（已用真实 PAC 核对）
| 列 | 来源 | 真实 PAC 实测 |
|---|---|---|
| 存储介质 | `Product/FlashTypeID` | `1` → `Nand Flash`（`0` = Nor，其它值原样上报，不臆测） |
| 文件 | scheme `IDAlias` | 随手写 `PAC:prodnv.img` |
| 命令 | scheme `Type` | `CODE2`/`EraseFlash2`/`NAND_FDL` 等 |
| 偏移 | `Block/Base` | 除 FDL1(`0x00005500`)、FDL2(`0x9EFFFE00`) 外全为 `0x0`，官方同样置空 |
| 大小 | `Block/Size`，无值时回退负载长度 | 仅 `ProdNV=0xA00000`、`PhaseCheck=0x100000` 非零 |

关键判读：**PAC 目录条目的 `Addr`/`AddrNum` 在真实包里全为 `0x0`**，因此偏移只能取自 scheme 的 `Block/Base`；这一点在实现前先用真实包验证过，没有依赖目录地址。

官方对照：列填充逻辑与 `reference/SPD_Flash_Tool_Source_Code` 中 `Source/MainPage.cpp:600-653`（`m_lstProductInfo` 填充）逐条一致，列名见 `DLoader.rc:818`。

## 实现改动（7 文件，+418/-29）
- `UotanStudio.Firmware/VendorFirmware/Pac/SprdPacLoaders.cs`：新增 `ResolveLayout`，解析 `IDAlias`、`Type`、`Block@id`、`Block/Base`、`Block/Size`、`FlashTypeID`。
- `UotanStudio.Comm/Protocols/Unisoc/UnisocFlashPlan.cs`：条目携带偏移、声明大小、介质、包内文件名；`PackagePath` 留在计划上（不在条目上）。
- `UotanStudio.Comm/Protocols/Unisoc/UnisocFlasher.cs`：新增 `externalImages` 通道，逐行可用外部文件替换包内条目；缺文件的行在写入前跳过。
- `UotanStudio/Services/Devices/DeviceMonitorService.Unisoc.cs`：透传该通道。
- `UotanStudio/ViewModels/Flash/FlashViewModel.Unisoc.cs`：`BuildUnisocPlanRows` 填五列（`DescribeUnisocStorageMedium`、`FormatUnisocBase`、`DescribeUnisocEntrySize`、`FormatUnisocPackagedFileName`），`AcceptsFile=true`、`FilePath=plan.PackagePath`。
- `UotanStudio/ViewModels/Flash/FlashViewModel.Operations.cs`：PAC 行选文件登记，且不并入生成包。
- `UotanStudio.Tests/Protocols/UnisocFlashTests.cs`：新增 3 项测试。

测试基建选择：没有改动既有 `BuildSchemeXml` 公共辅助方法（避免影响其它用例），而是新增专用 scheme 构造器 `LayoutSchemeXml()` 供新字段用例使用。合成的测试 PAC 头 `headerSize=2124`、条目 `entrySize=2580`。

## 过程中修掉的三个真实缺陷
1. **介质退回 0**：`FlashTypeOf` 原先依赖"包名匹配产品名"，而真实/测试包可能根本没有 `ProductName`，导致 `FlashTypeID` 恒为 0。新测试 `Load_SchemeDeclaresBlockBaseSizeAndAlias_PlanCarriesThemForTheGrid` 断言 `Expected 1 / Actual 0` 暴露了它；改为**直接取唯一 `Product` 的 `FlashTypeID`**（多 Product 时仍按名字匹配）。
2. **引用不存在的成员**：`image.PackagePath` 编译失败——`PackagePath` 属于计划，不在条目上。
3. **大小列语义与官方不符**：官方把 `Block/Size` 的 `0x0` 视为空；原实现对擦除行直接留空，导致有负载却显示空。改为 `Size` 非正值时回退负载长度，擦除行（无负载）仍为空。

另外修了两处自造问题：插入测试时把 `[Fact]` 顶到行首丢失缩进（`dotnet format whitespace` 报 `UnisocFlashTests.cs(521,6)`），以及 `BuildUnisocPlanRows` 的 XML 文档注释在实现变更后失真（仍称"擦除无大小"），均已同步。

## 验证（本轮实测）
- 全量 slnx Debug 构建：0 警告 0 错误。
- 全量测试：6490 总计 / 0 失败 / 6481 通过 / 9 跳过（51s）。
- 紫光定向 `UnisocFlashTests`：20 项全通过。
- `dotnet format whitespace` 与 `style`：均 exit=0。
- NativeAOT `win-x64 --self-contained` 发布：exit=0，仅既有 Dock XAML 蹦床 `IL2026` 警告，无新增裁剪警告。

## 未验证边界
- **界面列未目视确认**：本轮未改 XAML，但列取值内容变了；`UotanStudio/AGENTS.md` 要求触摸 XAML 渲染的改动需人工确认，仍需在真实紫光设备端点上目视核对。
- **本机无紫光实机**：`FlashTypeID` 与 scheme 字段均为文件级解析，端到端烧录未跑。
- **外部文件替换只到代码路径**：选文件与收集逻辑有测试，真实写入设备未测。
- 擦除行本身仍未在真机执行（沿用上一轮边界）。
