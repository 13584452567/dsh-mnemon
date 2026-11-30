---
id: "ac452cac-7cc9-4286-96b2-60f6b5e08008"
title: "UotanStudio 代码编辑器语法高亮补全（Tint 语法接线与自建 tmLanguage）"
description: "Tint/TextMate 语法接线完成记录：启用内置语法、新增 dts/toml/asm-x86 三份自建语法及许可、生成器类名与命名空间事实、30 语言/49 扩展名/34 语法与 AOT 实测结果、.m/.mm 与 Kotlin 近似着色等剩余边界。"
status: "active"
created_at: "2026-11-26T10:30:32.954Z"
updated_at: "2026-11-26T10:30:32.954Z"
content_hash: "cbe9c9b33c84f3dadf14ede75477043278a094db0324d2a482f253076051aa46"
source_paths:
  - "UotanStudio/UiAbstractions/SyntaxLanguageRegistry.cs"
  - "UotanStudio/Views/Controls/CodeEditor.cs"
  - "UotanStudio/Views/Controls/TintSyntaxColorizer.cs"
  - "UotanStudio/Views/Controls/Syntaxes/dts.tmLanguage.json"
  - "UotanStudio/Views/Controls/Syntaxes/toml.tmLanguage.json"
  - "UotanStudio/Views/Controls/Syntaxes/asm-x86.tmLanguage.json"
  - "UotanStudio/Views/Controls/Syntaxes/THIRD-PARTY-NOTICES.md"
  - "UotanStudio/UotanStudio.csproj"
  - "Directory.Packages.props"
session_ids:
  - "mnemon-review-v1-160cb80d-c8db-4538-b337-a29bf331cd35"
memory_body_ids:
  []
---

# UotanStudio 代码编辑器语法高亮补全（Tint / TextMate 语法接线）

完成时间：2026-11-26（本地）。目标：让编辑器的语言下拉、扩展名映射与语法分词三者一致，消除"语言可选但无语法"的落空分支。

## 1. 变更范围

接线 Tint 已内置但此前未启用的语法（约 20 个语言 id）：`python` `javascript` `typescript` `java` `kotlin` `go` `rust` `ruby` `php` `swift` `sql` `css` `scss` `html` `powershell` `batch` `dockerfile` `groovy` `objective-c` `diff`。

涉及文件：

- `Directory.Packages.props`（Tint 相关包版本）
- `UotanStudio/UiAbstractions/SyntaxLanguageRegistry.cs`（语言列表 + 扩展名映射，扩展名从 11 个扩到 49 个）
- `UotanStudio/UotanStudio.csproj`（语法文件作为 Tint 生成器输入）
- `UotanStudio/Views/Controls/CodeEditor.cs`（映射表扩展）
- `UotanStudio/Views/Controls/TintSyntaxColorizer.cs`（新增）
- `UotanStudio/Views/Controls/Syntaxes/`（新增目录：`dts.tmLanguage.json`、`toml.tmLanguage.json`、`asm-x86.tmLanguage.json`、`THIRD-PARTY-NOTICES.md`）
- `UotanStudio/Views/Controls/DeliveryOutputView.axaml`（删除无效的 `Language="plaintext"`）

顺带修正：`shell` → `shellscript`（VS Code 合法 id，`.sh` 此前一直无高亮）；补充 `.hpp/.hxx/.inl/.ipp`、`.mts/.cts`、`.xhtml`、`.markdown`、`.rake` 等扩展名。

## 2. 自建语法与来源

| 文件 | scope | 来源与许可 |
| --- | --- | --- |
| `dts.tmLanguage.json` | `source.dts` | 取自 VS Code 扩展 `plorefice.devicetree`（MIT），覆盖 `.dts/.dtsi/.dtso` |
| `toml.tmLanguage.json` | `source.toml` | 按 TOML 1.0 自写（Tint 不内置，未复制上游文件） |
| `asm-x86.tmLanguage.json` | `source.asm.x86` | 自写，GAS/Intel/NASM 三种写法，覆盖 `.asm/.inc` |

DTS 那份在上游基础上做了改进：补 `dtso` 扩展名、增加预处理器指令与属性名匹配、把上游错标为 `*.go` 的括号作用域纠正为 `*.dts`。完整 MIT 原文写在 `UotanStudio/Views/Controls/Syntaxes/THIRD-PARTY-NOTICES.md`。

## 3. 关键实现事实（可复用）

- 语法的类名由**文件名**决定（`dts.tmLanguage.json` → `DtsGrammar`），且生成器把类放在**项目默认命名空间**下（本仓库为 `UotanStudio`）。直接用全局命名空间的测试程序引用 `DtsGrammar` 会得到 CS0103。
- 生成产物形如 `<Namespace>.<Name>Grammar.g.cs`，类为 `internal sealed partial class ... : Tint.Grammars.IGrammarSource`，含 `GrammarInfo`（LanguageId + FileExtensions）与 `Instance` 单例。
- Tint 生成器在**构建期校验每个正则**，非法正则会变成编译错误——因此"能构建"即等价于"正则全部合法"。
- 写临时验证程序时不要在同一个 Program.cs 里混用命名空间前缀与顶级语句（会引发 CS1022/CS8803 一片报错）；改用完全限定的内部类名。

## 4. 验证结果（实测）

| 检查 | 结果 |
| --- | --- |
| 下拉栏 30 个语言逐一有语法 | 30/30，missing = 0 |
| 49 个扩展名解析到有效语法 | 49/49 |
| 34 个映射语法实际分词 | 34/34 产出彩色 token |
| `.dts` 实测 | 83 tokens / 39 彩色 |
| `.toml` 实测 | 106 tokens / 47 彩色 |
| `.asm.x86` 实测 | 51 tokens / 26 彩色 |
| `dotnet build UotanStudio.slnx -c Debug` | 0 错误（2 个既有 xUnit1051 警告） |
| `dotnet format` whitespace + style | 通过 |
| 架构测试全量 | 30/30 通过 |
| NativeAOT `-c Release -r win-x64` | 成功，产物 164.3 MB，零 Tint/语法相关警告 |

一次性验证产物（临时工程、`artifacts/tint-*`）已按仓库约定清理，未留在仓库内。

## 5. 已知边界与后续项

- **仍未覆盖的扩展名**：`.vue` `.svelte` `.cmake` `.pro` `.vbs` `.gradle` `.m`/`.mm` `.txt`——均以纯文本打开，不影响编辑。
- **`.m`/`.mm` 遗漏**：`objective-c` 语法已接但 `GetLanguageId` 未映射这两个扩展名（待补，一处小改动）。
- **`kotlin` 复用 `source.java`**：Tint 无 Kotlin 语法，Java 语法对 Kotlin 是近似着色（关键字/字符串正确，`fun`/`val` 等不识别）；如需精确需另写语法。
- **未做真实窗口目视验证**：验证止于 tokenizer/颜色数据层与 AOT 产物，未启动 GUI 实际看图。按仓库约定，XAML 渲染相关改动应人工打开 DTS/TOML/ASM 文件确认观感。
