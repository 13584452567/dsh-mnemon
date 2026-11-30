---
id: "4bc456c4-d30d-43d6-814f-39ce5657c3b0"
title: "全志（Sunxi）卡镜像组装器：材料（.fex 目录 / IMAGEWTY）→ GPT 卡镜像的布局与缺陷证据"
description: "Sunxi 卡镜像组装层（MaterialReader/ImageWriter/Assembler）的设计、厂商 GPT 布局（条目数组 LBA 2048 而非 LBA 2，否则覆写 LBA 16 eGON）、磁盘烧录页与设备烧录两个接入点、7 条测试与 4421 条固件测试的验证结果、未验证边界与批量改文件路径陷阱。"
status: "active"
created_at: "2026-11-21T22:26:28.658Z"
updated_at: "2026-11-21T22:26:28.658Z"
content_hash: "5a084c862374221f466206ffd8dce67d401afbc61f2cc49233d0bae1025bf27e"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardAssembler.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImageWriter.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardMaterialReader.cs"
  - "UotanStudio/Services/Flash/SunxiCardPackage.cs"
  - "UotanStudio/ViewModels/Shell/DiskFlashViewModel.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs"
  - "UotanStudio.Tests/Firmware/SunxiCardAssemblerTests.cs"
session_ids:
  - "mnemon-review-v1-63d76908-8c36-4f5f-8c2c-31180fd1125b"
memory_body_ids:
  []
---

# 全志（Sunxi）卡镜像组装器：材料 → 可烧录卡镜像

在原有两个入口（磁盘镜像烧录页、Sunxi 设备烧录）之上新增的一层**组装能力**：把厂商材料（`.fex` 目录或 `IMAGEWTY` 容器）转成一张完整卡镜像，再交给既有烧录流程。相关真机 FES 烧录缺陷与证据见关联文档 `4936f23f-22de-4005-88b3-781359392dd7`（本文只讲组装侧）。

## 1. 设计决定

分区布局**取自材料自身的 `sunxi_mbr.fex` 表**，不硬编码、不按固定模板拼装。材料可以是：

- `.fex` 目录（散装厂商材料，含 `boot0_sdcard.fex`、启动包、各分区负载）；
- `IMAGEWTY` 容器（已打包的固件容器）。

RC6 加密条目在读取阶段处理。

## 2. 分层落点

Firmware 层（可复用的真实能力，不依赖宿主）：

- `UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardMaterialReader.cs` — 以 `sunxi_mbr.fex` 为依据解析分区、`boot0_sdcard.fex`、启动包；处理 RC6 加密条目。
- `UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImageWriter.cs` — 写出完整卡镜像：保护性 MBR、首可用 LBA 34816 的 GPT 主备对、LBA 16 的 eGON、LBA 32800 的启动包、各分区负载。**失败时不留截断文件**。
- `UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardAssembler.cs` — 编排入口：读材料 → 按表定容量 → 组装。

宿主层接入两个入口：

- 磁盘镜像烧录页：`UotanStudio/Services/Flash/SunxiCardPackage.cs` + `UotanStudio/ViewModels/Shell/DiskFlashViewModel.cs`，作为继 SpacemiT 卡包、LoongHong 包之后的**第三种自动识别**；选中目录或容器即自动组装再写盘。
- Sunxi 设备烧录：`UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs`，`.fex` 目录先组装成临时卡镜像再交给既有 `SunxiFlashPlan`/FES 流程；容器与既有卡镜像仍按原样直接写入，临时镜像在 `finally` 中删除。

## 3. 关键缺陷与判据（只有实际写入再回读才暴露）

初版把 **GPT 分区条目数组放在 LBA 2**，会直接**覆写 LBA 16 的 eGON 引导程序**，导致镜像无法启动，且解析器报"没有 eGON"。

正确布局是厂商做法：**条目数组放 LBA 2048**，保护性 MBR 与 LBA 34816 起的主备 GPT 保持不变。改后镜像可被仓库现有 `SunxiCardImageFormat` 完整往返解析。

教训：磁盘布局类改动的验收必须"写入 → 用仓库解析器回读"，静态检查看不出来。

## 4. 验证（实测）

- `dotnet build UotanStudio.slnx -c Debug`：**0 警告 0 错误**。
- 新增 7 条测试 `UotanStudio.Tests/Firmware/SunxiCardAssemblerTests.cs`（7/7 通过）：写入器输出往返解析、fex 目录组装、分区落入引导区/重叠/负载超槽位被拒、缺 boot0 被拒、容量不足被拒。
- 固件测试命名空间全量：**4421 条，0 失败**，7 条跳过（缺 `file(1)` 与语料，既有环境门控）。
- `dotnet format` whitespace/style 对新增文件干净；仅剩两个非本次改动文件的 `FINALNEWLINE`（`UotanStudio.Comm/Protocols/Mtk/MtkLegacyBaudRate.cs`、`UotanStudio.Comm/Transports/Abstractions/ICommTransportBaudRateControl.cs`），未触碰以免干扰在途工作。

## 5. 未验证边界

只验证到**镜像组装与结构**（GPT 可解析、引导区可识别、分区负载就位）。**没有**在真实全志设备上做 FES 烧录或开机验证，也没有用真实厂商 `.fex`/`IMAGEWTY` 语料做端到端比对。补一条端到端组装验证需要一份真实固件包。

## 6. 过程中的操作陷阱（可复用）

批量修剪尾随换行时把路径写成 `UotanStudio\Firmware\...`，而真实目录是 `UotanStudio.Firmware\...`；`TrimEnd` 因此创建了三个**空的游离文件**。核查后确认真实源码完好（13711 / 22695 / 18924 字节）、无多余目录，改用正确路径修复。教训：批量改写文件后必须回读字节长度，脚本报"unchanged"不等于文件存在且正确。

另：并行运行的测试进程会锁住 `UotanStudio.Firmware.dll`/`UotanStudio.dll`，产生 MSB3021/MSB3027；这是文件锁而非代码错误，等待锁释放后串行构建即通过。
