---
id: "51c8fb32-81b2-4e64-9900-18fdf123ebef"
title: "UotanStudio 光驱烧录支持实现交接（DD 三平台扫描/写入）"
description: "为磁盘镜像烧录加入光驱设备支持的实现交接：DD 模型/扫描器/写入器/编排与提权线路协议变更、宿主与双语本地化接线、实测验证数字，以及远程接口探测失败、真机烧录未验证与工作区并行改动边界。"
status: "active"
created_at: "2026-11-18T21:54:10.646Z"
updated_at: "2026-11-18T21:54:10.646Z"
content_hash: "395e73c0d7372cbc2e4e887a386b57b5d8884a0b588bd99077ceb899170cd391"
source_paths:
  - "UotanStudio.DD/AGENTS.md"
  - "UotanStudio.DD/Drives/DriveCompatibility.cs"
  - "UotanStudio.DD/Drives/DriveCompatibilityEvaluator.cs"
  - "UotanStudio.DD/Drives/FlashDrive.cs"
  - "UotanStudio.DD/Drives/IDriveScanner.cs"
  - "UotanStudio.DD/Drives/FlashMediaKind.cs"
  - "UotanStudio.DD/Drives/Windows/WindowsOpticalDriveScanner.cs"
  - "UotanStudio.DD/Drives/MacOS/MacOpticalDriveScanner.cs"
  - "UotanStudio.DD/Drives/Linux/LinuxOpticalDriveScanner.cs"
  - "UotanStudio.DD/Writing/DiskScanFormat.cs"
  - "UotanStudio.DD/Writing/OpticalDiscWriterBase.cs"
  - "UotanStudio.DD/Writing/Windows/WindowsOpticalDiscWriter.cs"
  - "UotanStudio.DD/Writing/MacOS/MacOpticalDiscWriter.cs"
  - "UotanStudio.DD/Writing/Linux/LinuxOpticalDiscWriter.cs"
  - "UotanStudio.DD/OpticalDiscBurner.cs"
  - "UotanStudio/Services/Flash/DiskFlashService.cs"
  - "UotanStudio/ViewModels/Shell/DiskFlashViewModel.cs"
  - "UotanStudio/ViewModels/Shell/DiskFlashDriveItem.cs"
  - "UotanStudio/Locale/Common.resx"
  - "UotanStudio/Locale/Common.zh-CN.resx"
  - "UotanStudio/Locale/LocaleKeySets.cs"
  - "UotanStudio.Tests/DD/OpticalCommandTests.cs"
  - "UotanStudio.Tests/DD/OpticalDiscTests.cs"
session_ids:
  - "mnemon-review-v1-292fc4bf-f605-41bc-89f9-9e9d0d660f90"
memory_body_ids:
  []
---

# UotanStudio 光驱烧录支持实现交接

> 范围：在现有磁盘镜像烧录功能中加入光驱（CD/DVD/BD）设备支持，覆盖 Windows / macOS / Linux 三平台，并接入宿主烧录界面。这是一份实现交接，记录架构决策、文件清单、实测验证与未验证边界；并非用户偏好。
> 关联文档：`8f0f9aa4-fdbe-4528-80db-f059c76e3fed`（CI 门禁稳定性、`LocaleDictionaryTests` 键序失败判定方法与 AOT 裁剪警告基线）——涉及本地化键同步与最终验证门禁的环境背景见该文。

## 1. 架构与关键决策

- **模型**（`UotanStudio.DD`）：`FlashDrive` 增加 `MediaKind` / `DiscFormat` / `IsDiscWritable`；新增枚举 `FlashMediaKind`、`OpticalDiscFormat`。
- **扫描**：三个平台原生扫描器并入 `DriveScanner.CreateDefault()`：
  - Windows：IMAPI2 COM 自动化对象（接口形态经本地 Windows SDK 头文件核对，见第 5 节工具问题）；
  - macOS：`drutil list/status`；
  - Linux：`/sys/class/block/sr*` + `/proc/sys/dev/cdrom/info`。
- **写入**：新增 `IDiscWriter` / `OpticalDiscSession` 契约与 `PlatformDiscWriterFactory`；各平台写入器分别调用 IMAPI2 `MsftDiscFormat2RawCD.WriteMedia`、`drutil burn`、`xorriso`。共用基类 `OpticalDiscWriterBase`，命令构造经 `OpticalCommand` / `OpticalBurnArguments`。
- **编排**：`OpticalDiscBurner` 校验后刻录；兼容性规则（`DriveCompatibilityEvaluator`）区分光驱与磁盘——无介质、非 raw ISO 一律拒绝。
- **提权扫描线路协议**：`DiskScanFormat` 增加光驱字段，保持对旧扫描记录的向后兼容。
- **宿主接线**：`DiskFlashService.BurnDiscAsync`、`DiskFlashViewModel` 分支、`DiskFlashDriveItem` 光驱类型标签；中英双语各 7 个新键。

