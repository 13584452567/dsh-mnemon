---
id: "c2c81523-5420-494a-8b9c-d0e04ad2e4d8"
title: "MTK 握手最后一层根因：preloader 是 CDC-ACM 复合设备，命令接口需接受 Class 0x0A"
description: "真机日志证据（接口 #00 0A/00/00 bulk 0x01/0x81、#01 02/02/01 中断 0x83）证明设备为 CDC-ACM 复合形态且无 0xFF 厂商类，导致 MtkCommandInterfacePolicy.Select 返回 NoCommandInterface、MtkModeClassifier 判 Unknown；记录策略与分类器接受 0x0A 的修复、失败日志提级为 Warn、新增 MtkCommandInterfaceShapeTests 回归、产物时间戳对齐教训与真机未验证边界。"
status: "active"
created_at: "2026-11-20T00:15:28.867Z"
updated_at: "2026-11-20T00:15:28.867Z"
content_hash: "9a709aa554dc812be875e93eab2ee1da2556d593e5b36a1d78388fcdcd701a5f"
source_paths:
  - "UotanStudio.Comm/Devices/Protocols/Mtk/Discovery/MtkCommandInterfacePolicy.cs"
  - "UotanStudio.Comm/Devices/Services/DeviceController.Sessions.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
  - "UotanStudio.Tests/Protocols/MtkCommandInterfaceShapeTests.cs"
session_ids:
  - "mnemon-review-v1-bed57502-499d-4752-88d2-c2b53f78047b"
memory_body_ids:
  []
---

# MTK preloader 是 CDC-ACM 复合设备：命令接口策略必须接受 Class 0x0A

关联文档：`c3a791bf-76d2-4488-ae3e-654a09039298`（Dbcc_name 最短到达信号路径）、`3c39f000-ba06-4e14-bbca-573edcec1836`（COM 口轮询与 Ports 类卡点）。本文补上第三段：到达信号已送达、USB 会话已打开之后，**握手仍然失败的最后一层原因**。

## 1. 证据（真机日志，2026-11-20 08:05 / 08:10 两次插入）

```text
MTK arrival path observed: '\\?\USB#VID_0E8D&PID_2000#40000030#{a5dcbf10-...}'
MTK serial fallback: device node 'USB\VID_0E8D&PID_2000\40000030' is bound to WinUSB
        and exposes no serial port.
opened ...: bound alt setting 00 (0A/00/00), pipes in 0x81/out 0x01;
        the device exposes 2 interface(s):
          #00  0A/00/00  eps [0x01/02/512B, 0x81/02/512B]
          #01  02/02/01  eps [0x83/03/64B]
```

解读：

- 设备是 **CDC-ACM 复合设备**，不是厂商类 bulk 设备。
- 命令管道在接口 `#00`，类 `0x0A`（CDC Data），bulk 对 `0x01`(OUT) / `0x81`(IN)。
- 通知端点 `0x83`(中断 IN) 在接口 `#01`，类 `0x02`/`02`/`01`（CDC ACM + Abstract Control Model）。
- **整台设备没有任何 `0xFF` 厂商类接口**。
- 端点方向：`0x01` 无 bit7 = OUT，`0x81` 有 bit7 = IN。WinUSB 会话实际申请的正是这一对，方向正确。

## 2. 根因（两处硬编码 0xFF）

| 位置 | 旧行为 | 后果 |
| --- | --- | --- |
| `MtkCommandInterfacePolicy.Select` | 无显式过滤时只接受 `class == 0xFF` 且 bulk IN/OUT 成对 | 返回 `NoCommandInterface` |
| `MtkModeClassifier.Classify` | 只认 `0xFF` 才算 preloader | CDC 形态判为 `Unknown` |
| `MtkDeviceSessionFactory` | `LoggingOnly` 抛 `NotSupportedException`；接口选择非 `Selected`/`NoMetadata` 抛异常 | 握手在工厂层被拒，且当时只有 Debug 级日志，看不出卡点 |

即：到达信号、USB 打开、端点绑定全部正常，握手指令在"选接口"这一步被策略层否决。

## 3. 修复

1. `MtkCommandInterfacePolicy.Select`：无显式类/子类过滤时，`0xFF`（厂商）与 CDC Data `0x0A` 两种命令形态都接受；显式过滤仍然优先，不改变调用方声明的语义。
2. `MtkModeClassifier.Classify`：同步接受 `0x0A`，CDC 形态的 preloader 不再被判 `Unknown`。
3. `HandshakeMtkArrivalPathAsync` 的失败分支由 Debug 提升为 **Warn**：`MTK arrival handshake on '<path>' failed: <异常类型>: <原因>`，保证失败路径在默认日志级别下可诊断。
4. 新增回归测试 `UotanStudio.Tests/Protocols/MtkCommandInterfaceShapeTests.cs`：锁定 CDC 形态可被选中、可被分类，且不破坏原有 `0xFF` 形态（3/3 通过）。

## 4. 关键排障教训：产物时间戳要先对齐

08:11 那次测试"看不到任何握手结果"，最初被误判为新根因，实际是**跑了旧二进制**：

| 产物 | 时间 |
| --- | --- |
| CDC 修复源码 `MtkCommandInterfacePolicy.cs` | 08:06:30 |
| 当时运行的 `UotanStudio.Desktop.exe` | 08:10:25 |
| 含修复的 `UotanStudio.Comm.dll` | 08:12:47 |

Desktop.exe 比修复后的 Comm.dll 早 2 分钟，加载的仍是旧 DLL。排查顺序应为：先比对 `exe` 与依赖 `dll` 的 `LastWriteTime`，确认被测二进制包含修复，再分析新日志。另：多个后台构建/发布作业并行会让 SourceLink 写 `obj/**/UotanStudio.sourcelink.json` 冲突（`being used by another process`），需先停掉冲突作业再构建。

## 5. 验证状态（如实）

| 项 | 结果 |
| --- | --- |
| 定向构建（Comm / Desktop Debug） | 通过，0 警告 0 错误 |
| MTK 定向测试 | CDC 形态 3/3、协议契约 6/6、握手 10/10、到达判定 4/4 全通过 |
| 全量 `UotanStudio.slnx` Debug 构建 + 测试 | 通过（697 项，696 成功、1 跳过） |
| 产物时间一致性 | `Desktop.exe` 08:13:53 / `Comm.dll` 08:12:47，已对齐 |
| **真机 CDC 形态握手成功** | **未验证**：截至本轮结束用户尚未用新产物复测 |

预期复测日志：`MTK arrival path observed` → `Automatic MTK handshake completed on arrival path`；失败时应有 Warn 级 `MTK arrival handshake ... failed: ...` 指明残余原因。

## 6. 边界 / 后续

- 不要把"接受 CDC Data"扩成"接受任意类"：`0xFF` 与 `0x0A` 是已记载的两种命令形态，`LoggingOnly`（仅 bulk-IN）仍必须拒绝。
- 若后续出现 `0x0A` 但 bulk 对缺失或端点不匹配的形态，应落到 `Ambiguous`/`BoundEndpointMismatch`，而不是退回按枚举顺序绑定。
- 顺序提醒：调用链上任何一环（到达信号 → 串口回退 → USB 打开 → 模式分类 → 接口选择 → 会话工厂）都可能否决握手，失败时必须由 Warn 日志指明是哪一环。
