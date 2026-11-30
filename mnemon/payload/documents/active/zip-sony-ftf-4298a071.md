---
id: "4298a071-8549-42b9-8ca8-be7e74e948d3"
title: "ZIP 固件容器（Sony FTF）路由到固件信息视图：规则顺序、范围收窄与门禁"
description: "UotanStudio 中 .ftf 等 ZIP 固件容器双击后仍进文件管理器的修复：DocumentOpenRegistry 规则插入顺序与排除条件、IsZipFirmwareContainer 的扩展名路径、放宽到全部固件扩展名破坏 TAR 用例的教训、实测样本与全量门禁结果。"
status: "active"
created_at: "2026-11-29T08:00:50.829Z"
updated_at: "2026-11-29T08:00:50.829Z"
content_hash: "a2402f12d2d75da8b295260185fdac0b7759c0b20aebadc9d86fdcbdbb408373"
source_paths:
  - "UotanStudio/Services/Ui/Workspace/Documents/DocumentOpenRegistry.cs"
  - "UotanStudio/Services/Workspace/Documents/DocumentFormatPolicy.cs"
  - "UotanStudio.Tests/Services/DocumentOpenRoutingTests.cs"
  - "UotanStudio.Firmware/VendorFirmware/SonyFtf/SonyFtfFormatHandler.cs"
session_ids:
  - "mnemon-review-v1-8202c949-501b-4261-a6e4-e934049592ec"
memory_body_ids:
  []
---

# ZIP 固件容器（Sony FTF）路由到固件信息视图

## 背景

续 74d6ae20 的修复（u8 魔数字面量多转义使 .ftf 识别失败）。魔数修正后 FormatDetector 已能返回 Sony FTF，但宿主打开文档仍落到文件管理器：双击的真实路径是 DocumentOpenRegistry 的 header 规则表，"ZIP 魔数 → FileSystem" 规则排在固件规则之前，把 .ftf 当成可浏览文件系统镜像，加载时 CPIO 探测抛错。用户要求双击 .ftf 进入固件信息视图（FirmwareInfoViewModel）而非报档案损坏。

## 改动

- 规则顺序（UotanStudio/Services/Ui/Workspace/Documents/DocumentOpenRegistry.cs）：在 "ZIP 魔数 → FileSystem" 之前插入一条 "ZIP 魔数 + 被厂商固件处理器认出 → Firmware"。排除条件：detection.Handler.FormatName 不是 "Android Package (APK)"、扩展名不是 .apk、不是 Harmony 应用包（HAP）、不是 .jar。理由：APK/JAR/HAP 同为 ZIP，由更靠前的应用包规则先认领；该规则只在处理器真的认出格式时才触发，因此普通 zip 不会被误判为固件。
- 扩展名-only 路径（UotanStudio/Services/Workspace/Documents/DocumentFormatPolicy.cs）：新增 IsZipFirmwareContainer，先排除 IsApplicationPackage 再判扩展名，供 header 为 null（未读文件头）的调用方使用，保证两条入口结论一致。
- 范围收窄的教训：最初把判定放宽到"全部固件扩展名"，导致 9 个 TAR 用例（.tar.gz/.tgz）从 FileSystem 变成 Firmware，ArchiveBrowser 相关 34 个用例失败；收窄为仅 .ftf 后 34/34 通过。路由规则应按"被处理器认出的容器实例"触发，不要按扩展名集合放宽。
- 回归测试（UotanStudio.Tests/Services/DocumentOpenRoutingTests.cs）：新增 3 例锁定 .ftf → Firmware、普通 .zip → FileSystem、.apk → Apk，并同时覆盖 extension-only 与 header+detection 两条入口；5/5 通过。

## 实测结果（临时样本目录 D:\Firmware，事后清理临时探针）

| 文件 | 检测结果 | 路由 | 视图 |
| --- | --- | --- | --- |
| 4.1.2_C6603_...Telstra AU.ftf | Sony FTF | Firmware | FirmwareInfoViewModel |
| UPDATE.APP | Huawei update.app | Firmware | FirmwareInfoViewModel |
| 1.ozip / 2.ofp / 4.ops | Oppo Firmware | Firmware | FirmwareInfoViewModel |

其余 60+ 样本（.apk → Apk、.img/.tar/.cpio/.zip → FileSystem、.iso → Hex/Partition）与改动前一致，无回归。

## 门禁结果

- dotnet format whitespace 全量：exit 0；style 全量：exit 0。
- newline 专项：3264 个跟踪文件，0 个末尾多余空行。
- 固件测试：4522/4522 通过，0 失败（此前的 9 个失败随收窄修复）。
- 架构门 30/30、ArchiveBrowser 34/34、路由测试 5/5。
- NativeAOT publish 成功（exit 0）：UotanStudio.Desktop.exe 173,723,648 字节，发布目录 35 个文件。IL2026（Avalonia Dock 的 TypeUtilities.TryConvert）与 Tmds.LibC 加载提示属既有基线。

## 两个踩过的坑

1. FINALNEWLINE 与仓库规则：.editorconfig 为 insert_final_newline = false，400 个已跟踪 .cs 全部以 "}" 结尾、末尾无换行。4 个并行会话的文件以 "}\r\n\r\n" 结尾被判 FINALNEWLINE，需删除末尾 \r\n；第一次按"以 CRLF 结尾"判断写错，结果全部 skipped，按字节尾部核对后才修对。批量修复尽量用统一的去尾换行脚本再跑全量扫描确认。
2. 并行会话干扰：UotanStudio/Services/Harmony/HapSigningService.cs 被另一个会话持续编辑（CS1524/CS1513 语法错误），使最终复跑的全量 publish 失败。成功的那次 publish（exit 0）是在该文件稳定的间隙完成的，与本次改动无关；结论时须把"产物已验证"与"最终复跑被外部改动打断"分开说明。

## 未验证边界

- 未做 GUI 实机双击（需要人工在桌面环境操作），只验证了 ResolveMode/Detect 返回值与视图选择。
- .ftf 已确认路由到 FirmwareInfoViewModel，但未测 815 MB 文件在该视图的加载与渲染耗时。
