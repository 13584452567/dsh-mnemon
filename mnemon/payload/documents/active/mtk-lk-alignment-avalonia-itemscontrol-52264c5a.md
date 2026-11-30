---
id: "52264c5a-1d2a-4a35-94d4-b7ee36875b41"
title: "MTK LK 条目链 alignment 推进与 Avalonia ItemsControl 子元素叠放"
description: "真实 lk.img 条目链按头部 alignment 对齐推进的根因与规则、合成测试镜像须复刻对齐布局、Avalonia ItemsControl 直接子元素叠放的正确 ItemTemplate 模式、未验证主题资源的排查方式，以及并行会话打断全量构建时的分项目验证流程。"
status: "active"
created_at: "2026-11-26T15:21:43.769Z"
updated_at: "2026-11-26T15:21:43.769Z"
content_hash: "5be7ea4e32bd1a433077d5720adc21c2466d64d65ecf332f6cbb6300f99d772b"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/LkImageReader.cs"
  - "UotanStudio.Tests/Firmware/MtkTestImageBuilder.cs"
  - "UotanStudio.Tests/Firmware/MtkLkPreloaderTests.cs"
  - "UotanStudio/Views/Editors/MtkPreloaderView.axaml"
  - "UotanStudio/ViewModels/Editors/MtkPreloaderViewModel.cs"
  - "UotanStudio/Views/Editors/LkImageView.axaml"
  - "UotanStudio/Views/Editors/ElfInfoView.axaml"
session_ids:
  - "mnemon-review-v1-49cf586b-9f3d-4bb5-b2fa-74f18ce10da1"
memory_body_ids:
  []
---

# MTK LK 条目链按头部 alignment 推进，Avalonia ItemsControl 子元素叠放（2026-11-26）

两项根因修复的可复用结论，来自对真实 `lk.img` 与 Avalonia 视图结构的调查。相关既有文档：`f0233a48-2cad-49a3-8809-f065d4ffb441`（同一区域的 MTK LK 测试镜像契约与全量验证记录）。

## 1. LK 条目链必须按每个头部的 `alignment` 对齐推进

症状：真实 `lk.img` 解析时报 `The LK entry header magic is invalid`。

根因：条目并非紧接排布。文件头本身合法（`magic=0x58881688`、`name=lk`、`hdrSize=512`、`extMagic=0x58891689`、`alignment=0x10`、`isLast=0`）。首个 `lk` 负载 `dsize=1220844` 从偏移 512 开始，结束后下一头部在 **1221360** 而非常规推算的 `512+1220844=1221356`，即中间有 4 字节填充。原实现直接用"数据偏移 + 数据长度"定位下一头部，读到的是填充零字节，因此 magic 校验失败。

规则：下一头部位置 = `AlignUp(headerOffset + hdrSize + payloadSize, header.alignment)`；`alignment <= 1` 时退化为紧接排布。实现位于 [LkImageReader.cs](UotanStudio.Firmware/VendorFirmware/MediaTek/Lk/LkImageReader.cs)。

真实镜像按该规则可完整解析 6 个条目且全部落在文件范围内（1326464 字节）：

```text
lk (1220844) → cert1 (1709) → cert2 (957) → lk_main_dtb (97185) → cert1 (1709) → cert2 (957, isLast)
```

推论（测试侧）：合成测试镜像必须复刻同样的 16 字节对齐布局，否则结构缺陷在测试中不可见；见 [MtkTestImageBuilder.cs](UotanStudio.Tests/Firmware/MtkTestImageBuilder.cs) 与 [MtkLkPreloaderTests.cs](UotanStudio.Tests/Firmware/MtkLkPreloaderTests.cs)。

## 2. Avalonia `ItemsControl` 的直接子元素会全部叠放在原点

症状：preloader 视图四行字段文字重叠。

根因：`ItemsControl` 只把 `Items` 当作数据源，XAML 中直接书写的子元素会各自被测量并叠放在同一位置——与默认面板是否为 `StackPanel` 无关（Avalonia 默认面板本就是 `StackPanel`，所以"缺面板"不是此处的真凶）。对照可正常工作的 [ElfInfoView.axaml](UotanStudio/Views/Editors/ElfInfoView.axaml) 可见正确写法。

正确模式：视图声明 `ItemsSource="{Binding Fields}"` + `ItemsControl.ItemTemplate` 内的 `DataTemplate`，每行由 ViewModel 集合驱动（本任务新增 `Fields` 与 `PreloaderFieldRow`，语言切换时重建集合）。见 [MtkPreloaderView.axaml](UotanStudio/Views/Editors/MtkPreloaderView.axaml)、[MtkPreloaderViewModel.cs](UotanStudio/ViewModels/Editors/MtkPreloaderViewModel.cs)。

配套教训：

- 不要引入仓库中未被使用过的主题资源名（如 `SystemFillColorCautionBrush`），改用已验证存在的资源（`SemiColorWarning`、`SemiColorDanger`、`LogErrorBrush`）。用 grep 全仓确认资源实际被引用再使用。
- 同一视图家族要同时排查同类叠放：LK 视图分类列表的 `ItemsControl` 需要显式 `ItemsPanel`（`StackPanel`），见 [LkImageView.axaml](UotanStudio/Views/Editors/LkImageView.axaml)。
- `Assert.Single(x.Where(...))` 会触发 `xUnit2031`；改用接受过滤谓词的 `Assert.Single` 重载。

## 3. 并行会话打断全量构建时的验证边界

工作区允许并行功能改动，全量 `dotnet build UotanStudio.slnx` 常被无关文件阻塞。本次依次撞到：`FlashViewModel.Unisoc.cs` 缺 `FolderPickerOpenOptions`（并行编辑中途删了 `using Avalonia.Platform.Storage;`，随后自愈）、`SerialTransport.cs` 缺少 `ICommTransportZeroLengthWrite` 成员而接口文件尚未生成。

处理原则（已验证可行）：

1. 先用 `git status` 与文件 mtime 判断错误文件是否正被并行写入；`git diff` 确认它不在自己的改动集合内。
2. 不修改、不回退他人改动，改为只构建与测试自己涉及的项目（如 `UotanStudio.Firmware` 与 `UotanStudio.Tests`），并单独报告这一边界。
3. 最终全量验证需等并行改动落定后重跑，不能把局部通过写成全量通过。

本任务实测：`UotanStudio.Firmware` 构建 0 错误 0 警告；`MtkLkPreloaderTests` 12/12 通过；`dotnet format` whitespace 与 style 均通过。

## 未验证边界

界面重叠修复依据布局结构分析确定，未做真实窗口点击验证；全量 `slnx` 构建、NativeAOT 发布与真机验证均未在本次执行。
