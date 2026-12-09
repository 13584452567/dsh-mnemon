---
id: "0b55ed72-d912-4a17-8c25-80df594117b1"
title: "macOS USB 驱动方案可行性调查：kext / System Extension / DriverKit / IOUSBHost（2026-11-30）"
description: "为 UotanStudio 在 macOS 实现按设备接管 USB 的调查：kext 的门槛、System Extension/DriverKit 资格、IOUSBHost 是否废弃（文档元数据证据）与 deviceCapture 能力；结论与来源 URL。"
status: "active"
created_at: "2026-11-30T11:43:48.470Z"
updated_at: "2026-11-30T11:43:48.470Z"
content_hash: "52b77f76cec5c793130fa3c887ff11751fe2b37481d136a59292ae6d4442308c"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-3d2a052b-b1d1-4d94-a5c3-3f32a6dd9953"
memory_body_ids:
  []
---

# macOS USB 驱动方案可行性调查：kext / System Extension / DriverKit / IOUSBHost（2026-11-30）

> 范围：为 UotanStudio 在 macOS 上实现“配置设备 / 按设备接管 USB”能力，调查 kext、System Extension/DriverKit、IOUSBHost 用户态访问三条路线的技术可行性与准入门槛。
> 性质：Apple 文档与本机条件核对，**未改动代码或系统设置**；结论用于决策，尚未选定实现方向。
> 相关（不同问题）：`feb52510-a7d3-463b-8785-0bbf10fae11b`（LibUsb UsbContext 终结器崩溃，macOS 热插拔）、`2592f6ad-9a43-4d1b-b32c-3c292d8d23c8`（FastBootPortEnumerator 非 Windows 回退）。

## 1. 真机条件（本次核对时的快照）
- macOS 27.3 / arm64（Apple Silicon）。
- SIP 当前为 disabled；无任何代码签名身份（0 valid identities）。
- `kmutil`、`kextutil`、`kextlibs`、Command Line Tools SDK 齐备；抽查过 SDK 头 `IOUSBHostFamilyDefinitions.h`。

## 2. kext 方案结论：不作为产品实现
- kext 自 macOS 10.15 起弃用，Apple 推荐 system extension / DriverKit。
- 自 macOS 11 起第三方 kext 不能按需加载，必须并入 Auxiliary Kernel Collection（AuxKC）并在**重启**时生效；Apple Silicon 还需进入 1TR、降为 Reduced Security、显式允许 kext 并输入管理员密码，之后走用户批准流程。
- SIP 开启时 kext 必须用 Apple 签发的 Developer ID Kext 签名并安装到 `/Library/Extensions`，自签名不可用。SIP 关闭时跳过签名校验，本机可加载未签名 kext 做开发测试——但这只是开发态特例。
- 结论：达不到 Windows 那种“点一下按钮、静默按设备即时接管”；不能做成“配置设备”的产品实现。

## 3. System Extension / DriverKit（USB DEXT）
- 架构：System Extension 是用户态扩展，打包在 App 的 `Contents/Library/SystemExtensions`，用 `OSSystemExtensionRequest` 激活；DriverKit 是其中专做驱动的 DEXT，用 `USBDriverKit` 等框架替代内核态驱动。不需 kext、不需重启。
- 权限：驱动需 `com.apple.developer.driverkit`；USB 设备匹配用 `com.apple.developer.driverkit.transport.usb`，值为设备描述符字段（VID/PID/类/子类等）组成的数组。这些 entitlement 要向 Apple 申请，需提供公司 VID、设备描述、配套 App 说明——更适合作“自家硬件驱动”，不适合给任意第三方 VID/PID（高通、联发科、瑞芯微）做通用接管。
- 宿主 App 还需 System Extension 安装 entitlement；分发要求 Developer ID 签名 + 公证，用户在“系统设置 → 隐私与安全性 → 扩展”批准；本机开发可用 `systemextensionsctl developer on` 放宽。DEXT 与 App 通信需另设计 user client 及其 entitlement。
- 结论：技术可行但对本项目不划算；仍做不到静默、按设备即时接管。

## 4. IOUSBHost 用户态访问报告
- 现状：IOUSBHost 是 Apple 现行官方用户态 USB 框架（引入 macOS 10.15；当前文档版权 2026）。`IOUSBHostDevice`/`IOUSBHostInterface`/`IOUSBHostPipe`/`IOUSBHostStream` 提供枚举、声明设备、读描述符、控制/批量/中断传输与 hotplug interest handler。
- 是否会被废弃：核对 Apple 文档元数据，IOUSBHost 与 IOUSBHostDevice 均**无 deprecation 标记**。被废弃的是内核态 IOUSBFamily/IOUSBLib KPI（迁往 USBDriverKit），那是驱动侧，不是 App 侧用户态框架。短中期废弃风险低；Apple 方向是把驱动移出内核，用户态 USB 访问会长期保留；真正可能收紧的是权限/TCC 式提示，而非删除框架。
- 权限：沙盒 App 需 `com.apple.security.device.usb`；非沙盒 Developer ID App 基本访问无需特殊 entitlement。
- 关键能力 `IOUSBHostObjectInitOptions.deviceCapture`：可终止设备上现有驱动与客户端并独占该设备，比 kext 轻得多；但要求 `com.apple.vm.device-access` entitlement + `IOServiceAuthorize` 授权，**或 root 权限**；销毁对象时设备重置、原驱动重新注册。

## 5. 建议与未验证边界
- 不做 kext/DEXT 作为“配置设备”的实现。
- 优先评估 `deviceCapture` + 提权助手（smJobBless / 管理员授权）在运行期终止占用驱动并声明接口，作为更接近 Windows WinUSB 接管的路线；代价是设备重置、驱动稍后重新注册、需一次用户授权，但不需要 Apple 签发 kext、不需重启、不需改安全策略。
- 真机做最小验证属系统级权限操作，需先获用户明确同意；本次仅资料核对，未改代码或系统设置。

## 6. 主要来源（Apple 官方文档）
- 安全与 kext：support.apple.com/guide/security/securely-extending-the-kernel-sec8e454101b/web；developer.apple.com/library/archive/documentation/Security/Conceptual/System_Integrity_Protection_Guide/KernelExtensions/KernelExtensions.html
- 弃用 kext 与替代：developer.apple.com/support/kernel-extensions/
- IOUSBHost：developer.apple.com/documentation/iousbhost；IOUSBHostDevice：developer.apple.com/documentation/iousbhostdevice
- DriverKit entitlement 申请：developer.apple.com/documentation/driverkit/requesting-entitlements-for-driverkit-development；USB entitlement：developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.transport.usb
- 调试/激活：developer.apple.com/documentation/driverkit/debugging-and-testing-system-extensions
- deviceCapture：developer.apple.com/documentation/iousbhost/iousbhostobjectinitoptions/devicecapture
- USB entitlement：developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.usb
