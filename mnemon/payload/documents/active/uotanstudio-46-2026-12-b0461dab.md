---
id: "b0461dab-d646-49c6-8a0a-fcd8544f0ecd"
title: "UotanStudio 格式支持总览：46 个处理器、扩展名声明位置与能力空白（2026-12 盘点）"
description: "固件格式注册中心与检测语义、各域处理器及其 FileExtensions 声明路径、压缩层 12 种格式与入口、文件系统可写性边界、周边能力位置，以及 WIM/ESD/ISO9660/UDF/NTFS 与 XPRESS/LZX/LZMS 的能力空白。"
status: "active"
created_at: "2026-12-05T11:46:38.210Z"
updated_at: "2026-12-05T11:46:38.210Z"
content_hash: "5060e486909235b43d0a0b70b0d2c9492c6aaa30e994146df4f947323a423544"
source_paths:
  - "UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs"
  - "UotanStudio.Firmware/Application/Formats/PatchFormatProbe.cs"
  - "UotanStudio.Compress/CompressionFormats.cs"
  - "UotanStudio.Compress/CompressionService.cs"
  - "UotanStudio.Compress/CompressionFile.cs"
  - "UotanStudio.Firmware/FileSystem"
  - "UotanStudio.Firmware/BlockImage"
  - "UotanStudio.Firmware/VendorFirmware"
  - "UotanStudio.Comm/Protocols"
  - "UotanStudio.DD"
  - "UotanStudio.Pipeline"
  - "AGENTS.md"
session_ids:
  - "mnemon-review-v1-f9ca54e5-ecc2-4bd4-9636-8ce7fcb7d1a9"
memory_body_ids:
  []
---

# UotanStudio 格式支持总览：注册中心、处理器位置与能力空白（2026-12 盘点）

对仓库当前（约 2026-12）全部固件/容器/设备协议格式支持面做的一次只读盘点，目的是回答两个可维护的问题：**某个格式的能力实现在哪、由哪个处理器暴露**，以及**哪些格式域完全缺失**。结论来自代码检索（格式注册中心、处理器 `FileExtensions` 声明、目录规模统计），未做逐个格式的运行期验证。

## 1. 权威入口与检测语义

唯一注册入口：`UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs`（`RegisterAll()`），当前共 **46 个处理器**。

检测是"扩展名候选 + 内容复核"双重确认：先取声明了该扩展名的处理器，`CanHandle` 通过才采用；否则按注册顺序逐个试探。**注册顺序即优先级**，新增处理器若不放到正确位置会改变既有格式的归属。魔数表集中在 `PatchFormatProbe.cs`（Sparse/Zstd/DTB/DTBO/EROFS/F2FS 等）。

## 2. 固件格式处理器（`FileExtensions` 声明，44 处）

扩展名声明位置即处理器身份声明的核心位置（`public IReadOnlyList<string> FileExtensions => [...]`）：

