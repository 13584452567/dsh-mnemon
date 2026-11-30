---
id: "b0eeb198-86a8-45fa-8c54-0ddf73d7a390"
title: "Tegra RCM/APX 握手调查：帧格式、CMAC 签名与设备侧写入超时（macOS，2026-11-27）"
description: "NVIDIA Tegra 4 / APX (0955:7835) RCM35 握手调查：端点、RCM35 帧结构、官方 CMAC 签名流程、各传输后端一致写 0/超时的诊断与待重进干净 APX 的下一步。"
status: "active"
created_at: "2026-11-27T13:28:32.985Z"
updated_at: "2026-11-27T13:28:32.985Z"
content_hash: "a55b38134ba7afff7913ead6d3fc59163bd4c14fc4655a6667e480e9d9cfa676"
source_paths:
  - "UotanStudio.Comm"
  - "UotanStudio.Comm/Protocols/Tegra"
  - "tools/tegrarcm/rcm.c"
  - "tools/tegrarcm/rcm.h"
  - "tools/tegrarcm/main.c"
session_ids:
  - "mnemon-review-v1-2faad8c5-e8dc-470b-9a85-49c9e5a65fd2"
memory_body_ids:
  []
---

# Tegra RCM/APX 握手调查（2026-11-27，macOS）

> 范围：针对 NVIDIA Tegra 4 / pisces 设备，在 APX 恢复模式下的 RCM35 握手调查与协议对齐。属实现交接/调查证据，尚**未完成**握手与后续刷机流程，等待设备重进干净 APX。
> 关联文档：`8f0f9aa4-fdbe-4528-80db-f059c76e3fed`（UotanStudio CI 门禁与 AOT 基线，含 Tegra 协议第 6 项）。

## 1. 设备状态与端点

- 设备真正进入 APX：`idVendor:idProduct = 0955:7835`（ioreg `idProduct = 30773`）；之前所有握手失败的根因是设备从未真正进入 APX。
- USB 描述符：interface class `0xff`，bulk OUT `0x01`、bulk IN `0x81`，`maxpkt = 512`，`attr = 0x02`，USBSpeed=3 / 480000000。
- APX 计数以 `ioreg` 中 `idProduct=30773`（十进制）为准；Android ADB/MTP 枚举为 `10007:0368`（`idVendor=10007=0x2711`, `idProduct=872=0x368`）。
- 重启后设备回到 Android ADB 枚举 `10007:0368`，但 `adb devices` 为空（重启 adb server 后仍为空，疑似设备端 USB 调试授权未确认）。

## 2. 官方 RCM35 帧格式（来自 tegrarcm 源码 rcm.h / rcm.c）

- 第一条握手消息 = `QUERY_RCM_VERSION`，opcode = `0x6`；Tegra114 使用 RCM_VERSION_35 = `NVBOOT_VERSION(0x35,1)`。
- 命令码：`NONE=0x0` / `SYNC=0x1` / `DL_MINILOADER=0x4` / `QUERY_BR_VERSION=0x5` / `QUERY_RCM_VERSION=0x6` / `QUERY_BD_VERSION=0x7`。
- `RCM_MIN_MSG_LENGTH = 1024`；RCM35 结构体 `rcm35_msg_t` 关键偏移：`len_insecure` @0x000、`modulus`(256B) @0x004、`object_sig`(cmac_hash 16B / rsa_pss_sig 256B) @0x104、`reserved`(16B) @0x204、`ecid[4]` @0x214、`opcode` @0x224、`len_secure` @0x228、`payload_len` @0x22c、`rcm_version` @0x230、`args`(48B) @0x234、`padding`(16B) @0x264。
- 消息长度 = `message_size(sizeof(rcm35_msg_t)) + payload_len + padding`；本次 QUERY 帧构造为 1028 字节，`opcode@224 = 0x6`。
- 初始化顺序（`initialize_rcm`）：`rcm_init(RCM_VERSION_35, keyfile)` → `rcm_create_msg(RCM_CMD_QUERY_RCM_VERSION, NULL,0,NULL,0,&msg)` → `usb_write(msg, rcm_get_msg_len(msg))` → `usb_read(status,4)` 解析版本。

