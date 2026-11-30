---
id: "be6c228e-bc59-4cd0-85c3-4ee7d641942f"
title: "MTK 串口回退：Windows COM 与 macOS IOKit 分支（真机证据与未解缺陷）"
description: "为 MTK 增加串口回退（Windows Ports 类 COMn fail-closed 解析 + macOS IOKit IOSerialBSDClient 遍历），含 opener/会话工厂接入点、真机运行期证据（preloader 绑 wdm_usb 而非 WinUSB）、首次握手成功数据、重复握手失败的未解缺陷与两个竞争假设，以及无 macOS 设备可测的边界。"
status: "active"
created_at: "2026-11-19T03:12:11.291Z"
updated_at: "2026-11-19T03:12:11.291Z"
content_hash: "1774d05fb54141cc283071f7fcc6e3bc72fe77d50cc0519eeb662ec9cfa1a7fe"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/MacOS/MacIoRegistryNative.Serial.cs"
  - "UotanStudio.Comm/Devices/Services/CommDeviceTransportOpener.cs"
  - "UotanStudio.Comm/Devices/Services/DefaultDeviceSessionFactories.cs"
session_ids:
  - "mnemon-review-v1-c9036582-d17a-489a-84c6-cedacbaad365"
memory_body_ids:
  []
---

# MTK 串口回退：Windows COM 与 macOS IOKit 分支（含真机证据与未解缺陷）

## 1. 背景与目标

用户要求为 MTK 增加与 EDL 类似的串口回退，并同时补上 macOS 的 IOKit 回退。动机来自真实绑定形态：MediaTek preloader 常以 `wdm_usb`（Class=Ports，`PortName=COM7`）出现而不是 WinUSB，USB 直连在这种绑定下必然打不开，只能经串口节点握手。

## 2. 实现（4 处，全部在 `UotanStudio.Comm`）

1. **新增 `Transports/Usb/Backend/Windows/MtkSerialPortFallback.cs`** —— MTK 串口回退解析器，沿用 `EdlSerialPortFallback` 的 fail-closed 规则：
   - Windows：从端点设备接口路径推导 PnP 实例 ID；只接受类 GUID 为 Ports 且能解析出 `COMn` 的**精确节点或其直接子节点**；已绑定 WinUSB 的节点一律拒绝。
   - macOS：从 `IOKit:<entryId>` 路径匹配 `IORegistryEntryID`，向下遍历注册表后代查找 `IOSerialBSDClient` 服务，优先 `IODialinDevice`，退而取 `IOCalloutDevice`。
   - 端口以无流控 8N1 打开；每次调用重新解析，**不缓存端口名**。
2. **新增 `Transports/Usb/Backend/MacOS/MacIoRegistryNative.Serial.cs`** —— 在既有 IOKit 注册表层上增加串口平面读取，只读注册表、绝不打开设备，与现有枚举层约束一致。
3. **改 `Devices/Services/CommDeviceTransportOpener.cs`** —— 把 `mtk` 加入串口回退协议集合（原先是 `edl` / `unisoc`），并更新文档注释与跳过日志文案。
4. **改 `Devices/Services/DefaultDeviceSessionFactories.cs`** —— `MtkDeviceSessionFactory` 增加 `SerialTransport` 分支：串口形态没有 USB 描述符，因此**有意跳过**描述符级分类与命令接口选择，身份由握手本身确定；USB 形态仍保留两道守卫。

## 3. 构建期问题与修法

- 缺少 `System.IO.Ports` 引用与 Windows 平台标注导致 6 个编译错误；补 using 与 `[SupportedOSPlatform("windows")]`，并把同样调用该方法的 `TryReadSerialPortName` 及其调用链一并标注为 Windows 限定。
- 仓库 `.editorconfig` 为 `insert_final_newline = false`：`dotnet format whitespace --verify-no-changes` 报 `FINALNEWLINE`。只修剪了本次新建的两个文件；同批报错的 `UotanStudio.DD` 与 `UotanStudio.Tests` 文件属工作区既有改动，未触碰。

## 4. 真机证据（Windows，MT6582 preloader）

运行期证据，非推断：

```text
MTK serial fallback: '\\?\usb#vid_0e8d&pid_2000#10000030#{a5dcbf10-...}' opened as 'COM7' at 115200 baud.
TRANSPORT type=OwnedDeviceTransport`1[[UotanStudio.Comm.Transports.Serial.SerialTransport, ...]]
SERIAL_CONFIRMED port=COM7 baud=115200 connected=True
```

设备绑定为 `wdm_usb` / `Class=Ports` / `PortName=COM7`（**不是** WinUSB），USB 直连在该绑定下无法打开，因此确认走的是新增回退路径。首次握手拿到真实芯片数据：

```text
CHIP hw=0x6582 sub=0x8A00 hwver=0xCA01 swver=0x0001
SEC  cfg=0x00000000 secureBoot=False sla=False daAuth=False
ID   bl=01 brom=0xFF
```

与 adb 侧 `ro.hardware=mt6582` 一致，交叉印证协议解析正确。

## 5. 未解缺陷（真实、未修复）

重复握手全部失败：4 次独立尝试均报 `MtkProtocolException: The boot handshake echo did not match after 5 attempts.`，每次 403–455 ms；期间设备全程在位（`CM_PROB_NONE`，COM7 持续存在），所以不是掉线。

两个竞争假设，现有证据不足以区分：

1. preloader 的单次会话语义——首次握手已被消费；
2. 串口回退缺少打开后的清空/预热（flush、drain 或 warm-up）。

区分方法：让设备全新上电进入 preloader 后**只握手一次**，观察是否稳定成功。这是下一步验证的入口，不要在未区分前改动协议层时序。

## 6. 未验证边界

- macOS IOKit 分支只经过编译与静态核对，本环境无 macOS 设备，BSD 串口节点解析从未真实执行。
- `TryDeriveInstanceId`、`IsWinUsbBoundNode`、`TryParseRegistryEntryId` 等纯函数无测试覆盖（用户明确要求不改动测试工程）。
- 重复握手缺陷未定位、未修复。

## 7. 与其他交付面的关联

烧录面板侧目前仍把 MTK 视为 USB-only（本地化键 `Flash_MtkSerialUnsupported`），见文档 `6327b2d2-fcf5-4560-a98e-b0189f7e48b6`。设备层已经支持串口形态，若要在面板开放 MTK 串口烧录，需同时对齐该本地化键与能力判定，否则会出现能力与界面描述不一致。

## 8. 验证结论

| 项 | 结果 |
| --- | --- |
| `UotanStudio.Comm` 构建 | 0 警告 0 错误 |
| 全量 `UotanStudio.slnx` 构建 | 0 警告 0 错误 |
| `dotnet format whitespace --verify-no-changes`（Comm） | 通过 |
| Windows 串口回退真机触发 | 已证实 |
| 首次 MTK 握手 | 成功（MT6582） |
| 重复握手 | 反复失败（见第 5 节） |
| macOS IOKit 回退 | 仅编译与静态核对 |
