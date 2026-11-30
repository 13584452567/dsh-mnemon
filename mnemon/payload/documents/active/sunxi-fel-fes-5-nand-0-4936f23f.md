---
id: "4936f23f-22de-4005-88b3-781359392dd7"
title: "全志（Sunxi）卡镜像接入烧录链路与 FEL→FES 真机实跑：5 个缺陷与 NAND 容量为 0 的证据链"
description: "Sunxi 卡镜像接入烧录页/设备层后在 D1 板上的端到端实跑记录：修掉的 5 个阻断级缺陷（uboot 魔数、FES 租约释放、旧 FEL 身份、硬编码存储字、只认 IMAGEWTY）、storage=0/sectors=0 导致 0xFF 拒绝写入的判断依据、worktree 隔离验证法，以及未验证边界。"
status: "active"
created_at: "2026-11-17T20:53:52.404Z"
updated_at: "2026-11-17T20:53:52.404Z"
content_hash: "cf0aba4ba0de15a95dd9a80f2f155696ba8bcd9d4cd45d5d28f4a40ac371fea0"
source_paths:
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFesHandoff.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFlashPlan.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFlasher.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Sunxi.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs"
  - "UotanStudio.Tests/Devices/SunxiCardImageLiveTests.cs"
  - "UotanStudio.Tests/Flash/FlashSunxiCardImageTests.cs"
  - "UotanStudio.Tests/TestInfrastructure/SunxiCardImageBuilder.cs"
session_ids:
  - "mnemon-run-v1-876c75cf-26c9-4c15-8bb1-a83bd2409c3b"
memory_body_ids:
  []
---

# 全志（Sunxi）卡镜像接入烧录链路与 FEL→FES 真机实跑（UotanStudio）

承接 [全志卡镜像识别与只读解包](ebb62658-5d3c-45f7-a9d7-2944d8e52a67)：那份文档只做到镜像到 `.fex` 的字节比对，明确标注「未在真机验证」。本文记录把卡镜像接到烧录页与设备层后，在 D1 板上的真实端到端实跑、由此暴露并修掉的 5 个缺陷，以及"没写进去"的确切原因。

## 1. 结论先行

真机链路 **FEL 握手 → DRAM（fes1）→ FES 服务切换（service）→ FES 握手（status）→ 生成烧录计划 → 进入写入阶段** 全部走通，最后被介质拒绝写入。诊断证据：

```
start:        mode=Fes  id=0x00161000  storage=0  sectors=0
after-switch: mode=Fes  storage=0  sectors=0  capacity=0
before-flash: step=env-redund sector=43384 bytes=131072 tag=Flash
→ 设备应答 0xFF
```

FES 服务认得 NAND（`storage=0` 即 NAND 类型），但上报 `sectors=0 / capacity=0`，即这块介质上不存在可寻址空间。向零容量介质写入返回 `0xFF` 是**正确拒绝**，不是代码错误。用的是厂商原版 `u-boot.fex` + `sunxi.fex` + `config.fex` + `board.fex`，与本次改动的代码路径无关。

判别要点：失败点是 `DownloadChunkAsync`（写入的第一个数据块），不是 `QueryStorageAsync`。说明服务能应答、能协商，只是拒绝写；不要把 `0xFF` 一律当成握手/协议错误去查。

## 2. 本次修掉的 5 个真实缺陷

| # | 缺陷 | 影响 |
| --- | --- | --- |
| 1 | `ReadUboot` 只认 `u-boot\0\0` | 真实镜像魔数是 `uboot\0\0`，**任何真机 FES 切换都会失败** |
| 2 | `ReopenSunxiFesAsync` 在 `finally` 里释放了要返回的租约 | FES 会话返回时已被释放，后续动作拿不到有效会话 |
| 3 | `RunSunxiBootServiceAsync` 返回旧的 FEL 身份 | 切换成功后页面仍显示 `Fel`，状态与真实模式不符 |
| 4 | `SetFlashAsync` 硬编码存储字 0 | 与 `QueryStorageAsync` 的契约矛盾，介质类型可能不匹配 |
| 5 | 烧录页只认 `IMAGEWTY` 裸魔数 | 卡镜像退化成单文件行，分区表读不出来 |

