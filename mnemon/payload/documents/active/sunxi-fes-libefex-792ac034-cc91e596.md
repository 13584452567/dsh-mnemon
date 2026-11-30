---
id: "cc91e596-9f24-4061-9689-f48505420690"
title: "Sunxi FES 线协议校正与官方 libefex 交叉验证（提交 792ac034）"
description: "厂商头文件逐字校正的 FES 命令字与帧语义、erase 标志、卡镜像一等接入、官方 libefex/OpenixCLI 参照结论（storage=0 非接入层缺陷）、提交 792ac034 事实与未验证边界。"
status: "active"
created_at: "2026-11-17T21:42:17.090Z"
updated_at: "2026-11-17T21:42:17.090Z"
content_hash: "2b30622fc94c379d96875f4352fabdc3c9ec133ebe8aaa943bf3596ff493f899"
source_paths:
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiEfexProtocol.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFesHandoff.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFesSession.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFlashPlan.cs"
  - "UotanStudio.Comm/Protocols/Sunxi/SunxiFlasher.cs"
  - "UotanStudio.Firmware/VendorFirmware/Allwinner/CardImage/SunxiCardImageFormat.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Sunxi.cs"
  - "UotanStudio/ViewModels/Flash/FlashViewModel.Sunxi.cs"
  - "UotanStudio.Tests/Protocols/SunxiEfexProtocolTests.cs"
  - "UotanStudio.Tests/Protocols/SunxiFlashTests.cs"
session_ids:
  - "mnemon-run-v1-6b95167f-a11b-4506-a3bc-20253b91fc1a"
memory_body_ids:
  []
---

# Sunxi FES 线协议校正、卡镜像烧录接入与官方 libefex 交叉验证

补充 `4936f23f-22de-4005-88b3-781359392dd7`（卡镜像接入与 NAND 容量为 0 的证据链）。本文只记录该文档未覆盖的部分：厂商协议头文件逐字校正后的命令字与帧语义、官方 libefex 参照工具的交叉验证结论、以及提交 792ac034 的事实与边界。

工作区：`E:\UotanStudio`；设备：D1-H 板 + GD5F2GQ5 SPI-NAND，`REV_FFFF`（`USB\VID_1F3A&PID_EFE8`，实例路径 `10000030`）。

## 1. 官方参照工具的交叉验证（关键证据）

排查顺序与结论：

- **OpenixCLI 不是烧录工具**。`D:\Source Code\Openix`（net10.0，构建 0 错误）的参数只有 `-u` 解包、`-d` 转换、`-c` 生成 cfg、`-p` 打包、`-s` 算大小；全量搜索无任何 USB/FEL/FES/Device 代码。不能拿它当烧录参照。
- **真正的官方实现是 `OpenixSuit/src-tauri/libs/libefex/`**（C 语言），且在 `EVBHelper/libefex/build/` 有已编译二进制：`efex-cli.exe`（FEL 内存读写/执行）、`fes_flash.exe`（FES 烧录）、`fes_test.exe`（FES 协议自测）、`scan_device.exe`（设备扫描）。
- **三个官方工具对同一台板子全部报 `ERROR: USB transfer failed`**，同一时刻我方探针能正常通信并读到 `mode=Fes chip=Allwinner FES Devices id=0x00161000 storage=0 sectors=0`。

判别要点：官方工具能打开设备（设备描述符可读）但 USB 传输失败，说明它连上的是残留的、状态异常的 FES 端点，而不是设备没人应答。结论是 **`storage=0`（介质未被识别）不是接入层缺陷**——两份独立实现面对同一设备同一固件都读不到容量。剩余故障点落在 U-Boot 的 SPI-NAND 识别：`sys_config` 声明 `storage_type=5`，实际上报 0；控制器关/开两种状态容量探测都为 0 扇区。

开源实现与厂商头文件的两处印证：

