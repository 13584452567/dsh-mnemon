---
id: "ee72bd06-3ddf-4a83-8d55-f26d7de14a84"
title: "UotanStudio.Comm 分层重构落地与真实 aarch64 Linux 验证记录"
description: "Comm 四期分层重构的交付内容（Knowledge 叶子层、A1–A4 倒挂消除、DeviceController 分部类集中、KnowledgeLayerGuardTests）、aarch64 cix-linux 真机验证数据（Comm 构建 0/0、Architecture 52/52、Protocols 956/956、Devices 893/896 及 3 项 Windows-only 失败定性），以及远端验证踩坑与未验证边界。"
status: "active"
created_at: "2026-12-08T20:01:35.781Z"
updated_at: "2026-12-08T20:01:35.781Z"
content_hash: "0df35fe11dfba3a5388f5e973e8f7b28a6337633670a290d88b385c275931e2f"
source_paths:
  - "UotanStudio.Comm/README.md"
  - "UotanStudio.Comm/Protocols/BootPort/BootPortTable.cs"
  - "UotanStudio.Comm/Contracts/UsbEndpointDetails.cs"
  - "UotanStudio.Comm/Routing/DebugBridgeRoute.cs"
  - "UotanStudio.Comm/Transports/Tcp/HdcForwardTunnel.cs"
  - "UotanStudio.Tests/Devices/WinUsbTakeoverEndpointTests.cs"
  - "UotanStudio.Tests/Devices/WinUsbDriverReleaseTests.cs"
  - "UotanStudio.slnx"
session_ids:
  - "mnemon-review-v1-9426f364-2cfb-414d-9830-a968abfc4d5b"
memory_body_ids:
  []
---

# UotanStudio.Comm 分层重构落地与真实 aarch64 Linux 验证记录

本文记录 [UotanStudio.Comm 结构错位全仓普查与四期实施路径](documents/active/uotanstudio-comm-3fc7f623.md)（id `3fc7f623-af39-466d-83e2-8af3e0d46f19`）之后的**实施结果**与**真机验证数据**。前一篇是只读普查与路径设计，本文是可交付状态与实测证据；实施细节以本文为准，问题定义与普查数据仍看前一篇。

## 一、交付结果

### 期 1：新建 `Knowledge/` 第三叶子层

把"纯知识表"从协议实现目录里提出，形成与 `Contracts`、`Routing` 并列的第三个零上行依赖叶子层，承载：

- `BootPortTable`（原 `Protocols/BootPort/BootPortTable.cs`，34 组 VID/PID，无 I/O）
- `RockchipBootromRule`（从 `RkdlConstants` 抽出的判定规则）
- `NvidiaRcmRule`（从 `TegraConstants` 抽出）
- `UsbProtocolClassifier`
- `DriverBindingObservation`

理由：普查里 `BootPortTable` 是唯一同时满足"纯知识 + 反向依赖协议实现"的样本；抽出后该表不再依赖 `RkdlConstants`/`TegraConstants`，两个协议目录也不必相互引用。

### 期 2：消除四条分层倒挂（对应前文 A1–A4）

| 编号 | 原倒挂边 | 处理 |
|---|---|---|
| A1 | `Contracts` → `Transports/Usb`（`UsbEndpointDetails`、`UsbInfoCopy` 经 `UsbApiKind`） | `UsbApiKind` 上提，Contracts 恢复零依赖 |
| A2 | `Routing` → `Devices/Services`（`Routing/DebugBridgeRoute.cs:5`） | 依赖改由 Knowledge 叶子承载，Routing 恢复零依赖 |
| A3 | `Transports/Usb` → `Devices`（8 处：`UsbTopologyNodes`、3 个 `*UsbFinder`、3 个 `*DriverBindingProbe`） | `IDownloadDriverArbiter` 与绑定观测类型下沉到叶子层，传输层不再导入发现/仲裁层 |
| A4 | `Transports/Tcp` → `Protocols/Hdc`（`Transports/Tcp/HdcForwardTunnel.cs:3`） | 隧道所需契约下沉，承载层不再依赖协议层 |

### 期 3：目录与命名空间对齐

- `DeviceController` 的 **12 个分部类**集中到 `Services/DeviceController/`
- `Mtk.Security` 的 **6 个文件**归位到所在上下文

### 期 4：文档与门禁

- `UotanStudio.Comm/README.md` 的 Layers 表补齐 **12 个协议目录**，新增 `Knowledge` 行，明确三个叶子层
- 新增 `KnowledgeLayerGuardTests`（架构门禁，位于 `UotanStudio.Tests` 的 Architecture 套件）

## 二、门禁可信度：做过反向验证

不只跑绿：往 `Knowledge` 层注入一条违规上行 `using` 后，门禁能**精确定位到文件与行**并报错；移除后恢复通过。逐文件脚本核验三个叶子层当前的 `using` 集合，实测**零上行依赖**。