第 1、2 项是阻断级的：不修就永远切换不了 FES。第 1 项尤其说明"魔数按文档写"必须用真实厂商镜像核对，不能凭规格拼接。

## 3. 改动落点

主工作区 5 个 Sunxi 文件 + 3 个新增测试文件：

- `UotanStudio.Comm/Protocols/Sunxi/SunxiFesHandoff.cs`、`SunxiFlashPlan.cs`、`SunxiFlasher.cs`
- `UotanStudio/Services/Devices/DeviceMonitorService.Sunxi.cs`
- `UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs`
- 新增：`UotanStudio.Tests/Devices/SunxiCardImageLiveTests.cs`（真机端到端，环境门控）、`UotanStudio.Tests/Flash/FlashSunxiCardImageTests.cs`、`UotanStudio.Tests/TestInfrastructure/SunxiCardImageBuilder.cs`

## 4. 并行改动下的隔离验证法（可复用）

主工作区里同时有人在改 `Tegra`（`DeviceProtocolKind.Tegra` 枚举、`Tegra/` 目录 24 个编译错误）、`FlashControlGate`、`DeviceMonitorService.cs`。在同一个工作区构建验证会被这些半成品挡住，因此改用 `git worktree` 隔离验证，完事后删除 worktree 与分支：

1. 建 worktree 于同 commit（`E:/UotanStudio-sunxi`，分支 `sunxi-card-flash-verify`），把本次改动带过去；
2. 构建 → 跑协议/设备/固件定向测试 → 真机实跑；
3. `git worktree remove` + `git branch -D`，主工作区改动逐条确认仍在。

踩到的坑：HEAD 的 `FlashView.axaml.cs` 引用了 `OnSunxiRefreshClick`，而 HEAD 的 `FlashViewModel.Sunxi.cs` 里没有该方法——主工作区那份视图改动是**未提交的并行改动且自身缺处理器**。worktree 里视图与 VM 在 HEAD 状态下不自洽。处理方式是给 worktree 补一个语义等价的处理器（照 `OnUnisocRefreshClick`：清 `_sunxiStatusCache` 后调 `RefreshSunxiDeviceStatus()`），让 worktree 自洽，**不带视图文件过去、也不把补丁留在主工作区**。教训：worktree 里的构建失败要先判断题文件是否属于本次范围，别顺手改宿主 UI。

## 5. 验证状态（实测）

- `UotanStudio.Comm` Sunxi 协议测试 **33/33 通过**
- 设备测试 **551/551**
- 烧录页 / 架构 / 固件测试此前均通过
- worktree 隔离构建：**0 警告 0 错误**
- 真机：FEL 身份 `D1/D1S/F133/R528/T113`、`id=0x00185900`；三阶段 `fes1`/`service`/`status` 全过；FES 独立会话应答 `0x1611`

## 6. 未验证边界与被卡住的原因

- **未能实际写入 NAND**：设备上报容量 0。三个可能原因——该 GD5F2GQ5UEYIGR 未被这份 u-boot 的 NAND 表识别 / 硬件焊接或供电异常 / 该固件本是 SD 卡启动版、其 FES 服务对板载 NAND 支持不完整。**三个都无法从 USB 侧区分**，需要拆机或厂商资料。
- 未验证 SD 卡路径（走不同控制器初始化），未验证换用别的 u-boot 构建。
- 主工作区的 `Tegra` 半成品导致全量 slnx 构建与 NativeAOT 发布无法作为本轮门禁，本轮只做到项目级与 worktree 级构建 + 定向测试。

## 7. 复跑提示

设备会**停在 FES 模式**里（运行上一次上传的服务），此时再跑端到端会看到 `mode=Fes`、`storage=0`、`sectors=0` 而误判。复跑前必须断电重插让板子回到 FEL，日志首行应为 `start: mode=Fel`。
