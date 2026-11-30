---
id: "c2511625-6108-4ce9-9626-36b51532bfdc"
title: "AWUSB 老驱动（USBDrv_AMD64.sys / usbUDisc）导致拔出设备蓝屏：转储定位与驱动移除记录（2026-11）"
description: "三份 minidump 定位：0x50 与 0x0A 均由 USB\\VID_1F3A&PID_EFE8 设备及其 2014 年闭源驱动 USBDrv_AMD64.sys/usbUDisc 在移除路径上引发（!blackboxpnp 直接证据、栈与 IP_IN_PAGED_CODE 细节），0x119 属 amdkmdag 显卡问题；含已执行的驱动二进制删除与备份/残留项、WinUSB 回退路径、未验证边界与 kd.exe 版本错配等环境经验。"
status: "active"
created_at: "2026-11-17T19:14:33.746Z"
updated_at: "2026-11-17T19:14:33.746Z"
content_hash: "5fbd0dc9474a1a0dff5c0c651a945494e2169e34c49062ddfaa7c1e91b3fbb72"
source_paths:
  - "UotanStudio.Comm/Devices/Services/CommDeviceTransportOpener.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/AwUsbDevice.cs"
session_ids:
  - "mnemon-run-v1-a794ec9a-551f-4660-a367-c1b4cad6206b"
memory_body_ids:
  []
---

# AWUSB 老驱动（USBDrv_AMD64.sys / usbUDisc）导致拔出设备蓝屏：转储定位与驱动移除记录（2026-11）

## 结论

三份 Windows minidump 中的两次致命崩溃（0x50、0x0A）都指向同一个设备 `USB\VID_1F3A&PID_EFE8\40000030`（全志 FEL 设备），根因是该设备使用的古老 WDM 驱动 `USBDrv_AMD64.sys`（服务名 `usbUDisc`）：设备移除时驱动没有正确取消/完成挂起的 IRP 与设备扩展生命周期，令 PnP 移除序列读到被破坏的数据。第三次崩溃（0x119）是 AMD 显卡驱动问题，与 AWUSB 无关。

## 关键证据

### 0x50 PAGE_FAULT_IN_NONPAGED_AREA（2026-11-17 01:16）

