---
id: "341d7114-1212-447d-9988-f1f55ea01b4f"
title: "UotanStudio 随包 MiSans 可变字体修复：字重全部渲染为粗体（2026-11-24）"
description: "根因（usWeightClass 330/630 不在 Avalonia 的 50 步长字重网格）、改为单个 MiSansVF 可变字体并按 wght 轴映射、族名别名 MiSans VF→MiSans 的坑、端到端宽度递增验证与未验证边界。"
status: "active"
created_at: "2026-11-23T21:39:07.042Z"
updated_at: "2026-11-23T21:39:07.042Z"
content_hash: "3d498b98ce6551fdfc71ee5e036e298210260d2d92127bf169d1420aaa7909da"
source_paths:
  - "UotanStudio/Fonts/ZstdEmbeddedFontCollection.cs"
  - "UotanStudio/Fonts/BundledFont.cs"
  - "UotanStudio.Assets/AssetNames.cs"
  - "UotanStudio.Assets/Assets/manifest.tsv"
  - "UotanStudio.Tests/Assets/AssetCatalogIntegrityTests.cs"
  - "tools/compress-embedded-assets.cs"
  - "UotanStudio/AGENTS.md"
session_ids:
  - "mnemon-review-v1-84dbadee-4552-4581-976a-07f2e28bccfa"
memory_body_ids:
  []
---

# UotanStudio 随包 MiSans 可变字体修复：字重全部渲染为粗体（2026-11-24）

## 根因（实测证据）
- 随包的 MiSans 静态字面声明的 `usWeightClass` 是非标准值：Regular 为 **330**，Bold 为 **630**（从 ttf 的 OS/2 表实测）。
- Avalonia 的字重候选查找只按 **50 步长网格**（100/150/…/900）匹配，330/630 都不在网格上（见 Avalonia `FontCollection.TryGetGlyphTypeface` 及 `Typeface(...).Normalize()` 路径）。
- 于是任何字重请求（Normal 400、SemiBold 600 等）都匹配失败，回落到“首个可用字面”，实际是 Bold，导致整个界面正文渲染成粗体；带 `FontWeight` 的大标题（拆窗标题、SplashWindow 标题）最明显。

## 修复方案（已落地）
- **资源层**：`fonts` bundle 只随包可变字形 `MiSansVF.ttf`（`wght` 轴 150–700，默认字面 400），移除 `MiSans-Regular.ttf.zst` / `MiSans-Bold.ttf.zst`；`manifest.tsv` 由仓库脚本 `tools/compress-embedded-assets.cs` 重建，不手改。新增 `AssetNames.Fonts.Variable`。
- **注册层**：`UotanStudio/Fonts/ZstdEmbeddedFontCollection` 重写 `TryGetGlyphTypeface`——把请求字重夹取到 `BundledFont.MinimumWeight`/`MaximumWeight`（150/700），再以 `baseFace.WithVariations(FontVariationSettings.Parse(...))` 克隆可变字形，坐标用 `string.Create(CultureInfo.InvariantCulture, $"wght={wght}")` 构造。
- **族名别名（关键坑）**：可变字体自身声明的字族名是 `MiSans VF`，而 XAML / `FontManagerOptions` 引用的是 `fonts:UotanStudio/MiSans#MiSans`。Avalonia 要求族名精确匹配，所以在注册时补注册 `MiSans` 别名，既有引用继续有效。
- **配套**：`BundledFont` 增加轴边界常量；压缩脚本的精确载荷映射；字体完整性测试改为校验单可变字形（并改用明确的 sfnt 版本校验，避免 `"\\0"` 被解析成 `"0"` 的断言笔误）；同步更新 `UotanStudio/AGENTS.md`、`UotanStudio.Assets/Assets/README.md`、`UotanStudio.Assets/README.md` 中旧的 Regular/Bold 描述。

## 验证（真实程序集端到端）
无头 Avalonia（`SetupWithoutStarting()`）加载构建产物，探针程序集名取 `UotanStudio.Benchmarks` 以借 `InternalsVisibleTo` 访问 internal 类型，测量同一文本的排版宽度：

```
reference = fonts:UotanStudio/MiSans#MiSans
weight=Light     face=MiSans VF width=261.94
weight=Normal    face=MiSans VF width=267.02
weight=Medium    face=MiSans VF width=272.76
weight=DemiBold  face=MiSans VF width=278.45
weight=Bold      face=MiSans VF width=284.14
```

宽度随字重单调变化，证明 `wght` 真正参与渲染，而非全部落到同一字面。

- `UotanStudio` 项目与测试宿主构建：0 警告 0 错误（期间修复了一处 `CS8765` 可空性重写签名警告，仓库禁止新增警告）。
- `UotanStudio.Tests.Assets` 43/43 通过；`UotanStudio.Tests.Architecture` 30/30 通过。
- `dotnet format` whitespace 与 style 均为 exit 0（注意仓库 `insert_final_newline=false`，文件尾多一个换行会报 `FINALNEWLINE`）。
- `tools/compress-embedded-assets.cs -- --check`：manifest 一致。

## 未验证边界
- **未做人工界面验证**：`UotanStudio/AGENTS.md` 要求 Dock/XAML 渲染改动必须人工确认；需在应用内重点看正文、拆出的浮窗标题、SplashWindow 标题。
- 未执行 NativeAOT Release 发布门（根 AGENTS.md 要求合并前补跑）。
- 期间曾误判为 Dock 模板问题、加过 `ToolChromeControl` 样式，已完全回滚，`App.axaml` 无残留。

## 复用提示
- 排查“字重不生效/全粗体”时，先读随包字形的 `usWeightClass` 与 `fvar` 轴，再对照 Avalonia 的 50 步长字重网格。
- 换用可变字体时必须核对字体内部族名（如 `MiSans VF`）与 `fonts:...#FamilyName` 引用是否一致，否则注册成功但解析失败。

相关文档：UotanStudio 内嵌资源 zstd 压缩可行性评估（2026-10-24），id ccc1063c-92f3-4a7b-98cf-bc921c0c4b23（当年字体压缩与 Avalonia 12 字体原型的可行性验证）。
