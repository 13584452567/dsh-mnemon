---
id: "26949d9b-99c6-4784-ab3e-7568c9d5d4ff"
title: "MTK 握手身份接入设备详情与端点打开逻辑（VCOM preloader 空描述符场景）"
description: "设备详情展示链路已存在但对厂商 VCOM preloader 失效的根因、_mtkHandshakeIdentities/GetMtkHandshakeInfo 修复、真机身份数值，以及 MTK 端点打开的四信号→3s 流水线→VCOM/USB 直开→缓存复用的架构梳理。"
status: "active"
created_at: "2026-11-24T10:25:23.907Z"
updated_at: "2026-11-24T10:25:23.907Z"
content_hash: "0a66cd0a0e85ed366f751ac7e7bde007fbfcb4baeca7679086c5f8beb3c0603a"
source_paths:
  - "UotanStudio/Services/Devices/MtkConnectionCache.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs"
  - "UotanStudio/ViewModels/Devices/DeviceViewModel.Details.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Windows/MtkBootPortEnumerator.cs"
session_ids:
  - "mnemon-review-v1-777fd099-b4f7-43ff-949e-e7385db5da43"
memory_body_ids:
  []
---

# MTK 握手身份接入设备详情与端点打开逻辑

关联文档（同属 MTK 设备栈）：
- `10a6335c-bd40-40c9-ab7f-12ea0a3be688`（MTK 自动握手探测与 MtkConnectionCache 暂存租约设计）
- `c3a791bf-76d2-4488-ae3e-654a09039298`（热插拔失败根因：Dbcc_name 最短信号路径）
- `dfd23d02-e99b-4958-8b22-9b95ef42b50e`（重复握手根因：串口分支丢失 USB 身份）
- `13d2945f-9a23-4bc7-8aa9-ac82e702b5c8`（端点占用与有界等待）
- `be6c228e-bc59-4cd0-85c3-4ee7d641942f`（MTK 串口回退：Windows COM / macOS IOKit）

## 1. 背景：展示链路本已存在

项目原本已有完整的身份展示链路：`DeviceView.axaml` 绑定、`DeviceInfo.SetMtkInfo()`、`EnrichMtkInfoAsync()` 均已接线且正确。问题不在展示层。

## 2. 根因（厂商 VCOM 驱动 preloader 特有）

真机验证发现详情始终为空，原因是：

- 发现层给出 `state=''`、描述符分类 `MtkUsbMode.Unknown`；
- `ShouldQueryMtkIdentity()` 只允许 `brom` / `preloader` 两种状态，于是直接跳过二次查询；
- 与此同时 3s 流水线已经完成握手并拿到身份，只是无人取用；
- 握手租约短暂：preloader 窗口关闭后 `parked=null`，即便放宽门控，二次查询也拿不到数据。

结论：身份数据（如软件版本 51713）其实早已在握手中读到，只是没被展示；且短暂租约使"事后再查"这条路走不通。

## 3. 修复（4 文件，设计要点：不重发协议字节、不增 3s 预算、不依赖描述符状态）

| 文件 | 改动 |
| --- | --- |
| `UotanStudio/Services/Devices/MtkConnectionCache.cs` | 新增 `GetParkedDeviceInfo()`：从已暂存会话读取身份（无设备 I/O），按既有 `Covers` 规则匹配端口/路径/VID:PID。 |
| `UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs` | 新增 `_mtkHandshakeIdentities` **持久身份缓存**（端口消失后仍保留）；新增 `GetMtkHandshakeInfo()`：先查 USB key → 再按 PnP VID/PID 桥接 COM 口 → 最后查 parked 会话。 |
| `UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs` | 三条 MTK 握手分支（到达路径 / COM·VCOM / USB）成功后统一调用 `RememberMtkIdentity()` 捕获 `session.DeviceInfo`。 |
| `UotanStudio/ViewModels/Devices/DeviceViewModel.Details.cs` | `EnrichMtkInfoAsync()` 优先复用 `GetMtkHandshakeInfo()`；仅缓存未命中时才走原有状态门控二次查询。 |

## 4. 真机身份读取数值（厂商 VCOM preloader）

```
HW=0x6582/0x8A00  FW=51713/1
SEC=0x00000000  SBC=False SLA=False DAA=False
BL=0x01  BROM=0xFF
MEID=null SOCID=null
```

字段可得性：硬件码/子码、硬件/软件版本、安全配置字与 SBC/SLA/DAA、Bootloader 版本、Boot ROM 版本均可读；MEID/SOCID 为 null 是该目标不上报，属正常。

## 5. MTK 端点打开逻辑（架构梳理）

### 5.1 触发入口（4 条到达信号 → 同一 3s 流水线 `DeviceArrivalPipeline`）

