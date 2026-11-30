---
id: "dfd23d02-e99b-4958-8b22-9b95ef42b50e"
title: "MTK 重复握手缺陷根因：串口分支丢失 USB 身份导致误走 strict 握手"
description: "重复握手失败的代码级根因（串口会话未记录 USB 描述符身份 → UsesRelaxedBootHandshake 恒为 false → preloader 走无 0xA0 预热的 strict 路径）、NoteUsbIdentity 修复、路径切换的运行期证据，以及因设备异常回显/掉线而未闭环的真机验证边界。"
status: "active"
created_at: "2026-11-19T03:19:54.285Z"
updated_at: "2026-11-19T03:19:54.285Z"
content_hash: "6665ba20031f2568c73103cb81f7462ecf4b20fba49107a9736d5f1bd2edbede"
source_paths:
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.cs"
  - "UotanStudio.Comm/Devices/Services/DefaultDeviceSessionFactories.cs"
  - "UotanStudio.Comm/Contracts/UsbEndpointDetails.cs"
session_ids:
  - "mnemon-review-v1-3a343ade-de01-497d-9ae9-37091d9b80ed"
memory_body_ids:
  []
---

# MTK 重复握手缺陷：根因（串口分支丢失 USB 身份）与修复

关联文档：`be6c228e-bc59-4cd0-85c3-4ee7d641942f`（MTK 串口回退：Windows COM 与 macOS IOKit 分支）。该文档第 5 节把"重复握手全部失败"列为未解缺陷，并给出两个竞争假设；本文记录其后的代码级根因定位、修复与真机验证边界，取代那两个假设。

## 1. 根因（代码级确凿）

`MtkSession` 靠已观测的 USB 描述符选择握手路径：

```csharp
private bool UsesRelaxedBootHandshake => _usbProductId is { } productId && !IsBootRomUsbProduct(productId);
```

`_usbProductId` 只在 `NoteUsbDescriptor(UsbDeviceInfo)` 里被赋值。USB 形态在 `MtkDeviceSessionFactory` 中会调用它；而新增的串口分支直接 `new MtkSession(serial)`，**从未记录端点的 USB 身份**，于是：

- `_usbProductId` 恒为 `null` → `UsesRelaxedBootHandshake` 恒为 `false`；
- preloader（PID `0x2000`）被迫走 **strict** 路径；
- strict 路径没有裸 `0xA0` 预热，只在字节间做输入 drain + 10 ms 退避，对刚枚举完成的 preloader 端口 5 轮全败。

这解释了"USB 形态正常、串口形态重复握手失败"的差异：两者唯一区别就是是否记录了描述符身份。

## 2. 修复（2 个文件，均在 `UotanStudio.Comm`）

1. `Protocols/Mtk/MtkSession.cs`：抽出 `NoteUsbIdentity(ushort vendorId, ushort productId)`，`NoteUsbDescriptor` 改为委托给它，使"没有 `UsbDeviceInfo` 实例"的接管路径也能记录身份。
2. `Devices/Services/DefaultDeviceSessionFactories.cs`：串口分支创建会话后用 `endpoint.Usb`（`UsbEndpointDetails` 已带 VendorId/ProductId）调用 `NoteUsbIdentity`。

另修正一处遮蔽缺陷：局部变量 `Handshake` 与 `Handshake` 枚举同名，已改名，避免枚举被遮蔽后误编译/误读。

## 3. 运行期证据（修复确实改变了路径）

同一个验证程序，串口租约创建出的会话报错文案由 strict 的

```text
MtkProtocolException: The boot handshake echo did not match after 5 attempts.
```

变为 relaxed 的

```text
MtkProtocolException: The boot handshake did not synchronize after 5 attempts.
```

即 `UsesRelaxedBootHandshake` 现在为真，串口路径走的是 preloader 该走的 relaxed 握手。

## 4. 为什么当时无法闭环：设备侧异常态

原始字节探测显示设备对**任意字节原样回显**，与 MTK 协议无关：

```text
send=0x55 reply=55 -> ECHO
send=0x3C reply=3C -> ECHO
send=0x00 reply=00 -> ECHO
```

正常应答应为补码（`0xA0 → 5F`）。说明设备已不在正常 preloader 下载态，此时严格/宽松两条路径都不可能成功。随后设备掉线（`Could not find file 'COM7'`），先前那 3 轮"验证"发生在设备消失前的残存窗口，**不构成有效复验**。

留待下次的判据：必须观察到 COM 端口**先消失再出现**（真正全新上电），再连续跑多轮握手；第 2、3 轮也成功才算缺陷真正闭环。

## 5. 验证状态（如实）

| 项 | 结果 |
| --- | --- |
| 根因定位 | 代码级确认（`UsesRelaxedBootHandshake` 依赖未被赋值的 `_usbProductId`） |
| 修复实现 | 2 文件（`MtkSession.cs`、`DefaultDeviceSessionFactories.cs`） |
| 路径切换证据 | 通过：错误文案 strict → relaxed |
| `UotanStudio.Comm` 构建 | 通过，0 警告 0 错误 |
| 全量 `UotanStudio.slnx` 构建 | 通过，0 警告 0 错误 |
| `dotnet format` whitespace + style | 均零退出码 |
| 干净上电后多轮握手成功 | **未验证**（设备异常回显并掉线） |

## 6. 相关改动文件（本轮全部，均在 `UotanStudio.Comm`）

- 新增 `Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs`
- 新增 `Transports/Usb/Backend/MacOS/MacIoRegistryNative.Serial.cs`
- 改 `Devices/Services/CommDeviceTransportOpener.cs`
- 改 `Devices/Services/DefaultDeviceSessionFactories.cs`
- 改 `Protocols/Mtk/MtkSession.cs`
