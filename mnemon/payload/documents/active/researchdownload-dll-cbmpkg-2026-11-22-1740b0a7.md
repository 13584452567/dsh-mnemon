---
id: "1740b0a7-5dd0-413c-9559-220cf06bd73b"
title: "官方 ResearchDownload 工具链逐 DLL 排除结论与 CBMPkg 字节序语义（2026-11-22）"
description: "IDA 逐 DLL 排除官方 Spreadtrum 工具链中 BSL 帧编解码宿主的判据表（Config.dll/PortHound9d.dll/ResearchDownload.exe/DLFrame.dll 等）；CBMPkg this+65616 字节序开关与 this+65612 校验开关语义；大端字累加与 BSL 小端字累加的差异；后续抓包/可选开关建议。"
status: "active"
created_at: "2026-11-22T07:11:57.568Z"
updated_at: "2026-11-22T07:11:57.568Z"
content_hash: "415c0b2ff9c799d2602318a790b9c08627beff452733d9328cf361a9e40eeb05"
source_paths:
  - "reference/Spreadtrum Upgrade Tool/ResearchDownload"
session_ids:
  - "mnemon-review-v1-9eb9373a-9cf6-4eca-8a30-d56846f8c915"
memory_body_ids:
  []
---

# 官方 ResearchDownload 工具链逐 DLL 排除结论与 CBMPkg 字节序语义（2026-11-22）

## 范围与目的
在 [Unisoc BSL 帧编解码宿主定位：BMPlatform9.dll（IDA 反编译确认）](49e72eb1-1c77-4270-a44d-d425c943026e) 之后，继续按“方向 1”系统排查官方 Spreadtrum 升级工具目录 `reference/Spreadtrum Upgrade Tool/ResearchDownload` 下的全部候选 DLL，目标：确认是否存在可定位的 BSL 帧编解码单一宿主，并查清 `this + 65616` 字节序开关的语义。

方法学前提（沿用前份文档）：一律以 IDA 的 `find_bytes` + `decompile` 为唯一基准；自写 PE 解析得到的 RVA 不可信。IDA imagebase 均为 0x10000000。

## 逐文件排除判据（IDA 验证）

| 文件 | BSL 词汇（FDL/CheckBaud/erase/partition 等） | 0x7E 代码 | 0x7D 代码 | xor 0x20 | 判定依据 |
| --- | --- | --- | --- | --- | --- |
| BMPlatform9.dll | 0 | 7 | 0 | 4 | 通用包传输框架 `CBMPkg`（已完整逆向，非 BSL 帧协议） |
| DLFrame.dll | 0 | 26 | 1 | 413 | 高层 `IDownloadApi`；xor0x20 命中绝大多数为无关指令 |
| PortHound9d.dll | 0 | 7 | 3 | 8 | 串口端口侦测库；命中密集区经 IDA 验证为 MFC RTTI/字符串数据 |
| ResearchDownload.exe | 0 | 4 | 6 | 8 | 主程序；命中为 `"Baud rate"`、`"KernelImg2"` 等字符串常量巧合 |
| BMAFrame9.dll | 0 | 4 | 1 | 4 | BMA 框架（`CreateXmlConfigParse` 等） |
| SecBinPack9.dll | 0 | 5 | 0 | 2 | PAC 打包/加密层 |
| Config.dll | **2**（`FDL`、`CheckBaud`） | 0 | 1 | 19 | 仅配置/操作名映射；3 处 7E/7D 命中经 IDA 确认为 RTTI 数据区 |

### 决定性证据：PortHound9d.dll 导出枚举（13 项，序号导出）

`CreateDevHound`(1)、`DH_FreeMemory`(2)、`DH_GetPortName`(3)、`DH_Init`(4)、`DH_ScanPort`(5)、`DH_SetHoundInterval`(6)、`DH_SetPortStatusCB`(7)、`DH_SetReceiver`(8)、`DH_Start`(9)、`DH_Stop`(10)、`DH_Uninit`(11)、`ReleaseDevHound`(12)、`DllEntryPoint`。这是串口嗅探/收发层，不含帧结构。

### Config.dll 的 BSL 词汇表

字符串缓存中与 BSL 相关的仅有：`BMFTMiscSupportUnTransCode`、`SupportUnTransCode`、`BMTO_CheckBaudRom`、`BMTO_CBT_CheckBaud`、`BMTO_CBT_FDL`、`CheckBaudRom`、`CheckBaud`（位于 0x1008a580–0x1008b6b8）。属操作名映射，非帧编解码实现。

## this + 65616 的最终语义（CBMPkg，已完整逆向）

`sub_10004BF0`（`CBMPkg` 构造函数）：

```c
*((_DWORD *)this + 16404) = 1;   // this+65616：字节序开关，1 = 交换字节（小端写出）
*((_DWORD *)this + 16403) = 1;   // this+65612：校验算法开关（0=一补数，非0=CRC-16/XMODEM）
```

`sub_10004D20`（发送端）据此决定命令/长度/校验字段是否交换字节。

**但 CBMPkg 不是 BSL 协议**：其加性校验为**大端字累加**（指令序列 `movzx ecx,[edx]` → `shl ecx,8` → `add esi,eax` → `add esi,ecx`），与 BSL 实机验证过的**小端字累加**在所有长度上都不同。

## 综合判定

官方工具中**没有任何单个 DLL 同时具备 BSL 词汇与成规模帧编解码代码**。帧编解码应跨模块拆分：协议语义/操作名在 `Config.dll`，帧格式在 `Channel` 抽象的实现中，流程编排在主程序；官方可能用查表或位运算替代立即数比较，这是按常量特征扫描的固有盲区。

因此“完全对齐官方 CBMPkg”这一目标被证伪——对齐它会破坏 iPlay40/ums512 已验证可用的路径。

## 建议的后续路线

1. **运行态抓包**（推荐，一锤定音）：用官方 `CmdDloader.exe -pac <真实PAC>` 对真机或模拟器跑一次，捕获实际线上帧，确定命令/长度/校验的字节序与奇偶规则。不需要再逆向任何 DLL。
2. **可选字节序开关**：在现有实现上增加显式字节序选项（默认不变），把 CBMPkg 语义作为另一种 frame kind 独立支持，不触碰已验证路径。
3. 深挖 `ResearchDownload.exe`（放弃常量扫描，改用 vtable/回调枚举 + 数据流分析）：工作量最大且不保证成功。

## 复现路径

- IDA 载入各 DLL，等 `auto_analysis_ready: true` 后再查询（未完成前 `get_function` 对早期 RVA 返回 -1；分析期间 MCP 请求会超时，需后台轮询）。
- 特征扫描：`find_bytes` 搜 `3C 7E`/`3C 7D`/`B0 7E`/`B0 7D`（注意返回值是 list 包装，不是 dict）、`32 20`/`34 20`；再用 `get_function` 过滤掉 .rdata 与 RTTI 区。
- IDA 的 `py_eval` exec 环境不共享导入（`json` 未定义、`deps` 未定义）；改用 MCP 工具直调。JS 侧拼接含引号的 Python 字符串须避免直接字面量。

## 未验证边界

- 未做真机抓包与硬件验证；`Config.dll` 之外无文件命中 BSL 词汇这一点只由字符串缓存给出，未做全库 Unicode 字符串穷举。
- `this+65616` 的大小端开关在 CBMPkg 中的**设置条件**未追到（构造函数写死为 1），谁会改写该字段未定位。
- `Channel` 抽象的帧处理实现体仍未定位，可能位于未命名虚函数中。
