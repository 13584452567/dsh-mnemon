---
id: "6ea7f6ed-f051-485e-993d-1f49edd2eb25"
title: "Linux udev 规则单卡安装/移除与工具箱平台可见性（2026-11）"
description: "用设置页工具箱的单一 51-uotan.rules 卡片替代 USB 树按设备 udev 配置；非 Windows 隐藏厂商驱动/coinstaller 行，Linux 生成唯一 udev 规则行。含设计理由、改动文件、验证证据与未验证边界。"
status: "active"
created_at: "2026-11-29T17:05:35.895Z"
updated_at: "2026-11-29T17:05:35.895Z"
content_hash: "5e77f295638ab27dcb928c004d614ae1702f47e8ef58df1a672a44ae61cbfacf"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Linux/51-uotan.rules"
  - "UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUdevDeviceAccess.cs"
  - "UotanStudio/Services/Toolbox/ToolboxContentService.cs"
  - "UotanStudio/ViewModels/Shell/UsbTreeViewModel.cs"
  - "UotanStudio.Tests/Devices/LinuxUdevRuleTests.cs"
  - "UotanStudio.Tests/Services/ToolboxPlatformVisibilityTests.cs"
session_ids:
  - "mnemon-review-v1-6714a8a4-4b6c-4fd4-b26f-81f90a868d53"
memory_body_ids:
  []
---

# Linux udev 规则单卡安装/移除与工具箱平台可见性（2026-11）

本轮把原先 USB 树中“按设备配置/取消配置 udev”的入口，改为设置页工具箱中的**单一 udev 规则卡片**：安装/移除一条覆盖多芯片启动/下载端口的 `51-uotan.rules`，并让工具箱内容按平台收敛。承接并复验了 `2b160d46-2ca3-4ccc-8163-6072ace48fd0`（驱动包仅 Windows 嵌入的 RID 门控）——本轮**未改**该 csproj 门控，只确认它仍然有效。

## 1. 行为与设计理由

- **平台可见性**：`ToolboxContentService` 在非 Windows 平台不再生成“厂商驱动行”和“WinUSB coinstaller 资源行”；Linux 额外生成唯一一条 udev 规则行。这样把驱动包相关操作从非 Windows 界面彻底隐藏，只留下 Linux 需要的 udev 规则入口。
- **单一规则替代按设备配置**：USB 树（`UsbTreeViewModel`）中按设备的 udev 配置/取消配置操作被移除，避免每个设备一份规则；改为在所有启动/下载端口上共用一条规则文件。Windows 的驱动接管与驱动包安装路径保留不动。
- **udev 规则文件**：新增 `51-uotan.rules`（5983 字节），覆盖高通、联发科、索尼、瑞芯微、展锐、全志、进迭时空、Tegra 等芯片的启动/下载端口；作为程序集内嵌资源随 `UotanStudio.Comm` 发布。
- **安装/移除机制**：设置页工具箱的 Linux 专属行按钮为“安装规则/移除规则”。点击经 `pkexec` 提权子进程写入或删除 `/etc/udev/rules.d/51-uotan.rules` 并重新加载 udev；是否已安装通过与内嵌文本比对判定，安装后刷新为“移除规则”按钮。
- 配套新增双语资源键、`LocaleKeySets` 条目与项目指令文档同步（host/comm 两份 AGENTS.md）。

## 2. 改动文件

- `UotanStudio.Comm/Transports/Usb/Backend/Linux/51-uotan.rules`（新增，内嵌资源）
- `UotanStudio.Comm/Transports/Usb/Backend/Linux/LinuxUdevDeviceAccess.cs`（安装/移除与比对逻辑）
- `UotanStudio.Comm/UotanStudio.Comm.csproj`（内嵌资源项）
- `UotanStudio/Services/Devices/UsbDriverConfigService.cs`
- `UotanStudio/Services/Toolbox/ToolboxContentService.cs`（平台可见性）
- `UotanStudio/ViewModels/Settings/SettingsViewModel.Toolbox.cs`、`ToolboxContentItem.cs`、`Views/Settings/SettingsView.axaml`
- `UotanStudio/ViewModels/Shell/UsbTreeViewModel.cs`（移除按设备 udev 入口）
- `UotanStudio/Locale/LocaleKeySets.cs`、`Settings.resx`、`Settings.zh-CN.resx`
- `UotanStudio.Tests/Devices/LinuxUdevRuleTests.cs`（新增，5 项）
- `UotanStudio.Tests/Services/ToolboxPlatformVisibilityTests.cs`（新增，1 项）
- `UotanStudio/AGENTS.md`、`UotanStudio.Comm/AGENTS.md`

## 3. 验证证据

- Debug 全 solution 构建：**0 错误**。期间一次 `VisualPluginManagerViewModel` 的 `LanguageService` CS0103 是并行改动的中间快照；确认文件已有对应 using 后重建通过，未触碰该他人改动。
- 新增/相关定向测试：**6/6 通过**（udev 规则 5 项 + 平台可见性 1 项）。
- 全量测试套件：**7025 项，1 失败**；失败为 `Net11AgcClientTests.MemoryOverloads_MalformedJsonOrUtf8_ThrowJsonException`（AGC JSON 异常类型期望），属并行既存改动，与本轮无关。
- 改动文件 whitespace/style 格式检查：**均通过**（全局检查另有两处无关测试文件的既存失败）。
- win-x64 AOT 发布：**成功**，仅既存 Satori GC 实验性警告（SATORI002），无新增裁剪/AOT 警告。
- 驱动排除复验：按 RID 显式构建后核对嵌入资源清单——`linux-x64`/`osx-arm64` 无 `assets/drivers/*`、`win-x64` 保留，确认 `2b160d46` 的门控仍有效。

### cix-linux 远程实测

- 主机 cix-linux（192.168.31.225，aarch64，Armbian/Debian 13，内核带 udevadm）上 `udevadm verify` 对规则文件全部 **56 条规则通过**（Success 1 / Fail 0）。
- heredoc 安装/移除脚本在临时目录验证：写入内容与内嵌文本一致（`INSTALL_CONTENT_MATCH`）、移除后干净删除（`UNINSTALL_REMOVED`）。

## 4. 未验证边界

- cix-linux 上 `sudo` 需要密码、且未安装 `pkexec`，因此**未对 `/etc/udev/rules.d` 做真实提权安装**；安装/移除只在临时目录验证，真实提权写系统目录未经端到端确认。
- Windows 上**无法进行 Linux/macOS 交叉 AOT 发布**（Cross-OS native compilation not supported）；对应平台产物只做到按 RID 的资源清单核对。
- GUI 实际显示（设置页工具箱按钮、按平台隐藏行）**尚未人工验证**。

## 5. 相关文档

- `2b160d46-2ca3-4ccc-8163-6072ace48fd0`：驱动包 coinstaller 去重/USB-UART 移除/仅 Windows 嵌入——本轮复验其 RID 门控仍有效。
- `777b7891-a9d6-431a-ad5a-c37f1da3e3c0`：udev 热插拔监听 Linux 真机（netlink bind errno 98）验证——不同子系统（事件监听，非规则安装）。
