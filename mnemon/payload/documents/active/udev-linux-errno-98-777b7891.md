---
id: "777b7891-a9d6-431a-ad5a-c37f1da3e3c0"
title: "udev 热插拔监听 Linux 真机端到端验证（errno 98 修复确认）"
description: "在原报错主机 192.168.31.225（aarch64 Linux 6.18.44）上部署修复程序集，确认 UdevHotplugMonitor netlink bind 成功、真实 uevent 收到 22 条并全部解析为 specific hint；补齐文档 2b32205f/1a07de29 标记为未验证的 Linux 真机边界。另记录 HDC 直连 usbfs 权限/握手未完成的边界。"
status: "active"
created_at: "2026-11-25T23:49:42.574Z"
updated_at: "2026-11-25T23:49:42.574Z"
content_hash: "9425b1fc7377dbc87f8caa78b64e6b4e298ac7e03d4f946c543410e1aff374ba"
source_paths:
  - "UotanStudio.Comm/Transports/Usb/Backend/Linux/UdevHotplugMonitor.cs"
  - "UotanStudio.Tests/Devices/LinuxUsbfsUrbAbiTests.cs"
  - "UotanStudio.Comm/Protocols/Hdc/HdcSession.cs"
session_ids:
  - "mnemon-review-v1-b1a7b847-ba27-41d8-9dcb-94a06ebff537"
memory_body_ids:
  []
---

# udev 热插拔监听 Linux 真机端到端验证

承接文档 `2b32205f-e07e-499d-b714-0a661d9a49d2`（SockaddrNetlink 字段顺序修复交接）与 `1a07de29-fdfd-4bb5-885a-5b1202cf1042`（netlink bind errno 98 根因）。这两份文档把“修复后 Linux 真机实际接收 uevent”列为未验证边界；本次在该边界上补齐证据。

## 1. 验证环境

- 主机 `192.168.31.225`，aarch64 Linux 内核 6.18.44 —— 即原日志 `Could not bind the uevent netlink socket (errno 98)` 的发生主机。
- 部署修复后的程序集到该主机，构造 harness 时以 `UotanStudio.Tests` 程序集名获取 Comm internals 友元访问，直接构造项目原生类型 `UdevHotplugMonitor`（bind 发生在构造函数内）。

## 2. udev 监听验证结果（重点检查项：正常）

| 检查项 | 结果 |
|---|---|
| 构造 `UdevHotplugMonitor`（含 netlink bind） | **CONSTRUCT OK**，bind 成功，无 errno 98，不再回退 2 秒全量轮询 |
| 真实 uevent 接收（提权 `udevadm trigger --action=change`，不改变设备状态） | 6 秒窗口收到 **22 条 hint、22 次 change 回调** |
| hint 解析质量 | 每条带 VID/PID、devPath、DEVPATH 端口链，`IsSpecific=True` |
| 覆盖设备 | 含 adb `05C6:90DB`、HDC `12D1:5000`、ZTE `19D2:1353` 及全部在位 xHCI 根Hub，`kind=Changed` 正确 |

第一次非提权触发收到 0 条，原因是 `udevadm trigger` 写 `/sys/.../uevent` 被拒（Permission denied），非监视器问题；提权后收到全部 22 条。原修复前日志中的 `errno 98` 与 `falling back to polling monitor` 在修复后不再出现。

结论：`SockaddrNetlink` 字段顺序 + `Pid=0` 自动分配端口的修复在真实 Linux 上确认有效，事件驱动热插拔链路可用。

## 3. 附带记录：HDC 直连在此主机上的边界（未完成，非 udev 问题）

按“不侵入、不改设备状态”约束测试设备通信（经 `--mcp-cli` → `HeadlessDeviceManagerGateway` → Comm `DeviceController` 原生链路，未调用 adb/hdc 可执行文件）：

- ADB 设备通过：`adb_devices` 报告 `6b24c48f / device`，`adb_shell getprop` 只读命令返回 `sm6150 for arm64 / 9 / 28`；由本机 adb server（127.0.0.1:5037）管理，走 server 路由。
- HDC 设备 `12D1:5000`（接口 `FF/50/01`，序列号 `5XM0225C18001159`）可被发现（`list_devices`），但直连会话打不开：
  - 普通用户 `zicai` 对 `/dev/bus/usb/009/004`（`root:root 0664`）只有读权限，usbfs `O_RDWR` 返回 `EACCES`，Comm 报 `backend error -1`；设备未被任何内核驱动绑定。
  - 提权 `sudo -S` 后 usbfs 接口打开成功，但 `HdcSession` 需要显式 `Connect()` 握手，测试 harness 未调用导致 `IsConnected=False`、`param get` 报 `Connection not established`。
  - 该主机无 hdc server 监听（仅 adb 的 5037），无 server 路由可用。

HDC 直连的完整验证需要本机 hdc server 或可写设备节点；未修改 udev 规则/驱动绑定。HDC 的 `Connect()` 握手失败属于测试 harness 缺少调用，尚未判定为产品缺陷。

## 4. 相关文档

- `2b32205f-e07e-499d-b714-0a661d9a49d2`：SockaddrNetlink 修复实现交接（本次验证补齐其“未验证边界”）。
- `1a07de29-fdfd-4bb5-885a-5b1202cf1042`：netlink bind errno 98 根因调查。
- `64a77aaf-9665-44d1-8b37-0bfd4194e9e2`：HDC 直连/server 客户端故障隔离背景。
