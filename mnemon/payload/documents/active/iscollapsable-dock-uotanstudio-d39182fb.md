---
id: "d39182fb-c7f8-4c01-a474-f6a90b48927b"
title: "浮动空窗口残留的上游解法：IsCollapsable 与 Dock 自动回收（UotanStudio）"
description: "UotanStudio/Dock.Avalonia 12.2.0 中整面板拖回后残留空白浮动窗口的根因（宿主把面板锁成 IsCollapsable=false，挡住了上游 CollapseDock 回收）与解法：恢复上游默认可折叠、删除全部手动清理（净 −266 行），含探针证据、笔记者与未验证边界。"
status: "active"
created_at: "2026-11-25T00:24:15.836Z"
updated_at: "2026-11-25T00:24:15.836Z"
content_hash: "733d9b6fc32332e7ea42e37f6040a71d1a6eb8b17c0a1abf4930d9ecf11275a3"
source_paths:
  - "UotanStudio/Views/Workspace/WorkspaceDockFactory.cs"
  - "UotanStudio/Views/Nodes/NodeDockFactory.cs"
  - "UotanStudio/Services/Workspace/WorkspacePanelService.cs"
  - "UotanStudio.Tests/Services/WorkspaceDockWindowLifetimeTests.cs"
  - "UotanStudio/AGENTS.md"
session_ids:
  - "mnemon-review-v1-b0c8711c-aa65-4084-983f-c4217adb8008"
memory_body_ids:
  []
---

# 浮动窗口残留 / 空白窗口的根因与上游解法（UotanStudio, Dock.Avalonia 12.2.0）

结论先行：**不要再自己写“回收空窗口”的清理逻辑**。Dock 上游本来就负责这件事（`CollapseDock` 会移除被清空的停靠区并回收其浮动窗口），前提是停靠区**可折叠**（`IsCollapsable = true`，即上游默认值）。宿主曾把每个面板/列都锁成 `IsCollapsable = false`，正是这一点挡住了上游回收，才引出后续三轮手动清理补丁。

相关文档：`c5536ec9-7f7e-481c-9ca0-5dcfeffff436`（Dock 工具窗重停靠变文档窗），该文档把“空白窗口问题仍未修复”列为未验证边界，本文件即对这一边界的收尾。

## 排查路径（关键：先问上游有没有现成机制）

1. 需求是“尽量降低本项目的手动处理，使用上游提供的解决方案”。
2. 反查上游 `DockSettings`：**没有**“自动回收空窗口”开关，也没有对应的折叠开关（`IsActiveAutoFocus` 之类都不是）。
3. 真正的上游机制是 `IsCollapsable` 本身（内部 `CollapseDock`）。宿主历史上为了配合 `SyncDockHierarchy` 的手动列管理，把面板锁成了不可折叠。
4. 把面板交还上游默认值后，手动清理不仅不再需要，反而与上游行为重复。

## 证据（模型级探针，四类“整面板拖回”场景）

`blank` = 残留空窗口数：

```
panes IsCollapsable=false（旧，需手动清理）
  LeftPane -> Main (Fill)            windows=0 blank=1
  LeftPane -> CenterColumn (Left)    blank=1
  BottomPane -> Main (Fill)          blank=1
  LeftPane -> DocumentsPane (Fill)   blank=1

panes IsCollapsable=true（上游默认）
  LeftPane -> Main (Fill)            windows=0 blank=0
  LeftPane -> CenterColumn (Left)    blank=0
  BottomPane -> Main (Fill)          blank=0
  LeftPane -> DocumentsPane (Fill)   blank=0
```

可折叠时 `manualCleanup=True/False` 结果一致（都 `blank=0`），证明手动清理已无增益。

### 附带行为变化（必须知情）

清空的面板会被 Dock 自动从布局中移除，连所属列与分隔条一起：

```
IsCollapsable=false: main=[LeftPane,split,DocumentsPane,split,RightPane]  rightRemoved=False
IsCollapsable=true : main=[LeftPane,split,DocumentsPane]                   rightRemoved=True
```

这正是 `WorkspacePanelService.SyncDockHierarchy` 当初手工实现的效果，两者职责现在重叠。**目前共存无冲突**（`SyncDockHierarchy` 是幂等的，58 条测试全通过）。收敛到纯上游需要删除 `SyncDockHierarchy` 的列插入/移除逻辑、只保留比例恢复与面板重新插入，属于更大的重构，尚未执行。

## 实现（提交 `2af4c336`，净 +7 / −266 行）

- `UotanStudio/Views/Workspace/WorkspaceDockFactory.cs`：移除 7 处 `IsCollapsable = false`（`DocumentsPane`、`RightPaneTop`、`RightPane`、`LeftPane`、`BottomPane`、`WorkspaceCenterColumn`、`WorkspaceRightColumn`）；`RootDock` 上的 `IsCollapsable = false` 保留（根不可折叠是合理的）。注意 `DocumentDock` 的折叠由宿主 `UpdateDocumentDockCollapsibility` 自行管理，改回默认值不影响它。
- `UotanStudio/Views/Nodes/NodeDockFactory.cs`：同步移除 `IsCollapsable = false`；删除手写的 `CloseDockable`/`SafeRemoveDockable`（原先直接把停靠项从 `VisibleDockables` 摘除，绕过工厂的 closing/closed 通知，并在面板独占窗口时留下空窗）；现在等价覆写本身也被删除，直接走基类 `CloseDockable` 的标准流程。
- 删除 `UotanStudio/Views/Workspace/DockWindowLifetime.cs`（114 行辅助类）及全部调用点：`NodeDockFactory`（3 处）、`WorkspacePanelService`（2 处）。
- `UotanStudio.Tests/Services/WorkspaceDockWindowLifetimeTests.cs`：测试改为验证“可折叠面板拖回后窗口被 Dock 自行回收”，断言 `root.Windows` 为空、面板仍在会话快照中；测试布局不再写死 `IsCollapsable = false`。

## 验证

- `dotnet build`：0 错误 0 警告；`dotnet format whitespace` 无告警。
- `UotanStudio.Tests.Services`：58 条全通过（定向 1 条 + 全量 58 条各跑一次）。
- 未自动化覆盖、需人工确认（Dock 无可靠自动化覆盖，见 `UotanStudio/AGENTS.md`）：整面板拖出再停靠、面板隐藏/显示、节点编辑器画布拖出再停靠、收窄右侧面板后布局是否符合预期。
- 提交为本地 master，**未推送**。

## 复用要点

- 遇到“上游控件残留状态/资源”类问题，先枚举上游设置项与内部机制，再考虑自研补丁；本项目曾连出三轮补丁，最终被一行“恢复上游默认值”取代。
- `IsCollapsable = false` 在本仓库是有代价的：它会关闭 Dock 的自动回收。除非有明确理由（如 `RootDock`），不要逐面板锁死。
- 删除代码块时用行号区间批量删容易多切一行花括号，务必修完立刻构建（曾出现 `CS1519 成员声明中的标记“}”无效`）。