```
Arg1: ffffffffe0806122   ← 被引用的非法地址
Arg2: 0000000000000000   ← 读取
Arg3: fffff8009efe6320   ← 出错指令
Arg4: 0000000000000002
IP_IN_PAGED_CODE: nt!PnpNotifyUserModeDeviceRemoval+128
fffff800`9efe6320  cmp word ptr [rbp+rax*2],r11w
```

```
nt!MiSystemFault → nt!MmAccessFault → nt!KiPageFault
nt!PnpNotifyUserModeDeviceRemoval+0x128
nt!PnpProcessQueryRemoveAndEject+0x18c
nt!PnpProcessTargetDeviceEvent+0xe7
nt!PnpDeviceEventWorker+0x28e
```

`!blackboxpnp` 是决定性证据（无法从 System 日志获得，崩溃后立即重启、日志窗口不重叠）：

```
PnpEventInformation: 3      (设备移除事件)
PnpEventInProgress : 1
PnpProblemCode     : 24     (CM_PROB_DEVICE_NOT_THERE)
VetoString         :
DeviceId           : USB\VID_1F3A&PID_EFE8\40000030
```

### 0x0A IRQL_NOT_LESS_OR_EQUAL（2026-11-17 00:20）

- `FAILURE_BUCKET_ID: AV_nt!KeSetEvent`，栈为 `IopCompleteRequest+0x3da → KeSetEvent+0xad → KiPageFault`。
- `!irp ffffa58e4a1ea010`：该 IRP 为 `IRP_MJ_PNP(1b) / IRP_MN_START_DEVICE(0)`，状态 "Irp is completed. Pending has been returned"；其 DeviceObject `ffffa58e371082d0` 已不可读。
- `!blackboxpnp` 给出同一个 `DeviceId = USB\VID_1F3A&PID_EFE8\40000030`。

### 0x119 VIDEO_SCHEDULER_INTERNAL_ERROR（2026-11-15 19:54）

`FAILURE_BUCKET_ID: 0x119_5_DRIVER_FAULTED_SYSTEM_COMMAND_amdkmdag!unknown_function`，`MODULE_NAME: amdkmdag`，栈为 `dxgmms2!VidSchiProcessIsrFaultedPacket → watchdog`。属于显卡驱动看门狗超时，与 AWUSB 无关，删驱动后依然存在。

## 驱动身份

- 文件：`C:\Windows\System32\drivers\USBDrv_AMD64.sys`，18392 B，`DriverVer=01/24/2014,1.0.0.1`，2007 年版权，签名者 "Scott"，原始文件名 `ScottUSBDriver.sys`。
- 安装方式：`oem128.inf`（原始 `USBDrv.inf`），DriverStore 目录 `usbdrv.inf_amd64_f5be727b0af8a2ab`；服务 `usbUDisc`，`Start=3`（按需启动），崩溃时 STATE=STOPPED / WIN32_EXIT_CODE 1077。
- 数据通道：设备控制码 `0x22201E`（写）/ `0x222021`（读）+ OVERLAPPED 挂起 IRP 做批量传输，这正是移除路径上遗留未完成 IRP 的来源。

## 已执行的处置（删除驱动二进制）

用户明确要求直接删除驱动二进制，执行过程与结果：

1. 删除前确认服务 STOPPED、设备未连接（文件未被占用）。
2. 备份到 `C:\dsh-symbols\driver-backup\`：`USBDrv_AMD64.sys`、`USBDrv.inf`、`driversotre_usbdrv\usbdrvX64.cat`（目录名 "driversotre" 是笔误，不影响内容）。回滚方式是把这三个文件按原路径复制回 `System32\drivers\` 与 DriverStore。
3. 删除 `System32\drivers\USBDrv_AMD64.sys` 与 `USBDrv.inf` 成功。
4. DriverStore 副本首次删除被拒绝（需要 SYSTEM/TrustedInstaller 权限）；用 `takeown` + `icacls` 接管所有权后删除，4 个文件 0 失败，目录 `usbdrv.inf_amd64_f5be727b0af8a2ab` 已不存在。
5. 复核：三处路径均为 GONE。

### 故意保留的残留（超出"删除二进制"范围，未自行清理）

- 服务注册表键 `HKLM\SYSTEM\CurrentControlSet\Services\usbUDisc` 仍存在（现为"启动时找不到镜像"状态）；彻底清理需 `sc.exe delete usbUDisc`。
- OEM 驱动包记录 `oem128.inf` 仍在 `pnputil /enum-drivers` 中（指向的 DriverStore 目录已删，实际不会安装任何东西）；清理需 `pnputil /delete-driver oem128.inf /uninstall /force`。

## 应用侧影响与建议路径

删除后 `VID_1F3A&PID_EFE8` 设备插入会显示为未知设备/无匹配驱动，应改用 Zadig 绑定 WinUSB。UotanStudio 已经支持该回退：[CommDeviceTransportOpener.cs](UotanStudio.Comm/Devices/Services/CommDeviceTransportOpener.cs#L129) 在 `AwUsbDevice.TryOpen` 失败后继续尝试标准 WinUSB 通道，[AwUsbDevice.cs](UotanStudio.Comm/Transports/Usb/Backend/Windows/AwUsbDevice.cs#L10) 也将该驱动标注为 legacy。对闭源 2014 年二进制做 IRP 生命周期修复不可行，换 WinUSB 是唯一彻底方案。

## 未验证边界

- 换绑 WinUSB 后"连接 → 传输 → 拔出"不再蓝屏：基于机理的预期，**尚未实测**。
- 0x0A 与 AWUSB 的因果是**栈形态推断**（不像 0x50 有 `!blackboxpnp` 的直接设备 ID）；驱动内部具体哪一个 IRP/引用计数错误破坏链表需要私有符号，当前无法定位。
- 崩溃前 System 日志中没有移除瞬间的 PnP 记录（崩溃后立即重启，日志窗口不重叠），"物理拔线"动作本身无日志直接佐证。

## 本次排障的环境经验

- Windows Kits 2016 版 `kd.exe`（10.0.14321.1024）因 `dbghelp.dll` 被换为 2026 版，启动即 `STATUS_ORDINAL_NOT_FOUND (0xC0000138)`；改用 WinDbg 商店包自带 `kd.exe`（10.0.29680.1004）后正常。符号与产物在 `C:\dsh-symbols\`。
- 通过 pwsh 一次性提交很长的命令时输出偶发为空（退出码 0、stdout 空）；改为先把命令输出写入文件再读取即可稳定拿到结果。
