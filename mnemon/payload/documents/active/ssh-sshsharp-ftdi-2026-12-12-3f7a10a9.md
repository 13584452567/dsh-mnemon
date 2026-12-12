---
id: "3f7a10a9-18ab-48a3-9103-102e7607931a"
title: "工作区遗留改动收敛为四个提交：SSH/SshSharp、画布网格、FTDI 协议与界面（2026-12-12）"
description: "把遗留工作区拆成 ca26209c/5422b710/e8226a1a/b763bab9 四个提交的过程与验证；记录 FTDI 线无法按 Comm/宿主分层拆分的原因（DeviceProtocolKind.Ftdi、DeviceInfo.IsFtdiBridge 定义在宿主项目、测试宿主引用宿主），Porta.Pty 2.2.5 的并入偏差、索引错位修复与 100/960/220 测试通过、未推送状态。"
status: "active"
created_at: "2026-12-11T22:53:26.603Z"
updated_at: "2026-12-11T22:53:26.603Z"
content_hash: "96f34d55330e2d4f4d8a7854e1a032a05cce7700e2960d3edde0a5d9d571ada6"
source_paths:
  - "UotanStudio/Services/Remote/SshRemoteFileSystem.cs"
  - "UotanStudio/Views/Controls/CanvasGrid.cs"
  - "UotanStudio.Comm/Protocols/Ftdi/FtdiOfflineImageFactory.cs"
  - "UotanStudio/Services/Devices/FtdiDeviceMatcher.cs"
  - "UotanStudio.Tests/Devices/FtdiDiscoveryTests.cs"
  - "Directory.Packages.props"
session_ids:
  - "mnemon-review-v1-9107cbf6-6ced-4d42-8c9a-95f372429e11"
memory_body_ids:
  []
---

# 剩余工作区收敛为四个提交：SSH 迁移、画布网格、FTDI 协议与界面（2026-12-12）

日期：2026-12-12。范围：`E:\UotanStudio` 的遗留工作区清理与提交。状态：已提交到本地 `master`，**未推送**（`origin/master` 仍为 `0952aa1b`），工作区干净（status 60 → 0），临时工作树已删除。

## 一、新增四个提交

| 提交 | 说明 | 主要内容 |
| --- | --- | --- |
| `ca26209c` | `refactor(remote): move SFTP sessions to SshSharp` | SFTP 会话迁到 SshSharp 1.3.0（替换 SSH.NET），主机密钥改用应用自有 `known_hosts` 校验；4 文件 +57/−48 |
| `5422b710` | `fix(ui): draw the node canvas backdrop in the host` | 新增 `CanvasGrid`，修复 NodifyM 网格在缩放或重挂后不刷新的问题；3 文件 +211 |
| `e8226a1a` | `feat(comm): add the FTDI bridge protocol` | FTDI 芯片识别、EEPROM 编解码与校验、D2XX/WinUSB 读写校验、`FT_EEPROM` 模板文件、离线镜像；26 文件 +3978 |
| `b763bab9` | `feat(ui): configure FTDI bridges from the USB tree` | EEPROM 卡片编辑、模板导入导出、写入确认、离线配置窗口，`Porta.Pty` 2.2.4→2.2.5；34 文件 +3752/−676 |

前两条（SSH、画布网格）在工作区早已稳定且无关 FTDI，先单独提交并快进 `master`；FTDI 线在提交期间仍被编辑（新增 `FtdiOfflineImageFactory` 与 `FtdiOfflineConfigWindow`），等 5–6 分钟无编辑再追赶提交。

## 二、FTDI 线无法按层拆分的原因（重要约束）

原本计划拆成「Comm 协议层」与「宿主界面层」两条提交，先只提交 `UotanStudio.Comm/Protocols/Ftdi` 及协议测试，**单独构建失败**（9 个错误）：

- `DeviceProtocolKind` 未包含 `Ftdi` 定义（`FtdiDiscoveryTests.cs` 多处 CS0117）；
- `DeviceInfo` 未包含 `IsFtdiBridge` / `HasDistinctVendorName`（CS1061）。

原因：这些枚举与属性定义在宿主项目 `UotanStudio`，而唯一的测试宿主 `UotanStudio.Tests` 同时引用各层项目与宿主（`..\UotanStudio\UotanStudio.csproj`），因此任何「协议层」中间态都绕不开宿主类型。结论：**FTDI 相关测试一旦入库，协议提交就必须连带宿主侧模型**；按层拆分在本仓库不可行，最终拆成「Comm 协议 + 协议测试」与「宿主与界面接入」两条，并各自单独构建通过。这与 EDL 三提交拆分文档中「必须逐中间态构建，否则带警告入库」的教训同类。

## 三、需要留意的偏差

- `Porta.Pty` 2.2.4→2.2.5 与 FTDI 改动无直接关系，但在工作区中与 FTDI 同时存在且不属于任何独立功能线，被并入 `b763bab9` 并在提交说明中写明；如需独立成 `chore(deps)` 可再调整。
- `UotanStudio.Tests/Usb/UsbTreeDriverActionTests.cs` 被删除，对应职责由 `FtdiDeviceMatcherTests`、`FtdiEepromCodecTests`、`UsbTreeFtdiSelectionTests` 等新增测试接管（该文件此前也曾在 `2333231b` 因误删被恢复过）。
- `UsbProtocolClassifier.cs`、`DecompressNodeViewModel.cs` 显示为已修改但 diff 仅为空白行差异。

## 四、验证与 Git 纪律

- 每个新增提交都在临时工作树（`%TEMP%\uotan-rest-wt`）中单独构建，均 0 警告 0 错误；`master` 上全量构建同样 0 警告 0 错误。
- 测试：USB/FTDI 100/100、Protocols 960/960、Services 220/220 全部通过。
- 快进 `master` 时索引一度与工作区错位（出现 `D CanvasGrid.cs` 与若干 `MM`），确认磁盘文件完好后用 `read-tree` 刷新索引消除，未使用任何破坏性重置。
- 10 个未推送提交均带 `Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 `Co-authored-by`；未执行 push。
