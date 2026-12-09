---
id: "98ce695e-40b9-446b-9fbc-691b0a8a0db6"
title: "macOS USB 独占接管实现交接：deviceCapture 助手 + USB 树配置（2026-11-30）"
description: "macOS 按设备独占接管 USB 的实现与真机验证交接：Swift deviceCapture 助手、MacUsbCaptureService、USB 树集成、osascript/sudo 与路径白名单约束、独占/释放真机证据、使用方式；关联可行性调查 0b55ed72。"
status: "active"
created_at: "2026-11-30T12:40:50.361Z"
updated_at: "2026-11-30T12:40:50.361Z"
content_hash: "6f47ea80fe23a10ea80247b728cd2908db688a5d51b3ed064a8d4b028b642ee7"
source_paths:
  - "tools/macos-usb-capture/main.swift"
  - "tools/macos-usb-capture/build.sh"
  - "UotanStudio/Services/Devices/MacUsbCaptureService.cs"
  - "UotanStudio/Views/Shell/UsbTreeWindow.axaml.cs"
session_ids:
  - "mnemon-review-v1-e80a6ba3-d442-47ab-8cff-1c68a11a2cdf"
memory_body_ids:
  []
---

# macOS USB 独占接管实现交接：deviceCapture 助手 + USB 树配置（2026-11-30）

> 范围：把「配置设备 / 按设备接管 USB」在 macOS 上落地为可用实现，并在真机验证独占与释放。已完成编码、宿主编译、格式校验与真机独占/释放验证；**改动未提交**。
> 前置调查（不同阶段，不重复）：`0b55ed72-d912-4a17-8c25-80df594117b1`（kext / System Extension / DriverKit / IOUSBHost 可行性，结论是优先评估 `deviceCapture` + 提权助手，当时尚未选定方向）。本文件即该建议的实现与验证交接。

## 1. 实现内容

### Swift 独占助手 `tools/macos-usb-capture/main.swift` / `build.sh`
- 以 `IOUSBHostObjectInitOptions.deviceCapture` 独占指定的 IORegistry 服务路径；成功后打印 `OK captured <path>`，失败打印 `ERR ...`。
- 收到 SIGTERM / SIGINT 时 `destroy()` 释放：设备复位、原驱动重新注册。
- 对服务路径做白名单校验（见 §3）；构建产物为同目录 `uotan-usbcapture`（真机已编译）。

### C# 服务 `UotanStudio/Services/Devices/MacUsbCaptureService.cs`
- 通过 `osascript` 的 `do shell script ... with administrator privileges` 启动助手，解析 `OK` / `ERR`。
- 同一时间只允许独占一台设备；视图模型释放时终止助手进程。

### USB 树集成 `UotanStudio/Views/Shell/UsbTreeWindow.axaml.cs`
- macOS 后端改为 `MacOSIoRegistry`；仅当助手可用时才显示「配置设备」。
- 危险操作确认弹窗新增 macOS 专属文案 key `UsbTree_ConfigureDetailMacCapture`（Windows 仍用 `UsbTree_ConfigureDetailWinUsb`，Linux 用 `UsbTree_ConfigureDetailUdev`）。
- 「配置设备」在 macOS 分支调用独占服务。按用户明确选择**不新增「取消配置」按钮**；释放发生在 USB 树窗口关闭 / 应用退出时。

## 2. 调试中确认的约束（避免重踩）

- **AppleScript 只认双引号字符串**：`do shell script '...'`（单引号）报 -2741 语法错误。正确构造是先拼 `'<helper>' '<path>'` 命令串，再对 `\` 与 `"` 转义后包进 `do shell script "<escaped>" with administrator privileges`。
- **路径白名单要包含双引号与空格**：真实 IORegistry 路径含 `"HDC Device"`（双引号 + 空格）。最初白名单仅 `字母数字 @_/:.-` 导致 `invalid service path`；补上 `"` 后仍 `service not found`，再补上空格才通过。最终：
  - Swift：`Set("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@_/:.-\" ".unicodeScalars)`（仍拒绝单引号与 shell 元字符）。
  - C#：`character is not ('@' or '_' or '/' or ':' or '.' or '-' or '"' or ' ')`。
- **无界面 SSH 会话无法弹管理员授权框**：`osascript ... with administrator privileges` 报 -60007（管理员用户名或密码不正确）。可行方式是把密码仅经环境变量传入，用 `echo "$PW" | sudo -S "$HELPER" "$DEV"`；密码不写入任何文件、不进入输出。
- 真机设备路径：`IOService:/AppleARMPE/arm-io/AppleT602xIO/usb-drd0@2280000/AppleT8112USBXHCI@00000000/usb-drd0-port-hs@00100000/"HDC Device"@00100000`。

## 3. 真机验证（macOS 27.3 / arm64）

- 助手编译通过；非法路径被拒绝、非 root 独占被 hdc 的独占拒绝——均符合预期。
- 经 `sudo -S` 启动助手：返回 `OK captured`；设备 `UsbExclusiveOwner` 从 `pid 14581, hdc` 变为 `pid 30857, uotan-usbcapture`。
- 发送 SIGTERM：助手退出，占用方恢复为 `pid 14581, hdc`，hdc 进程仍在运行（用户中途明确要求「保留 hdc 进程进行测试」，全程未杀 hdc）。
- 临时脚本与日志已清理；授权密码未写入文件、未进入输出。

## 4. 其它验证与未验证边界

- 宿主项目 `dotnet build`（Debug）：0 警告 / 0 错误；本次改动文件 whitespace/style `--verify-no-changes` 通过；USB 树 XAML 良构。
- 全量 slnx 构建被并行会话正在改动的 Comm 源码阻断，**未计入通过**。

## 5. 使用方式

- 助手已在真机 `tools/macos-usb-capture/uotan-usbcapture` 编译好；运行 App 时设置 `UOTAN_USB_CAPTURE_HELPER` 指向该路径，或把二进制放到程序目录，USB 树才会显示 macOS 的「配置设备」按钮。
