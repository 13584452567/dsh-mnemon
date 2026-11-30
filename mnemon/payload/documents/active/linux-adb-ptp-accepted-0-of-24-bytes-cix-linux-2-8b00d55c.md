---
id: "8b00d55c-2f0e-489e-8ec9-c6b368e8861f"
title: "Linux 直连 ADB 误绑 PTP 接口（accepted 0 of 24 bytes）根因与修复 + cix-linux 远端验证环境（2026-11-30）"
description: "LinuxUsbFinder 首选非 ADB 接口 + 会话工厂不校验接口 + 握手重试复位已释放传输导致 ADB 直连失败；含修复、真机验证证据与 cix-linux /opt/uotan 源码同步注意事项。"
status: "active"
created_at: "2026-11-29T17:34:55.043Z"
updated_at: "2026-11-29T17:34:55.043Z"
content_hash: "9c17b5d6769cc0b4863f270308aac224d99a9e1776fb6192c4e3e71a4a56c63c"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUsbFinder.cs"
  - "UotanStudio.Comm/Devices/Services/Sessions/DefaultDeviceSessionFactories.cs"
  - "UotanStudio.Comm/Protocols/Adb/AdbConnection.cs"
  - "UotanStudio.Tests/Workflow"
session_ids:
  - "mnemon-review-v1-2b358435-6610-49a6-8939-33dd5e882f7c"
memory_body_ids:
  []
---

# Linux 直连 ADB 误绑 PTP 接口导致 “accepted 0 of 24 bytes”（2026-11-30 排查与修复）

本次排查起点是一条重启日志：`Reboot 18D1:4EE2 -> bootloader failed: ADB transport accepted 0 of 24 bytes`，随后 `USBDEVFS_RESET ... errno 9`（EBADF）。该错误只是结果，真因是发现层、会话工厂、握手重试三段缺陷叠加。相关但不同主题的既有记录见 `c6aa8e7b-f2bf-487f-87b2-18dead97d3f0`（直连 USB 端点“释放中占位”卡死）与 `49ac1526-5aa6-4e33-8124-d8469eb37d45`（ADB 配对用例超时门禁偶发）。

## 根因（三层叠加）

1. **发现层接错接口（根本原因）**。`UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUsbFinder.cs` 的 `TryParseDescriptor` 在没有过滤器时取“第一个带 bulk 端点对的接口”。复合手机把 PTP 接口（`06/01/01`）排在 ADB 之前，设备键因此变成 `18D1|4EE2|06|01|01`——与日志中的键一致。而 `UsbProtocolClassifier` 只认 `ff/42/01` 为 ADB。
2. **会话工厂不校验接口**。`Devices/Services/Sessions/DefaultDeviceSessionFactories.cs` 的 `AdbDeviceSessionFactory` 只检查 `endpoint.Protocol == "adb"`，`AdbSession.ForDirectUsb` 直接包装租约里的 USB 会话，从不验证实际绑定的是否为 ADB 接口。CNXN 帧因此写进 PTP 的 bulk 管道，设备关闭管道，`UsbDevice.Write` 将其折成“接受 0/24 字节”。
3. **握手重试对已释放传输再复位**。`Protocols/Adb/AdbConnection.cs` 的 `VerifyWrite` 失败时已 `Dispose` 传输，`Connect/ConnectAsync` 的 catch 仍调用 `_transport.Reset()`，即日志里的 `USBDEVFS_RESET ... errno 9`，随后还重放一次 CNXN。

噪声项：`SocketException Connection refused`（5037/8710）是 server 不存在时的正常探测，已被正确降级为直连，不是故障。

## 修复

- `LinuxUsbFinder.cs`：枚举时优先选择已知调试桥三元组（`ff/42/01`、`ff/42/03`、`ff/50/01`、`ff/fe/02`），枚举顺序只在同类接口之间决胜。
- `DefaultDeviceSessionFactories.cs`：新增 `RequireAdbInterface`，直连 ADB 会话必须绑定 `FF/42/01`，否则在写出任何字节之前失败（快速失败胜过错管道写入）。
- `AdbConnection.cs`：握手重试增加 `_connected` 守卫，传输已被作废时不再 `Reset`、不再重放 CNXN。

## 验证证据

- 全量 `UotanStudio.slnx` 构建 0 警告 0 错误；`dotnet format ... whitespace` 干净。
- 新增回归测试：`LinuxUsbInterfacePreferenceTests`（3 项）、`AdbHandshakeRetryPolicyTests`（2 项）全绿；`Protocols` 801 项、`Devices` 624 项通过。
- **cix-linux 真机复现**（设备 `18d1:4ee6`，`if0=06/01/01`、`if1=ff/42/01`，与故障日志同形）：
  - 修复前形态：设备键 `18D1|4EE2|06|01|01`（PTP）。
  - 修复后：`key=18D1|4EE6|FF|42|01` → `[ok] connected=True version=0x01000001`，`shell:getprop ro.product.model` 返回 `sm6150 for arm64`，真实 ADB 直连会话跑通。
- 设备随后重启回安卓：`adb devices` 为 `6b24c48f device`，USB 为 `05c6:90db`，两侧临时产物已清理。

## 环境注意事项：cix-linux 的 /opt/uotan 副本

cix-linux 上 `/opt/uotan` 的仓库副本不是 git 检出，且整体落后于本地工作区；直接编译会连锁报 `CS0246`/`CS0117`（如 `MtkBromLayoutHeader`、`PacImage`、`AssetCatalog.WinUsbCoinstaller`、`SprdChecksum16`）。逐文件补齐不可靠，需按依赖顺序整份同步源码后编译：

1. 远端构建会因 SSH 前台超时被截断，必须用分离式后台执行（`nohup` 脱离会话）并轮询日志。
2. 上传有大小上限：`UotanStudio.Firmware` 全量约 11.2 MB 需分卷（约 6.3 MB + 5.5 MB）tar 依次上传；`UotanStudio.Assets` 含约 39 MB 资源载荷，只同步 `.cs`/`.csproj` 与清单目录（≈69 KB）即可编译。
3. Linux 文件系统区分大小写：`AvbVBMetaFlags.cs` 与 `AvbVBMetaFlags.cs` 并存会触发 `NETSDK1022` 重复 Compile 项。以本地真实文件名（`AvbVBMetaFlags.cs`）为准，删除远端旧副本残留。
4. 远端验证环境不得改动用户工作区；本次只同步了远端副本。
