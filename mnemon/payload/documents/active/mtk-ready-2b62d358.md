---
id: "2b62d358-9ad2-4295-887d-23cb88308311"
title: "MTK 重复握手缺陷闭环：已握手识别 / READY 噪声 / 预热回显 + 串口句柄重试（含协议审计）"
description: "重复握手缺陷的真正闭环：三处协议语义（已握手状态识别、READY 横幅有界吸收、裸 0xA0 预热回显消费）与串口独占句柄 4 次有界重试，3/3 轮真机握手成功证据、错误演进链、JUMP_DA 与校验和/XFlash/SLA 审计结论，以及全量构建被并行 DD 改动阻塞的边界说明。"
status: "active"
created_at: "2026-11-19T03:56:13.610Z"
updated_at: "2026-11-19T03:56:13.610Z"
content_hash: "085ccf491b206df11c60f2034cc854422d0ff789a09d968932520479c6b215e5"
source_paths:
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.Preloader.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.XFlashTransfer.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.LegacyTransfer.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs"
  - "UotanStudio.Comm/Devices/Services/DefaultDeviceSessionFactories.cs"
  - "UotanStudio.Comm/Devices/Services/CommDeviceTransportOpener.cs"
session_ids:
  - "mnemon-review-v1-b3c72e03-a1c3-4788-bc9c-d7ddbc1e739e"
memory_body_ids:
  []
---

# MTK 重复握手缺陷闭环：RELOAD/READY/预热回显三处协议语义 + 串口句柄重试

关联文档：`dfd23d02-e99b-4958-8b22-9b95ef42b50e`（串口分支丢失 USB 身份导致误走 strict 握手）、`be6c228e-bc59-4cd0-85c3-4ee7d641942f`（MTK 串口回退：Windows COM 与 macOS IOKit）。这两篇都把"干净上电后多轮握手成功"列为未验证缺陷；本文记录使其闭环的实现细节与真机证据，并记录同轮对照 `reference/GeekFlashCore` 与 `reference/mtkclient-main` 的协议审计结论。

## 1. 闭环证据（此前 0/169 轮成功，现 3/3）

同一验证程序连续三轮握手，全部成功并读到芯片信息：

```text
round 1: HANDSHAKE_OK state=Bootloader
  CHIP hw=0x6582 sub=0x8A00 hwver=0xCA01 swver=0x0001
  SEC cfg=0x00000000 secureBoot=False
  ID bl=01 brom=FF
round 2: HANDSHAKE_OK ...（同上）
round 3: HANDSHAKE_OK ...（同上）
```

- `hw=0x6582` 与 adb 侧 `ro.hardware=mt6582` 一致，确认读到的确实是目标芯片而非噪声。
- 第 2、3 轮成功即证明"重复握手"本身不再失败；修复前第 2、3 轮必然失败。

## 2. 三处协议语义（对照参考实现，均在 `UotanStudio.Comm/Protocols/Mtk/MtkSession.cs`）

**2.1 无法识别"设备已握手"状态（根因）**

参考 `MtkBromSession.Handshake.cs` 用 `if (step == 0 && response == HandshakeStart) alreadyHandshaken = true;` 跳过剩余握手字节。我们原先只接受补码 `value ^ 0xFF`，设备回显裸 `0xA0`（`HandshakeStart`）时直接判失败。设备一旦已进入命令态，`InitializeAsync` 就永远失败——这是所有失败轮次的直接根因。

**2.2 缺少 READY 横幅噪声吸收**

preloader 刚枚举时会先打印 `READY`（可能分片或重复）。参考实现用 64 字节有界前缀吸收这些噪声；我们直接把它当握手回显，导致失步。

**2.3 裸 `0xA0` 预热回显未消费**

relaxed 路径先发裸 `0xA0` 唤醒，设备回一个**未取反**的 `0xA0`。不读走它，后续 `0xFD` 的回显会整体错位一字节。

**2.4 串口独占句柄未重试**

连续握手时上一个租约释放后句柄尚未完全释放，单次打开会误报"设备不可打开"。加入 4 次有界重试（间隔 150 ms），实现于 `Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs`。

## 3. 错误演进链（定位正确的强证据）

修复过程出现稳定的错误文案演进，每一级都精确对应一处语义：

```text
echo did not match        ← 2.1 未识别已握手
→ did not synchronize     ← 2.2 READY 噪声
→ boot command echo did not match ← 2.3 预热回显未消费
→ HANDSHAKE_OK            ← 全部修复
```

调试 MTK 握手时，"错误文案停在哪一级"可直接定位到哪一处语义缺失。

## 4. 同轮协议审计结论（对照 mtkclient 与 GeekFlashCore）

| 项 | 结论 |
| --- | --- |
| Opcode 映射 `0xFD/0xFC/0xFE/0xFF/0xE1/0xE7` | 与 mtkclient `Cmd` 一致 |
| `0xB3` NAND 写、`0xD0-D4` 读写、`0xD7` SEND_DA | 一致 |
| SLA 分支 | **已有实现**（早前评估称"缺失"是错的） |
| 校验和分工 | `WordSum32LittleEndian`（`MtkSession.Preloader.cs`）、`ByteSum16`（`MtkSession.XFlashTransfer.cs`、`MtkSession.LegacyTransfer.cs`）存在且分工正确 |
| XFlash 写包校验 | 每包 `ByteSum16 & 0xFFFF` 先发，再 `SendStreamAsync`；失败即 `FaultXFlashStorage()` |
| JUMP_DA（`0xD5`） | **已修正**：地址写入不回显、回读校验地址、状态在读后立即取（参考实现注释明确"Do NOT read status after sleep"） |
| ArrayPool 归还后读取、UFS CID 偏移 34 | 旧 P0，均已修 |

`StartDownloadAgentAsync(..., echoJumpAddress: true)` 保留逐字节应答地址路径；`false` 走裸写 + 回读比对。

## 5. 验证门禁（本轮）

| 项 | 结果 |
| --- | --- |
| `UotanStudio.Comm` 构建 | 通过，0 警告 0 错误 |
| `dotnet format` whitespace / style | 均零退出码 |
| MTK 相关测试 | 133/133 通过 |
| 真机连续 3 轮握手 | **3/3 成功**（本文闭环项） |
| 全量 `UotanStudio.slnx` 构建 | 失败，但错误全部在 `UotanStudio.DD` |

全量构建失败原因与 MTK 无关：`UotanStudio.DD/Writing/OpticalBurnArguments.cs` 与 `Drives/MacOS/MacOpticalDriveScanner.cs` 重复定义 `ScanAsync`/`ReadStatusAsync`（CS0111），来自工作区中并行会话的未提交改动（`git status` 显示 DD 下 8 改 1 新，均非本轮触碰）。本轮改动仅限 `UotanStudio.Comm`：`Protocols/Mtk/MtkSession.cs`、`Devices/Services/CommDeviceTransportOpener.cs`、`Devices/Services/DefaultDeviceSessionFactories.cs`、新增 `Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs`、新增 `Transports/Usb/Backend/MacOS/MacIoRegistryNative.Serial.cs`。

## 6. 运维注意

- 并行 `dotnet` 会话抢占构建资源会让全量构建长时间无输出（实测数十个 dotnet 进程争用），门禁应按顺序串行执行，不要与并行会话同时跑全量构建。
- preloader 端口在 `Status=OK`、`Service=wdm_usb`、`SERIALCOMM=COM7` 下走串口回退而非 WinUSB；WinUSB 直连可能因端口被占用而瞬时失败，回退路径属预期行为。
