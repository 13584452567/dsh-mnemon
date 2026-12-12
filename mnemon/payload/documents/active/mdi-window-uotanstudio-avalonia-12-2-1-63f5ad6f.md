---
id: "63f5ad6f-bb81-45e3-8bde-7614d9678c1c"
title: "移动端单窗口 MDI 化与去 Window 化可行性评估（UotanStudio / Avalonia 12.2.1）"
description: "21 个 Window 派生类的结构性归类、UiWindowService 改造杠杆、Avalonia 12.2.1 承载机制反射实测（OverlayLayer/Popup 存在、EmbeddableControlRoot 缺失）、L1/L2/L3 模态分层与 ShowDialog→TCS 改造方案，含未验证边界与待决产品问题。"
status: "active"
created_at: "2026-12-12T05:31:52.743Z"
updated_at: "2026-12-12T05:31:52.743Z"
content_hash: "d140a241d8a7e7128ec93e7685ed7bc844bba322a13d52b6eae1ef82df02c1b1"
source_paths:
  - "UotanStudio/App.axaml.cs"
  - "UotanStudio/Views/UiWindowService.cs"
  - "UotanStudio/Views/Controls/DockHostWindow.cs"
  - "UotanStudio/Views/Workspace/WorkspaceDockFactory.cs"
  - "UotanStudio/Views/Nodes/NodeDockFactory.cs"
  - "UotanStudio/Services/Ui/DialogService.cs"
session_ids:
  - "mnemon-review-v1-d7f11cb7-7c93-461f-a061-ace9437ff52c"
memory_body_ids:
  []
---

# 移动端单窗口 MDI 化与「去 Window 化」可行性评估（Avalonia 12.2.1 / Android）

## 结论摘要

- 仓库现有 **21 个 `Window` 派生类**、**27 处 `new XxxWindow()`**、**19 处 `ShowDialog`**、**18 处 `IClassicDesktopLifetime`**、**0 处 `ISingleViewLifetime`**。移动端要跑通必须先收敛窗口。
- 单窗口 MDI 可行，但**不能靠「把 Window 当控件嵌入」**：12.2.1 中 `EmbeddableControlRoot` 在 `Avalonia.Controls` 里**不存在**（反射 `GetTypes()` 未找到）。必须走「内容即视图」——把 `Window` 拆成 `UserControl` + host 包装。
- 「屏幕内非全覆盖合成子窗体」可行：子窗体 = 当前 TopLevel 内的 `Control` 层（`Border` + `Canvas` 定位 + `Thumb` 缩放），与背景同属一次 Skia 合成，背景自然可见。
- 模态需要**分层（L1/L2/L3）而非二元模态**，否则会丢失上下文与 `CenterOwner` 语义。

## 关键证据：窗口清单与归属

`UiWindowService.ShowToolWindow(ref holder, factory)` 是**唯一的工具窗缓存点**，管 14 个工具窗，也是改造杠杆：把 `holder.Show()` 换成 `shellPresenter.PresentPage(holder)` 即可统一 14 个入口。

结构性窗口（不在 `UiWindowService` 管理范围内，必须单独处理）：

| 窗口 | 构造位置 | 性质 |
| --- | --- | --- |
| `MainWindow` | `App.axaml.cs:259`、`MainSplashWindow.axaml.cs:168` | 主窗口，唯一 TopLevel 载体 |
| `MainSplashWindow` | `App.axaml.cs:145` | 启动窗，早于主窗口 |
| `DockHostWindow` | `WorkspaceDockFactory:492`、`NodeDockFactory:162` | 浮动 dock 宿主，**Dock 库动态创建、数量不可预测** |
| `CompositeInterfaceWindow` | `NodeEditorView.Composites.cs:20` | 封装复合节点预览，`ShowDialog<bool>` |
| `RemoteConnectionWindow` | `MultiColumnBrowserView.axaml.cs:991` | 远程连接 |
| `DangerousConfirmDialog` | `Services/Ui/DialogService.cs:191` | 危险确认 |

