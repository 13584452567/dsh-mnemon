---
id: "ad3b99ef-bb60-4f19-85a1-c5c3c38d7c9f"
title: "UotanStudio 文件关联格式专属图标替换实现（2026-11）"
description: "按扩展名区分的系统/应用内图标替换：9 张 PNG→ICO 资产、FileAssociationService 映射、ExplorerIconCatalog/AppIcon 视图加载、可空解析器的回退取舍，以及定向测试与未验证边界。"
status: "active"
created_at: "2026-11-26T15:21:16.423Z"
updated_at: "2026-11-26T15:21:16.423Z"
content_hash: "2e718c0d95e645aedb161d383ed905f6d1c8b5387334885b4cf3c5843d4faf74"
source_paths:
  - "UotanStudio/Services/FileAssociationService.cs"
  - "UotanStudio/ViewModels/Workspace/ExplorerIconCatalog.cs"
  - "UotanStudio/Views/Controls/AppIcon.cs"
  - "UotanStudio.Tests/Services/FileAssociationServiceTests.cs"
session_ids:
  - "mnemon-review-v1-2767edee-05f1-48e2-9734-087346a4f85a"
memory_body_ids:
  []
---

# UotanStudio 文件关联格式专属图标替换实现（2026-11）

把系统文件关联与应用内资源管理器/对比视图的单一 `uotan.ico`，替换为按扩展名区分的专属位图图标（apk/arsc/dex/hap/log/prop/qcn/rc/img）。相关但不覆盖本文：文件关联的单实例转发与冷启动优化见 `59bde357-6bc5-4df9-aee7-f0393d7818ed`（同样改动 `FileAssociationService.cs`，但聚焦启动链路，不含图标映射）。

## 来源与资产

- 从 `D:\Download\图标 (1).zip` 提取 9 张 PNG，按文件名映射为 `apk/arsc/dex/hap/log/prop/qcn/rc/img`。压缩包内中文名图片（实际为 `光盘.png`）按用户指示作为 `IMG.png` 处理，映射为 `img` 图标——图案映射完全依据文件名，未经肉眼确认。
- 生成 9 个多分辨率 ICO（16/24/32/48/64/128/256），放入 `UotanStudio.Desktop/Assets`，供注册表 `DefaultIcon` 引用；原 PNG 放入 `UotanStudio/Assets` 作为 Avalonia 内嵌资源。结构校验：ICO 头合法、PNG 尺寸 176×176。

## 代码落点

- `UotanStudio/Services/FileAssociationService.cs`：新增扩展名→图标映射；`BuildSpecs` 为每个关联格式指定自己的 ICO。
- `UotanStudio/ViewModels/Workspace/ExplorerIconCatalog.cs` 与 `UotanStudio/Views/Controls/AppIcon.cs`：资源管理器树、对比视图等应用内视图加载对应 PNG 位图；位图加载失败时回退原有矢量图标。
- `UotanStudio.Tests/Services/FileAssociationServiceTests.cs`：新增映射、`BuildSpecs` 图标选择、视图解析的定向测试。

## 关键设计取舍：回退不能当成"专属图标"

最初 `IconFileFor` 把未知扩展名一律回退到 `img.ico`，`BuildSpecs` 因此正常；但定向测试 `Resolve_FormatExtension_UsesBundledFormatIcon` 捕获到真实缺陷：这个回退让**每个**未知扩展名在应用内都像是拥有专属图标（`FormatIconName(".uotan")` 返回 `"img"`），覆盖了它们本应保留的 Iconica 矢量图标。

修法：新增**可空**的图标名解析器，只有显式映射的格式才返回图标名；`ExplorerIconCatalog.FormatIconName` 改用该解析器，未映射扩展名返回 `null` 并继续使用原有矢量图标。系统注册表的 `DefaultIcon` 仍保留 `img.ico` 回退（未映射格式需要一个具体图标文件），两层回退语义不同，不可混用。

## 验证结果

- 全量 Debug 构建：0 警告、0 错误。
- 定向测试 `FileAssociationServiceTests`：14/14 通过；架构门禁：30/30 通过。
- `dotnet format` whitespace 与 style 检查：均通过。

## 未验证边界

- 系统外壳图标与界面实际显示需运行程序验证：注册表只在设置页"应用文件关联"或启动时刷新；GUI 图标需打开资源管理器/对比视图肉眼确认。
- 本模型无法预览图片，图案映射完全依据文件名。
- 过程中初次构建失败来自另一并行会话新增的 `ICommTransportZeroLengthWrite.cs`（Comm 暂不可编译）及残留测试进程 PID 20004 占用测试输出 DLL；两者随后消失，最终全量构建通过，未改动那些无关文件。
