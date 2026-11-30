---
id: "0a20b1c5-ceec-4ff6-8364-211276b3d82f"
title: "ADB AUTH 签名构造根因：挑战原文即 SHA-1 DigestInfo（UotanStudio 修复与真机验证）"
description: "UotanStudio 直连 USB 每次弹「允许USB调试？」的根因：SignToken 先对 token 做 SHA-1 再签名，而 ADB 协议要求把 20 字节挑战原文直接放进 PKCS#1 v1.5 DigestInfo；含假 adbd 抓包取证、修复、回归测试、真机验证矩阵与两个提交（未推送）。"
status: "active"
created_at: "2026-11-18T17:44:41.769Z"
updated_at: "2026-11-18T17:44:41.769Z"
content_hash: "8656b98f3f5a1fd231519c6524d402697df84c3b307c90cb9236c1f596177fcb"
source_paths:
  - "UotanStudio.Comm/Protocols/Adb/AdbAuthentication.cs"
  - "UotanStudio.Tests/Protocols/AdbTokenSigningTests.cs"
  - "UotanStudio/ViewModels/Editors/MirrorExportStallWatcher.cs"
  - "UotanStudio/ViewModels/Editors/ScreenMirrorViewModel.cs"
  - "UotanStudio/Views/Editors/ScreenMirrorGpuPresenter.cs"
  - "UotanStudio.Tests/Media/MirrorExportStallWatcherTests.cs"
session_ids:
  - "mnemon-review-v1-6415f10d-0046-42d6-b5c0-ec71d3c7232a"
memory_body_ids:
  []
---

# ADB AUTH 签名构造根因：挑战原文即 SHA-1 DigestInfo（UotanStudio 修复与真机验证）

本轮定位并修复"UotanStudio 直连 USB 每次连接都弹「允许USB调试？」授权窗"。前序相关调查见文档 `b0d26a11-54d6-45e5-8af6-80139df146e4`（MI 3 反复授权实为 logcat `-v year` 被旧 adbd 拒绝，授权握手本身成功）；该文档曾记"签名验证是死路"，本轮用假 adbd 取证推翻，拿到完整证据链。

## 一、根因

- `UotanStudio.Comm/Protocols/Adb/AdbAuthentication.cs` 的 `SignToken`（约 :317）原实现是 `Sha1.ComputeHash(token)` 后 `SignHash`——DigestInfo 里装的是 **SHA1(token)**。
- ADB 协议（上游 adb/adbd 都是）实际是 `RSA_sign(NID_sha1, token, 20)`：把 **20 字节挑战原文直接当作 DigestInfo 里的 SHA-1 摘要**。PKCS#1 v1.5 SHA-1 DigestInfo 前缀为 `30 21 30 09 06 05 2b 0e 03 02 1a 05 00 04 14`，`04 14` 之后跟的就是 token 原文。
- adbd 验签时拿 token 原文比对 DigestInfo 内容，遇到 SHA1(token) 必然不匹配 → 重发 TOKEN 挑战 → 无限循环 → 每次连接弹授权窗。这也是手机 `adb_keys` 里同一把 Mac 公钥被重复写入两次的原因。

## 二、定位过程关键证据（排除法 + 假 adbd 取证）

- 逐一排除：公钥 blob 编码（与官方逐字节一致）、密钥配对、帧格式、checksum、banner、USB clear_halt/alt-setting——全等仍失败。
- 用"假 adbd"捕获官方 adb 的真实握手，`verifyrecover` 还原官方签名的 PKCS#1 明文：`04 14` 后直接是 **token 原文**（而非哈希）——实锤构造差异。
- 修复后构造与官方签名**逐字节相同**（`sig == official sig: True`）。
- 真机直连验证：Mac Studio → MI 6，AUTH TOKEN → SIGNATURE → CNXN **一次签名即授权，零弹窗**（banner len 302 与官方一致）。

## 三、修复与验证

| 项 | 结果 |
| --- | --- |
| `SignToken` 改为 `SignHash(token, SHA1, Pkcs1)` | 构建 0 警告 0 错误 |
| 新增回归测试 `UotanStudio.Tests/Protocols/AdbTokenSigningTests.cs` | 4/4 通过（断言 DigestInfo 携带挑战原文、拒绝旧哈希行为） |
| Protocols 全套件 | 691 跑 / 690 过 / 0 失败 / 1 环境跳过（日志中的 [Error] 行为测试故意注入的坏帧场景） |
| 真机直连（Mac Studio → MI 6） | AUTHORIZED，无弹窗 |
| dotnet format（改动文件） | whitespace/style 干净 |

## 四、提交（本地 master，未推送）

- `3e384da9` — `fix(adb): sign auth tokens with the challenge as the SHA-1 digest`：`AdbAuthentication.cs`（15 行修复）+ `AdbTokenSigningTests.cs`（115 行新测试）。
- `d14b5087` — `fix(mirror): recover from a frozen GPU-export composition`（同轮并行改动，独立提交）：新增 `UotanStudio/ViewModels/Editors/MirrorExportStallWatcher.cs`——视频包持续到达而合成呈现器完成帧计数冻结满 3 秒（`StallMilliseconds`）且覆盖标志仍声称合成器持有视频区时，恰好触发一次：撤销覆盖（`ScreenMirrorGpuPresenter.ReportExportStall` 记录可恢复失败，防止迟到的合成完成重新压回覆盖）、回退 NV12 readback（关闭 `MediaFoundationGpuVideoDecoder.GpuExportEnabled`）并请求关键帧。计数前进或覆盖撤销都会重置观察窗口。接入 `ScreenMirrorViewModel.cs` 解码循环；测试 `UotanStudio.Tests/Media/MirrorExportStallWatcherTests.cs`。

两提交均为英文 Conventional Commit，无 Co-authored-by，带 `Signed-off-by: Zi_Cai <zicai@openatom.club>`；`reference/` 目录被 gitignore，AOSP 参考源码（`reference/adb-aosp/framework/AdbDebuggingManager.java`）不入库。

## 五、说明与未验证边界

- 设备侧残留的 `adb_temp_keys.xml` 与 `adb_keys` 重复行是历史弹窗堆积产物，修复后不再产生新重复；如需清理可在手机上撤销授权后重新允许（非必需）。
- 未执行全解决方案构建与 NativeAOT 发布（改动仅 15 行 + 新测试文件，Protocols 门禁全绿）；最终交付门禁可再跑全量 slnx + publish。
- `DeviceMonitorService.Tegra.cs` 存在既有 FINALNEWLINE 格式问题，属其他并行任务，未触碰。
- 修复说明的 CLI 路径：真机验证用 `RSA_sign(NID_sha1, token, 20)` 语义，即挑战原文作为摘要传入，不先哈希。