其余 14 个 `Views/Shell` 工具窗（`DeviceWindow`、`LogWindow`、`AvbToolWindow`、`BootPatchWindow`、`DiskFlashWindow`、`KeyManagerWindow`、`UsbTreeWindow`、`APPSigningWindow`、`VisualPluginManagerWindow`、`NewProjectWindow`、`QrPairingWindow`、`AboutDialog`、`ChecksumWindow`、`RegexGeneratorWindow`、`CheckUpdateWindow`）都由 `Views/UiWindowService.cs` 创建。

按调用点计数会误判「A 类已覆盖绝大部分」；**按窗口种类**看，结构性窗口才是移动端崩溃主因——尤其 `DockHostWindow`，用户每拖一次面板就新增一个 `IWindowImpl`。

## Avalonia 12.2.1 承载机制实测（反射 `Avalonia.Controls.dll` / `Avalonia.Base.dll`，net10.0）

| 机制 | 状态 | 定位 |
| --- | --- | --- |
| `OverlayLayer`（`Avalonia.Controls.Primitives`） | ✅ 存在，含静态 `GetOverlayLayer(Visual)` | 当前 TopLevel 内叠层，TopLevel 坐标系 |
| `Popup` / `PopupRoot` / `OverlayPopupHost` | ✅ 存在，含 `Topmost`、`PlacementTarget`、`PlacementRect`、`OverlayDismissEventPassThrough` | 非全屏浮层 |
| `EmbeddableControlRoot` | ❌ **不存在** | 无法把 Window 塞进控件 |
| `TransitioningContentControl`、`SplitView`、`DrawerPage`、`TabControl` | ✅ 存在 | L3 页面切换 |
| `NavigationView` | ❌ 不存在 | — |

仓库现有用法：`<Popup` 0 处、`<Flyout` 3 处、`<TabControl` 12 处、`OverlayLayer` 0 处——浮层能力几乎未被使用，目前全靠独立窗口。

## 分层设计

```
ShellHost (单一 TopLevel, Grid)
├── [0] MDI 工作区（Dock 单根，浮动被吸收为 tab）
├── [1] L3 全屏页层（TransitioningContentControl + 返回栈，非阻断）
└── [2] 子窗体/模态层
      ├── 半透明遮罩 Border（Opacity 0.4~0.6，吃掉 PointerPressed 但保留下层渲染）
      └── L1 底部卡片 / L2 居中或可拖动卡片
```

| 层 | 实现 | 阻断背景 | 全屏 | 对应调用点 |
| --- | --- | --- | --- | --- |
| L1 轻提示 | `Popup` / 底部 `Border` sheet | 是（点击遮罩关闭） | 否 | `DangerousConfirmDialog`、`SaveChangesAsync`、普通 `Confirm` |
| L2 事务卡片 | 子窗体层 + 遮罩 | 是，且必须显式选择 | 否（可拖动/缩放） | `NewProjectWindow`、`QrPairingWindow`、`CompositeInterfaceWindow` |
| L2+ 非模态子窗 | 子窗体层，无遮罩 | **否，背景可交互** | 否 | 桌面「设备窗 + 日志窗并排」的移动端等价 |
| L3 页面 | `TransitioningContentControl` | 否（可返回） | 是 | 14 个工具窗窄屏展开态 |

要点：

- 遮罩**不能是不透明全屏页**：用 `<Border Background="#000" Opacity="0.5" />` 叠在内容之上，下层继续渲染。
- 遮罩必须插在**当前最上层内容之上**（L3 页面上弹 L1/L2 时遮罩盖 L3），不能固定在第一层之后。
- `OverlayLayer` 只用于跨全层临时视觉（拖拽预览、Toast），不用于业务子窗体；它默认不吃输入。
- `Popup` 无法拖动/缩放，达不到 MDI 子窗观感，只适合做 L1。

## `ShowDialog<T>` 改造

```csharp
// 现：嵌套消息循环
// 改：TaskCompletionSource
var tcs = new TaskCompletionSource<TResult>();
layer.Place(content, backdrop: true, onClose: r => tcs.TrySetResult(Map(r)));
return await tcs.Task;
```

调用点 `await` 形态不变（抽查 `DialogService` 内 19 处均为统一形态），是唯一能做到「调用点近似零改动」的路径。

