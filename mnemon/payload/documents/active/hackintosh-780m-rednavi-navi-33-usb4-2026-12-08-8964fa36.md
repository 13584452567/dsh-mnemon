---
id: "8964fa36-daff-405e-b4d9-a16b06043bbf"
title: "Hackintosh 硬件可行性调查：780M / RedNavi (Navi 33) / USB4（2026-12-08）"
description: "一台 AMD Phoenix 笔记本（7840HS + 780M + 7600M XT）在 macOS 上的驱动可行性：RedNavi 对 Navi 33 仅只读、内屏必须走 nullarc、USB4/雷雳因 Apple 无 x86 离散驱动而基本不可行；含 PCI ID、证据与优先级。"
status: "active"
created_at: "2026-12-07T18:25:53.987Z"
updated_at: "2026-12-07T18:25:53.987Z"
content_hash: "f8b5f55bf2d6cf56053f891a5417ed7c8b32591456d4d69e78052ee55cf4de8e"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-9466a46d-0b8f-4f9a-8d1c-aaedfee45693"
memory_body_ids:
  []
---

# Hackintosh 硬件可行性调查：780M / RedNavi (Navi 33) / USB4（2026-12-08）

> 范围：为一台 AMD Phoenix 笔记本（Ryzen 7 7840HS + Radeon 780M 核显 + RX 7600M XT 独显）评估在 macOS 上可推进的驱动方向。
> 性质：**只做外部资料与本机拓扑核对，未改动任何代码或系统设置**。结论为决策依据，不是已验证的实现。
> 已检索过的相关文档：本调查与 `0b55ed72-d912-4a17-8c25-80df594117b1`（UotanStudio 的 macOS USB 接管路线）**不是同一问题**，后者讲产品侧 kext/DriverKit 准入门槛，本文件讲这台机器的硬件栈。

## 1. 本机关键硬件事实（Windows 侧枚举）

| 部件 | 标识 | 备注 |
| --- | --- | --- |
| CPU | Ryzen 7 7840HS（Zen 4, Phoenix） | — |
| 核显 | Radeon 780M，`PCI\VEN_1002&DEV_1900` | 内屏的父设备即此 ID |
| 独显 | RX 7600M XT，`1002:7480`（Navi 33） | `7480` 同时覆盖 RX 7600 / 7600 XT / 7600M XT / 7600S / 7700S / PRO W7600 |
| 内屏 | BOE 2560×1440 240Hz eDP（`DISPLAY\BOE0B7D`） | **接在 780M 上**，不走独显 |
| USB4 主控 | `1022:1668`（Linux 称 "Pink Sardine USB4/Thunderbolt NHI"） | 集成于 Phoenix，位于 `14EB` 根端口 0x43；Windows 用 `usb4hostrouter.inf` |
| 扩展坞 | `8086:1578`（Intel Goshen Ridge） | **不是主板设备**，是插着的 HP 雷雳3 Dock 内部控制器 |
| xHCI | AMD `15B9/15BA/15C0/15C1` + ASMedia `1B21:1142` | USB-C 在不走隧道时回落到这些控制器 |

## 2. RedNavi（Navi 32/33 的 macOS 原生驱动）

- 项目定位：macOS **完全没有 RDNA3 支持**（Metal 编译器无 GFX11 后端），因此没有可冒用的官方驱动；路线为 kext 内跑厂商开源内核驱动 → 用户态 Mesa RADV → 在 RADV 上把 Metal 翻译为 Vulkan（AIR→SPIR-V）。与 nullarc（780M）、NullMoth（NVIDIA）同路。
- Navi 33 已到 `docs/NAVI33_LADDER.md` 的第 1–5 级：PSP/SMU 固件加载、GC、SDMA、MES、图形/计算队列、RADV 的 Vulkan 计算与图形测试、Metal 14 项测试套件（连续 4 次启动通过）。
- **但仍是只读**：`asic_navi33.cpp` 中 `{0x7480, "AMD Radeon RX 7600", 8192, ...}` 这一行 `write_ok = 0`、`replay = nullptr`；表内板子标注为 "known from Linux captures only, nobody has run the kext on one"，所有写显存/点屏阶段 fail-closed 关闭。文档原文："these results do not establish native display support"，测试机显示器插在另一块 GPU 上。
- 测试机上 Navi 33 的显示块是 clock-gated 的，读一下寄存器即 `device lost from bus`。
- README 中"RX 7600 验证过桌面"指的是**台式机 RX 7600 接 DP 显示器**的离屏 CoreAnimation 测试，与笔记本 MUX/核显内屏架构不是一回事。