| 域 | 处理器 | 扩展名 |
| --- | --- | --- |
| 文件系统 | `FileSystem/Erofs/ErofsFormatHandler.cs` | img erofs |
| 文件系统 | `FileSystem/Ext4/Ext4FormatHandler.cs` | img ext4 |
| 文件系统 | `FileSystem/F2fs/F2fsFormatHandler.cs` | img f2fs |
| 文件系统 | `FileSystem/Squashfs/SquashfsFormatHandler.cs` | img squashfs sqsh sfs |
| 文件系统 | `FileSystem/Romfs/RomfsFormatHandler.cs` | img rom romfs |
| 文件系统 | `FileSystem/Fat/FatFormatHandler.cs`、`Fat/ExFatFormatHandler.cs` | img fat / img fat exfat |
| 块镜像 | `BlockImage/Sparse/SparseFormatHandler.cs` | img simg sparse |
| 块镜像 | `BlockImage/Lp/LpFormatHandler.cs` | img super simg sparse raw |
| 分区 | `BlockImage/Gpt/GptFormatHandler.cs` | img dat |
| 启动安全 | `BootSecurity/BootImage/BootImageFormatHandler.cs` | img boot vendor_boot |
| 启动安全 | `BootSecurity/Avb/AvbFormatHandler.cs` | img vbmeta |
| 启动安全 | `BootSecurity/LogoPartition/LogoPartitionFormatHandler.cs` | img |
| OTA/差分 | `OtaDelta/Payload/PayloadFormatHandler.cs` | bin payload |
| OTA/差分 | `OtaDelta/Dat/DatFormatHandler.cs` | list |
| OTA/差分 | `OtaDelta/Diff/DiffFormatHandler.cs` | bsdiff |
| Android 元数据 | `AndroidMeta/Apk/ApkFormatHandler.cs` | apk |
| Android 元数据 | `AndroidMeta/Dex/DexFormatHandler.cs` | dex |
| Android 元数据 | `AndroidMeta/AXml/AXmlFormatHandler.cs` | xml |
| Android 元数据 | `AndroidMeta/Arsc/ArscFormatHandler.cs` | arsc |
| 设备树 | `DeviceTree/Dt/DtFormatHandler.cs` | dtb dtbo img |
| 归档 | `Archive/CpioFormatHandler.cs` | cpio（及 .cpio.gz/.cpio.xz 组合） |
| 厂商 | `VendorFirmware/Oppo/OppoFormatHandler.cs` + `OppoSplashFormatHandler.cs` | ofp ops ozip / img |
| 厂商 | `VendorFirmware/OnePlusOps/OnePlusOpsFormatHandler.cs` | ops |
| 厂商 | `VendorFirmware/NTPi/NtpiFormatHandler.cs` | ntpi bin fw |
| 厂商 | `VendorFirmware/Allwinner/ImageWty/`、`Allwinner/CardImage/` | img bin / img |
| 厂商 | `VendorFirmware/MediaTek/MtkFormatHandler.cs` | scatter xml bin |
| 厂商 | `VendorFirmware/Nb0/Nb0FormatHandler.cs` | nb0 |
| 厂商 | `VendorFirmware/Dz/DzFormatHandler.cs` | dz kdz bin |
| 厂商 | `VendorFirmware/HarmonyOS/HarmonyUpdateBinFormatHandler.cs` | bin |
| 厂商 | `VendorFirmware/Rockchip/RockchipFormatHandler.cs` + `RockchipLoaderFormatHandler.cs` | rkfw rkaf / 无扩展名 |
| 厂商 | `VendorFirmware/Pac/PacFormatHandler.cs` | pac bin |
| 厂商 | `VendorFirmware/UpdateApp/UpdateAppFormatHandler.cs` | app bin |
| 厂商 | `VendorFirmware/Htc/Ruu/RuuFormatHandler.cs` | ruu |
| 厂商 | `VendorFirmware/Amlogic/AmlogicFormatHandler.cs` | img aml ampack |
| 厂商 | `VendorFirmware/Coolpad/Cpb/CpbFormatHandler.cs` | cpb |
| 厂商 | `VendorFirmware/Lenovo/Qsb/QsbFormatHandler.cs` | xml |
| 厂商 | `VendorFirmware/Meizu/Mpk/MpkFormatHandler.cs` | mpk |
| 厂商 | `VendorFirmware/SonyFtf/`、`SonySin/` | ftf / sin |
| 应用级 | `Application/Formats/CompressFormatHandler.cs` | 多压缩扩展名 |

单厂商处理器细节已有专门文档：HTC RUU（`51661ebf-5726-4a90-8090-cfe069640436`）、HarmonyOS update.bin（`1ded92c8-51ea-4402-b7f3-22f6b828ab17`）、酷派 CPB（`1d17fe25-755e-4d34-a207-81ee15fb1bde`）。本表只记录"在哪、认哪些扩展名"，不重复其协议细节。

## 3. 压缩层（`UotanStudio.Compress`）

