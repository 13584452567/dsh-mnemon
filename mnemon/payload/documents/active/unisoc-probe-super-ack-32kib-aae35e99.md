---
id: "aae35e99-0202-4492-bde9-55574f372b04"
title: "unisoc-probe super 慢速根因诊断：串口非瓶颈、ACK 往返延迟，提速日志 + 32KiB 分块 + 断点续传"
description: "承接 8fd10019：实测 super 仅 ~233KB/s，判定瓶颈是 4096 字节 READ_MIDST+ACK 往返而非 921600 波特率；新增 CHANGE_BAUD 日志、storageBlockSize=32768、临时文件断点续传；新探针 pwsh-b3bb4f2d 等待回读验证。"
status: "active"
created_at: "2026-11-26T05:59:50.609Z"
updated_at: "2026-11-26T05:59:50.609Z"
content_hash: "41f952603331e0bcc5e9b180cac28c444670446843f1b755a503cbcdf2cd9d6b"
source_paths:
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
  - "tools/unisoc-probe/Program.cs"
session_ids:
  - "mnemon-review-v1-0b0c153b-d19a-4ebe-ab21-fc117df4c80e"
memory_body_ids:
  []
---

# unisoc-probe `super` 备份慢速根因诊断与三项改动

关联文档（按时间）：`8fd10019-cf3a-4a23-95ff-2292853e5cb6`（两段式提速顺序修正 / `--exclude userdata` 定点补备，结尾留下「修正后 921600 下 super 实际回读与耗时尚未回读」）。本文承接该待办，记录本轮对「为什么 `super` 这么慢」的真机诊断与落地改动。

## 1. 背景 / 用户意图
- 用户问「现在是 921600 的速度吗」，并确认要执行两项改动：(1) 加波特率切换日志；(2) 加大读块。
- 现场：`super` 备份持续推进但极慢；`userdata` 按既有请求排除；已知 34/42 分区（479 MB）带 SHA-256 完成。

## 2. 实测数据与 ETA 修正
- 30 秒窗口内 `super.tmp` 从 70.3 MB 涨到 77.5 MB → **约 232.9 KB/s = 0.227 MB/s**，CPU delta 仅 2.78。
- 当时进度约 77.1 MB / 4100 MB ≈ 1.9%，剩余约 4023 MB。
- 测量脚本的 ETA 有 bug：`Max(1, speed)` 下限把 0.227 钳成 1，得出错误的 67.1 分钟；正确 ETA ≈ 295 分钟（约 4.9 小时）。

## 3. 根因结论：瓶颈不是串口速率，而是协议往返
- **找不到 921600 已生效的证据**：真机 probe 日志中无任何 `CHANGE_BAUD` / baud 相关行；COM16 为 USB VCOM（SPRD U2S Diag），WMI / 注册表查不到实时波特率（Windows 对 USB 串口的波特率多为配置值，实际走 USB bulk）。
- **代码层面自动提速应当触发**：`UnisocDeviceEngine.cs` 的 `UploadFdl1Async` 中，地址命中 iPlay40 的 FDL1 地址 `0x5500`（规则 `0x5500` / `0x65000800` / `0x65008000`）时，`TransferBaudRate=0` 会走默认 921600；且 CHANGE_BAUD 已在版本探测与 CONNECT ACK **之后**发出（沿用 8fd10019 的顺序修正）。但缺少成功日志，无法确认设备是否 ACK、主机端口是否真的切到 921600。
- **关键判断**：0.227 MB/s 远低于 921600 应有的水平；该速度更符合「每个 READ_MIDST 仅 4096 字节 + 逐块 ACK 往返」的协议开销限制，而非串口线速限制。参考工具的高速度来自更大的 `blk_size` / rawdata 路径。因此即使 921600 生效，真正的限速环节也是**分块 ACK 往返次数**。

## 4. 三项落地改动（均已构建通过）

### 4.1 CHANGE_BAUD 明确日志
- `UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs:327-339`：设备 ACK 时打印 `UNISOC CHANGE_BAUD: device ACKed {effective}, host port reconfigured.`；设备拒绝时打印实际应答码 `UNISOC CHANGE_BAUD: device replied 0x{reply.Type:X4} to {effective}; staying at current rate.`。下一轮握手即可从日志确定是否真切到 921600。
- 注意：初版编辑漏了 `using System.Buffers.Binary;`（`BinaryPrimitives.WriteUInt32BigEndian` 所需），补上后 Comm 项目重建 0 警告 0 错误。

### 4.2 读块 4096 → 32768（协议上限）
- 在 `DeviceController.Sessions.cs` 把 `storageBlockSize` 参数贯穿 `HandshakeUnisocSerialPortAsync` → `BuildUnisocSerialLeaseAsync`，默认 0 保持 4096（`UnisocConstants.DefaultStorageBlockSize`），避免改变生产行为。
- `tools/unisoc-probe/Program.cs:382-383` 与 `:803-804` 的握手调用传入 `storageBlockSize: 32768`。每个 READ_MIDST 承载 8 倍数据，ACK 往返降到 1/8。

### 4.3 断点续传（避免重启丢失 super 进度）
- `Program.cs:719-760`：备份循环改为枚举 `.{name}.*.tmp` 取最大文件续读；`alreadyRead` 作为源偏移（`at = offset + alreadyRead`），`FileMode.Append` 续写；对已有 temp 内容用 `Sha256.CreateAccumulator()` 先 seed 摘要再继续，保证最终哈希覆盖整分区。
- 已完成且大小等于声明值的 `.img` 直接 `SKIP ... resume-skipped`，不再占用脆弱的 FDL2 会话重读。

## 5. 构建 / 操作 / 边界
- 每次改 DLL 前必须先停掉持有 `unisoc-probe.dll` / `UotanStudio.Comm.dll` 的后台 watcher，否则 MSB3026/3027「文件被 .NET Host 锁定」失败。本轮停掉 PID 17752（作业 pwsh-5f5acff3）后重建成功。
- **重要数据修正**：早先用文件长度判断进度得到 77 MB，是被独占锁 / 缓冲影响的误读；停掉旧 watcher 后确认 `super` 临时文件实际已到 **679.8 MB**（`.super.2344f6554ce94ee09547a865768652c4.tmp`），该临时文件已保留，新探针从该偏移续读。
- 最终新探针以作业 `pwsh-b3bb4f2d076943e9` 启动，PAC 校验通过、`D:\uotan-backup` 可写、COM16 记为基线、edge-triggered 等待用户拔插（0→1 边沿）；携带波特率日志、32KiB 分块、断点续传、`--exclude userdata`。构建 0 警告 0 错误，Unisoc 协议测试 30/30 通过。
- **未验证边界**：新会话握手后是否打印 `CHANGE_BAUD ... ACKed 921600`、32KiB 分块下实测吞吐是否高于 233 KB/s、`super` 整盘回读与最终 SHA-256，本 checkpoint 内均尚未回读；需等待新探针握手成功后检查日志与吞吐。
- 擦除 / 写入仍不在自动范围（沿用此前约束）。

## 6. 主要文件
- `UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs`：`UploadFdl1Async` 的 CHANGE_BAUD ACK/拒绝日志（含 `using System.Buffers.Binary;`）。
- `UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs`：`storageBlockSize` 参数贯穿并写入 `UnisocSessionOptions`。
- `tools/unisoc-probe/Program.cs`：握手调用传 32768；partial-temp 续读（`alreadyRead`、摘要 seed、FileMode.Append）与已完成 `.img` 的 SKIP。
