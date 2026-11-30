---
id: "64f3cc38-f6a7-41c1-a7c5-a6d9406aa7cf"
title: "投屏切页黑屏真因：BindPresentationHost 空.DataContext 真拆表面（2026-11-19 追踪轮）"
description: "对 9ff08665 修复的追踪：用户复测问题依旧，UOTAN_MIRROR_TRACE 真机 trace 证实页面切换走 `bind next=null` → DetachCompositionVisual 真拆路径，使同 TopLevel 表面复用永远不命中；修复为 ScreenMirrorVideoControl.BindPresentationHost 在 DataContext=null 时改走 ScheduleDetachCompositionVisual（保留表面），真拆仅限换 VM 绑定与文档关闭。构建/测试全绿，待用户手动复验。"
status: "active"
created_at: "2026-11-18T19:39:55.767Z"
updated_at: "2026-11-18T19:39:55.767Z"
content_hash: "57998bf0a77a026d5c35cc8188d4505964f136f495e2179836de139cec4ddc1d"
source_paths:
  - "UotanStudio/Views/Editors/ScreenMirrorVideoControl.cs"
  - "UotanStudio/Views/Editors/ScreenMirrorGpuPresenter.cs"
  - "UotanStudio/ViewModels/Editors/ScreenMirrorViewModel.cs"
  - "UotanStudio/ViewModels/Editors/MirrorExportStallWatcher.cs"
session_ids:
  - "mnemon-review-v1-55c4b7f4-524e-4a26-90a0-32ee947ce2b4"
memory_body_ids:
  []
---

# 投屏切页黑屏真因：BindPresentationHost 空 DataContext 真拆表面（2026-11-19 追踪轮）

接续文档 `9ff08665-7ea9-45b0-8483-32c701dcf0e2`（同 TopLevel 表面复用 + 解码停滞看门狗）。该轮修复交付后用户复测"问题依旧存在"，本轮以用户级环境变量 `UOTAN_MIRROR_TRACE` 抓取真机 trace（写入 `%TEMP%\uotan-mirror-user.log`），定位到上一轮修复失效的真正根因。

## 关键背景约束

用户明确要求：**不使用 computer use，由用户手动验证**；诊断用 trace 环境变量（用户级设置，手动重启应用仍生效）。

## Trace 证据与事件链

真机复现路径：开始投屏 → 切到其他页面 → 切回工作区 → 选投屏标签。trace 显示每次页面切换的事件顺序为：

```
view detach vm=… → control detach → bind next=null → detach core host=… surface=True
… 新视图 attach → attach start … reuse=False → attach ok restored=True（全量重建）
```

多轮切页均重复此模式，且 `attach start … reuse=False` 每次出现——上一轮放宽的复用条件（同 TopLevel + 健康表面）**永远等不到表面**，因为页面切换时旧视图销毁分支已经把表面真拆了。部分 trace 事件（如 `decoded` 冻结、`decode idle`）与看门狗维度相符，但切页黑屏的主链是拆面-重建。

## 真正根因

`ScreenMirrorVideoControl.BindPresentationHost`（修复前）：`DataContext` 变 null（Dock/页面切换重建视图）时走 `DetachCompositionVisual`——与"文档关闭"共用同一清理语义，执行**真拆表面**；随后新视图挂载只能全量重建空白表面 → 黑屏窗口。

## 修复（ScreenMirrorVideoControl.cs，约 143 行起）

`BindPresentationHost` 中：

- 保留：换 VM 绑定（`!ReferenceEquals(next, _boundModel)`）与 presenter 变化时 `DetachCompositionVisual` 真拆；
- **新增**：`next is null || VisualRoot is null` 分支改走 `ScheduleDetachCompositionVisual`（暂停呈现但**保留表面**），不再真拆；
- 真拆路径收敛为：换 VM 绑定与文档关闭（`presenter.Dispose`）。

配合上一轮的同 TopLevel 复用判定，页面切换全程表面存活、最后一帧直接可见，无重建、无黑屏窗口。**验证修复生效的直接 trace 标志：`attach start … reuse=True`（此前永远 `reuse=False`）**。

## 验证状态

- 宿主 + Desktop 构建：0 警告 0 错误；`UotanStudio.Tests.Media` 207 测试：206 过 / 0 失败 / 1 环境跳过。
- 上一轮导致卡死的重画机制（`RepaintRebuiltSurfaceAsync`）仍保持移除状态。
- **真机行为待用户手动复验**（用户手动启动 `UotanStudio.Desktop\bin\Debug\net11.0\UotanStudio.Desktop.exe`）：① 投屏 → 切页 → 回工作区选投屏标签，画面应立即恢复（无帧间隙）；② 最小化/遮挡还原画面持续；③ 关闭投屏文档会话正常停止（真拆仅此时触发）。异常时拉取 `%TEMP%\uotan-mirror-user.log` 分析。

## 工作区纪律

工作区含大量并行改动（交付页、Locale、AdbShellClient、ProjectPersistenceService 等 22 文件），非本任务范围，保持原样；本轮实际只改投屏呈现相关文件。

## 未验证边界

- 复用路径 `reuse=True` 在真机 trace 中尚未回执确认；
- 跨 TopLevel（浮动拆分到不同窗口）全量重建路径未在本轮重新验证；
- 关闭投屏文档时的真拆-释放路径待用户手动确认。

## 源码入口

- `UotanStudio/Views/Editors/ScreenMirrorVideoControl.cs`（BindPresentationHost 修复点）
- `UotanStudio/Views/Editors/ScreenMirrorGpuPresenter.cs`（表面生命周期、复用判定）
- `UotanStudio/ViewModels/Editors/ScreenMirrorViewModel.cs`（解码停滞看门狗）
- `UotanStudio/ViewModels/Editors/MirrorExportStallWatcher.cs`（导出停滞兜底）
