---
id: "1bf89e81-6efe-404a-ad72-e9191788817d"
title: "资源管理器展开状态“空即丢失”缺陷复盘（UotanStudio）"
description: "Root cause: CaptureExpandedPaths 返回空列表而非 null，捕获/还原两侧的 Count:>0 门控把“全部收起”当“无数据”，旧值覆盖导致展开状态永不落盘；修复为仅 null 才回退，附测试与验证边界。"
status: "active"
created_at: "2026-12-01T14:20:31.732Z"
updated_at: "2026-12-01T14:20:31.732Z"
content_hash: "6023259c5690aaca687b35241c1d2f02bd7c27347b91b5b784cf5a35d62653dd"
source_paths:
  - "UotanStudio/Services/Ui/Projects/ProjectOperationsService.cs"
  - "UotanStudio/ViewModels/Workspace/ProjectExplorerViewModel.cs"
  - "UotanStudio.Tests/Services/ExplorerExpansionStateTests.cs"
  - "UotanStudio/AGENTS.md"
session_ids:
  - "mnemon-review-v1-40dcd5aa-d59e-4d7a-97b3-3e9427e1fdc4"
memory_body_ids:
  []
---

# 资源管理器展开状态“空即丢失”缺陷复盘（UotanStudio）

对既有实现文档 [dcf19c6b]（窗口几何 / 展开状态持久化）的**纠错与补充**：那份文档记录的“捕获失败时保留旧值”在本轮被证明被错误地实现成了“捕获到空集合时也保留旧值”，从而让“全部收起”这一合法状态永远无法落盘。

## 1. 现象

解决方案管理器的展开/收起状态在关闭并重开后不生效（尤其“全部收起后保存，重开又变回旧的展开形状”）。

## 2. 链路本身是对的

链路完整：`ProjectExplorerViewModel.CaptureExpandedPaths()` → `ProjectOperationsService.CaptureSolutionState()` 写入 `SolutionSnapshot.State["explorer"]` → 树重建后 `RestoreExpandedPathsAsync` 逐条展开。

排查中已排除：时序（还原在 `ProjectContextChangedMessage` 之后）、绑定（`ProjectExplorer` 只在 `WorkspaceDockFactory` 赋值，且会话切换链路正常）、算法（路径规范化与惰性加载正确）、根目录不一致（`ProjectContextService.RootDirectory` 与树根一致）。这些方向都有测试覆盖，不是问题所在。

## 3. 根因：两端都把“空列表”当成“没有数据”

`CaptureExpandedPaths()` 在所有文件夹都收起时返回**空列表**（不是 `null`；`null` 只在无解决方案根时出现）。

- **捕获侧**：原条件 `CaptureExpandedPaths() is { Count: > 0 }`。空列表不匹配，于是落入 `else` 分支，把 `_session.SolutionState` 里的**上一次旧值写回**——全折叠状态永远存不进去。
- **还原侧**：同一 `Count: > 0` 门控，空数组直接跳过，无法还原“全部收起”。

两处叠加使状态在任何“先被清空”的路径（最典型是树重建）后都被旧值覆盖，表现为持久化整体失效。提交 `f26f6940`（feat(host): keep the project explorer expansion in the solution file）的意图是“**没有绑定资源管理器时**保留旧值”，实现却写成了“**有资源管理器但没有展开项时**也保留旧值”。

## 4. 修复（`UotanStudio/Services/Ui/Projects/ProjectOperationsService.cs`）

1. 捕获：`ProjectExplorer is { } explorer && explorer.CaptureExpandedPaths() is { } expanded` → 只要有 explorer 实例就写入真实捕获结果（含空数组）；仅 `ProjectExplorer` 为 `null` 时才回退旧值。
2. 还原：去掉 `Count: > 0`，空数组也进入还原路径（`RestoreExpandedPathsAsync` 对空列表是安全空操作，正好表示“全部收起”）。
3. 还原从裸 `_ = model.RestoreExpandedPathsAsync(...)` 抽成带异常记录的 `RestoreExplorerExpansionAsync`，不再静默吞异常。

diff 共 2 文件、+70/−6，语义改动之外无其他重构。

## 5. 可复用规则

- **`null`（无数据源）与空集合（合法的“无内容”）必须分开判断**。`{ Count: > 0 }` 模式串起两者会静默丢状态：既不报错也不写日志，最难排查。
- 状态捕获用 `is { } x`（仅排除 `null`），把“空”交给下游语义处理；只有数据源本身不可用时才回退旧值。
- fire-and-forget 的还原路径应有异常记录，否则失败只表现为“看起来没生效”。
- 用户可见 UI 状态（Dock/XAML 相关）的最终验收仍需人工：展开几层 → 全部收起 → 保存 → 关闭重开。

## 6. 验证（实测）

| 检查 | 结果 |
| --- | --- |
| `dotnet build UotanStudio.Tests` | 成功，0 警告 0 错误 |
| `--filter-class ExplorerExpansionStateTests` | 5/5 通过（新增 2 例：全折叠捕获返回空列表而非 null；空列表还原不改动树） |
| `dotnet format` whitespace / style（改动文件） | 均 exit 0 |

**未验证边界**：真实界面上的展开/收起点击与关闭重开无自动化覆盖；按 `UotanStudio/AGENTS.md`，触摸 Dock/XAML 的改动需人工验证。本轮未执行 NativeAOT publish；全量 slnx 构建与 format 全量校验未在本轮最终执行（只跑了改动范围）。

## 7. 相关文件

- `UotanStudio/Services/Ui/Projects/ProjectOperationsService.cs`（捕获/还原两侧语义）
- `UotanStudio/ViewModels/Workspace/ProjectExplorerViewModel.cs`（`CaptureExpandedPaths` / `RestoreExpandedPathsAsync`）
- `UotanStudio.Tests/Services/ExplorerExpansionStateTests.cs`（新增测试）
- `UotanStudio/AGENTS.md`（`State` 只写 `delivery`/`panels`/`explorer` 的约定）
