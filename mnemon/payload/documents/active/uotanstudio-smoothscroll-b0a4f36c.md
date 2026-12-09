---
id: "b0a4f36c-f8c2-4da6-8e1f-a872c08f8391"
title: "UotanStudio 平滑滚动：按控件显式启用 SmoothScroll（不替换全局主题）"
description: "SmoothScroll.Avalonia 接入决策与实测证据：全局替换主题会使 AvaloniaEdit 滚动塌缩/ScrollToLine 失效，故改为 ListBox/TreeView 的 smooth-scroll 类作用域样式；含 29 文件改动清单、0 警告构建/8184 测试/桌面窗口定向验证结果，以及 MSB3277 归因（K4os 1.3.9 并行改动）与未跑 NativeAOT 发布的边界。"
status: "active"
created_at: "2026-12-07T14:29:10.511Z"
updated_at: "2026-12-07T14:29:10.511Z"
content_hash: "7482f79a1fb98cbce368178cb8f8644d8d2d9c39490d32fd6bc32c53a52c9722"
source_paths:
  - "Directory.Packages.props"
  - "UotanStudio/UotanStudio.csproj"
  - "UotanStudio/App.axaml"
  - "UotanStudio/Themes/SmoothScrollViewer.axaml"
  - "UotanStudio/Views/Workspace/ProjectExplorerView.axaml"
  - "UotanStudio/Views/Editors/MultiColumnBrowser/MultiColumnBrowserView.axaml"
session_ids:
  - "mnemon-review-v1-823ad1ba-c912-4dd0-a54a-6e57e77b6dca"
memory_body_ids:
  []
---

# UotanStudio 平滑滚动：按控件显式启用，不替换全局 ScrollViewer 主题

记录时间：2026-12-07。目标：让长列表（ListBox / TreeView）具备平滑滚动，同时不得破坏带自有滚动逻辑的控件（重点 AvaloniaEdit）。

## 1. 决策与理由（关键结论）

第一版按 SmoothScroll.Avalonia 包 README 做的**全局**主题替换（在 `App.axaml` 直接把全局 `ScrollViewer` 主题换成 `ScrollViewerSmoothTheme`）在真实桌面窗口中被实测证伪：

- AvaloniaEdit 的滚动区 `Extent` 从约 8952 塌缩到 400；
- `ScrollToLine` 完全失效（编辑器无法定位到指定行）。

因此改为**类作用域显式启用**：全局 `ScrollViewer` 主题保持 Semi 默认不动，只有显式声明 `smooth-scroll` 类的 ListBox / TreeView 把其**内部** ScrollViewer 换成平滑模板。这样 Dock 标签栏、页面级 ScrollViewer、AvaloniaEdit 等自带滚动逻辑的控件全部保持原样。

样式选择器（类作用域穿透到模板内部）：

```xml
<Style Selector="ListBox.smooth-scroll /template/ ScrollViewer">
    <Setter Property="Theme" Value="{StaticResource SmoothScrollViewerTheme}" />
</Style>
<Style Selector="TreeView.smooth-scroll /template/ ScrollViewer">
    <Setter Property="Theme" Value="{StaticResource SmoothScrollViewerTheme}" />
</Style>
```

## 2. 涉及文件

| 文件 | 改动 |
| --- | --- |
| `Directory.Packages.props` | 新增 CPM 版本 `SmoothScroll.Avalonia 12.0.0.15` |
| `UotanStudio/UotanStudio.csproj` | 新增 `PackageReference SmoothScroll.Avalonia` |
| `UotanStudio/Themes/SmoothScrollViewer.axaml`（新增） | 以 Semi 默认 ScrollViewer 主题为 `BasedOn`，仅替换 `Template` 为 SmoothScroll 的 `ScrollPresenter`，并保留 `PART_ScrollBarsSeparator` 选择器 |
| `UotanStudio/App.axaml` | 引入上述 `ResourceInclude`；新增上面两条类作用域样式 |
| 25 处 ListBox / TreeView 的 `.axaml` | 在原有 `Classes` 后追加 `smooth-scroll`（不新增属性），例如 `Classes="key-list smooth-scroll"` |

覆盖的视图目录：`Views/Editors/*`（Arsc/Dtb/FileManager/Manifest/MultiColumnBrowser/Partition/Qcn/RockchipConfig）、`Views/Nodes/NodeEditorView`、`Views/Shell/*`（AvbTool/Device/DiskFlash/KeyManager/NewProject/UsbTree/VisualPluginManager）、`Views/Workspace/*`（AiAssistant/PatchTool/ProjectExplorer/WindowsImageTreeView）、`Views/Delivery/Components/*`。合计 29 个文件改动、+53/−35。

## 3. 验证（实测）

| 检查 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.slnx -c Debug`（先 `dotnet restore ... -p:Configuration=Debug`） | 0 警告 / 0 错误 |
| `dotnet format` whitespace / style `--verify-no-changes` | 均 exit 0 |
| 架构测试 | 45/45 通过 |
| 全量测试 | 8184/8184 通过（1m 24s） |
| 真实桌面窗口定向验证 | ListBox `smooth=yes, extent=10457, offset=400`；TreeView `smooth=yes, extent=2149, offset=400`；AvaloniaEdit `smooth=no, extent=8732, offsetAfterScrollToLine=8044`（滚动正常） |
| 应用启动冒烟 | 启动序列到 `Ready` 正常，日志无资源/XAML 解析错误 |

### 排查记录：32 条 MSB3277 与本次改动无关

中途全量构建出现 32 条 `MSB3277`（共 1012 行警告文本），一度怀疑由新增依赖引起。逐项确认后：

- 警告全部是 `K4os.Compression.LZ4 / LZ4.Streams` 的目标框架冲突，与 Avalonia、SmoothScroll 无关；项目并未直接引用 K4os。
- 根因是同一工作区里**他人并行改动**把 K4os 从 1.3.8 提到 1.3.9，而本机 NuGet 缓存/还原状态不一致；重新 restore 后警告消失，重建为 0 警告。

结论（可复用判据）：本项目里 MSB3277 的成对出现几乎总指向工作区的 K4os 版本与还原缓存不同步，先 `dotnet restore` 复验再怀疑代码。

## 4. 未验证边界

- **未跑 NativeAOT 发布**：按根 `AGENTS.md` 最终验证应包含 `dotnet publish UotanStudio.Desktop -c Release -r win-x64 --self-contained`。本次只新增纯 XAML 主题资源、未改会在 AOT 下触发裁剪分析的代码路径，此前基线为 39 条第三方 trim 警告；若需门禁，需补跑发布并对比该基线。
- **平滑滚动的手感**（惯性曲线、触控板与滚轮差异）是主观体验，自动化无法覆盖，必须人工点选列表确认。
- 未在 ARM64 / LoongArch 等非 Windows 桌面环境验证滚动手感。

## 5. 环境与流程备注

- 工作区存在多人并行改动（`AGENTS.md`、`K4os` 版本、`UotanStudio.Assets/HttpAssetSourceTransport.cs` 等），本次未触碰。
- 临时验证目录（`uotan-smoothscroll-* / uotan-app-verify / ss-src3` 等，位于 `%TEMP%`）已在验证后删除，符合根 `AGENTS.md` 的一次性产物清理要求。