## 三、真实 aarch64 Linux 验证（关键数据）

验证机：**cix-linux**（aarch64 / Armbian trixie，12 核，**.NET SDK 11.0.100** 装在 `/opt/dotnet`）。
工作区为远端独立副本 `~/verify-comm`，同步改动源码后**现场 restore + build + test**，不是在 Windows 上推断。

| 项目 | 结果 |
|---|---|
| `UotanStudio.Comm` 构建 | **0 Warning(s) / 0 Error(s)** |
| Architecture | **52 / 52 通过** |
| Protocols | **956 / 956 通过** |
| Devices | 893 / 896（3 项失败，见下） |
| 全量测试样本 | 896 项 / 20.2s（Devices 套件） |

### 3 项失败的定性：Windows 专属，与重构无关

| 失败测试 | 位置 | 原因 |
|---|---|---|
| `WinUsbTakeoverEndpointTests.ParseInterfaceGuids_BracedMultiSz_ReturnsDistinctGuids` | `UotanStudio.Tests/Devices/WinUsbTakeoverEndpointTests.cs:62`，断言在 `:85` | 测试自身调用 `AssertSkippedOutsideWindows()`，在 Linux 上**主动抛出**"仅限 Windows" |
| `WinUsbTakeoverEndpointTests.ParseInterfaceGuids_SingleStringAndMissingValue_AreHandled` | 同上 | 同上 |
| `WinUsbDriverReleaseTests.IsOwnStagedInfName_InvalidFileNameCharacter_ReturnsFalse` | `UotanStudio.Tests/Devices/WinUsbDriverReleaseTests.cs:106` | 依赖 Windows 文件名非法字符集；Linux 下语义不同（`Assert.False()` 失败） |

结论：这是仓库 `AGENTS.md` 那句"Windows-only 构建与测试不证明 Linux 行为"的实例边界——Linux 上这 3 项应视为**预期差异**，而不是回退信号。

### riscv64-linux

连通性已确认，但**机器上没有 .NET SDK**，无法编译或测试，本轮不构成验证证据。

## 四、远端验证时踩到的坑（复用时先看这里）

1. **传输不完整会在 restore 阶段静默失败**。漏传 `Version.props` 与 `embedded-assets` 缓存时，`dotnet build` 报 `NETSDK1004: Assets file ... project.assets.json not found`——看似"没还原"，实为还原从未真正跑完。先补传再到 `obj/project.assets.json` 确认存在再构建。
2. **`SolutionMembershipGuardTests.EveryRepositoryProject_IsDeclaredInTheSolution` 会因远端缺项目而失败**。为压传输体积跳过 `UotanStudio.Benchmarks` 时该测试报错（`.slnx` 含 23 个项目）。`Benchmarks` 下有 133 个文件，其中大量是 `artifacts/` 历史报告；只需上 **38 个源文件 + csproj** 即可满足成员检查，不必搬报告。
3. **用 `setsid` 后台跑构建会被会话回收打断**：日志停在还原阶段、进程数为 0、DLL 不出现。改为前台执行并放宽等待时间后正常。
4. **SSH 工具自身超时不等于远端失败**。多次出现 `Remote command timed out`，但远端 MSBuild/VBCSCompiler 仍在跑；靠 `ps`、`%CPU`、以及 `bin/Debug/net11.0/*.dll` 是否出现来判断真实进度，再用日志尾部收口。
5. **测试日志里的 `[Error] [COMM] adb-link` 大段十六进制**是 `ScriptedCommTransport` 的**预期**错误路径输出，不是套件失败；只看 `Test run summary`。

## 五、自我纠错记录（保留给后续同类批量改动）

- 一次**过宽的批量正则**替换误删了无关 `using`，用 `git checkout` 回退该文件后改为**逐点精确修改**。教训：依赖方向的批量改写不能用全域正则扫 `using` 行，必须先按文件清单精确到行。
- 传输侧两次"看起来构建坏了"都源自**缺失文件**，而不是代码；先核查文件齐全性再怀疑改动。

## 六、未验证边界（不得写成已通过）

- **macOS 实机**：按用户指示暂缓，仅有 Windows/Linux 编译保证。
- **riscv64**：无 SDK，未编译。
- **NativeAOT 发布**（`dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained`）：本轮**未执行**，因为全链构建被在途的 `Compress`（XZ/Lzma 重构）改动阻塞。
- 唯一失败的功能测试 `PayloadReadPerformanceTests...Xz` 归因于 `Compress`/`FileSystem` 的**并行在途改动**，不是本次分层重构造成；本轮也没有触碰那些文件。

## 七、待决

改动尚未提交（无 commit，符合"未经明确要求不提交"的仓库纪律）；下一步是用户审阅 diff 或授权提交。
