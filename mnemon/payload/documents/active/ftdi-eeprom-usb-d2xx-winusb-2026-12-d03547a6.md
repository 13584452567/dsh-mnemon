---
id: "d03547a6-cf8e-4e02-9dda-7c70e131dc4c"
title: "FTDI EEPROM 配置实现：USB 树侧边栏、D2XX/WinUSB 双通路、真机只读验证（2026-12）"
description: "在 UotanStudio 为 FTDI 桥接芯片增加 EEPROM 配置：Comm/Protocols/Ftdi 编解码与双通路传输、宿主侧边栏面板、分类器与过滤集成、真机（FT2232H 0403:6010）只读验证数据、测试与门禁结果、未验证边界与仓库 format 规则坑位。"
status: "active"
created_at: "2026-12-11T17:39:15.710Z"
updated_at: "2026-12-11T17:39:15.710Z"
content_hash: "907195ccec5f03fd9d8b60efb0e2b4307f65349cfac6e098e4bbecfab9fa6d65"
source_paths:
  - "UotanStudio.Comm/Protocols/Ftdi/FtdiChipFamily.cs"
  - "UotanStudio.Comm/Knowledge/Ports/UsbProtocolClassifier.cs"
  - "UotanStudio/Services/Devices/FtdiEepromHostService.cs"
  - "UotanStudio/ViewModels/Shell/UsbTreeEepromViewModel.cs"
  - "UotanStudio/ViewModels/Shell/FtdiEepromEntries.cs"
  - "UotanStudio.Tests/Usb/FtdiEepromCodecTests.cs"
  - "UotanStudio.Tests/Usb/FtdiDeviceRecognizerTests.cs"
  - "UotanStudio.Tests/Usb/FtdiTemplateDocumentTests.cs"
session_ids:
  - "mnemon-review-v1-f08fa0ce-f585-4d3e-b58d-c26c0d693dcc"
memory_body_ids:
  []
---

# FTDI EEPROM 配置：USB 树侧边栏面板、D2XX/WinUSB 双通路与真机验证

2026-12 交付。在 `E:\UotanStudio` 仓库中为 FTDI 桥接芯片（FT 系列）在 USB 设备树里增加 EEPROM 配置能力，配置内容融入宿主右侧边栏，不新开窗口。相关既有文档：`2b160d46-2ca3-4ccc-8163-6072ace48fd0`（驱动包资源重构，含早期 ftdi-cdm 驱动包移除）。

## 1. 交付结构

`UotanStudio.Comm/Protocols/Ftdi/`（新增目录）承担全部协议与硬件访问：
- 芯片表 `FtdiChipFamily.cs`（按 `bcdDevice` 与 EEPROM 容量码识别芯片，例如 93C56 容量码 `0x18=0x56`）；
- EEPROM 编解码（含 FTDI 厂商校验和算法 / checksum）；
- 双路径传输实现（见第 2 节）；
- 服务门面；
- FT_Prog 模板读写（`Templates` 下的 FT2232D、FT245、FT4232H 与 `template.xml` 四份官方模板）。

宿主侧：`UotanStudio/Services/Devices/FtdiEepromHostService.cs`、`ViewModels/Shell/FtdiEepromEntries.cs`、`ViewModels/Shell/UsbTreeEepromViewModel.cs`，以及 `Views/Shell/UsbTreeWindow.axaml(.cs)` 的侧边栏承载。分类器 `UotanStudio.Comm/Knowledge/Ports/UsbProtocolClassifier.cs` 新增 FTDI 桥接识别并带 `ftdi` 标记。

侧边栏面板包含：标识、字符串描述符、供电与版本、**芯片硬件专属页**（通道 VCP-D2XX 与 RS485、IO 引脚驱动强度/施密特触发/压摆率）、原始十六进制视图。

## 2. 访问通道：两者都做，运行时择一

用户明确选择“两条通路都实现，运行期择一”：
- **D2XX 运行期动态绑定**：用 `NativeLibrary` 按库名解析 `ftd2xx`，未安装驱动库时功能自动隐藏，避免静态引用带来的 NativeAOT/裁剪风险。
- **WinUSB 厂商请求**：`0xC0/0x90` 读、`0x40/0x91` 写、`0x40/0x92` 擦除，用于已被本应用接管的芯片。
- **同一芯片只上报一次，D2XX 优先。** 这是实测中发现的真实缺陷：两条通路都对同一块 FT2232H 报出条目，用户会选中无法打开的路径。

## 3. 真机验证（本机 FT2232H，VID:PID 0403:6010）

| 检查 | 结果 |
| --- | --- |
| 读取配置区 | 256 字节，`bcdDevice=0x0700`，容量码 `0x18` |
| 校验和 | 有效 |
| 描述符 | FTDI / USB <-> Serial Converter / FT2232HL |
| 读→解码→再编码 | 与原字节逐字节一致 |
| 编辑后草稿 | 字段与校验和正确，芯片本身未被改动 |
| 模板解析 | `mfr=ACME product=Dual UART serial=ACME0001 ch=2 pins=4` |

只读验证脚本的输出作为证据（`device untouched: serial on chip = FT2232HL`）。

## 4. 门禁与测试

- 全量 `UotanStudio.slnx` 构建：0 警告 0 错误（Debug，`-c Debug` 必须显式给出）。
- USB 命名空间测试 80/80 通过（含新增 39 项 FTDI 测试：`UotanStudio.Tests/Usb/FtdiDeviceRecognizerTests.cs`、`FtdiEepromCodecTests.cs`、`FtdiTemplateDocumentTests.cs`）。
- 架构门禁 `UotanStudio.Tests/Architecture/CompressArchitectureGuardTests.cs` 11/11 通过。
- 本地化键一致性校验通过。

## 5. 安全与健壮性

- 模板 XML 解析禁用 DTD 与外部解析（XXE 用例已有测试覆盖）。
- 写入前弹危险确认，写后读回比对。
- 对过短区域必须拒绝解码：曾在 39 项测试中暴露“区域过短仍被解出字段”的真实缺陷，修法是在解码入口加严格边界检查，而不是在调用点补判断。

## 6. 未验证边界（不可写成已通过）

- **真机写入未执行**：那会重写正在被当作串口使用的 FT2232H 描述符。写入路径的读回校验逻辑已实现并单测覆盖，但无真实芯片写盘验证。
- **WinUSB 路径未在真机跑通**：本机该芯片绑定 FTDI 驱动，实际走的是 D2XX。

## 7. 仓库规则注意事项（本次踩到）

- 根 `.editorconfig` 为 `insert_final_newline = false`：新增/修改的 `.cs` 文件**不能**以换行结尾，否则 `dotnet format whitespace --verify-no-changes` 报 `FINALNEWLINE` 错误。
- 本工作区存在大量并行无关改动（Compress 目录重构等）。`whitespace` 门禁报告的 7 个 `UotanStudio.Compress/Processor/Lzma/*.cs` 末尾换行错误属于其他改动，**不应**顺手修掉；只修自己创建/修改的文件。全文另见仓库 `AGENTS.md` 的 Git 与工作区一节。
