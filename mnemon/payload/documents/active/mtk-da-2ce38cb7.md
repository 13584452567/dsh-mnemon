---
id: "2ce38cb7-4ad3-45d3-b116-fe75d8440dee"
title: "MTK DA 选择判据与在线自动拉取方案（设计提案）"
description: "MTK DA 只能按硬件身份四元组 + 版本策略唯一匹配的判据清单、子码通配与 fail-closed 边界、仓库现有能力盘点与缺口，以及\"包内提取优先于联网下载\"的四阶段在线拉取编排、安全护栏与待决策开放点。"
status: "active"
created_at: "2026-11-21T21:56:38.472Z"
updated_at: "2026-11-21T21:56:38.472Z"
content_hash: "94b71409a368d84c2e219734a1b3a7395983f657af340e0e0c4bcd2e2331bcde"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/MediaTek/MtkDaFile.cs"
  - "UotanStudio.Comm/Protocols/Mtk/Profile/MtkLoaderProfile.cs"
  - "UotanStudio.Comm/Protocols/Mtk/Profile/MtkProfileSelection.cs"
  - "UotanStudio.Comm/Protocols/Mtk/MtkBootstrapOptions.cs"
  - "UotanStudio/Services/Flash/MtkScatterPackage.cs"
session_ids:
  - "mnemon-review-v1-5eaa15c9-f199-400e-996e-745129329026"
memory_body_ids:
  []
---

# MTK DA 选择规则与在线自动拉取方案（设计提案）

> 状态：**设计提案，未实现**。仓库中没有新增任何 DA 下载代码；本文只记录选择判据、边界与落地分期。
> 关联文档：`4bbd31b9-44d4-4d46-ac09-7c9bd226ad64`（MTK 遗留 MBR 与 DA 子码通配对齐，含真机错误演进链）。

## 1. 核心结论

- DA **不能**按机型名、芯片名或文件名选择，只能按设备回报的硬件身份 + 版本策略选择。
- 仓库已具备该语义：`MtkLoaderProfile.SelectEntry` + `MtkBootstrapOptions.From`（后者只接受 `SingleMatch`）。应复用，不另建选择器。

匹配键只有四个字段，来自握手阶段查询（`0xFD`/`0xFC`，或 XFlash 的 `GET-CHIP-ID`）：`HardwareCode`、`HardwareSubCode`、`HardwareVersion`、`SoftwareVersion`。

## 2. 已验证的选择注意事项

1. **子码 `0x0000` 是通配符，非零必须严格相等**。厂商容器常按芯片家族只放一条并留空子码，而设备报出具体子码；把 0 当通配是唯一正确解读，放宽非零子码则错误。
2. **必须唯一匹配**。`Ambiguous`/`NoMatch`/`NeedsExplicitSelection` 一律不得上传，只能要求用户显式选条目；猜错等于砖机。
3. **`hw_code == 0` 的占位条目必须跳过**，不能当匹配。
4. **容器代系 ≠ 协议方言**：同一 v5 容器内可能同时有 XFlash 与 Legacy 条目，必须按条目判而不能按文件判。
5. **签名存在 ≠ 认证通过**：DAA/SBC 要求带签名的 DA1，设备仍可能拒绝；拒绝即停，不降级、不换密钥重试。
6. **两套版本策略**：`Exact`（HW/SW 全等）与 `Minimum`（条目 ≤ 设备）。Minimum 取最高且不超过设备的条目，最终仍必须唯一。

## 3. 现状能力盘点

已具备：DA 容器解析（`MtkDaFile`/`MtkDaContainerReader`）、身份匹配（`MtkLoaderProfile`）、启动装配（`MtkBootstrapOptions.From`）、auth/证书注入、HTTP 下载（`UotanStudio.Net`）、哈希清单（`UotanStudio.Assets`）。

**唯一缺口是「DA 从哪来」**：目前完全依赖用户手动指定本地文件；`IMtkBootResourceProvider` 只覆盖 E0/E2 这类启动资源，DA 本体仍走外部注入。

## 4. 建议的编排顺序

```text
握手查身份 → ① 本地候选（用户文件 / 固件包内提取 / 缓存）
            → ② 逐个 SelectEntry
            → ③ 全部落空才在线拉取（清单 → 流式下载 → SHA-256 校验 → 原子落盘）
            → ④ MtkBootstrapOptions.From 装配（失败即中止，不发任何 DA 字节）
```

**关键判断：第二优先级应当是「从固件包内提取 DA」而不是联网下载。** 多数「没有 DA」的用户所持的固件包/官方线刷包内已自带 `DA_PL.bin`/`MTK_AllInOne_DA.bin`，同包 DA 与本机匹配度最高，且零网络依赖、零信任风险。

分期：P1 包内发现 + 校验 → P2 按哈希缓存 + 回退 → P3 `UotanStudio.Net` 在线客户端 → P4 可选社区源（默认关闭）。

## 5. 必须写进实现的安全护栏

- HTTPS-only + SSRF 护栏（参考 `UotanStudio.Net` 的 `AgcClient` 先例）。
- 强制 SHA-256 校验，哈希来自清单而非响应头。
- 响应体大小上限、`AppPaths.Root` 下原子发布。
- 不内置任何 exploit/补丁，与仓库既有约束一致。
- **层次归属**：下载归 `UotanStudio.Net`，编排归宿主；`UotanStudio.Comm` 只接收已落盘的本地路径，不引用 `Net`。

## 6. 待用户决策的开放点

1. 主要场景是「有固件包但不会用其中的 DA」还是「必须联网获取」——决定 P1 与 P3 的先后。
2. 仓库能否内置/镜像 DA 二进制。DA 属厂商资产，公开分发有授权与合规问题；若不可行，方案改为「只内置哈希清单 + 来源指引」。
3. 信任策略：社区来源（如 mtkclient 的 loader 集合）是否允许「默认关闭、手动开启」。
4. 缓存位置与保留版本数。

## 7. 来源证据

- 完整提案：`reference/local/mtk/MTK-DA-SELECTION-AND-ONLINE-PROVISIONING.md`（含架构代码块、来源可行性评估、P1–P4 分期）。
- 流程归纳：`reference/local/mtk/MTK-BOOT-FLASH-READBACK.md`。
- 参考实现：`reference/GeekFlashCore`、`reference/mtkclient-main`、`reference/SP_Flash_Tool_v5.2228`/`v6.2228`。
