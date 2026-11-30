---
id: "2360a528-6550-4d66-85e1-d053068e1241"
title: "EDL 三提交拆分：过期 HELLO 回放、USB STALL 误映射为超时、诊断日志未订阅（2026-11-11）"
description: "按关注点拆成 1e727263/7d3ffb76/4546649d 三个提交：探测层缓冲 HELLO 无时效导致目标已放弃仍回放、usbfs STALL→零长读→Timeout 的误映射链、Sahara 渲染 32 步协议但宿主从未订阅 LogMessage；含逐提交构建暴露的 CS0219/CS0169 真实警告、523 项回归与无真机未验证边界。"
status: "active"
created_at: "2026-11-10T17:09:19.735Z"
updated_at: "2026-11-10T17:09:19.735Z"
content_hash: "f712688cc7c2eae3f73ad1a1cb81267b03ecdd099e127eb3b624111f035e670c"
source_paths:
  - "UotanStudio.Comm/Protocols/Edl/EdlProbeTransport.cs"
  - "UotanStudio.Comm/Protocols/Edl/SaharaProtocol.Packets.cs"
  - "UotanStudio.Comm/Protocols/Edl/SaharaProtocol.Handshake.cs"
  - "UotanStudio.Comm/Protocols/Edl/EdlSession.cs"
  - "UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUsbDevice.cs"
  - "UotanStudio.Tests/Protocols/SaharaStaleEvidenceTests.cs"
session_ids:
  - "mnemon-run-v1-4852cb4e-01aa-40bb-9109-88876bc35240"
memory_body_ids:
  []
---

# EDL 追问 HELLO 回放、USB STALL 误映射与诊断日志未订阅（三提交拆分，2026-11-11）

日期：2026-11-11。范围：`UotanStudio.Comm` 的 EDL/Sahara 探测路径与宿主日志接入。状态：已提交，未推送（`master...origin/master [ahead 3]`），工作区干净。

## 一、三个独立关注点与对应提交

工作区原有 7 个文件改动，实际横跨三个互不依赖的关注点，按关注点拆成三个提交，每个中间态都单独构建验证过。

### A. 过期 HELLO 证据被回放 —— `1e727263`（`fix(comm): stop replaying a probe HELLO the target already gave up on`）

- 症状：用户在文件选择上耗时约 45 秒后，握手仍回放探测层缓冲的 HELLO 并补发 `HELLO_RESP`，而目标早已放弃该交互位置。
- 根因：探测层缓冲的 HELLO 没有任何时效限制。
- 修复：超过 3 秒的缓冲证据丢弃并清空唤醒标记，迫使重新唤醒目标。
- 关键设计约束：时效检查同时放在 `TryReadSaharaHello` **和**握手真正读取的 `Read`/`ReadAsync` 接缝上——只守前者会被回放路径绕过。这是本提交最容易被后续改动破坏的点。
- 文件：`UotanStudio.Comm/Protocols/Edl/EdlProbeTransport.cs`、`UotanStudio.Tests/Protocols/SaharaStaleEvidenceTests.cs`（新增）。

### B. USB STALL 被折叠成空读再折叠成超时 —— `7d3ffb76`（`fix(comm): report a USB stall as a stall instead of an empty read`）

- 症状：日志里 28 ms 就报「Read operation timed out」，与真实超时不可区分。
- 根因链：usbfs 把 STALL 折叠为零长度完成 → `MapOutcome` 再把它折叠成 `Timeout` → `ReadExactAsync` 一见 `n == 0` 立即抛超时。
- 修复：保留 STALL 状态；异步批量路径经统一的 `SubmitChunkAsync` 按共享重试策略重试；零长度读改为消耗读取预算而非立即失败。
- 文件：`UotanStudio.Comm/Protocols/Edl/SaharaProtocol.Packets.cs`、`UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUsbDevice.cs`、测试文件。

### C. Sahara 渲染了协议步骤，但宿主从未订阅 —— `4546649d`（`feat(comm): route every EDL protocol step into the host log`）

- 根因：Sahara 侧渲染了 32 个协议步骤，宿主却从未订阅 `LogMessage`，全部被丢弃；因此此前所有 EDL 失败都只能靠抓 USB 字节流归因。
- 修复：新增 `EdlSession.ProtocolLogMessage`，接入 Sahara/Firehose/Streaming 三层，在 `RunEdlAsync`（所有 EDL 操作的唯一入口）以 `Edl` 分类写入宿主日志。
- 同时补齐的取证点：首包命令与长度、HELLO 版本与模式、首包实际读取耗时、`HELLO_RESP` 双向记录、缓冲回放的年龄、零长度读次数、STALL 及其重试数。
- 文件：`EdlSession.cs`、`SaharaProtocol.Handshake.cs`、`SaharaProtocol.Packets.cs`、`EdlProbeTransport.cs`、`UotanStudio/Services/Devices/DeviceMonitorService.Transactions.cs`、测试文件。

## 二、拆分过程中暴露的两个真实缺陷

逐中间态构建（而非仅验证完整态）才暴露出来，都不是拆分产生的假象：

1. `zeroLengthReads` 计数器只服务于诊断日志；放在提交 B 会让 `SaharaProtocol.Packets.cs` 触发 `CS0219`（赋值未使用）。已下移到提交 C。
2. 测试替身 `ZeroLengthThenHelloTransport` 的 `_helloDelivered` 字段在重写注入逻辑后已无引用，触发 `CS0169`。已删除。

结论：任何「按关注点拆分」的提交序列，若只在最终态跑一次全量构建，会带着警告入库；必须逐提交构建。

## 三、验证

| 项 | 结果 |
| --- | --- |
| 三个提交各自 checkout 后独立构建 | 均 0 警告 / 0 错误 |
| 全量 `UotanStudio.slnx` | 0 警告 / 0 错误 |
| `Tests.Protocols` | 523 总计 / 522 通过 / 1 跳过（`UOTAN_SAHARA_MANIFEST_SAMPLE` 未设）/ 0 失败 |
| `dotnet format` whitespace | 干净 |
| 提交格式 | 英文 Conventional Commit 标题 + 英文概述，三个提交各含 `Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 Co-authored-by |

## 四、未验证边界

- **无真机**：机上无 9008 设备在位，全部结论来自日志字节解码 + 脚本化 `ICommTransport` 回放，没有端到端硬件验证。
- A 的 3 秒阈值是经验值，未经真机调参。
- B 只证明了「不再误报超时」，STALL 重试的真实行为正确性待真机确认。
- NativeAOT `dotnet publish` 未执行。
- 建议真机复测时直接用新日志判定：应能看到 `Edl` 分类下的 HELLO 版本、首包耗时、缓冲年龄，以及失败究竟是迟到应答、真实超时还是 STALL，无需再抓 USB 字节流。

## 五、相关文档

- `4805b050-cc45-4c94-8339-923d5f71bcc7`：Sahara 握手恢复总预算被单次读切片截断的修复与日志自锁循环诊断（2026-11-10），是本轮的前置上下文。