**隐藏差异**：桌面 `ShowDialog` 期间是重入 UI 消息循环且 owner 不可交互，由平台窗口系统保证；改 TCS 后不重入，阻断全靠自绘遮罩。若某调用点在对话框期间经其它路径修改了下层内容，桌面端被嵌套循环挡住、移动端会直接生效——需逐点评审。

## 去 Window 化改造模式

```csharp
// 现
public partial class DeviceWindow : Window { ... }
// 目标
public partial class DeviceView : UserControl { ... }   // 内容
// 桌面：ShellWindowHost 包一层 Window；移动：MdiChildHost 包一层 Border
```

`Window` 独有的 `Title`、`Icon`、`WindowState`、`ShowDialog`、`Owner`、`Closing`、`WindowStartupLocation` 需移入 host 或抽象；`ChecksumWindow.SetFile()`、`NewProjectWindow` 的 `INewProjectDialog` 等带行为成员要提到 `IPresentable` 一类接口，上层不得依赖具体类型。`IWindowService` 返回 `object?` 已预留「不是 Window」的可能，但 14 个工厂目前都返回 `Window`。

## 收敛清单

| 类别 | 窗口 | 处理 |
| --- | --- | --- |
| 结构性（必须改） | `MainWindow`、`MainSplashWindow` | 变 `ShellHost` 根内容；splash 换 Android splash theme |
| 结构性（必须吸收） | `DockHostWindow` × 2 工厂 | `CreateHostWindow()` 返回无窗口实现；`SplitToWindow` 降级为 `DockToMainWindow` |
| L1/L2 模态 | `DangerousConfirmDialog`、`MessageBoxWindow`、`NewProjectWindow`、`QrPairingWindow`、`CompositeInterfaceWindow`、`RemoteConnectionWindow`、`AboutDialog` | `PresentModalAsync<T>` + 分层卡片 |
| L3 页面 | 14 个 `UiWindowService` 工具窗 | `ShowToolWindow` 改为推入 L3 返回栈 |
| 桌面专属 | `ChecksumWindow`、`RegexGeneratorWindow`、`CheckUpdateWindow` | 移动端隐藏或降级为 L3 |

`DockHostWindow` 有两条路线待产品决策：甲）移动端完全禁用 Dock 浮动，所有面板固定单根（最稳，拖出能力消失）；乙）保留拖出手势但重定向为切 L3 全屏页（体验连续，需在 Dock 手势层拦截并假实现 `IDockWindow` 生命周期）。倾向前者。另一未决项：L3 是否支持同时多开 + 左右滑动（Tab 栈 vs 简单返回栈），决定 `IShellPresenter` 接口形态。

## 未验证边界（静态分析 + 反射，未运行）

- `DockHostWindow` 能否返回 null 而不破坏 Dock 内部状态；
- 19 处 `ShowDialog` 改 TCS 后是否存在隐藏同步依赖；
- `OverlayLayer` 在 Android 单 TopLevel 下的坐标与命中测试行为；
- **`Popup` 在 Android 上是否同树合成，还是仍走独立 `PopupRoot` 而触发第二窗口**——这是最需先实测的点；若成立，L1 也要退化为普通 `Border` 层；
- 子窗体拖动/缩放手势与滚动容器冲突处理。

建议阶段 0 先做「去 Window 化」并在桌面端保持行为一致地验证，同时实测 `Popup` 在 Android 的行为。

## 相关文档

- `98d253d8-8f3c-4dfc-b71d-a7f2902eeaee`：子窗体打开集合与几何持久化缺口分析。移动端单窗口化后，该文中的「窗口位置表」需按 L2/L3 层内几何重新解释。

## 源文件

- `UotanStudio/App.axaml.cs`
- `UotanStudio/Views/UiWindowService.cs`
- `UotanStudio/Views/MainSplashWindow.axaml.cs`
- `UotanStudio/Views/Controls/DockHostWindow.cs`
- `UotanStudio/Views/Workspace/WorkspaceDockFactory.cs`
- `UotanStudio/Views/Nodes/NodeDockFactory.cs`
- `UotanStudio/Views/Nodes/NodeEditorView.Composites.cs`
- `UotanStudio/Services/Ui/DialogService.cs`
- `UotanStudio/Views/Editors/MultiColumnBrowser/MultiColumnBrowserView.axaml.cs`