1. **启动前已插入端口**：`Start()` → `HandshakeAlreadyPresentMtkPorts()`，PnP 只读枚举厂商 VCOM 口（`VID_0E8D` + boot PID + `Class=Ports`），提交 `DeviceArrival(portName, Mtk, quality=ComPort, FallbackKey=portName)`。
2. **OS 到达路径**：`UsbArrivalPathObserved` → `OnArrivalPathArrived()`，`quality=ArrivalPath`，`FallbackKey=路径`。
3. **COM 口出现**：`MtkComPortProbe`（100ms 轮询）→ `OnComPortArrivedForPipeline()`，`quality=ComPort`。
4. **USB 描述符到达/扫描兜底**：`ScheduleImmediateMtkHandshake` / `ScheduleMtkHandshakes` → `OnDeviceArrived(info, quality)`，携带真实 USB key 与 `UsbDeviceInfo`。

流水线按 StableKey 去重：高质量信号抢占低质量任务（1 路径 < 2 COM < 3 描述符 < 4 清单），每条操作 3s 硬预算。

### 5.2 宿主编排 `BuildMtkArrivalWork`（`DeviceMonitorService.Arrivals.cs:49-109`）

```
有 FallbackKey（只有端口名/路径，无 USB key）？
  ├─ COM 口 → HandshakeMtkSerialPortAsync(port,115200)
  ├─ 设备路径 → HandshakeMtkArrivalPathAsync(path,115200)
  └─ 成功 → RememberMtkIdentity()；路径形状再 ParkArrivalLeaseAsync()；直接返回
     （失败不再回落 HandshakeAsync：裸路径不是 USB key，会抛键格式异常）
无 FallbackKey（有 USB 描述符与真实 key）？
  ├─ 按 key 在缓存清单找 UsbDeviceInfo
  ├─ HandshakeVcomAsync(info)  ← 串口优先，成功即记住身份返回
  └─ 否则 HandshakeAsync(device, token, info) ← 精确 USB key 打开，记住身份
```

### 5.3 Comm 层实际打开

- **按端口名**（`DeviceController.Sessions.cs:237` `HandshakeMtkSerialPortAsync`）：`OpenMtkVcomPort()` 4 次重试/150ms 间隔、无流控，容忍句柄瞬时占用；成功后 `BuildSerialLeaseCoreAsync` 建租约并握手。
- **按设备路径**（`Sessions.cs:189` `HandshakeMtkArrivalPathAsync`）：`MtkSerialPortFallback.TryOpenConnected(devicePath)` 从拓扑解析该端点真正绑定的 COM 口再重试打开；串口失败才回落 `OpenLeaseByKeyAsync(BuildArrivalKey(path), Mtk)` 直开 USB。
- **从 USB 描述符**：`HandshakeVcomAsync` → `vcomOpen` 委托即 `OpenVcomLeaseAsync(info)`，走同上拓扑解析+重试。
- **USB 直开（WinUSB 绑定）**：`MtkConnectionCache.HandshakeAsync` → `open` 委托 `OpenLeaseByKeyAsync(device.Key, Mtk)` 按精确 USB key 打开；`InitializeAsync()` 做反码握手与身份查询，成功后 park。

### 5.4 缓存复用与保活（`MtkConnectionCache.cs`）

- 每端点一个 `Entry`，`Operation` 信号量串行；同键握手最多等 8s，超时直接新开。
- `Park()` 暂存握手成功租约；`LeaseIsLive()` 检查会话在线+传输代际匹配。
- `TryAdoptCoveringLeaseAsync()` 按证据强度 **精确串口 → 精确 USB 路径 → VID/PID+序列号 → 仅 VID/PID（15s 窗口）** 让不同到达形态接管同一物理租约，避免重复握手烧掉短窗口。
- `HandshakeAsync` 若已有 live parked 租约直接复用（不再发协议字节）；身份另存 `_mtkHandshakeIdentities`（USB key / COM 口键），端口消失后仍可供详情展示。

一句话：信号层用 PnP/路径/COM/描述符四种证据统一进 3s 流水线并去重抢占；打开层优先按拓扑解析的 VCOM 串口（带重试）握手，串口不可用才精确 USB key 直开；缓存层按端口/路径/VID:PID 暂存租约并可被任意到达形态接管复用。

## 6. 验证状态

- 全量 `dotnet build UotanStudio.slnx -c Debug`：0 错误 0 警告。
- `dotnet format` whitespace/style：通过。
- `DeviceArrivalPipelineTests` 6/6、`MtkBootPortEnumeratorTests` 7/7。
- 真机身份读取：见第 4 节。
- Devices 命名空间全量 578 项中 577 通过；唯一失败为既有 `AdbTlsTransportTests`（并发 TLS 2 分钟超时，单独运行通过，与本次改动无关）。

## 7. 注意事项

- 会话期间其它并行会话仍在编辑 `UnisocFlasher.cs`、`FlashViewModel.Unisoc.cs` 等；其引起的临时编译错误与 DLL 锁定在对方完成后消失，本次未改这些文件。
- 探针位于 `%TEMP%`（`uotan-mtk-*`），不入测试集/解决方案，可随时删除。
