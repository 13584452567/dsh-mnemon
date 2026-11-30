---
id: "fa3e0269-b8f9-43de-be46-4e4e3ce13544"
title: "unisoc-probe 2 秒 U2S 窗口握手：残留节点陷阱、到达路径 resolver bug 与直开 COM 口生产接缝"
description: "展锐 U2S 端口仅出现约 2 秒时探针无法握手的三处根因（残留注册表节点、到达路径把 COM 口名当 USB 路径解析、500ms 超时），以及 watch/pac-check 模式、直开 COM 口公开接缝、50ms 轮询与 PAC 离线验证结果；真机握手仍待重插验证。"
status: "active"
created_at: "2026-11-26T00:21:26.906Z"
updated_at: "2026-11-26T00:21:26.906Z"
content_hash: "3aaab99c89dd600fda5c744c3beca66765ca5828fb01c7350851c57a42705561"
source_paths:
  - "tools/unisoc-probe/Program.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
session_ids:
  - "mnemon-review-v1-e4442108-faf9-4863-a2a5-f918adb1f507"
memory_body_ids:
  []
---

# unisoc-probe 2 秒 U2S 窗口握手调查与修复

关联文档：`975fd93b-3ece-40f0-92e2-817e48175f5b`（展锐下载口被 MTK 监视器抢占 / `--arrival` 全量备份探针）。本文档是那条线程的后续：上次留下「用户重插设备后探针须在到达瞬间抓住设备」的待办，本次调查解释了为何抓不住并给出修复。

## 1. 触发与约束

用户明确：U2S 端口插入后**只出现约 2 秒**。因此改为「先启动程序进入监听、就绪后再通知接入设备」，探针新增 `watch` 模式野生等待设备节点，并要求在 2 秒窗口内完成握手。新增 `pac-check` 模式用于离线校验 PAC 与 FDL 加载地址。

## 2. 三处根因（按发现顺序）

### 2.1 残留注册表节点误触发
- 首个 watcher（`pwsh-374f57a236f94207`）一启动就命中 `COM16` 节点 `6&3878ef1f&0&2`，这是插入前就存在的**历史残留节点**（此前 `Present: False`），握手随即失败：`No Unisoc endpoint appeared in the snapshot after the arrival`。
- 注册表里三个展锐节点（`6&3878ef1f&0&2`/COM16、`7&36eeb143&0&4`/COM17、`9&20f94215&0&1`/COM18）**都没有 `Present` 值**，无法靠注册表判断在不在位。
- 修复：以 `SerialPort.GetPortNames()` 作为**在线闸门**——残留节点的 COM 口不在活动列表里；并对同一节点 30 秒内不重复触发。

### 2.2 到达路径把 COM 口名当 USB 路径解析（核心 bug）
- 第二个 watcher（`pwsh-1d634718b09a4f75`）在 COM16 真正上线时触发，但握手失败。
- 根因：`HandshakeUnisocArrivalPathAsync` 把 `"COM16"` 传给一个**要求 `USB\` 设备路径**的解析器，必然失败；随后 6 秒的快照刷新又错过了 2 秒窗口。用户反馈「握手速度太慢，设备端口已经消失」，印证该分析。

### 2.3 快速路径写超时过短
- 快速路径 `CommandTimeoutMs=500`，比此前实测失败的 1000ms 还小；raw 诊断用 2000ms 成功。提到 **2000ms**，保留短的应答预算。

## 3. 修复设计

- **公开直开 COM 口接缝**：`UnisocDeviceSession.OpenAsync` 及所有传输包装均为 `internal`，独立探针无法调用。因此在 `DeviceController` 增加一个公开的、opt-in 的 `HandshakeUnisocSerialPortAsync`（与既有 MTK 版平行，复用 `OpenMtkVcomPort` + `BuildUnisocSerialLeaseAsync`），按端口名直接打开并握手，跳过失效的路径解析。
- **探针改用新入口优先**：检测到在线 COM 口后不再调用慢速发现/快照遍历，毫秒级直开握手；轮询间隔降到 **50ms**。
- **`watch` / `pac-check` 模式**：watch 野生等待设备节点（在线闸门 + 30s 去重）；pac-check 离线校验 PAC。

## 4. 证据与验证

- PAC 离线校验通过：`D:\Firmware\iPlay40(T1020S)_Android10_20201127\线刷固件\T1020S-CN-20201127.pac`，CRC 通过（21050 ms）；FDL1 `id=FDL` size=60388 `@0x00005500`，FDL2 `id=FDL2` size=636036 `@0x9EFFFE00`；36 个镜像、42 个声明分区、ExtTable=none。
- 加平台守卫后（消除 `RunWatchAsync` 的 CA1416 警告），Comm 与探针两个项目构建均 **0 警告 0 错误**。
- 残留节点修复后 watcher 只在端口真上线时触发；直开 COM 口改造后 watcher 重启（`pwsh-13003014e55942f1`）进入等待状态。

## 5. 未验证边界

- **真机握手仍待验证**：最后一次 watcher 正在等待用户把设备接入下载模式；尚未在真实 2 秒窗口内验证直开 COM 口握手成功、FDL2 提升与全分区只读备份。
- 不主动反复重插折腾设备；按用户节奏接入后读取握手结果，成功再进入 FDL2 与备份（NV/fixnv 类默认跳过）。
- 擦除/写入不在自动范围内，仍需单独授权。

## 6. 主要文件

- `tools/unisoc-probe/Program.cs`（watch / pac-check 模式、在线闸门、直开 COM 入口调用、50ms 轮询、备份循环抽取为可复用方法）
- `UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs`（公开的 `HandshakeUnisocSerialPortAsync` 接缝；快速路径 `CommandTimeoutMs` 500→2000ms）
