---
id: "74d6ae20-3ccb-4e01-9f84-c681c70fc030"
title: "Sony FTF 无法识别：u8 魔数字面量多转义与守卫测试盲区"
description: "UotanStudio 中 .ftf 被当作损坏档案的根因链（u8 魔数字面量写成双反斜杠导致 CanHandle 恒 false、APK 抢占、CPIO 探测抛错）、修复、守卫测试加固与实测验证；含全量构建受阻的边界说明。"
status: "active"
created_at: "2026-11-29T06:23:46.356Z"
updated_at: "2026-11-29T06:23:46.356Z"
content_hash: "de7491376997692b5e82fecfbc4f84eb2990c41d39c2cb28fa7b61aa918025a6"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/SonyFtf/SonyFtfFormatHandler.cs"
  - "UotanStudio.Tests/Firmware/Architecture/U8LiteralByteSemanticsTests.cs"
  - "UotanStudio/Services/FileManagement/ImageBrowserSession.Loading.cs"
session_ids:
  - "mnemon-review-v1-a45b83e8-1353-42de-8d6f-d5fed10d0198"
memory_body_ids:
  []
---

# Sony FTF 无法识别：u8 魔数字面量多转义一层与守卫测试盲区

## 症状链

用户报告打开 `D:\Firmware\4.1.2_C6603_10.1.A.1.350_Telstra AU.ftf` 时不是固件容器提示，而是 CPIO/TAR 探测抛 `Unknown archive format`（显示为档案损坏类异常）。文件本身完好。

故障链逐层：

1. `SonyFtfFormatHandler.CanHandle` 用 `HeaderProbe.ProbeMagic(filePath, 4, 0, "PK\\x03\\x04"u8)` 校验 ZIP 魔数。
2. `u8` 字面量**不做转义解释**：该写法实际是 10 个字符 `P K \ x 0 3 \ x 0 4`，永远不会匹配 `50 4B 03 04`，所以 `CanHandle` 恒为 `false`。
3. `FormatDetector.Detect` 因此跳过 FTF 处理器，APK 处理器用正确的 `PK\x03\x04` 抢占了同一文件（返回 `Android Package (APK) / ValidatedStructure`）。
4. `ArchiveBrowser.SupportsPath` 靠 ZIP 魔数嗅探认为可浏览，把 `.ftf` 送进 `LoadCpio`，CPIO/TAR 探测器抛异常。
5. 宿主侧 `UotanStudio/Services/FileManagement/ImageBrowserSession.Loading.cs:216` 的“这是固件容器，先用解包动作”守卫依赖 `Detect` 返回 Sony FTF，同样失效，于是异常直接冒泡到界面。

关键点：**两层拦截都依赖同一个探测结果**，单点字面量错误即可让两层同时失效，且表现为“文件损坏”而非“识别失败”，容易误导排查方向。缺陷自提交 `76e6df9e` 引入后一直未被发现。

## 修复

- `UotanStudio.Firmware/VendorFirmware/SonyFtf/SonyFtfFormatHandler.cs`：`"PK\\x03\\x04"u8` → `"PK\x03\x04"u8`（真正的 4 字节魔数）。
- `UotanStudio.Tests/Firmware/Architecture/U8LiteralByteSemanticsTests.cs`：原守卫只能发现“宽于一个字节的转义”（`\xD0`、`\u00D0` 之类），看不到 `\\x` 双反斜杠写法。新增 `ReadEscapedBackslashEscapes`（识别 `\\x` / `\\u` / `\\U` 三连序列）并接入仓库全量扫描，同时为重载断言补了正反用例。全仓库 5022 个 `.cs` 中仅此一处违规。

## 验证（实测）

- `Detect`：修复前 `Android Package (APK)`，修复后 `Sony FTF`（`ExtensionOnly` / `extension:ftf`）；`ftf.CanHandle` `False` → `True`。
- `ReadMetadata`：`Sony FTF bundle with 12 SIN images and 13 files.`，`Container=ZIP`，`EntryCount=13`，`SinCount=12`。
- `Unpack`：13 个文件全部写出，`kernel.sin` 头部 `03 53 49 4E`（有效 SIN 魔数）；临时目录事后删除。
- `dotnet build UotanStudio.Tests/UotanStudio.Tests.csproj --nologo -c Debug`：0 警告 0 错误；`U8LiteralByteSemanticsTests` 2/2、固件架构测试 55/55 通过。

## 未验证 / 边界

- 全量 `UotanStudio.slnx` 构建在本次会话内未能通过，原因与本次改动无关：另一个并行会话在 14:16 改坏了 `UotanStudio.Net/Agc/AgcClient.cs`（第 469–470 行 `using (document)` 后直接跟声明，报 6 个 CS1023/CS0103）。14:13 的全量构建为 0 错误；未修该文件，也未重跑全量构建、`dotnet format` 与 Release NativeAOT publish。
- 未在 GUI 里手动点击验证“打开 .ftf 提示解包”的最终呈现，只验证了 `Detect` 返回值与解包链路。

## 可复用结论

- 依赖魔数嗅探的格式处理器，其 u8 魔数字面量一旦多转义一层，会同时击穿“处理器识别”和“宿主守卫”，最终伪装成损坏档案。排查此类问题时先打印 `Detect` 的真实返回，再看宿主守卫条件。
- 守卫测试要覆盖两类违例：宽于一个字节的转义（`\xD0`），以及被转义的反斜杠后跟转义形式（`\\x`）。后者在 `u8` 字面量里是完全合法的编译产物，只有语义扫描才能发现。
