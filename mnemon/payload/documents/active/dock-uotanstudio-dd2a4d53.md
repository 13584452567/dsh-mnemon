---
id: "dd2a4d53-26a7-441f-a5cd-33a091294600"
title: "空文档区被 Dock 折叠：中间留白消失、底部工具组撑满（UotanStudio）"
description: "Dock.Avalonia 12.2.0 比例布局把 IsCollapsable 且 IsEmpty 的文档区折叠，导致中央留白消失、底部工具组撑满并写入坏会话比例；修复为初始文档区 IsCollapsable=false + LeavesRoomForSiblings 丢弃退化比例，含回归测试与和既有 IsCollapsable 文档的分层关系。"
status: "active"
created_at: "2026-11-25T03:13:28.965Z"
updated_at: "2026-11-25T03:13:28.965Z"
content_hash: "db25abcbd1572e5c4bbe878aef207f9e0b893394820ddb7144f020e9eb23a82c"
source_paths:
  - "UotanStudio/Views/Workspace/WorkspaceDockFactory.cs"
  - "UotanStudio/Services/Ui/Workspace/WorkspaceAutoSaveService.cs"
  - "UotanStudio.Tests/Services/WorkspaceDockEmptyDocumentPaneTests.cs"
session_ids:
  - "mnemon-review-v1-1702690b-8ada-4914-af3d-00f10d2afc4f"
memory_body_ids:
  []
---

# 空文档区被 Dock 折叠：中间留白消失、底部工具组撑满（UotanStudio, Dock.Avalonia 12.2.0）

结论先行：**初始文档区必须保持 `IsCollapsable = false`**。这一条与 `d39182fb-c7f8-4c01-a474-f6a90b48927b`（浮动空窗口：把 `IsCollapsable` 交还上游默认值）看似冲突，实际是分层的：除`初始文档区`外，面板与其余停靠区仍应使用上游默认可折叠；只有"静止态的空文档区"要锁成不可折叠。

相关文档：`d39182fb-c7f8-4c01-a474-f6a90b48927b`（IsCollapsable 与 Dock 自动回收）、`c5536ec9-7f7e-481c-9ca0-5dcfeffff436`（Tool 重停靠变文档窗）。

## 根因（实际运行复现，非推测）

初始文档区是一个普通 `DocumentDock`，`IsCollapsable` 取了上游默认 `true`。Dock 的比例布局把"既 `IsCollapsable` 又 `IsEmpty`"的停靠项当作可回收面板：把 0 高度的文档区折叠掉，整个中央列的高度让给相邻的底部工具停靠区；随后 `DocumentsPane=0 / BottomPane=1` 又被写进 `workspace-session.json`，坏状态跨重启存活。

现象因此是"底部终端/输出/设备日志高度异常 + 中间一直空白"。移走会话快照后全新启动仍复现，证明不是旧快照单独造成。

## 修复（提交 `763ff0ce`）

- `UotanStudio/Views/Workspace/WorkspaceDockFactory.cs`（`CreateLayout` 与 `CreateDocumentDock`）：两处都把初始文档区的 `IsCollapsable` 设为 `false`。空文档区是工作区**静止态**，会渲染"未打开任何文档"占位，不应自我退役；只有分栏产生第二个文档区时，才由既有的 `SyncDocumentDocks` / `UpdateDocumentDockCollapsibility` 恢复可折叠。
- `UotanStudio/Services/Ui/Workspace/WorkspaceAutoSaveService.cs`：新增 `LeavesRoomForSiblings`，还原会话比例时丢弃会把同级挤成 0 的退化值（如 `BottomPane=1`），改用布局默认比例 —— 用户已有的坏快照在下次启动后自行恢复。
- 新增回归测试 `UotanStudio.Tests/Services/WorkspaceDockEmptyDocumentPaneTests.cs`（3 条）：断言创建的文档区不可折叠；把某个 pane 钉满整轴的比例被拒绝，可共享的比例被保留。

## 验证与边界

Debug 全量构建 0 警告 0 错误；`whitespace` 与 `style` 双格式门通过；新增 3 条测试 + 既有 5 个 Dock/工作区测试类共 16 条通过；全新启动与"带旧坏快照启动"两种情形均实机截图确认中央留白恢复、底部约占 1/4 高度。

未验证边界：Window/Dock 的真实渲染仍属人工验证，结论来自本机运行与截图，无自动化 UI 断言。

## 后续 agent 注意

若依据"恢复上游默认可折叠"的结论去批量删除 `IsCollapsable = false`，**不要删除初始文档区那一处**，否则本问题会立刻复发；折叠管理只对非静止态的文档区生效。