## 3. CMAC 签名流程（握手关键）

- 签名入口 `rcm_sign_msg` 按版本分派：`rcm35_sign_msg` / `rcm40_sign_msg` / `rcm1_sign_msg`。
- `rcm35_sign_msg`：对 `reserved` 起始、`crypto_len = len_insecure - sizeof(len_insecure) - sizeof(modulus) - sizeof(object_sig)` 的字节计算 CMAC，写入 `object_sig.cmac_hash`；若给定 `rcm_keyfile` 再做 `rsa_pss_sign` 写入 `object_sig.rsa_pss_sig` 与 `modulus`。
- 关键认知：官方用**全零 AES 密钥**对消息计算 CMAC，boot ROM 会校验；之前手工帧的 CMAC 字段为全 0，是潜在错误点。macOS 上可用库已确认：`Crypto.Cipher.AES`、`cryptography.hazmat.primitives.cmac`、`Cryptodome.Cipher.AES`。

## 4. 写超时诊断（多路径一致失败）

- 两条 C# 路径：`tegra-rcm-probe` NativeAOT 可执行文件（无需 dotnet）的 native IOKit 后端与 `--libusb`（libusb/LibUsbDotNet）后端在 `--check` 均为 `FAIL IOException: The transport accepted 0 of 1028 RCM frame bytes`。
- pyusb 直发：端点 `0x01 OUT / 0x81 IN` 正确，但对 bulk OUT 写 1028 字节持续 `USBTimeoutError [Errno 60] Operation timed out`。
- 一致复现范围：native/libusb/pyusb、原生帧与 CMAC 签名帧、USB reset 前后、clear halt 后均失败；USB 状态正常（`status dev 0100`，iface/ep halt 清零，`ep1out/ep81in status 0000`），vendor control OUT 报 `Pipe error`。
- 对照：同一 pyusb 脚本在 fastboot 阶段（`18d1:d00d`）用 `ep_out.write()` 写 bulk OUT 成功并读到 `OKAY`；唯一一次 APX 写入成功是刚进 APX 后的第一帧（读到 4 字节 `04000000`），之后不可复现。
- 结论：设备确实在 APX、端点正确、帧格式已对齐，写入失败指向**设备侧 RCM boot ROM 已不处于干净监听状态**（收到格式不符的后续帧后停止接收），需重新进入干净 APX 再验证。

## 5. pyusb API 坑

- `dev[0][0]` 遍历报 `TypeError: 'int' object is not subscriptable`；正确方式：`cfg = dev.get_active_configuration(); intf = cfg[(0,0)]`，再从 `intf` 用 `usb.util.find_descriptor` 找 IN/OUT 端点。
- macOS `is_kernel_driver_active` 对多接口可能返回 `Entity not found`（Errno 2）。
- `pyusb` 的 `Configuration` 没有 `bValue` 属性。

## 6. 工具链与未验证边界

- 本机工具链：`clang++`/`g++`/`make` 可用；`pkg-config`、`cmake` 缺失；libusb 头文件在 `/opt/homebrew/include/libusb-1.0/libusb.h` 但无 pc 文件；cryptopp 头/pc 均无。未能在本机编译官方 `tegrarcm`。
- 已部署握手脚本 `/tmp/rcm_final.py`（严格按官方 RCM35 帧 + 全零 AES 密钥 CMAC，1028 字节），语法校验通过，**尚未执行**。
- 用户选择物理重启重进 APX（ask_user 结果 `apx_reentry` = “我来物理重启重进 APX（推荐）”）。交接点：确认 `ioreg` 出现 `idProduct=30773` 后，只发这一帧、不做 reset/额外试探；握手成功后再按 握手→miniloader→分区表→备份→刷 boot→回系统 顺序继续，回读比对按用户要求跳过。
- 真机硬件交互未验证：握手、miniloader、分区表、备份、刷机均待设备侧操作后确认。
