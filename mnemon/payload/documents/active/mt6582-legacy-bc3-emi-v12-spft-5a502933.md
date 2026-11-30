---
id: "5a502933-2272-4fc6-8ba3-352c82143520"
title: "MT6582 Legacy BC3 静默根因：EMI v12 载荷与速率协商统一到 SPFT 枚举"
description: "定位并修复 MTK Legacy BC3 交换静默的根因（送入 EMI 版本/载荷错误：应为 MTK_BLOADER_INFO_v12、wire 0x0C、载荷 0x2F0）；并按用户要求把速率协商从 mtkclient 的 4 字节数值改为 SP Flash Tool 的单字节 UART_BAUDRATE 枚举码，含 SerialTransport.SetBaudRate 零调用方缺陷修复、构建/格式/697 测试结果与真机未复验边界。"
status: "active"
created_at: "2026-11-21T20:08:06.659Z"
updated_at: "2026-11-21T20:08:06.659Z"
content_hash: "4318fe27599d1c9e76eb0685809c94bb5c496c902838679cef1854670cee298c"
source_paths:
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.LegacyDram.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.LegacyTransfer.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkLegacyBaudRate.cs"
  - "UotanStudio.Comm/Transports/Abstractions/ICommTransportBaudRateControl.cs"
  - "UotanStudio.Comm/Transports/Serial/SerialTransport.cs"
  - "reference/SP_Flash_Tool_v5.2228/BootRom/DOWNLOAD.H"
  - "reference/SP_Flash_Tool_v5.2228/BootRom/flashtool_api.h"
  - "reference/mtkclient-main/mtkclient/Library/DA/legacy/dalegacy_lib.py"
session_ids:
  - "mnemon-review-v1-72695c26-2c3a-4f04-b707-e7ff2f8581bd"
memory_body_ids:
  []
---

# MT6582 Legacy 卡点根因：EMI 版本/载荷错配与速率协商统一到 SPFT 枚举

## 1. 任务与结论

用户指令：「协商速率按照 SP Flash Tool 的进行统一」（不再沿用 mtkclient 的做法）。

本轮定位并修复了 MTK Legacy（6582）流程「E8 已收到 0x5A 但不回 dramlength、30s 超时」的根因，并把速率协商语义统一到 SPFT。**真机未复验**（设备未接入），属于待验证结论。

## 2. 根因：送入 BC3 的 EMI 参数错误

仓库自带的 `MtkEmiReader` 一直是对的，但 harness 绕过它，用反射硬编码了 `version=0` + 整段容器。

| 项 | 修复前 | 实测正确值 |
|---|---|---|
| EMI 版本 | `0` → 线上 `0xFFFFFFFF` | **`12` → 线上 `0x0000000C`** |
| 载荷 | 整段 MMM 容器 `0x1CF5C` | **`MTK_BIN` 之后的 `0x2F0` 字节** |

`backup.bin` @0x800 的 preloader 实含 `MTK_BLOADER_INFO_v12`；`int("12")`=12=0x0C，命中 mtkclient 的 `[0x0C,0x0D]` 分支。解析出的首部 `m_type=0x0203` 与 SPFT 注释表 `MCP(eMMC+DDR3)` 对应。

**为什么卡住**：`version=0` 走 `0xFFFFFFFF` 分支，该分支在 mtkclient 源码中标注 `# toDo`、从未被真机验证；双方对「谁先给出长度」互相等待，正好表现为「已回 0x5A 但不回 dramlength」。

## 3. 速率协商语义：SPFT 用单字节枚举，mtkclient 用 4 字节数值

关键证据（均在 `reference/SP_Flash_Tool_v5.2228`）：

- `BootRom/DOWNLOAD.H:157` `#define DA_SPEED_CMD 0xD2`；`:205-220` 的 `/* SPEED_PARA */` 定义 `UART_BAUDRATE` 枚举：`UART_BAUD_921600 = 0x01`、`UART_BAUD_460800 = 0x02` … 直到 110 对应 `0x0D`。
- `flashtool_api.h:213`：`typedef int (__stdcall *CALLBACK_SET_HIGHSPEED_BAUDRATE)(HANDLE hCOM, unsigned char BaudrateId, void *usr_arg);` —— 参数名 `BaudrateId`、类型 `unsigned char`，确证官方语义是**单字节枚举码**而非波特率数值。

