---
id: "c5536ec9-7f7e-481c-9ca0-5dcfeffff436"
title: "Dock 工具窗重新停靠变文档窗：根因（Tool 也实现 IDocument）、修复与回归守门（UotanStudio）"
description: "Dock.Avalonia 12.2.0 中 Tool 同时实现 ITool/IDocument，导致 WorkspaceDockFactory.UseDocumentDock 对工具恒判为文档；修复为 ITool/IToolDock 优先判定，附模型级探针证据、回归测试、构建锁文件与 FINALNEWLINE 格式坑、未验证边界。"
status: "active"
created_at: "2026-11-24T14:15:01.686Z"
updated_at: "2026-11-24T14:15:01.686Z"
content_hash: "26f0be161860c06af6433ef219a7e21c26bdad01105119ce7e3c98074f8ffb26"
source_paths:
  - "UotanStudio/Views/Workspace/WorkspaceDockFactory.cs"
  - "UotanStudio.Tests/Services/WorkspaceDockSplitPolicyTests.cs"
  - "UotanStudio/AGENTS.md"
  - ".editorconfig"
session_ids:
  - "mnemon-review-v1-8afadf7d-1d4d-482f-95ea-3673d8732d62"
memory_body_ids:
  []
---

# Dock 工具窗重新停靠变文档窗：根因、修复与回归守门（UotanStudio）

提交：`4379511b fix(workspace): keep a re-docked tool pane a tool pane`（在 `d33c573a` 之后，仓库 master，未推送远程）。

## 症状与历史

- 症状：工具窗（Tool）拖出后重新停靠，会被降级成文档窗（落入 DocumentDock），表现为“工具窗变成文档窗”。
- 更早一次尝试：在 `WorkspaceDockFactory.UseDocumentDock` 中把 `IDocument` 判定提到最前，**无效**；同时配套改动 `MoveDockable` 的重定向，反而改变了拖放落点，用户实测“无法停靠”。该次改动已整体还原。这次回归说明：判定顺序改反（`IDocument` 优先）与工具模型自身语义叠加时，任何“看起来等价”的重排都不改变结果。

## 根因（关键陷阱）

反编译 Dock.Avalonia 12.2.0 后可见 `Dock.Model.Mvvm.Controls.Tool` 同时实现 `ITool` 与 `IDocument`：

```csharp
public class Tool : DockableBase, ITool, IDockable, IControlRecyclingIdProvider, ILocalTarget, IDocument, IMdiDocument, IDockingWindowState
```

因此原有判定 `source is IDocument || target is IDocumentDock` 对**任何工具恒为真**，重新停靠时策略一律要求新建 `DocumentDock`，工具窗被搬进文档区。同理，任何以 `is IDocument` / `is IMdiDocument` 区分“工具 vs 文档”的写法在该 Dock 版本上都不成立；`ToolDock`/`DocumentDock` 分别实现 `IToolDock`/`IDocumentDock`，这两者才是可靠判据。

## 修复

`UotanStudio/Views/Workspace/WorkspaceDockFactory.cs` 的 `UseDocumentDock` 改为工具优先：

```csharp
public bool UseDocumentDock(IDockable source, IDock target, DockOperation operation)
    => source switch
    {
        ITool or IToolDock => false,
        IDocument or IDocumentDock => true,
        _ => target is IDocumentDock
    };
```

要点：`ITool`/`IToolDock` 分支必须排在 `IDocument` 之前；不要改动 `MoveDockable`（上一轮回归就来自那里）。

## 验证方法与证据

- 用真实 Dock 模型（非窗口）跑对照探针，输出每组的 `ok`（分栏是否执行）、`owner`（落点停靠区）与 `becameDoc`（源项是否落入文档区）：
  - 修复前：tool → tool pane `becameDoc=True`；tool → doc pane `becameDoc=True`（都变文档窗）。
  - 修复后：tool → tool pane `becameDoc=False`；tool → doc pane `becameDoc=False`；document → doc pane 行为不变。
- 探针中途暴露过两次“策略返回值与打印不符”的假象，原因都是探针自身的类型判定写错（`is IDocument` 对 Tool 为真）；排障时应先核实 `Tool` 的继承/实现，而不是继续调策略。
- 回归测试新增 `UotanStudio.Tests/Services/WorkspaceDockSplitPolicyTests.cs`（3 条，其中一条专门锁定“Tool 也实现 IDocument”这一陷阱）。此前 `Services` 下没有 Dock 相关测试。
- `dotnet build UotanStudio/UotanStudio.csproj -c Debug`：0 错误 0 警告；定向测试 3 条通过。

## 踩坑记录（下次省时间）

- **构建被运行中的宿主锁文件**：`UotanStudio.Desktop` 运行时锁定 dll，全量 slnx 构建会失败；`UotanStudio.Firmware/obj/**.sourcelink.json` 也会被并行进程占用（`MSB3021`/sourcelink 写入失败）。绕法是只编译目标工程（如 `UotanStudio.Tests`），别把它当作代码错误。
- **新测试文件末尾多一个换行会被仓库格式规范拒绝**：根 `.editorconfig` 是 `insert_final_newline = false`，`dotnet format whitespace --verify-no-changes` 报 `FINALNEWLINE`。修正后用 `git commit --amend` 补进同一提交。
- 新增测试若用 `IDocument` 类型，需 `using Dock.Model.Controls;`（`Dock.Model.Core` 下没有该类型），否则 `CS0246`。

## 未验证边界 / 后续

- **“空白窗口”问题仍未修复**：模型级复现未覆盖真实路径，不应提交未验证的修复。
- Dock 改动没有可靠自动化覆盖，按 `UotanStudio/AGENTS.md` 必须人工确认：工具窗拖出再停靠后保持工具窗、其它停靠操作（文档分栏、Fill、浮动）正常。
- 全量 `UotanStudio.slnx` 构建需关闭运行中的宿主后再执行。
