---
id: "f7ba115c-5954-4efc-9129-28fe5db4fa1f"
title: "unisoc-probe 真机 FDL2 验证：输出目录 bug、跨进程 attach 失败与单进程 watch --backup 最终流程"
description: "承接 fa3e0269 的真机后续：握手/FDL1/FDL2 实机成功；watch --backup 漏建输出目录已修下沉到 BackupWithLeaseAsync；跨进程 attach 实测超时故备份须单进程同会话完成；末次 pwsh-601d2c39 仍等待重插、备份结果待回读。"
status: "active"
created_at: "2026-11-26T00:58:49.949Z"
updated_at: "2026-11-26T00:58:49.949Z"
content_hash: "b048d52d9cedb5a5a07f68d73eead33ce3f29091f9ac07d49025d7bd403cc6ac"
source_paths:
  - "tools/unisoc-probe/Program.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocSession.cs"
  - "UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
session_ids:
  - "mnemon-review-v1-0eecf7d5-89ea-407d-a561-7bd93c94f40f"
memory_body_ids:
  []
---

# unisoc-probe 单进程 watch --backup 真机验证：目录 bug、跨进程 attach 失败与最终流程

关联文档：`fa3e0269-b8f9-43de-be46-4e4e3ce13544`（2 秒 U2S 窗口握手 / 直开 COM 口生产接缝，结尾留下「真机握手仍待验证」）。本文档是该线程的真机验证后续：握手实际上已成功推进到 FDL2，并暴露了备份阶段与跨进程续用的两个新结论。

## 1. 真机验证结论（承接上次待办）

- 在 2 秒 U2S 窗口内，直开 COM16 的握手成功：**FDL1/FDL2 上传全部成功**，设备 Stage 到达 FDL2。上次文档的「真机握手待验证」边界至此闭环。
- 失败点不在握手或 FDL 加载，而在**备份写 manifest 时**：watch 路径漏建输出目录，抛 `DirectoryNotFoundException`，导致已到达的 FDL2 会话被浪费。

## 2. 两个新根因与修复

### 2.1 watch --backup 漏建输出目录
- `RunBackupAsync`（普通 backup 入口）有 `Directory.CreateDirectory(outDir)`，但 watch 到达路径 `HandleArrivalAsync` 直接调用 `BackupWithLeaseAsync` 前未创建目录。
- 修复：把 `Directory.CreateDirectory(outDir)` 下沉到共享的 `BackupWithLeaseAsync` 开头，使 **backup 与 watch --backup 两条入口都先建目录再打开 manifest**。
  - `tools/unisoc-probe/Program.cs`（`BackupWithLeaseAsync`）
- 顺带修正取消语义：此前一个 10 秒 `CancellationTokenSource` 会在 FDL 上传/备份仍在进行时误切断；改为握手只用调用方 token，FDL 上传与完整备份（分钟级）持有同一长生命周期 token（普通 backup 入口最长 60 分钟）。

### 2.2 跨进程「挂载现有 FDL2」(attach) 失败——必须单进程完成
- 为避免反复插拔，曾实现 attach 路径：在 `UnisocSessionOptions` 增加 `CheckBaudAlreadySent`/选项，`
  UnisocDeviceEngine` 增加 attach 分支（不发 CHECK_BAUD，仅发一次 DISABLE_TRANSCODE 后直用存储面），`DeviceController` 增加 attach 入口，探针增加 `attach` 命令。
- 真机结果：`attach` 挂载**超时**（`UnisocProtocolException: link timed out waiting for a reply`）。结论：**进程退出、COM 口关闭与租约释放后，设备并未稳定停在可直接续用的 FDL2**（可能回落 BootROM 或进入静默）。注意这与参考要点所称「FDL2 跨进程存活」不符；以真机为准。
- 因此备份必须在**同一进程、同一会话**内完成：`watch --backup` 在检测到新 0→1 边沿后，握手 → FDL1/FDL2 → 备份全程持有同一 `DeviceLease`，不再跨进程重连。attach 代码虽已构建通过，但对真机不可靠，不应作为恢复手段依赖。

## 3. 最终验证状态与运行方式

- 两个项目（Comm 与 unisoc-probe）构建均 **0 警告 0 错误**。
- 最终方案：`watch --backup --pac <pac> --out <dir>`，仅在新 USB\VID_1782&PID_4D00 COM 口 0→1 边沿触发；每个分区写临时文件、校验 SHA-256 后原子发布，记录在 `<out>/backup-manifest.tsv`；NV/fixnv 类默认跳过以避免挂死。
- 末次探针以作业 `pwsh-601d2c39512c49b5` 启动并处于 `status: running`、等待用户拔掉后重插进入下载模式；**该最终单进程备份结果在本 checkpoint 内尚未回读**，属于待回读边界。
- 擦除/写入仍不在自动范围，需单独授权。

## 4. 主要文件

- `tools/unisoc-probe/Program.cs`：`BackupWithLeaseAsync` 下沉目录创建；`attach` 命令与开关；`HandleArrivalAsync` 取消语义（握手用调用方 token、备份长生命周期）。
- `UotanStudio.Comm/Protocols/Unisoc/UnisocSession.cs`：`UnisocSessionOptions` 增加 `CheckBaudAlreadySent` 与 attach 选项。
- `UotanStudio.Comm/Protocols/Unisoc/UnisocDeviceEngine.cs`：attach 分支（跳过 CHECK_BAUD，单次 DISABLE_TRANSCODE）。
- `UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs`：attach 专用 `BuildUnisocSerialLeaseAsync` 参数与 controller 入口。
