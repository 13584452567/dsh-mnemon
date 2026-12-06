---
id: "718cb751-bb8b-410e-871d-337c9befb9b4"
title: "HarmonyOS 真机 hdc 看不到 USB 设备：火绒 hrdevmon 上过滤器拦截（实测排除链）"
description: "hdc 3.2.0 仅列 UART、libusb 报 [5] 拒绝访问的完整排查：设备侧正常、排除权限/MuMu adb/版本冲突后定位到火绒 hrdevmon.sys 作为 USB 类上过滤器，附处置方案与可复用诊断顺序。"
status: "active"
created_at: "2026-11-19T23:14:59.021Z"
updated_at: "2026-11-19T23:14:59.021Z"
content_hash: "a46b9a28515fc12e6823b04c1740d0786c0d46d8b92459c48f14b073746f9875"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-96682d12-f7ac-46d0-befe-ac308ff93530"
memory_body_ids:
  []
---

# HarmonyOS 真机 hdc 无法识别：火绒 USB 类过滤器拦截（2026-11-20 实测）

排查 `E:\AtomGit-mobile4Harmony` 真机联调时 hdc 只列出 UART 通道、看不到 USB 设备的过程与结论。真机签名与网络策略边界见 `fed28b3d-1e46-48f7-9a8d-8d5ecdd7f819`，模拟器上可安装未签名 HAP 的先例见 `fbcd9725-e11b-4caf-bb71-be8de4bc322e`。

## 现象

- hdc 版本 `Ver: 3.2.0f`，系统内唯一实例：`C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe`。
- `hdc list targets -v` 只返回 `COM3/COM4/COM5/COM6  UART  Ready  unknown...  hdc`，USB 真机始终不出现。
- `hdc.log` 中 USB 关键行：
  - `[winusb_get_device_list] failed to initialize device`
  - `[init_device] could not get node connection information': [5] 拒绝访问`
  - `[enumerate_hcd_root_hub] could not infer VID/PID of HCD`
  - 全程 grep 不到 `videvid_12d1` / `12d1`：设备在 libusb 层就没被枚举到。

## Windows 侧设备状态（设备本身正常）

- `Get-PnpDevice`：`HDC Device`，InstanceId `USB\VID_12D1&PID_5000\5XM0225C18001159`，`Status=OK`，`Present=True`。
- WinUSB 设备路径：`\\?\USB#VID_12D1&PID_5000#5XM0225C18001159#{f72fe0d4-cbcb-407d-8814-9ed673d0dd6b}`。
- 位置信息：`DEVPKEY_Device_LocationInfo = Port_#0004.Hub_#0003`，`BusNumber=0`，`Address=4`。
- 即驱动已绑定为 WinUSB、设备在位，问题出在"hdc 拿不到枚举权限"。

## 已排除的猜测（按排查顺序）

| 猜测 | 排除证据 |
| --- | --- |
| hdc 命令写错（3.2.0 用 `tconn` 而非 `connect`） | 无线通道确实用 `tconn`；但有线本就该自动发现，与命令无关 |
| 多版本 hdc 冲突 | 全盘搜索只有 DevEco SDK 下这一个 `hdc.exe` |
| 会话权限不足 / 非管理员 | 当前会话 integrity `False`、Groups 无 Administrators；但 `[5] 拒绝访问` 由安全驱动拦截也会产生 |
| MuMu 模拟器 adb 占用真机 | 杀掉 `MuMu\nx_main\adb.exe` 后由 `MuMuNxService` 守护自动重启（PID 37964 → 30152 → 21704）；且该 adb 的 `adb devices` 为空，未持有手机，判断不成立 |
| WinUSB 设备被别的进程独占 | 持有 WinUSB 句柄的进程只有 MuMu adb（空闲）与 hdc 自身 |
| 直接 Open 设备路径失败 | PowerShell 打开 `\\?\usb#vid_12d1...` 报 Could not find file，属路径语法/权限表象，不是独立根因 |

## 根因

火绒安全软件（Huorong Internet Security）的设备监控内核驱动 **`hrdevmon.sys`** 注册为 USB 设备类**上过滤器**，在内核层拦截了 hdc 的 libusb 枚举访问：

```
{36fc9e60-c465-11cf-8056-444553540000}  UpperFilters: hrdevmon
服务名  : hrdevmon
DisplayName : Huorong Internet Security Devmon Kext
Status  : Running
StartType : Boot        BINARY_PATH_NAME : \SystemRoot\system32\DRIVERS\hrdevmon.sys
```

配套进程：`HipsDaemon`(3748)、`HipsTray`(`C:\Program Files\Huorong\Sysdiag\bin\HipsTray.exe`)。`{745a17a0-74d3-11d0-b6fe-00a0c90f57da}`（HID 类）无此上过滤器，说明拦截只作用于 USB 设备类。

## 处置方案（需用户操作，命令行不应绕过内核安全驱动）

1. 火绒 → 信任区 / HIPS 白名单，加入 `C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe`；
   或关闭火绒"设备管控 / USB 设备控制"。
2. 加白后 `hdc kill` 再 `hdc list targets`，USB 真机即应出现。
3. 临时验证可退出火绒（测完恢复）；不要尝试禁用 `hrdevmon` 服务或改注册表绕过。
4. 并行兜底：本地回环模拟器无需任何改动即可安装未签名 HAP（见 `fbcd9725-e11b-4caf-bb71-be8de4bc322e`），可先完成易盾验证码等 UI 验证，待火绒加白后再真机复测。

## 可复用的诊断顺序

1. `hdc list targets -v`：只有 UART 行 → USB 通道未建立。
2. `hdc.log` 里 grep `winusb_get_device_list` / `init_device` / `拒绝访问`，确认是"枚举被拒"还是"设备未插入"。
3. `Get-PnpDevice` 确认 `HDC Device` 状态 OK、Present True（区分设备侧与主机侧故障）。
4. 注册表查 USB 类 `UpperFilters`（`{36fc9e60-c465-11cf-8056-444553540000}`）是否有第三方安全驱动（火绒 `hrdevmon`、其他 HIPS/EDR）。
5. 若存在第三方上过滤器，直接判定为内核拦截，转交用户加白，不再尝试命令层面绕过。
