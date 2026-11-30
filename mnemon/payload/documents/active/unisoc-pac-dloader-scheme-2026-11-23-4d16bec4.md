---
id: "4d16bec4-620d-4ded-ba2a-e57ef8c68671"
title: "Unisoc PAC 烧录计划：官方 DLoader scheme 语义与擦除步骤对齐（2026-11-23）"
description: "官方 ResearchDownload 源码证据：Flag bit0、CheckFlag 默认勾选、Product 名选 scheme；30 分区 + 7 操作步骤的真实 PAC 核对；擦除行实现、三个真实缺陷修复与验证结果。"
status: "active"
created_at: "2026-11-22T22:01:56.544Z"
updated_at: "2026-11-22T22:01:56.544Z"
content_hash: "1fdcfd2a48433e90ac1bb57e70e00f57d168aa6caf04481772cc0258f545d6cf"
source_paths:
  - "reference/SPD_Flash_Tool_Source_Code"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocFlashPlan.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Unisoc.cs"
  - "VERIFICATION.md"
session_ids:
  - "mnemon-review-v1-193d7691-cf69-4c5c-b63f-0fcbde36e01f"
memory_body_ids:
  []
---

# Unisoc PAC 烧录计划：官方 DLoader 语义对齐与擦除步骤（2026-11-23）

## 范围
UotanStudio 的紫光展锐（Unisoc/Spreadtrum）PAC 烧录计划原先把 scheme 中的无负载操作步骤全部忽略、所有负载步骤默认全选。本轮以官方 ResearchDownload 源码为准，把 scheme 的选取语义、操作/擦除步骤、以及若干真实包暴露的缺陷一次对齐，并完成静态与测试层验证（擦除未上真机）。

相关既有文档：PAC 加密 XML 判读为 `df359003-f4c4-4456-aa92-0fb425b36e31`（当时 XML 判读失败，与本轮"scheme 已可解析"结论不同，以后者为准），BSL 帧宿定位为 `49e72eb1-1c77-4270-a44d-d425c943026e`。

## 官方源码证据（reference/SPD_Flash_Tool_Source_Code）
- `Source/BinPack.h`：`_FILE_T` 注释给出两套独立语义 —— `nFileFlag`（0 = 该条目本身不需要文件，只是操作；1 = 需要文件）与 `nCheckFlag`（1 = 必须下载）；`_X_FILE_INFO_T` 直接保存 XML 的 `dwFlag`/`dwCheckFlag`。
- `Source/XListCtrl.h`：`DI_IS_NEED_FILE(d)=(d)&0x1` —— scheme 的 `Flag` 只按**第 0 位**解释，因此实现改为 bit0 掩码（两份真实 PAC 只有 0/1，结果不变）。
- `Source/BinPack.cpp`：逐字读 `Flag`/`CheckFlag` 两个节点；方案选取路径为 `/BMAConfig/ProductList/Product[@name]/SchemeName`，产品名取自 PAC 头的 `szPrdName`。
- `Source/MainPage.cpp`：默认勾选由 `CheckFlag` 决定（1 = 必须勾选，2 = 可省略，0 = 默认不勾选）。仓库现行为"所有 scheme 负载步骤可勾选且默认全选"，与官方此点**尚未对齐**；方案选取仍是"第一个携带 FDL 角色的 scheme"，多 Product 包才会与官方分歧（两份真实 PAC 的 `ProductList` 只有一个 `Product`，故结果相同）。

## 真实 PAC 的文件级核对
`T1020S-CN-20201127`（4,515,278,898 字节）与 `iPlay40(T1020S)-EN-20210526`（4,515,296,082 字节）：
- 包目录 40 条目 = 30 个 `type=1` 镜像 + 1 XML + 2 FDL + 7 个零长度操作条目。
- 嵌入的 `ums512_1h10.xml` scheme 有 39 个 `File`：`Flag=1` 32 个（含 FDL/FDL2，故 30 个真实分区），`Flag=0` 7 个（`EraseSPL`/`PhaseCheck`/`EraseUBOOTLOG`/`FLASH_LTE`/`EraseMisc`/`EraseSysdumpdb`/`EraseMetadata`）。
- scheme 的镜像集合与包内 `type=1` 条目集合完全相同，差异只在顺序：包目录乱序，scheme 为官方写入顺序 —— 因此刷写计划**由 scheme 驱动**。
- 两包 FDL1 基址 `0x00005500`、FDL2 `0x9EFFFE00`。`flash_use` 在 40 条目里 39 个非零（仅 XML 为零），不具选取力，不用于过滤。

## 实现结果
- 计划层：`Type` 以 `EraseFlash` 开头的无负载步骤展开为"仅擦除"条目（无字节、长度 0）。`PhaseCheck` 属 `CODE2` 检查类，**不**算擦除、不展开。
- 界面层：擦除行带 `IsDestructiveErase`；全选与"已全选"判断统一经 `FlashPartitionEntry.TakesSelectAll`，脚本步骤行与擦除行都不参与全选。
- 勾选擦除行时先撤销勾选、弹危险确认框，确认后才恢复勾选；撤销/恢复经抑制标志实现，不重复弹窗。
- 官方把 `Flag=0` 的操作步骤纳入执行序列，仓库计划已解析但仍未在界面与烧录路径展开（遗留项）。

## 本轮修掉的三个真实缺陷
1. 擦除步骤给的是 `EraseMisc` 这类**操作名**，设备报告的是分区名 `misc`；必须按分区名解析，否则会被误判"设备无此分区"并静默跳过。
2. 真实 scheme 的 `FLASH_LTE` 要擦除 `l_runtimenv1`，而存储层对含 `nv` 的分区直接抛异常；改为跳过并上报，避免烧录中途整体中断。
3. `CheckFlag` 缺失时原先拒绝整个包，与官方"按实际内容取值"不符；改为取零默认值。

## 验证（全部为静态/测试层）
- 定向 `UnisocFlashTests` 18/18 通过（新增：擦除条目暴露、`CODE2` 不列入、产品名匹配、三种回退、全选排除判定）。
- 全量测试 6483 条、0 失败、8 跳过；`dotnet format` whitespace 与 style 均 exit=0；NativeAOT 发布 exit=0，IL2026 警告全部来自 Dock 既有 XAML 弹跳代码。
- 代码中 `Common.resx` 等键顺序与索引相差 1000+ 处：基线复测为 1032 处差异，说明 `LocaleKeySets` 只保证集合相同、不要求文档顺序，新增键后两侧数量一致（1839），不是回归。

## 未完成边界
- 擦除行**未在真机执行过实际擦除**（不可逆，需明确授权 + 真机）。
- 内嵌紫光驱动文件（`UotanStudio.Assets/Assets/drivers/unisoc-spreadtrum/` 仍为空目录）、USB 树筛选与按钮 UI 接线未开始。
