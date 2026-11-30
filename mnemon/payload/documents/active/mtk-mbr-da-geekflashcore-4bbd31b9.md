---
id: "4bbd31b9-44d4-4d46-ac09-7c9bd226ad64"
title: "MTK 遗留 MBR 读取与 DA 子码通配对齐（GeekFlashCore 判据 + 真机阻塞边界）"
description: "为 MTK 增加遗留 MBR/EBR 解析（MtkMbrSnapshot、MtkSession.LegacyMbr 的 fail-closed 扩展链遍历），并把 DA 身份匹配的子码 0x0000 通配语义在 SelectEntry 与 ValidateIdentity 两处对齐 GeekFlashCore 判据；含真机错误演进链、COM7 被 poll.cs 占用的排查过程与真机读表未完成的边界。"
status: "active"
created_at: "2026-11-19T04:12:45.931Z"
updated_at: "2026-11-19T04:12:45.931Z"
content_hash: "93f1912dcb9433607af4f8a57e1dd42247a3491c5b09cddac2c5dc37f1a3ef15"
source_paths:
  - "UotanStudio.Comm/Protocols/Mtk/MtkMbrSnapshot.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkSession.LegacyMbr.cs"
  - "UotanStudio.Comm/Protocols/Mtk/Profile/MtkLoaderProfile.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkBootstrap.cs"
  - "reference/GeekFlashCore/src/GeekFlashCore.Protocol.Mtk/Loaders/MtkDaParser.cs"
  - "reference/GeekFlashCore/src/GeekFlashCore.Protocol.Mtk/MtkProtocol.cs"
session_ids:
  - "mnemon-review-v1-2aacdeda-6a98-4013-9d23-0d345a69e813"
memory_body_ids:
  []
---

# MTK 遗留 MBR 读取 + DA 子码通配对齐（2026-11-19 真机阶段交接）

关联文档：`2b62d358-9ad2-4295-887d-23cb88308311`（重复握手闭环，提供 `hw=0x6582 sub=0x8A00 hwver=0xCA01 swver=0x0001` 的设备身份基线）、`be6c228e-bc59-4cd0-85c3-4ee7d641942f`（串口回退与 COM 句柄）。本文记录「读取分区表并回读分区」在真机上推进到的位置：代码能力已就绪并通过编译与身份匹配两关，真机读表未完成。

## 1. 问题起点：全部 DA 判定 NoMatch

扫描 6 个候选 DA 文件后，只有 2 个含 `hw=0x6582`，且都声明 `sub=0x0000`，而设备上报 `sub=0x8A00`：

| DA 文件 | entries | hw=0x6582 条目 | 判定 |
| --- | --- | --- | --- |
| `MTK_AllInOne_DA.bin` | 35 | 0 | NoMatch |
| `DA_PL.bin` | 35 | 0 | NoMatch |
| `DA_SWSEC.bin` | 7 | 0 | NoMatch |
| `MTK_DA_V5.bin` | 50 | idx=9 sub=0x0000 hwver=0xCA00 | NoMatch（子码严格相等） |
| `MTK_DA_V6.bin` | 9 | 0 | NoMatch |
| `MTK_AllInOne_DA_mt6590.bin` | 27 | idx=6 sub=0x0000 hwver=0xCA00 | NoMatch |

用户在两个选项（修改实现 / 换 DA）中选择了「修改实现：sub=0x0000 视为通配」，并在后续消息补充验收口径：「确认逻辑与 geekflashtool 一致即可」。

## 2. 参考实现的判据（逐行核对，非推测）

GeekFlashCore 两处独立身份判定都把子码 0 当通配：

```csharp
// GeekFlashCore\src\GeekFlashCore.Protocol.Mtk\Loaders\MtkDaParser.cs:81-82
var matches = Parse(source, kind).Where(e => e.HardwareCode == MtkChipCatalog.GetDaHardwareCode(target, alias) &&
    (e.HardwareSubCode == 0 || e.HardwareSubCode == target.HardwareSubCode) &&
    e.HardwareVersion <= target.HardwareVersion && e.SoftwareVersion <= target.SoftwareVersion && ...);

// GeekFlashCore\src\GeekFlashCore.Protocol.Mtk\MtkProtocol.cs:374-375
if (entry.HardwareCode != MtkChipCatalog.GetDaHardwareCode(target, _options.DaHardwareCode) ||
    entry.HardwareSubCode != 0 && entry.HardwareSubCode != target.HardwareSubCode || ...)
```

其余判据同样是「版本下界比较」（`entry.HardwareVersion <= target.HardwareVersion`）而不是相等，且 `MtkDaParser.Select` 在并列最优（同 hw/sw 多解）时抛 `ambiguous DA`——即 fail-closed 与唯一性要求是参考实现自带的，不是本项目额外加严。