**推论**：内屏只能靠 780M → 走 nullarc；RedNavi 对这台机器当前唯一可用形态是"只读 probe kext + 把 IP discovery / PSP/SMU / VBIOS 报告提 issue"（README 明确欢迎 Linux 或 Hackintosh 机器的 read-only capture），属纯开源贡献。

## 3. USB4 驱动：可行性基本为 0

三层障碍，任何一层单独即足以否决：

1. **Apple 没有离散 USB4 驱动**。社区（tonymacx86 的 joevt，逆向过雷雳栈）结论：Maple Ridge（`8086:1137`）是离散 USB4，"Apple hasn't made a discrete USB4 driver yet"；Apple Silicon 的集成 USB4 控制器叫 `acio`，驱动 `AppleThunderboltNHIType5` **只有 arm64 切片**，x86_64 macOS 无 USB4 驱动代码。
2. **AMD NHI 不在任何 Apple 驱动的 `IOPCIMatch` 表里**。`AppleThunderboltNHI` 只匹配 Intel ID；即便是 Intel 的 Maple Ridge，社区也只能靠改固件 + 手工伪造雷雳总线树点亮，且限于 Intel 平台。
3. **同平台实证**：`github.com/kevin8717/TongFang-7840HS-Hackintosh`（同方 7840HS + 780M，macOS 26）直接写 "USB4 / Thunderbolt ❌：NHI `1022:1669`；`AppleThunderboltNHI` 无 x86 可执行文件且只匹配 Intel ID。USB-C 的 USB3 部分仍可用"，并把"需独立 AMD NHI 内核驱动，ACPI/SSDT 无法解决"列为已知边界、不做跟进；AMD OS X 论坛 ProArt X670E 的 USB4 讨论（2024-08）结论相同。

自研成本：需从零实现 PCIe 隧道、DisplayPort 隧道、USB3/USB2 隧道、连接管理器（路由器配置/带宽分配/XDomain 发现）、RTD3 与热插拔，量级约等于 Linux `drivers/thunderbolt/`（约 1.5 万行）；且 macOS 侧 IOKit 没有公开的雷雳内部 API，Apple 实现私有且仅 arm64。与 RedNavi"有 Linux 参考 + 可复用 RADV"的情形根本不同。

**不会变砖的部分**：USB4 不可用 ≠ USB-C 不可用。USB-C 在隧道不可用时回落到原生 xHCI，U 盘/键鼠/USB 网卡/USB 声卡照常；HP 雷雳3 Dock 会被当作普通 USB Hub，其 USB 口与 USB 网口可用，但 **Dock 上的 PCIe 设备与 DP 输出无效**，雷雳链式设备与雷雳显示器无解。

## 4. 结论与优先级

| 目标 | 依赖 | 可行性 |
| --- | --- | --- |
| 内屏点亮 + 加速 | nullarc（780M `1002:1900`） | ⚠️ 约 50–60%，赌 240Hz BOE eDP 适配 |
| 独显做计算/Vulkan | RedNavi Navi 33 分级测试 | ❌ 目前只读，写阶段全关 |
| 帮 RedNavi 扩支持 | 只读 probe kext | ✅ 可行，纯贡献 |
| USB4 / 雷雳 | 自研 AMD NHI | ❌ ≈0，不建议投入 |
| 省事方案 | 屏蔽独显、只用 780M | ✅ 推荐方向 |

建议优先级：内屏（nullarc）> 声卡 > 触控板 > Wi-Fi/蓝牙 > 独显（RedNavi 只读）> USB4（≈0）。

**待确认的下一步**：在 Windows 内确认内屏与 HDMI 口各自直连哪颗 GPU、是否存在 MUX 开关——这决定 7600M XT 未来是否能接管外屏。

## 5. 来源

- `docs/NAVI33_LADDER.md`、`asic_navi33.cpp`、README（RedNavi 仓库内文件）
- https://github.com/kevin8717/TongFang-7840HS-Hackintosh （同平台 USB4 实证）
- https://linux-hardware.org/?id=pci%3A1022-1668-1022-1668 （`1022:1668` 设备条目）
- https://reviews.freebsd.org/D49451 （USB4 Pink Sardine 控制器支持，佐证 NHI 语义）
- tonymacx86 "Z490 & Z590 - Will Z590 ever have macOS Support?" 第 71 页 joevt 关于离散 USB4 与 `AppleThunderboltNHIType5` 的说明
- AMD OS X 论坛 "No Thunderbolt 4/USB4 on ASUS ProArt X670E-CREATOR WIFI"（2024-08）
