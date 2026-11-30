---
id: "a493e1c1-a7e3-4ce3-ba72-c6e43aa8a5d9"
title: "OPPO/OnePlus SPLASH!! LOGO.img 分区解码：表布局识别与交织 RGB RLE8 流（UotanStudio）"
description: "固件 SPLASH!! 读取器把 OPPO/OnePlus LOGO.img 误判为 Qualcomm CAF 帧的根因、头部/帧表/负载差异、交织 RGB（非三平面）的判定证据、实现与边界校验、两笔提交、实测数字与未验证边界。"
status: "active"
created_at: "2026-11-18T21:41:39.845Z"
updated_at: "2026-11-18T21:41:39.845Z"
content_hash: "f9d1ad1da7f4469ce144a46f856b3099fdfca2ec0ce4e9c12d80653e7b1ae087"
source_paths:
  - "UotanStudio.Firmware/BootSecurity/LogoPartition/LogoPartitionFormat.cs"
  - "UotanStudio.Tests/Firmware/LogoPartitionFormatTests.cs"
  - "reference/MIO-KITCHEN-SOURCE/logo_gen_decoder.py"
  - "reference/MIO-KITCHEN-SOURCE/opsplash.py"
session_ids:
  - "mnemon-review-v1-29bf568a-8cf1-4af6-85c4-a30b58cfbc3d"
memory_body_ids:
  []
---

# OPPO/OnePlus SPLASH!! LOGO.img 分区解码（UotanStudio）

> 相关：同为「真实固件文件逆向 + 字节级验证」的调查见文档 `7eea27ea-914e-4b61-a137-7f2c1eaf6822`（单容器多张 GPT 表）。本文只覆盖 SPLASH!! logo 分区这一格式。

## 1. 症状
`UotanStudio.Firmware` 的 splash 读取器拒绝 OPPO/OnePlus 的 `LOGO.img`，报 `SPLASH!! frame declares unsupported dimensions or encoding`。用户能看到图且指出「解码应含大量白色文本」，说明不是文件损坏而是解码模型错误。

## 2. 根因：CAF 帧与 OPPO 变体不是同一种布局
旧代码按 Qualcomm CAF 的 `SPLASH!!` BGR24 帧处理，在偏移 8/12 读宽高，OPPO 文件在这两处是 0 → 直接抛 unsupported dimensions。实测 OPPO 变体差异：

| 项 | Qualcomm CAF | OPPO/OnePlus 变体 |
| --- | --- | --- |
| 头部几何 | 偏移 8/12 读宽高 | 几何字段移到 **0x20** |
| 帧偏移 | 旧式 | **0x30 处的帧偏移表** |
| 每帧头 | CAF 结构 | **0x1000 字节头**，资源名在 **0x180** |
| 负载 | `(value,count)` 的 BGR24 run | **连续 RLE8 流**，run 跨像素边界，每 3 个分量为一组 **交织 RGB 三元组 (R,G,B)** |

注：RLE 仍按 `(value,count)` 对编码（`sum(count)=w×h×3`，因为每像素 3 个分量），但 run **不对齐像素边界**，必须线性展开后再按 3 分量一组解释。

## 3. 判定交织 RGB 的决定性证据（纠正「三平面」误判）
初次修复误把负载当成 B/G/R 三个平面（`DecodePlanarRle8Frame`：先线性展开再 de-planar 成 BGR），图像仍不可读。改用「纯白像素数」做判据后定论：

- 四种映射模型的白像素数：Model A（三平面 BGR）=0、Model B（**每像素交织 B,G,R**）=**21029**、Model C（行平面）=0、Model D=A=0。
- 原始流中连续 `[255,255,255]` 三元组 = 60433；展开后最常见的彩色三元组 `(132,220,61)` ×4331 = OnePlus 招牌黄绿色，白色 `(255,255,255)` ×21029。
- 结论：交织组内顺序是 **(R,G,B)** 而非 (B,G,R)；白文本只有交织模型能产生，三平面模型一个白像素都没有。
- 参考实现来自仓库内 `reference/MIO-KITCHEN-SOURCE` 的 `logo_gen_decoder.py` / `opsplash.py`（本次会话网络检索工具认证失败，未依赖外部来源）。

## 4. 实现要点
- 文件：`UotanStudio.Firmware/BootSecurity/LogoPartition/LogoPartitionFormat.cs`（生产，+329/−1）、`UotanStudio.Tests/Firmware/LogoPartitionFormatTests.cs`（测试，+180）。
- 布局检测：以「Qualcomm 字段全零 + 合理的帧表」识别新布局，遍历帧表并逐个探测被引用的帧头。
- 解码：线性展开连续 RLE8 流（run 跨像素/平面边界），每 3 分量一组按 (R,G,B) 交织取出，交换 R/B 写入标准 BMP 的 BGR；每 64K 分量检查一次 `CancellationToken`。
- 边界校验：任何 payload 物化前，验证每个 offset、count、解码尺寸都落在容器内且不超过预算（`MaximumPixels` / `MaximumEntryBytes` / `int.MaxValue`），越界帧头与越界 offset 一律拒绝。
- 同步更新相关 XML 注释（类/枚举/解码方法）以反映交织 RGB 语义，而非三平面。

## 5. 提交（master，**未推送**，`ahead 2`）
- `cf742f98` `feat(firmware): support OPPO SPLASH!! logo partitions`（生产代码）
- `594d908b` `test(firmware): cover OPPO SPLASH!! logo partition decoding`（测试：布局区分、帧元数据、像素解码、越界帧拒绝）

两条均为英文 Conventional Commit + 概述，带 `Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 Co-authored-by（手写字 trailer +`-s` 不会重复签名）。只提交自己的两个文件，工作区其余并行改动未被暂存。

## 6. 验证（实测）
- Firmware 定向构建：0 警告 / 0 错误。
- 定向测试 `LogoPartitionFormatTests`：8/8 通过。
- Firmware + Tests 的 `dotnet format` whitespace / style：全部退出 0。
- Release NativeAOT 发布（`dotnet publish UotanStudio.Desktop/UotanStudio.Desktop.csproj -c Release -r win-x64 --self-contained`）：成功。
- 真实 `LOGO.img` 端到端：**59 帧全部精确消费 payload**（示例帧 88020/88020）；白色文本像素 21029（bbox x 335..657 / y 520..1798）、OnePlus 招牌色 `(132,220,61)` 像素 4331、邻域差 h=0.348 / v=0.287（文本边缘平滑、图像可读）。

## 7. 未验证 / 遗留边界
- 全量 `slnx` 构建 / format / 测试门禁当时**未通过**，错误全部来自其他并行会话正在编辑的 `UotanStudio.DD` 与遗留进程文件锁，与本改动无关，按仓库纪律未改：
  - `UotanStudio.DD/Drives/MacOS/MacOpticalDriveScanner.cs` 语法错误（CS1010/CS1012/CS1026/CS1002，中间状态）；
  - `WindowsImapi.cs` / `WindowsOpticalCommand.cs` / `IDiscWriter.cs` 的 FINALNEWLINE；
  - 此前卡住的旧测试进程（`UotanStudio.Tests` PID 23244）锁定 DLL 造成新测试构建失败。
  - 需等并行改动落定、清理遗留进程后重跑全量 slnx 门禁与全量测试。
- 未推送远程。
- 真实 GUI 中打开 logo 图片的视觉效果无自动化覆盖；以像素统计指标作为可读性判据。
