---
id: "f78eea9d-3071-4ee0-8ae7-f88227ddff7f"
title: "单槽设备 A-only 槽位标签：bootslots/ab_update 判定与验证边界（UotanStudio）"
description: "「当前槽位」字段的 A-only 判定：鸿蒙 ohos.boot.bootslots=1、Android ro.build.ab_update 显式 false、ParseSlot 识别 aonly 标记，含设计理由、本地化键、测试结果、无 A-only 真机可对照的未验证边界与三次提交拆分。"
status: "active"
created_at: "2026-11-29T03:12:49.841Z"
updated_at: "2026-11-29T03:12:49.841Z"
content_hash: "eb7630b39224c7bbee40562cee314e53202ba48d9487c9f74462101622f0d7ee"
source_paths:
  - "UotanStudio/Services/Devices/DevicePropertyReader.cs"
  - "UotanStudio.Tests/Devices/DevicePropertyReaderTests.cs"
  - "UotanStudio/Locale/Device.resx"
  - "UotanStudio/Locale/Device.zh-CN.resx"
  - "UotanStudio/Locale/LocaleKeySets.cs"
session_ids:
  - "mnemon-review-v1-920e6146-b6de-453c-8c7f-47560b01f148"
memory_body_ids:
  []
---

# 单槽设备 A-only 槽位标签（UotanStudio）

将「设备当前槽位」字段从仅显示 `Slot A`/`Slot B` 扩展为能显示 `A-only`，用于鸿蒙单槽设备与明确不支持 A/B 的 Android 设备。本文记录判定依据、理由与验证边界；槽位显示名与 `ParseSlot` 的基础映射见既有文档 [a-b-parseslot-adb-uotanstudio-896d5b33](a-b-parseslot-adb-uotanstudio-896d5b33.md)。

## 判定规则（`UotanStudio/Services/Devices/DevicePropertyReader.cs`）

| 平台 | 依据 | 结果 |
| --- | --- | --- |
| 鸿蒙（HDC） | `hidumper -c base` 的 cmdline 中 `ohos.boot.bootslots` | 值等于 `1` 时把槽位标签替换为 `A-only`，其余保留 `Slot A`/`Slot B` |
| Android（ADB） | `ro.build.ab_update` | 仅当明确为 `false`/`0` 时判定 A-only，并把 `slot` 写成 `aonly` 标记 |
| `ParseSlot` | `aonly`/`a-only`/`a_only` | 统一返回 `A-only` |

新增 `ResolveSlotLabel`（鸿蒙）与 `IsAdbAOnly`（Android）两个私有判定，`A-only` 落在既有的「当前槽位」字段里，不新增行、不调整布局；设备详情卡片与 Fastboot 卡片自动沿用。

## 设计理由

- **只认槽位数量这个决定性信号**：鸿蒙侧以 `ohos.boot.bootslots` 为准，缺失时不改写标签，避免把「未上报」误判成单槽。
- **不从「缺少 `ro.boot.slot_suffix`」反推 A-only**：很多旧 Android 构建本来就没有该属性，缺属性与单槽不可混为一谈，因此 Android 侧只在 `ro.build.ab_update` 显式为 false 时标记。
- **忽略 update 分区类型**：它描述的是 payload 格式，而不是设备的实际槽位数量。

## 本地化

`UotanStudio/Locale/Device.resx`、`Device.zh-CN.resx` 各新增一个 `Device_SlotAOnly`（中英文均为 `A-only`），并同步 `UotanStudio/Locale/LocaleKeySets.cs`。资源键与键集合必须同一次提交，否则本地化键集合测试失败。

## 验证

| 项目 | 结果 |
| --- | --- |
| 全量 `UotanStudio.slnx` 构建 | 0 错误 0 警告 |
| `DevicePropertyReaderTests` | 70 通过 |
| `UotanStudio.Tests.Devices` 全命名空间 | 611 通过 0 失败 |
| `UotanStudio.Tests.Architecture` | 30 通过 0 失败 |
| `dotnet format` whitespace / style（改动文件） | 干净 |

新增用例覆盖：单槽 + 有 currentslot、单槽 + 仅后缀、双槽 A/B、缺失 `bootslots` 保持原标签、ADB `ab_update` 四种取值、以及无信号时不做猜测。

## 未验证边界

- **没有 A-only 鸿蒙真机可对照**：`bootslots=1 → A-only` 按 OpenHarmony 命名约定实现并由单元测试固定，未经真机验证。
- 唯一真机（`5XM0225C18001159`）是双槽，仅验证了「`bootslots=2` 不误判为 A-only」这一侧。
- 工作区既有的 3 个 FINALNEWLINE 格式告警（`CopyFeedback.cs`、`RegexGeneratorViewModel.cs`、`RegexGeneratorWindow.axaml.cs`）与本改动无关且未触碰。

## 提交拆分（已提交，未推送）

按关注点拆为三个提交，沿用仓库 `type(scope): 英文标题 + 英文正文 + Signed-off-by` 样式，无 Co-authored-by：

- `6b555e83` `feat(host): report A-only devices in the current slot field` — 判定逻辑
- `22e87846` `feat(host): localize the A-only slot label` — 资源键与 `LocaleKeySets`
- `a3ddca51` `test(host): cover A-only slot resolution` — 单元测试

拆分依据：逻辑可独立回滚而不破坏资源引用；资源键与其键集合必须同提交；测试单独成条符合仓库 `test(host): cover ...` 惯例。
