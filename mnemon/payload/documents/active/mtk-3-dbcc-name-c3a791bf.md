---
id: "c3a791bf-76d2-4488-ae3e-654a09039298"
title: "MTK 热插拔失败根因：全量枚举追不上 3 秒窗口，改走 Dbcc_name 最短信号路径"
description: "从应用日志定位的热插拔失效根因链（WM_DEVICECHANGE 后先做 1-2 秒全量枚举，preloader 3 秒窗口内设备已消失，ComputeChanges 返回空、回调整体不触发），以及用 Dbcc_name 接口路径绕过枚举直接握手 MTK 的实现（UsbArrivalBroadcast、DeviceController.UsbArrivalPathObserved、HandshakeMtkArrivalPathAsync、宿主 OnUsbArrivalPath）与该轮验证状态、真机未验证边界和 100ms 轮询兜底方案。"
status: "active"
created_at: "2026-11-20T00:02:37.383Z"
updated_at: "2026-11-20T00:02:37.383Z"
content_hash: "fcadfe1315496ffe70265d737dadc4b69ada717e2cd55fbac8055cf38d87b4a9"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/UsbWindowsHotplugMonitor.cs"
  - "UotanStudio.Comm/Transports/Usb/Core/UsbArrivalBroadcast.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
session_ids:
  - "mnemon-review-v1-8c3a935a-5a35-421e-8088-35a9457d9f36"
memory_body_ids:
  []
---

# MTK 热插拔失败根因：全量枚举追不上 3 秒窗口，改走 Dbcc_name 最短信号路径

关联文档：`3c39f000-ba06-4e14-bbca-573edcec1836`（COM 口 100 ms 轮询与"设备非 Ports 类"未决卡点）、`dfd23d02-e99b-4958-8b22-9b95ef42b50e`（串口分支丢失 USB 身份）、`10a6335c-bd40-40c9-ab7f-12ea0a3be688`（扫描期自动握手与 MtkConnectionCache）。

本文回答 `3c39f000` 遗留的未决问题（"设备只在数秒内出现、热插拔回调从未触发"），给出日志级根因链与修复实现。

## 1. 现象与日志证据（应用日志，2026-11-20 07:55）

| 证据 | 含义 |
| --- | --- |
| `DeviceManager - Scan completed: 0 device(s) found.` @ 07:55:36.833、07:55:40.143 | 两次全量扫描都发生在设备出现**之前** |
| `WinUSBFinder: Confirmed device added: key=serial:40000030` @ 07:55:42.949 | 设备确实被枚举层看到（`EnumerateInterfacesCore done, devices=12`） |
| `LogDeviceChanges 事件: 0` | 热插拔变化回调**一次都没有触发** |
| 07:55:42.947 的 `WinUSBFinder: node [...]` 列表中不含 `USB\\VID_0E8D&PID_2000\\40000030` | 该 key 是在与节点遍历不同的路径上被加入（缓存/metadata 分支），因此不能把"枚举到"当作"拓扑事件已产生" |

关键推论：设备确实出现过并被 WinUSBFinder 枚举，但 controller 的 snapshot 从未包含它，`UsbTopologyChanged` 也从未发出 Added —— 所有挂在拓扑事件上的握手逻辑在这台机器上必然永远等不到回调。

## 2. 根因（代码级）

`UotanStudio.Comm/Transports/Usb/Backend/Windows/UsbWindowsHotplugMonitor.cs`：

- `DispatchWindowMessage` 收到 `WM_DEVICECHANGE`（`DBT_DEVICEARRIVAL` / `DBT_DEVICEREMOVECOMPLETE`）后，只做两件事：`WinUSBFinder.InvalidateInventoryForPath(ReadBroadcastInterfacePath(lParam))` 和 `monitor.TriggerPoll()`。
- `TriggerPoll` → `PollLoop` → `PollOnce`：`UsbDeviceMonitor.BuildMap(_enumerator())` 是**全量枚举**（本机 80+ 设备、1–2 秒），随后 `UsbDeviceMonitor.ComputeChanges(currentSnapshot, _lastSnapshot)`。
- preloader 只存在约 3 秒。等全量枚举算完，设备已经消失，`ComputeChanges` 返回空/null，`_onChanged` 不被调用 —— 回调静默丢失。

即：**监视器自身依赖全量枚举，因此追不上它本应监视的那个窗口**。`Dbcc_name`（精确设备接口路径）明明就在消息负载里，却只被用来失效缓存，没有被当成"到达信号"使用。

## 3. 修复：最短信号路径（绕过枚举）

到达信号不再等枚举，直接沿 `WM_DEVICECHANGE` 的 `Dbcc_name` 上抛并立即握手：

1. 新增 `UotanStudio.Comm/Transports/Usb/Core/UsbArrivalBroadcast.cs` —— 到达路径广播通道。
2. `UsbWindowsHotplugMonitor.cs:241` —— 在 `InvalidateInventoryForPath` **之后**、`TriggerPoll` **之前**发布路径（顺序重要：先失效缓存，避免随后任何读库存者拿到旧结果；再发信号，避免被枚举阻塞）。
3. `UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs` —— 新增公开方法 `HandshakeMtkArrivalPathAsync`：按路径先试 VCOM（`MtkSerialPortFallback.TryOpenConnected` 语义），失败再回退 USB 直开，跳过 USB 清单遍历与 WinUSB 打开尝试（串口绑定的 preloader 无法应答它们）；配套 `BuildSerialLeaseAsync`。
4. `UotanStudio.Comm` 内新增 `DeviceController.UsbArrivalPathObserved` 公开事件，controller 自己订阅广播并向宿主暴露（与 `DeviceRemoved`/`DeviceChanged`/`UsbTopologyChanged` 同一事件族），宿主因此不需要 `InternalsVisibleTo` —— 项目规则明确不向宿主开放内部类型。
5. `UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs` —— `OnUsbArrivalPath` 认 `vid_0e8d` + 已知 PID 后立即后台握手，并加诊断日志 `MTK arrival path observed: '...'`。

## 4. 验证状态（如实）

| 项 | 结果 |
| --- | --- |
| `UotanStudio.Comm` 构建 | 通过，0 警告 0 错误（分批验证多次） |
| 全量 `UotanStudio.slnx` Debug 构建 | 通过，0 错误 |
| 定向测试（到达判定 4/4、缓存 4/4） | 通过，失败 0 |
| `dotnet format` | 通过，无格式错误 |
| 真机到达信号送达 | **未验证**（需用新 Debug 构建复现后看日志） |

判定方法：复现后日志应出现 `MTK arrival path observed: '\\?\usb#vid_0e8d&pid_2000#40000030#{...}'`，随后 `Automatic MTK handshake completed on arrival path` 或 Debug 级失败原因。若第一条日志都不出现，说明 `DBT_DEVICEARRIVAL` 未投递到隐藏窗口（可能是接口 GUID 注册不全），此时改用 100 ms 的 USB 设备节点轮询兜底。

## 5. 教训 / 后续边界

- 任何依赖"全量枚举差异"的检测都与 3 秒级短命端点不兼容；最短路径必须由 OS 事件负载（`Dbcc_name`、COM 端口名）直接驱动。
- "枚举层能看到设备"不等于"拓扑事件已产生"，日志里必须分别取证（`Confirmed device added` vs `LogDeviceChanges 事件`）。
- 真机行为仍未闭环：不要在到达路径信号被证实送达之前继续调整协议层时序。
