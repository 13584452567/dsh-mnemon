---
id: "b0d26a11-54d6-45e5-8af6-80139df146e4"
title: "旧版 adbd 拒绝 logcat -v year 引发反复授权与掉线：证据链、回退修复与提交（UotanStudio）"
description: "小米 MI 3（Android 4.4.4）连接后反复要求 ADB 授权并掉线的根因定位：不是授权握手失败，而是 logcat -v year 被旧 adbd 拒绝后 usage 文本被当日志、5 秒退避反复重开 shell 冲击 USB 端点；含完整日志证据链、AdbLogcatReader 回退修复、7 例测试、验证数字与未验证边界，以及单提交落盘（未推送）。"
status: "active"
created_at: "2026-11-17T12:54:11.433Z"
updated_at: "2026-11-17T12:54:11.433Z"
content_hash: "a64846528a6109933c1e1bbc71d96c5ebc73ee442dfd8d664737732175e1e0e3"
source_paths:
  - "UotanStudio/Services/Devices/AdbLogcatReader.cs"
  - "UotanStudio.Tests/Devices/AdbLogcatReaderTests.cs"
session_ids:
  - "mnemon-run-v1-309a6378-8385-405a-ab7b-83b43969b9d1"
memory_body_ids:
  []
---

# 旧版 adbd 拒绝 logcat `-v year` 引发反复授权与掉线：证据链、回退修复与提交（UotanStudio）

本轮定位并修复"小米 MI 3 连接后反复要求 ADB 授权并掉线"的问题。根因不在授权握手本身，而在授权成功后自动打开的 logcat 流。前序关于共享 ADB 会话池与日志抓取自愈退避的结论见文档 `ef57d6e3-b882-46a9-8645-6cd36cb43a18`；本文只记录本轮新增的根因、证据链与回退修复，避免重复。

## 一、设备与证据链

- 设备：小米 MI 3（pisces），Android 4.4.4 / MIUI V9，VID 2717:PID 0368；直连 USB，无 adb server。
- 三次连接的 ADB 认证**都成功**：`AUTH TOKEN → SIGNATURE → TOKEN → RSAPUBLICKEY → CNXN`，随后 `getprop` 与属性采集全部 `exit=0`。主机公钥三次完全相同；手机 uptime 连续（2890→2924→2999 s），没有重启。因此排除密钥变更与授权被拒。
- 真正触发点：详情采集后日志页打开 logcat 流，主机发 `logcat -b all -v threadtime -v year '*:V'`；旧 adbd 回 `Invalid parameter to -v 'year'` 并打印 usage。该设备支持的格式只有 `brief process tag thread raw time threadtime long`（日志约第 824 行），不支持 `year`。
- 旧 adbd 的 usage 文本被当作正常日志行收下，shell 随即退出；`AdbLogViewModel` 把这次当作"无有效数据"，按 5 秒退避反复重开（日志中该命令被打开 18 次），每次重新占用/释放共享 ADB 会话与 USB 端点。
- 持续冲击后 WinUSB 报 `ERROR_GEN_FAILURE(31)` / `ERROR_INVALID_COMMAND(22)`、`ADB read timeout`，设备从总线消失（`USB device removed: 2717:0368`），约 5 秒后重新枚举 → 下一轮授权提示再次弹出。这就是"反复要求授权 + 掉线"的成因。
- 附带结论：签名验证是死路——`adb-link` 日志行被截断，log 里只有公钥的 base64 文本，拿不到完整 RSA 公钥，已放弃该方向。

## 二、修复

- `UotanStudio/Services/Devices/AdbLogcatReader.cs`：
  - 新增 `LegacyLogcatCommand = "logcat -b all -v threadtime '*:V'"`（去掉 `-v year`）。
  - 首选命令的输出回调里识别 `-v` 格式被拒行（`LooksLikeFormatRejection`：含 `Invalid parameter to -v`，或同时含 `unrecognized option` 与 `-v`），并屏蔽随后的 usage 横幅（`LooksLikeUsageLine`：空行、`Usage:`、`options include:` 或以 `-` 开头），不再污染日志视图。
  - 首选流结束后若检测到格式被拒且令牌未取消，记一条 Info 日志并用 legacy 命令重试；现代设备不触发回退。取消令牌与流生命周期不变。
- `UotanStudio.Tests/Devices/AdbLogcatReaderTests.cs`（新增 7 例）：旧设备回退、现代设备只跑首选格式、错误行与正常日志的区分等。

## 三、验证

| 项目 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.slnx -c Debug` | 0 警告 0 错误 |
| `dotnet format whitespace/style --verify-no-changes` | 通过 |
| `AdbLogcatReaderTests` | 7/7 |
| `AdbLogcatDecoderTests` | 4/4 |
| `Protocols` 命名空间 | 621/621 |
| `Devices` 全命名空间 | `HdcServerTransferTests` 2 个并行负载下偶发超时；单独重跑 10/10，与本次改动无关 |

## 四、未验证边界

- 本环境无真机，未确认小米 MI 3 上弹窗与掉线是否消失；需在真机上连接后观察是否仍每 5 秒重开 logcat、是否仍掉线。
- `web_search` 外部能力本轮返回 401（凭据无效），未用于查证厂商文档；不影响本地日志分析与修复。

## 五、提交

按仓库惯例（如 `24088d90` 把同类生产代码与脚本测试放在同一 fix commit），生产实现与回归测试合并为一个提交：
- `7279f486 fix(adb): negotiate legacy logcat format on old adbd`——英文标题与概述，`Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 co-author。工作树干净，**未推送远程**。
- Git 提示两条 LF→CRLF 规范化警告，属仓库 autocrlf 配置，不影响提交内容。
