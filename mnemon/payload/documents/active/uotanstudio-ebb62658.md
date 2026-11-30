---
id: "ebb62658-5d3c-45f7-a9d7-2944d8e52a67"
title: "全志卡镜像（卡启动盘）识别与只读解包接入（UotanStudio）"
description: "全志卡镜像的逐字节布局（MBR/GPT/eGON.BT0/sunxi-package/7 分区）、sunxi_gpt.fex 非分区与 env 整槽保留等易错结论、SunxiCardImage 处理器检测条件与注册顺序、与厂商 .fex 的「前缀相同 + 尾部全零」等价性断言、FindMatch 缓冲区修正，以及 4808 项测试/AOT 实测与真机未验证边界。"
status: "active"
created_at: "2026-11-17T16:51:14.485Z"
updated_at: "2026-11-17T16:51:14.485Z"
content_hash: "f54bedab20b2734b97d57c2d9fedf1d34f2338ab7a4a81661c7ee30126ad7c55"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImage.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardParser.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImageFormat.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImageFormatHandler.cs"
  - "UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs"
  - "UotanStudio.Tests/Firmware/SunxiCardImageTests.cs"
session_ids:
  - "mnemon-run-v1-7c483bc2-6204-4d87-8c0e-f7f30b826a8f"
memory_body_ids:
  []
---

# 全志（Allwinner）卡镜像识别与只读解包接入（UotanStudio）

## 背景

分析一份 68,939,776 B 的真实固件：它**不是** `IMAGEWTY` 线刷包，而是全志「卡镜像」（卡量产/卡启动用）。逐字节核实后的布局：

| 偏移 | 内容 | 对应厂商 .fex |
| --- | --- | --- |
| 0x0 | MBR（`55AA`，类型 0x0C + 0xEE 保护分区） | — |
| 0x200 | GPT 头（`EFI PART`，主备 CRC 均通过，磁盘 GUID `15536006-…`），`firstUsableLBA=34816` | — |
| 0x2000 | eGON.BT0 一级引导（`j 0x3C80006F` + `eGON.BT0` + 校验字，版本 0x10000，`b_gap="4.0"`） | `boot0_sdcard.fex` |
| 0x100000 | GPT 条目表（128×128） | — |
| 0x1004000（LBA 32800） | sunxi-package 启动包：`MIE;` 记录、0x170 字节、3 项（opensbi / u-boot / dtb） | `boot_package.fex` |
| 7 个分区 | `boot-resource`（FAT16 + bootlogo.bmp）、`env`、`env-redund`（U-Boot 环境）、`boot`（复用 `ANDROID!` 头，内核段为 RISC-V `Image`）、`rootfs`（SquashFS）、`dsp0`（ELF）、`recovery`（内容为 `blank.fex` 占位） | — |

末尾有备份 GPT。

## 关键结论（容易踩的坑）

1. **`sunxi_gpt.fex` 是构建产物模板，不是镜像切块**，不能当作分区内容。
2. **`boot-package` 区是遗留数据**：`cardscript.fex` 的 `[boot_1_0]` 已指向 LBA 32800，镜像并未在该旧位置写入，因此不从那里切文件。
3. **判定条件不能用「有 GPT 就归本处理器」**：必须同时满足 MBR 签名、LBA1 的 `EFI PART`、LBA16 的 `eGON.BT0` 三者成立；普通 GPT 盘仍归通用 GPT 处理器（有专门反例用例）。
4. **env 分区必须整槽保留**：U-Boot 环境区是固定长度，不能按尾部零裁剪。
5. **与厂商切块的等价性断言**：厂商 `dsp0.fex` 为 263580 B（非块对齐），本实现按 512 对齐补零。因此断言改为「**前缀逐字节相同，且多出的尾部全为 0**」，而非等长比较。`boot-resource.fex` 则与厂商 dump 逐字节完全相等。

## 实现

新增 `UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/`：

- `SunxiCardImage.cs` — 模型（分区、引导区、eGON、sunxi-package、env、boot-resource）
- `SunxiCardParser.cs` — 各结构的有界解析
- `SunxiCardImageFormat.cs` — 分层读取与名称处理
- `SunxiCardImageFormatHandler.cs` — 检测、元数据、解包
- 注册于 `UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs`，**排在通用 GPT 处理器之前**
- 测试 `UotanStudio.Tests/Firmware/SunxiCardImageTests.cs`

负载探测按 magic 分派 `SunxiCardPayload`（SquashFS、Android boot image、FDT、ELF、eGON、RISC-V `Image`、OpenSBI、U-Boot、FAT16/32 卷、环境文本、`.fex` 占位、空、Unknown），并配有 `IsTextLike` 判断空/占位分区形态。

顺带修正 `FindMatch` 的缓冲区尺寸越界风险：预读窗口多出 2×overlap，而此前只按 1×overlap 租借。

## 验证（实测）

- 固件测试全量 **4808 项 / 0 失败**（19 跳过均为环境门控）
- 架构检查 55 + 30 项通过
- 全量 `UotanStudio.slnx` 构建 **0 警告 0 错误**；`dotnet format` whitespace 与 style 均无差异
- NativeAOT 发布成功，**无新增裁剪/AOT 警告**（唯一警告是 SDK 自带 `SATORI002`），产物为 168 MB 原生 exe

## 未验证边界

1. **未在真机验证**：没有实际烧录到 D1-H 并启动，只做镜像到 `.fex` 的字节级比对。
2. **boot0 校验字（0x0C 处）覆盖范围未定义**：32 位字求和无论是否将该字段清零都不匹配，故按原样报告，不声称已校验。
3. `recovery` 分区内容是厂商写入的 `blank.fex` 占位文本，按原样切出（512 B），未特殊处理。
4. **未实现反向打包**（由 `.fex` 重新生成卡镜像）：按选定范围只做只读接入；若要补，需重算 GPT 主备表与分区容量。