- `fes_flash.c` 里 `struct uboot_base_head_t` 的 `magic[8]` 注释写成 `"u-boot"`，但实测字节是 `uboot\0\0`。**官方注释本身是错的**，按实测修正的 `ReadUboot` 魔数才是对的。
- `work_mode`/`storage_type` 位于 `dram_para[32]` 之后的偏移 176/180，与代码里的 `WorkModeOffset = 48 + 176` 完全一致。

## 2. 厂商头文件逐字校正出的线协议缺陷

| 现象 | 真相 |
| --- | --- |
| `QueryStorageList` 用 `0x0232` | `0x0232` 是芯片 id 字，不是存储列表命令 |
| `FlashSwitch` 用 `0x0233` | 厂商头文件不定义此命令，是臆造；已连同 `FlashSwitchAsync` API 与其测试一并删除，而不是留一个必然失败的接口 |
| `PartitionErase` 映射到 `0x1` | 应为 `0x11` |
| `KeepData` 跳过擦除 | 必须发 `0x2` 标志 |
| 普通分区模式不发擦除标志 | 也必须发；NAND 介质拒绝写未被擦除的页 |
| 只有分区最后一块带完成标记 | 每个 64 KiB 帧都要带 transfer finish tag，厂商流程里一帧本身就是一次完整 download，只标记尾块会让服务等前面的帧 |

写入被拒绝的具体落点是 `DownloadChunkAsync`（第一个数据块），不是 `QueryStorageAsync`；因此 NAND 写返回 `0xFF` 属正确拒绝，不要当成握手错误去查协议。

## 3. 卡镜像作为一等 FES 目标

- `SunxiFlashPlan.Load` 按字节自行判别形态：厂商 `IMAGEWTY` 包仍产出 MBR/分区/boot 变体步骤；SD 卡镜像按 GPT 条目逐条生成扇区寻址的 Flash 步骤。
- 卡镜像自带启动链、两份 GPT 与 boot 包，因此不以下载 MBR/boot0/boot1 标签，`SunxiFlasher` 也跳过只对厂商包有意义的 boot 变体要求。
- 烧录页改为向格式注册表求证，而不是探测前 8 字节是否 `IMAGEWTY`；卡镜像因此每个分区产出一个可勾选网格行，而不是单行文件名。
- 容量探测按厂商顺序**先关闭 flash 控制器**（打开的 NAND 报零），并新增 `ProbeSunxiCapacityAsync` 用于在同一块板上对比两种控制器状态。

## 4. 提交事实

`792ac034` — `feat(sunxi): flash Allwinner card images over FES and align the wire protocol`，15 文件 +754/−257，`Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 Co-authored-by，提交后 `ahead 1` **未推送**。

- 15 个全志文件经 `tegra/sunxi` 关键词计数确认零 Tegra 掺杂后才暂存；并行会话的 Tegra 与文件关联改动原样留在工作区。
- 空的 `undefined/` 目录是脚本误创建产物，未纳入提交。

## 5. 未验证边界与遗留

- **烧录未验证通过**：FEL→FES 切换约 7 秒、五个服务组件上传、切换后 FES 身份握手应答，这些已通过；但没有任何分区写入被端到端证明。
- 下一步的判别实验：用原厂 PhoenixCard / 量产工具在同一块板试一次。若原厂工具也读不到容量，则是这套测试固件 u-boot 对 GD5F2GQ5 支持不全；若正常，则问题在固件选择而非硬件。
- `E:\UotanStudio-sunxi-verify` 残目录有宿主进程占用，已从 git worktree 注册表 `prune`，主工作区不受影响，待进程退出后手动删除。
- 主工作区仍被并行会话半成品阻塞（`FlashControlGate.Tegra` 缺失），本轮无全量 slnx 构建与 NativeAOT 发布门禁。
- 复跑前必须断电重插回到 FEL，日志首行应为 `start: mode=Fel`；停在 FES 里直接复跑会看到 `mode=Fes storage=0` 而误判。