权威位置：`UotanStudio.Compress/CompressionFormats.cs` 的 `AllFormats`（12 项）。

- 双向：Gzip、Zlib、Deflate、Brotli、LZ4、LZ4 Legacy、LZMA、XZ、Bzip2、Zstd、Lzop。
- 仅解：Zopfli（`.gz`）。
- 流式能力仅 Gzip/Zlib/Deflate/Brotli/LZ4/Bzip2 具备；LZMA/XZ/Zstd/Lzop 只有一次性 API。

方法入口：`CompressionService.Compress/Decompress`（字节数组与流重载）、`CreateCompressionStream/CreateDecompressionStream`、`CompressionFile.CompressFile/DecompressFile/DecompressFileAuto/DetectFile`、`Detection/CompressionDetector`（魔数识别）、`Zip/ZipContainer`（唯一 ZIP 容器入口）。

格式域裸原语（public，允许 Firmware 直接调用，属 `CompressionImplementationBoundaryTests` 例外）：`Codecs/Lz4/Lz4BlockCodec`、`Codecs/Zstd/ZstdBlockCodec`、`Codecs/Lz4/Lz4DestinationCodec`、`Codecs/Lzo/Lzo1x`、`Codecs/Deflate/PuffDeflateCodec`。

## 4. 文件系统可写性边界

EROFS/Ext4/F2FS 均实现"读 + 重建"，FAT 系（DiscUtils）为只读，SquashFS/RomFS 只读。共享设施在 `Firmware/FileSystem/Metadata`、`Extraction`、`Rebuilding`。这些重建器面向 Android 分区镜像，**不是通用写入器**：没有跨平台挂载，也没有 NTFS 写入实现。

## 5. 周边能力位置

- 设备协议：`UotanStudio.Comm/Protocols/` 14 个族（MTK 150、EDL 101、ADB 23、HDC 23、Fastboot 19、Bootrom 16、Tegra 16、SpacemiT 14、Sunxi 13、Unisoc 11、Common/Diag/BootPort），传输层 `Comm/Transports/`（USB/TCP/UDP/串口）。
- 裸盘烧录：`UotanStudio.DD/{Images,Drives,Writing}`（raw/gzip/xz/bzip2/ZIP → Windows/Linux/macOS）。
- 交付：`UotanStudio.Pipeline/Delivery`（Super/Payload/Recovery 输出、卡刷包）与 `Pipeline/Projects`。
- 启动安全子域规模：Avb 31、BootImage 30、Patcher 14、Workflow 6、Selinux 4、Kernel 3、LogoPartition 3。

## 6. 明确的能力空白（本次盘点的关键结论）

1. **完全没有 Windows 领域**：仓库无 WIM、ESD、ISO9660、UDF、NTFS 的任何实现，现有体系全为 Android/嵌入式固件。
2. **压缩层缺 WIM/ESD 必需算法**：无 XPRESS、LZX、LZMS。
3. **无通用可写文件系统**：重建能力限定在 Android 分区格式；FAT/exFAT 依赖 DiscUtils 且只读。
4. **没有独立磁盘/镜像文件系统写入路径**：DD 只做整盘镜像烧录，不做文件级写入。

上述四点共同界定了"扩展 Windows 镜像/安装介质支持"这类工作的落点：新增格式处理器 + 在 `Compress` 中补三种 LZX 家族算法（或显式例外登记），并同步 `SolutionMembershipGuardTests` 与 `ProjectReferenceDirectionGuardTests` 的清单、`AGENTS.md` 项目地图与 README 格式表。

## 7. 维护提示

- 新增/移动处理器必须同步：注册顺序、扩展名声明、`AGENTS.md` 项目地图、README/README-EN 格式表、架构与成员守卫清单。
- 本次盘点为静态检索，未执行任何构建或测试；统计规模（Firmware ≈770 文件、Comm 641 文件、协议层 402）来自目录枚举，用于判断投入量级而非精确计数。
