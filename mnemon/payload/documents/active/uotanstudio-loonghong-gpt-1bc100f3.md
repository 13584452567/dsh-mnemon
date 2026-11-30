---
id: "1bc100f3-14af-49fb-ba1c-f3d1fc5afd3c"
title: "UotanStudio LoongHong 烧录包整盘 GPT 镜像合成实现交接"
description: "为龙芯 loonghong_flash_tool.zip 增加识别与整盘 GPT 镜像合成：LoongHongFlashPackage 解析 partition_config.json、EFI FAT32 卷保留与启动文件补入、-u 容量扩展语义、界面与双语本地化接线、真实包端到端验证数字（分区边界与官方日志一致）及未验证边界。"
status: "active"
created_at: "2026-11-21T21:47:19.036Z"
updated_at: "2026-11-21T21:47:19.036Z"
content_hash: "e4ef91ff4ac8d81753f42641904cae6f7a1c64a8cfea504d1270e09cff0cba05"
source_paths:
  - "UotanStudio/Services/Flash/LoongHongFlashPackage.cs"
  - "UotanStudio/ViewModels/Shell/DiskFlashViewModel.cs"
  - "UotanStudio/Views/Shell/DiskFlashWindow.axaml"
  - "UotanStudio.Tests/Services/LoongHongFlashPackageTests.cs"
  - "UotanStudio.Tests/Services/NativeBinArchiveExtractorTests.cs"
  - "UotanStudio/Locale/LocaleKeySets.cs"
session_ids:
  - "mnemon-review-v1-35c720a0-0afc-4e9a-a910-60867a0eb491"
memory_body_ids:
  []
---

# LoongHong 烧录包 → 整盘 GPT 镜像合成（UotanStudio 实现交接）

## 1. 背景与目标

UotanStudio 的磁盘烧录（DiskFlash）此前支持原始镜像、ZIP/压缩镜像与 SpacemiT 卡刷包。本次为龙芯（LoongHong）官方烧录包 `loonghong_flash_tool.zip` 增加识别与整盘 GPT 镜像合成，使该包能走既有的"写入 → 校验 → 提权"烧录路径。

验收标准：合成出的镜像分区边界必须与官方烧录日志逐条一致；EFI 分区为 FAT32 且包含启动文件；勾选 `-u` 时镜像精确等于目标容量。

## 2. 实现要点

- **新包类型** `UotanStudio/Services/Flash/LoongHongFlashPackage.cs`：识别 `loonghong_flash_tool.zip`，解析包内 `partition_config.json`，用既有 `GptImageComposer` 组装整盘 GPT 镜像。逐分区流式写入，避免整镜像驻留内存；EFI 分区保留原卷并补入 `ramdisk.img`、`vmlinux.efi`、`updater.img`（外加 `grub.cfg`）；包内没有对应镜像的分区生成空卷占位。
- **探测顺序** `UotanStudio/ViewModels/Shell/DiskFlashViewModel.cs`：镜像探测失败后依次尝试卡刷包、LoongHong 包；烧录时把镜像合成到临时文件，再复用既有写入、校验与提权路径。临时镜像按仓库规则落在 `%TEMP%`，用完删除。
- **`-u` 语义** 对应官方烧录工具的 userdata 开关：写入 userdata 并把该分区扩展到驱动器剩余空间，此时镜像大小精确等于目标容量。
- **界面** `UotanStudio/Views/Shell/DiskFlashWindow.axaml`：新增 userdata 复选框，`IsVisible` 绑定 `HasLoongHongPackage`，仅在该类包下出现，其他镜像保持隐藏。
- **本地化** `UotanStudio/Locale/Common.resx`、`Common.zh-CN.resx`、`LocaleKeySets.cs`：新增 `DiskFlash_ImageLoongHong`、`DiskFlash_IncludeUserData` 两个键，中英双语各一处。
- **测试** 新增 `UotanStudio.Tests/Services/LoongHongFlashPackageTests.cs`（10 个用例）。

## 3. 实测证据（本次会话）

真实包（`reference/LoongHong/loonghong_flash_tool.zip`，约 950MB）端到端合成：

- 输出镜像 `imageSize = fileLength = 11,703,156,736` 字节，9 个分区，耗时约 21.6 s。
- 分区 LBA 与官方烧录日志逐条一致：`efi` 2048–1048575、`system` 1048576–9437183、`vendor` 9437184–11534335、`sys_prod` 11534336–15728639、`chip_prod` 15728640–17825791、`eng_system` 17825792–18874367、`factory` 18874368–19922943、`rvt` 19922944–19988479、`userdata` 19988480+（type GUID 与官方一致）。
- EFI：`type=Fat32`，label `EFI`，可用空间 412,535,296 字节；`ramdisk.img`、`vmlinux.efi`、`updater.img`、`grub.cfg` 全部就位。
- `-u` 路径：`imageSize = 21,474,836,480` 与目标 20GiB 精确相等，userdata 扩展为 19,988,480–41,940,991（11,239,686,144 字节）。
- 全量 `-t:Rebuild`：0 警告 0 错误；LoongHong 定向测试 10/10 通过；`dotnet format` whitespace、style 均无违规。

## 4. 未验证边界（不得写成已通过）

- 只验证到镜像组装与结构（GPT 可解析、EFI 卷可挂载读取）。
- **没有**对真实物理磁盘执行烧录，也未在龙芯实机上开机验证——这两项需要管理员权限与实机。

## 5. 过程要点与易错处

- **`.resx` 的 UTF-8 BOM**：程序化写入 `.resx` 会去掉文件开头的 BOM，产生整文件级别的伪差异。修改 `.resx` 后必须恢复 BOM，否则 diff 会被无关变更淹没。
- **增量构建不重放警告**：`dotnet build` 在无重编译时不显示已有警告，核实"0 警告"须用 `-t:Rebuild` 全量重建，否则会把旧警告误判为已修。
- **`dotnet format` 只覆盖已跟踪/新建文件**：本次收尾时仅剩两处 `FINALNEWLINE` 报错，位于并行会话新建的未跟踪文件（`UotanStudio.Comm/Protocols/Mtk/MtkLegacyBaudRate.cs`、`UotanStudio.Comm/Transports/Abstractions/ICommTransportBaudRateControl.cs`），不属于本任务，不应代为修改。
- **编译警告修复（用户后续要求）**：全量重建暴露出唯一警告 `xUnit1051`（`UotanStudio.Tests/Services/NativeBinArchiveExtractorTests.cs:151` 调用 `TryExtractAsync` 未传 `TestContext.Current.CancellationToken`，同文件第 139 行同类调用已传）。补上后全量重建 0 警告，相关测试 7/7 通过。此类 xUnit 分析器警告在增量构建中容易长期潜伏。

## 6. 相关文档

- 光驱烧录与 DD 扫描/写入线路：`51c8fb32-81b2-4e64-9900-18fdf123ebef`（UotanStudio 光驱烧录支持实现交接）
