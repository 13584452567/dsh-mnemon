---
id: "5fb7ea03-0d9c-4f00-917a-784d1e10d643"
title: "Flash 侧边操作区 2×4 矩阵与读取信息/读取分区表拆分（UotanStudio）"
description: "FlashView 通用动作区改固定 2×4 Grid 的排布与取舍；ReadFactsAsync/ReadAsync 拆分、PartitionTableAvailable 与 ShouldReplacePartitionRows 语义、PartitionTableRead 门控范围、本地化键、构建/格式化/测试实测结果与未做界面走查的边界。"
status: "active"
created_at: "2026-11-09T13:50:55.368Z"
updated_at: "2026-11-09T13:50:55.368Z"
content_hash: "af66d295de59a91da67bd885d84067fe59254622dd40ece43806c2641f399b92"
source_paths:
  - "UotanStudio/Views/Shell/FlashView.axaml"
  - "UotanStudio/Views/Shell/FlashView.axaml.cs"
  - "UotanStudio/Services/Flash/FastbootDeviceInfoService.cs"
  - "UotanStudio/ViewModels/Flash/FlashControlGate.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Gating.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Operations.cs"
  - "UotanStudio/Locale/Common.resx"
  - "UotanStudio/Locale/Common.zh-CN.resx"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio.Tests/Flash/FlashControlGateTests.cs"
session_ids:
  - "mnemon-run-v1-abacc7e2-06ea-4cee-8151-319345e7d759"
memory_body_ids:
  []
---

# Flash 侧边操作区改造：2×4 按钮矩阵与「读取设备信息 / 读取设备分区表」拆分（UotanStudio）

## 背景与目标

[FlashView.axaml](UotanStudio/Views/Shell/FlashView.axaml) 的通用动作区原本是 `JustifiedWrapPanel` + 6 个按钮，新增动作后换行位置不可控。同时「读取设备信息」在 fastboot 下同时承担设备状态与主分区表回填两件事，无法只刷新其中一半。

## 布局：固定 2×4 矩阵

- 通用动作容器由 `JustifiedWrapPanel` 换成两列四行 `Grid`，每格显式写 `Grid.Row`/`Grid.Column`，等宽两列、行/列距 6px；沿用原 `pane-action` 样式（居中、`MinHeight 32`、12px 换行文字、`MaxLines 2`）。
- 排布：`发送引导程序 | 读取设备信息`、`回读选中分区 | 刷入选中分区`、`擦除选中分区 | 取消`、`切换槽位 | 读取设备分区表`。
- 代价与取舍：固定网格放弃了自动换行/拉伸，窗口极窄时不再自适应；收益是格子顺序与视觉分组稳定，测试可断言「每个 (row,col) 唯一且铺满 2×4」。

## 读取动作拆分

- [FastbootDeviceInfoService.cs](UotanStudio/Services/Flash/FastbootDeviceInfoService.cs)：新增 `ReadFactsAsync`，只取设备事实（不枚举分区表、不查 `is-userspace`）；原 `ReadAsync` 保留分区表路径。`FastbootDeviceInfo.PartitionTableAvailable` 标明本次是否真的枚举到分区表——用它区分「枚举成功但为空」与「根本没查」。
- [FlashViewModel.Operations.cs](UotanStudio/ViewModels/Flash/FlashViewModel.Operations.cs)：`OnReadInfoClick` 的 fastboot 分支只填设备状态表，不再清空/回填主分区列表；新增 `OnReadPartitionTableClick` 负责回填。是否替换现有行由 `ShouldReplacePartitionRows` 判定：必须枚举成功，且未加载进迭时空（SpacemiT）包时保留其条目。包状态重置抽到 `ResetLoadedPackageState`。
- 门控 [FlashControlGate.cs](UotanStudio/ViewModels/Flash/FlashControlGate.cs)：新增 `PartitionTableRead`，只对 fastboot 开放（BootROM 下载模式除外——其它协议各有自己的分类读取动作）。注册点 [FlashViewModel.Gating.cs](UotanStudio/ViewModels/Flash/FlashViewModel.Gating.cs)，并补 `AutomationProperties.Name`。
- 本地化：[Common.resx](UotanStudio/Locale/Common.resx) / [Common.zh-CN.resx](UotanStudio/Locale/Common.zh-CN.resx) / [LocaleKeySets.cs](UotanStudio/Locale/LocaleKeySets.cs) 新增 `Flash_ReadPartitionTable`、`Flash_PartitionTableUnavailable`、`Flash_PartitionTableKeptPackage`。

**不变量**：信息读取（`ReadFactsAsync`）永远不写主分区列表；分区表写入只有 `OnReadPartitionTableClick` 一条路径，且必须先过 `PartitionTableAvailable` 与 `ShouldReplacePartitionRows`。相关门控基线见文档 `24ce81b6-1a5a-4a89-be15-0fb27385a294`（忙碌态名单与常启用集合）与 `10a83a9a-0d60-45c3-a914-e4889ba4749c`（启用策略与 `SetBusy` 语义）。

## 验证（本次实测）

- 全量 `dotnet build UotanStudio.slnx -c Debug`：0 警告 0 错误。
- `dotnet format` 的 `whitespace` 与 `style` 双门 `--verify-no-changes`：退出码均 0。
- 定向测试：`Flash` 命名空间 188/188、`Architecture` 27/27、`Services` 2082 通过 / 7 跳过（环境门控）、`LocaleDictionaryTests` 6/6。
- 全量 `dotnet test --project UotanStudio.Tests`：9122 用例 / 9081 通过 / 4 失败 / 37 跳过。4 例失败全部是 `Firmware.FileMagicDifferentialTests`：本机 `PATH` 上的 `file` 对 XZ/Zstandard/bzip2/cpio 短夹具返回 `data`/`ASCII text`，属既有 oracle 环境差异，与本次改动（不涉及 magic 侦测）无关，已手工复现该 `file` 输出。

## 未验证边界

- **运行时界面观感未做人工走查**：启动了 `UotanStudio.Desktop.exe` 试图截图核对，但 WCU 截图通道连续多次返回同一张缓存帧（字节数完全相同），无法确认实际排布；矩阵结构只经 XAML 解析测试与编译绑定校验。
- 未提交（按仓库纪律，用户未要求提交）。

## 复现提示

- 判断「分区表是否可用」要看 `PartitionTableAvailable`，不要用「行数为 0」推断；空表是合法结果。
- 新增通用动作按钮时同步改三处：`Grid.Row`/`Grid.Column`、`FlashControlGate` 的开放集合、以及矩阵铺满测试的期望单元格数。
