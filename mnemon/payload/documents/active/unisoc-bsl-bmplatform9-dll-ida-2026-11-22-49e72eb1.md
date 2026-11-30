---
id: "49e72eb1-1c77-4270-a44d-d425c943026e"
title: "Unisoc BSL 帧编解码宿主定位：BMPlatform9.dll（IDA 反编译确认，2026-11-22）"
description: "官方 ResearchDownload 工具链中 BSL/HDLC 帧封装与收帧解析位于 BMPlatform9.dll 的证据（sub_10005460 反转义状态机、sub_100055E0 解包/长度/校验）；与现有 UnisocFrames/UnisocFrameParser 逐项对照一致；小端开关未实现；含早期 RVA 误判的教训。"
status: "active"
created_at: "2026-11-22T06:48:14.228Z"
updated_at: "2026-11-22T06:48:14.228Z"
content_hash: "d22a8685890e55b801e2d07bc4227eb127f51a6b5c12488436e14651fd3d0336"
source_paths:
  - "reference/Spreadtrum Upgrade Tool/ResearchDownload"
session_ids:
  - "mnemon-review-v1-958b0c4c-6a57-448d-9d6b-38a647a2558c"
memory_body_ids:
  []
---

# Unisoc BSL 帧编解码宿主定位：BMPlatform9.dll（IDA 反编译确认）

面向 UotanStudio 的 Spreadtrum/Unisoc 下载协议（BSL/HDLC 帧）实现核对。目标问题：官方 ResearchDownload 工具链中，帧的封装/转义与收帧解包究竟在哪个 DLL，以及现有 `UnisocFrames`/`UnisocFrameParser` 是否与官方实现一致。

## 结论

帧编解码宿主是 **`BMPlatform9.dll`**，且没有导出符号（MFC 静态链接，按函数名搜索找不到），只有按**常量特征**扫描代码段才能定位。

先前两次判断落空及其原因：

- `Channel9.dll`/`Channel9D.dll`：纯串口传输层，只导出 `CreateChannel`/`ReleaseChannel`。
- `PortHound9d.dll`：端口侦测 + MFC 界面（11k 字符串几乎全是界面资源）。
- `DLFrame.dll`：高层下载 API（`IDownloadApi`），协议细节下沉。
- `SecBinPack9d.dll`：PAC 打包/加密。

**方法学教训**：早年用自写 Python PE 解析得到的 RVA 偏移是错的，据此得出的"转义编码在 RVA 0x27D0–0x27FF"结论被 IDA 反汇编推翻——那段实际是 MFC 静态初始化（`_atexit`、`RegisterWindowMessageW`），属噪音。此后一律以 IDA 的 `find_bytes` + `decompile` 为唯一基准。

## 关键证据（IDA，imagebase 0x10000000）

定位方式：`find_bytes` 搜 `3C 7E`（`cmp al,7Eh`）得 10 处命中，逐个 `get_function` 过滤后只剩两处真在函数体内且反汇编确为 `cmp al, 7Eh`。

### 1. `sub_10005460`（0x10005460，351 字节）— 收帧反转义状态机

`switch (*(this + 65544))` 的状态机：

- case 0：找帧头，`if (v6 == 126)` → state 1（0x7E = '~' 定界符）。
- case 1：跳过多余的连续 0x7E。
- case 9：正文；遇 `125`（0x7D 转义标记）则取下一字节 `^ 0x20` 还原；遇 `126` 则按缓冲区水位判定帧结束（`*(this+65540) < *(this+65604)` 则复位重来，否则调 `sub_10005170(this)` 交付整帧）。
- case 0xA：跨包转义字节，同样 `^ 0x20`。
- 缓冲上限 `0x10000`，溢出时置 `*(this+65602) |= 2` 并复位。

### 2. `sub_100055E0`（0x100055E0，688 字节）— 收帧解包、长度字段与校验

- case 0/1：找并跳过帧头后，一次取 4 字节（`v7 = *(_DWORD*)v3`）写入缓冲，读出 `*(WORD*)(buffer+2)` 作为长度字段。
- 长度字段存在**可切换的大小端分支**：`*(this+65616) != 0` 时做 `HIBYTE(v9) | (BYTE(v9) << 8)` 交换；随后 `state = (v10 == 0) + 6`，即长度为 0 走另一分支。
- case 2..5：逐字节取命令/长度/负载。
- callee 含 `_memmove`（缓冲搬移）与 `sub_10005170`（帧交付）。

## 与现有实现的对照

| 官方行为（BMPlatform9.dll） | UotanStudio 现状 | 判定 |
|---|---|---|
| `0x7E` 帧定界符 | `UnisocConstants.HeaderByte = 0x7E` | 一致 |
| `0x7D` 转义标记 | `EscapeByte = 0x7D` | 一致 |
| 转义还原 `^ 0x20` | `EscapeMask = 0x20` | 一致 |
| 连续 `0x7E` 跳过 | 解析器有相同处理 | 一致 |
| 长度字段大端，含可切换分支 | 固定大端 `ReadUInt16BigEndian` | 一致（官方默认路径即大端） |
| 缓冲上限 `0x10000` | `MaximumPayload = 0xFFFF` | 一致 |

结论：`UnisocFrames` 的帧格式、转义规则、状态机语义与官方实际实现完全吻合；无需修改编码/解码逻辑。

## 未覆盖边界

- `sub_100055E0` 中 `*(this + 65616)` 是大小端开关，未追到由何种条件设置；因此**小端模式未实现**，现有实现固定按大端处理，与官方默认路径一致。若真机实测出现长度字段异常，从此处继续深入。
- 本轮验证状态（相关改动仅 `CHECK_BAUD` 探测字节数 4→1）：全量构建 0 警告 0 错误，测试 6444 通过 / 0 失败 / 8 跳过，`dotnet format` 通过。未做真机硬件验证。

## 复现路径

1. IDA 加载 `BMPlatform9.dll` 并等 `auto_analysis_ready: true`（未完成前 `get_function` 对早期 RVA 全返回 -1）。
2. `find_bytes` 搜 `3C 7E` / `66 83 F8 7E` / `C6 06 7E` 等特征，再用 `get_function` 过滤掉 .rdata 与非代码命中。
3. 对 `sub_10005460`、`sub_100055E0` 做 hexrays 反编译。

反汇编参考文件：官方工具目录 `reference/Spreadtrum Upgrade Tool/ResearchDownload` 下的 `BMPlatform9.dll`（同一目录还有 `PortHound9d.dll`、`SecBinPack9d.dll`、`DLFrame.dll`、`Channel9.dll`）。PAC 加密与本处协议层无关，见同目录体系下的 [Unisoc/ums512 PAC 加密 XML 判读结论与加载器地址方案](df359003-f4c4-4456-aa92-0fb425b36e31)。
