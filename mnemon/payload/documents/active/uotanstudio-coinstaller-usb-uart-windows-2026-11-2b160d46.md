---
id: "2b160d46-2ca3-4ccc-8163-6072ace48fd0"
title: "UotanStudio 驱动包资源重构：coinstaller 去重、USB-UART 驱动移除、仅 Windows 嵌入（2026-11）"
description: "驱动负载从 54/11.84 MiB 降到 41/11.18 MiB 的实施方案：WinUSB coinstaller 共享 bundle 与门控条件、删除 silabs-cp210x/ftdi-cdm、csproj RID 门控、MSBuild -getItem 验证法、测试覆盖与未验证边界。"
status: "active"
created_at: "2026-11-21T21:14:34.728Z"
updated_at: "2026-11-21T21:14:34.728Z"
content_hash: "1bf26b879161b4a290fcb923e4ecc3806090bae1dafc0259557cbb0f279b67cf"
source_paths:
  - "UotanStudio.Assets/UotanStudio.Assets.csproj"
  - "UotanStudio.Comm/Transports/Usb/Drivers/DriverPackageAssets.cs"
  - "UotanStudio.Comm/Transports/Usb/Drivers/DriverPackageCatalog.cs"
  - "UotanStudio.Tests/Devices/DriverPackageCoinstallerTests.cs"
  - "UotanStudio.Assets/Assets/manifest.tsv"
  - "tools/compress-embedded-assets.cs"
session_ids:
  - "mnemon-review-v1-5bdd913d-bec6-4ea6-ae5f-663fa5500b91"
memory_body_ids:
  []
---

# UotanStudio 驱动包资源重构：coinstaller 去重、USB-UART 驱动移除、仅 Windows 嵌入

2026-11 完成的一次驱动负载（`UotanStudio.Assets/Assets/drivers`）重构与验证。目标是减小非 Windows 发布体积、去掉重复二进制、删除不再使用的 USB-UART 桥驱动。相关既有文档：`ccc1063c-92f3-4a7b-98cf-bc921c0c4b23`（内嵌资源 zstd 可行性）。

## 1. ADB 驱动 coinstaller 去重

Google（`google-usb`）与 Rockchip（`rockchip-adb`）两包中的 `amd64__WdfCoInstaller01009.dll` 与 `amd64__winusbcoinstaller2.dll` 原本逐字节相同。改为集中存放于新 bundle `drivers/winusb-coinstaller`，由 `DriverPackageAssets.Materialize` 在物化（抽出到磁盘）时按需合并。

关键约束与理由：
- **门控条件**：只有携带 `android_winusb.inf` 的包才需要 WinUSB coinstaller（`DriverPackageAssets.NeedsSharedCoinstallers`）。因此只用 `cdc-acm` 的 `mediatek-vcom` 不会多写出无用 DLL。
- **自有副本优先**：`mediatek-full` 自带同名 DLL 时保留自身文件，不被共享副本覆盖。
- **描述符一致性**：`DriverPackageCatalog.Describe` 的 `FileCount`/`TotalBytes` 必须计入合并后的实际落盘数量（共享负载按去重后的路径计数），否则目录元数据与物化结果不符。曾出现的 bug 是返回处仍用 `files.Count` 而非累加后的 `fileCount`。
- **覆盖范围不变**：三个包覆盖的 VID 段（18D1 / 2207 / 0E8D）保持原样，去重不改变匹配行为。

## 2. 删除 USB-UART 桥驱动

`silabs-cp210x`、`ftdi-cdm` 两个 bundle 及其压缩帧整体删除，并同步移除：`DriverPackageCatalog` 条目、`AssetNames`/`AssetCatalog` 键、`LocaleKeySets` 与 `UotanStudio/Locale/Device.resx`、`Device.zh-CN.resx` 文案。`reference/driver-pkg/` 下的原始 zip 保留未动（原始来源留档）。

## 3. 仅 Windows 发布嵌入驱动

`UotanStudio.Assets/UotanStudio.Assets.csproj` 中全部驱动内嵌项移入条件为
`Condition="'$(RuntimeIdentifier)' == '' or $(RuntimeIdentifier.StartsWith('win'))"` 的 `ItemGroup`。
语义选择：无 RID 构建也包含驱动（本地开发/测试与 `dotnet build` 行为不变），只有显式非 Windows RID 才排除。

## 验证方法（可复用的关键技巧）

- **不触发构建地检查嵌入项**：`dotnet msbuild -getItem:EmbeddedResource` 直接求值，避免为验证 RID 而真实构建。实测 `linux-x64`/`osx-arm64` = 20 项（驱动 0），`win-x64`/无 RID = 61 项（驱动 41）。
- **真实发布产物核对**：分别 `dotnet publish` 后读取程序集资源清单 —— linux 13.875 MiB / 0 个驱动资源名，win 19.825 MiB / 41 个。
- **清单双射校验**：`tools/compress-embedded-assets.cs -- --check` 报 OK，`manifest.tsv` 与压缩帧一一对应。
- **踩过的坑**：用 `-p:BaseIntermediateOutputPath`/`-p:BaseOutputPath` 隔离输出会串到被引用的共享工程，导致 `CS0579` 重复 AssemblyInfo；`dotnet build --base-output-path` 参数不存在。要对比不同 RID 的嵌入项应使用 `-getItem` 求值或独立 publish，不要改中间目录。

## 结果数字

驱动负载 54 个 / 11.84 MiB（帧 8.70 MiB）→ 41 个 / 11.18 MiB（帧 8.28 MiB）；非 Windows 发布的程序集体积各减约 5.95 MiB。

## 测试与边界

- 新增 `UotanStudio.Tests/Devices/DriverPackageCoinstallerTests.cs` 覆盖：共享 DLL 摘要与清单一致、落盘无重复路径、`mediatek-full` 保留自有副本、不需要 coinstaller 的包不被注入。
- 定向测试通过：DriverPackageCoinstallerTests 3/3、DriverPackageCatalogMatchTests 5/5（含 USB-UART 供应商 ID 不再匹配的断言）、RockusbDriverPackageTests 2/2、`Tests.Assets` 43 通过 + 1 既有跳过。
- 全量 `dotnet build UotanStudio.slnx -c Debug`：0 错误（仅 1 个既有无关 xUnit1051 警告）。
- **未验证**：未在真实 Windows 主机执行 `SetupCopyOEMInf` 端到端安装/卸载；未跑全量测试套件（`Tests.Devices` 命名空间含真实设备探测，整体运行超过 5 分钟无输出，改为按类定向执行）。
- 仓库 `dotnet format whitespace` 仍有 2 个 FINALNEWLINE 报错，来自未跟踪的既有文件（`MtkLegacyBaudRate.cs`、`ICommTransportBaudRateControl.cs`），不属于本次改动范围。