对比 mtkclient（`reference/mtkclient-main`）：`self.usbwrite(self.Cmd.SPEED_CMD + b"\x01\x01")`，另一处 `set_speed()` 发送 **4 字节大端 921600**（`00 0E 10 00`）。两者语义不同，本项目按用户要求统一到 SPFT。

## 4. 已实施改动

harness：
- 改用 `MtkEmiReader.ReadPreloader(..., MtkEmiPayloadLayout.BinaryParameters)`，两处重复的错误构造合并为一条（`MtkLab` 侧 `SniffEmi.BuildEmi()` 统一走同一路径）。实测输出 `version=12 (wire 0x0C) payload=0x2F0`；新增 `MtkLab emi` 离线校验命令。

`UotanStudio.Comm`：
- E8 与版本字拆成两次独立写；`0x5A` 与 `0x80000001` 也拆成两次独立写（对齐参考的两次 `usbwrite`）。
- 版本白名单补 `0xE/0x12/0x13`；重复 `0xBC3` 现在报「EMI 版本被拒」，不再误报 NAND marker 缺失（`MtkSession.LegacyDram.cs`）。
- 速率协商改为 `DA_SPEED_CMD` 后跟单字节 `UART_BAUDRATE` 枚举码；新增 `MtkLegacyBaudRate`（`FromBaudrate` 映射）与 `ICommTransportBaudRateControl`。
- 顺带修掉确定缺陷：`SerialTransport.SetBaudRate` 在 Comm 内**零调用方**，主机永远停在 115200 而设备已切 921600，备份阶段必然错位。现改为收到 `0x5A` 后立即切换宿主串口速率，再发 `0xC0` 重同步（最多 10 次），随后 `0x5A` 回环标记与 0x00-0xFF 全字节回环校验，最后查询 USB 速度码。

## 5. 验证结果

- 全量 `UotanStudio.slnx` Debug 构建：**0 警告 0 错误**
- `dotnet format` whitespace 校验：通过（退出码 0）
- 定向协议测试：**697 通过 / 0 失败 / 0 跳过**（日志中的 `[Error]` 是 ADB 负向用例的预期输出，非失败）
- 改动范围：3 文件修改（`MtkSession.LegacyDram.cs`、`MtkSession.LegacyTransfer.cs`、`SerialTransport.cs`）+ 2 文件新增（`MtkLegacyBaudRate.cs`、`ICommTransportBaudRateControl.cs`）

## 6. 边界与后续

- **真机未复验**：接入设备（无电池 BROM）后跑 `MtkLab.exe sniff COMx <DA>`，期望链：`E8 → 0x0C → 5A → dramlength → 5A → 0x2F0 参数 → 校验和 → 5A+80000001 → ret=0 → 10 字节 geometry`。
- 推翻了两个子代理的误判：①「mtkclient 无法提取该 preloader 的 EMI」（实测可以）；②「握手错位/串口帧边界是根因」（身份已正确读出、数百次 0x5A 命中，与这两点矛盾）。
- 另有 4 项已确认未改的次要问题：NAND 清单读取策略、DA1 完成帧 4B vs 2B、握手捷径、身份匹配逃逸。
- 交接/复审记录：`%TEMP%/mtk6582-lab/MTK6582_REAUDIT_2026-11-22.md`、`MTK6582_HANDOFF.md`（临时目录，不属仓库）。

## 7. 方法论教训

- 同一判据在两处实现时容易只改一处（本仓库已知模式，见关联文档的 `SelectEntry`/`ValidateIdentity`）。EMI 构造同样是两处重复，已合并为单一路径。
- 参考实现的「未验证分支」（`# toDo`）不能作为跨芯片通用语义使用；版本号应取 preloader 头部实际值而非猜 `0xFFFF`。
- 协议字段宽度必须以官方 ABI/头文件为准（本例：回调参数 `unsigned char BaudrateId` 一举定论），不要照抄第三方客户端的字节布局。