mtkclient 侧 `daconfig.py:196` 的 `if da.hw_sub_code == da.hw_sub_code` 是自我比较（恒真，等于不校验子码），不能作为判据参考，只能作为「子码不应参与硬匹配」的旁证。

## 3. 实现改动：两处独立校验点

只改子码谓词，其余 fail-closed 语义不变（仅 `0x0000` 通配，非零仍严格相等，且仍要求唯一匹配）：

1. `UotanStudio.Comm/Protocols/Mtk/Profile/MtkLoaderProfile.cs` 的 `SelectEntry`（约 L151 `var subCodeMatches = entry.HardwareSubCode == 0 || entry.HardwareSubCode == device.HardwareSubCode;`；L170 的诊断原因串同步区分「子码通配」与「子码不符」）。
2. `UotanStudio.Comm/Protocols/Mtk/MtkBootstrap.cs` 的 `ValidateIdentity`（L261-269）。

第 2 处是关键发现：只改 `SelectEntry` 后真机仍然失败在第 268 行 `throw new InvalidOperationException("The selected loader entry does not match the queried hardware identity and revision policy.")`——`ConnectSerialAsync` 路径上还有一处**独立的**身份校验，会绕过选择阶段的谓词。这类「同一判据在两处实现」是这个仓库里必须警惕的重复点：修改 DA 身份匹配时两处都要过一遍。

改后：`UotanStudio.Firmware` + `UotanStudio.Comm` 构建 0 警告 0 错误。

## 4. 真机错误演进链（定位证据）

```text
BOOTSTRAP_FAIL InvalidOperationException: ... does not match the queried hardware identity ...
  ← 改 SelectEntry 后仍复现：ValidateIdentity 未改
→ 两处都改后：身份校验通过，进入 DA 上传
→ BOOTSTRAP_FAIL TimeoutException: Serial read timed out after 5000ms.
```

身份从 NoMatch 变为后续阶段超时，是子码对齐**生效**的直接证据（与关联文档里「错误文案停在哪一级即定位到哪一处语义」的诊断方法同构）。

## 5. 新增 MBR/EBR 读取能力

此前只有 GPT 解析，本次补上遗留 MBR：

- `UotanStudio.Comm/Protocols/Mtk/MtkMbrSnapshot.cs`：4 个主分区条目、扩展链逻辑分区、`0x55AA` 签名校验、`0x05`/`0x0F` 扩展类型判别。
- `UotanStudio.Comm/Protocols/Mtk/MtkSession.LegacyMbr.cs`：`ReadLegacyMbrAsync`，逐扇区读取、扩展链有界遍历；对跳数上限、已访问集合、区间越界全部 fail-closed，不修复、不猜测损坏的分区表。

## 6. 未完成与阻塞（如实边界）

真机分区表读取**没有**完成，不得记为通过。失败链：

1. ✅ 身份校验失败 → 子码通配修复
2. ⚠️ DA 上传后 `Serial read timed out after 5000ms`
3. ❌ 此后 COM7 完全打不开

占用排查过程（对后续调试有价值）：

- `Failed to open serial port COM7` → `请求的资源在使用中`（`ERROR_ACCESS_DENIED`），说明有进程持有句柄。
- 先怀疑 `VBCSCompiler`/`MSBuild` 构建服务器（16 个 `dotnet.exe` 节点），全部 `dotnet build-server shutdown` 后仍然占用 → 排除。
- 真正占用者是 **PID 3132**，命令行 `dotnet.exe C:\Users\...\Temp\uotan-mtk-poll\poll.cs`——早前启动的一次性 MTK 端口轮询程序，每 600 ms 尝试开 COM7 并发握手字节，持续约 40 分钟。杀掉后设备节点仍是 `Status=OK / CM_PROB_NONE / wdm_usb`，但串口错误从「资源在使用中」变为 `连到系统上的设备没有发挥作用`（`ERROR_GEN_FAILURE`），即 preloader 固件侧已进入异常状态。
- `Disable-PnpDevice`/`Enable-PnpDevice` 重枚举被拒（当前非管理员），软件方式无法恢复。

**结论与下一步**：需要物理断 USB 重新进入 preloader（拔线 → 断电 → 按住音量键再插入），端口重新枚举后重跑「上传 DA → 初始化存储 → 读 MBR → 回读分区」。

## 7. 遗留教训

- 一次性真机轮询/探测脚本必须绑定明确生命周期并在退出时释放串口；长期持锁会污染后续所有测试，甚至把 preloader 推到需要物理断电才能恢复的状态。
- MTK 真机调试前先确认没有残留 dotnet 探测进程持有 COM 句柄。