## 2. 文件清单

修改（12 个，均在仓库内）：`UotanStudio.DD/AGENTS.md`、`UotanStudio.DD/Drives/{DriveCompatibility,DriveCompatibilityEvaluator,FlashDrive,IDriveScanner}.cs`、`UotanStudio.DD/Writing/DiskScanFormat.cs`、`UotanStudio/Locale/{Common.resx,Common.zh-CN.resx,LocaleKeySets.cs}`、`UotanStudio/Services/Flash/DiskFlashService.cs`、`UotanStudio/ViewModels/Shell/{DiskFlashDriveItem,DiskFlashViewModel}.cs`。diffstat 合计约 277 增 / 26 删（含他人并行改动）。

新增（15 个）：`FlashMediaKind.cs`、三平台 `*OpticalDriveScanner.cs`、macOS `MacOpticalDevice.cs`、Windows `WindowsOpticalCommand.cs`、`OpticalDiscBurner.cs`、三平台 `*OpticalDiscWriter.cs`、`OpticalBurnArguments.cs`、`OpticalCommand.cs`、`OpticalDiscWriterBase.cs`，以及测试 `UotanStudio.Tests/DD/{OpticalCommandTests,OpticalDiscTests}.cs`。

## 3. 实测验证（数字均来自本次会话）

- 全量源码定向编译到临时目录（规避用户进程占用 bin 目录）：**0 警告 / 0 错误**，耗时约 1 分 19 秒。
- 新增 14 项单元测试（兼容性规则、线路协议往返、命令构造、PowerShell 脚本转义）：**14/14 通过**，xUnit v3 In-Process Runner，0 失败 0 跳过。
- `dotnet format whitespace --verify-no-changes` 在 DD / Tests / 宿主三个项目上均通过。
- 本地化键位置在 EN / ZH / `LocaleKeySets` 三处完全一致：本次 7 个新键位于 1593–1598、1606；三语言键数均 1830。

## 4. 未验证 / 限制（不可写成已通过）

- **远程主机原生接口未实测**：按会话强制的非交互 SSH 策略连接两台主机返回 `Permission denied (publickey,password,...)`；认证失败后不得改用密码或 plink 重试。因此 macOS/Linux 接口形态未经真实主机核对；如需实测，需配置公钥免密登录或回贴探测命令输出。
- **真实光驱/介质刻录、GUI 人工交互**均未验证。
- **全量 `dotnet build UotanStudio.slnx` 未完成**：用户正在运行的 `devenv`、`UotanStudio.Tests`、`UotanStudio.Desktop` 占用 DLL 导致文件锁错误（MSB3027/3021 类，非编译错误）；未终止这些进程。
- 本次未执行 `dotnet format style`、全量测试套件与 NativeAOT 发布；这些属于 AGENTS.md 要求的最终门禁，交接时尚未满足。

## 5. 过程与环境要点（可复用的判定方法）

- **临时输出目录**：编译定向输出到 `%TEMP%` 下一次性目录（如 `E:\TempUotanVerify`）再用 xUnit 跑目标测试类，用完删除；可绕开被占用 bin 目录。副作用：需要仓库检出的测试（locale 字典测试、架构测试）在该目录下会 SKIP 或失败——属环境门控假象，非真实回归。
- **locale 键的并行改动边界**：`Common.resx` / `Common.zh-CN.resx` / `LocaleKeySets.cs` 在本任务开始前已被其他并行会话修改。本次仅贡献 7 个 `DiskFlash_*` 键与文件末尾换行移除；`Delivery_*` 新增、`Dock_*` 删除属他人改动，不要动。末尾换行移除符合根 `.editorconfig` 的 `insert_final_newline = false`。
- **既有键序错位**：locale 文件在索引 324 存在先于本次的错位（`Flash_EdlLunScan` vs `Flash_EdlBootableValueHint`），与本次无关。判定 resx/键集失败时先查文件 LastWriteTime 是否与测试窗口重叠（见关联文档 8f0f9aa4）。
- **工具问题**：`web_search` 返回 HTTP 401（API 凭据无效）；改用 `web_fetch` + 本地 Windows SDK 头文件完成 IMAPI2 接口核对。
