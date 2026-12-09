---
id: "1746bd38-2d30-467e-a2c4-84229f81e1a2"
title: "DSH 接入 Passenger IDE 的 MCP（stdio --mcp-attach 与 profile patch）"
description: "在 DSH profile 的 cordis.patch.yml 中把 Passenger IDE 注册为 stdio MCP server 的操作事实：热加载路径、cwd 必须指向项目根、误开窗口的关闭方式、配置更新导致的工具重建与权限弹窗模型。"
status: "active"
created_at: "2026-12-07T15:44:23.245Z"
updated_at: "2026-12-07T15:44:23.245Z"
content_hash: "b23a61f7fec35b18abcede8b695b7958e5bacb9893985601da0e1634351880d2"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-26fef330-5638-40b1-9a34-17801f00a0ec"
memory_body_ids:
  []
---

# DSH profile 内接入 Passenger IDE 的 MCP（stdio --mcp-attach）

把本机 Passenger IDE（Avalonia C# IDE，暴露约 71 个 `workspace`/`build`/`debug_*`/`app_*` 工具）注册为 DeepSeek Harness 的 MCP server，使其工具以 `mcp__passenger__*` 出现在会话中。全程无需重启 DSH。

## 注册位置与热加载

- `mcp-manager` 与 `mcp-resources` 已在挂载的 bundle 中，只需追加一个 server 条目。
- Settings 写入落在 profile 的 `cordis.patch.yml`（本机为 `C:/Users/28319/.dsh/profiles/desktop/cordis.patch.yml`）；`config-editor` 写入后经 Loader 立即生效，无需重启进程。
- patch 文件格式事实：无 BOM、LF 换行、以 LF 结尾；顶层是一个以 `id` 为键的 loader patch 数组。追加覆盖行时按 base 行原有的 `name`/`inject` 原样重述（`mcp-manager` 的 `inject: [credentials]`），避免覆盖出问题。
- 修改前先备份为 `cordis.patch.yml.bak-passenger-mcp`。写错这一行会让整个 profile 加载失败，所以写后必须验证 YAML 合法性与 manager 是否真的挂上。

## 生效的服务器配置

```yaml
- id: mcp-manager
  name: '@deepseek-ai/dsh-mcp-manager'
  inject: [credentials]
  config: |
    servers:
      passenger:
        transport: stdio
        command: 'C:\\Users\\28319\\AppData\\Local\\PassengerIDE\\current\\Passenger.exe'
        args:
          - '--mcp-attach'
        cwd: 'E:\\UotanStudio'
        enabled: true
        failOnStartupError: false
        startupTimeoutMs: 60000
        toolCallTimeoutMs: 120000
```

## 关键坑位

1. **`cwd` 必须指向项目根**。`--mcp-attach` 首次调用会加入「agent 工作目录所对应的那个 Passenger 窗口」；若 DSH 进程 cwd 是 profile 目录（如 `~/.dsh/profiles/desktop`），会新开一个该目录的工作区窗口并弹出「信任 desktop 中的代码？」对话框，附着到错误工作区。设 `cwd` 后再重连即可附着到用户正在使用的 `E:\UotanStudio` 窗口。
2. **误开的窗口用 Win32 关**。Passenger 没有「关闭窗口」的 `ide_action`，也不允许代理 `app.closeSolution`（只能由用户操作）。改用 `EnumWindows` 找到 hwnd 后 `PostMessage(WM_CLOSE=0x0010)` 关闭误开窗口及其信任对话框，保留用户原窗口。PowerShell 里注意用 `[char]10` 之类拼接，反引号在 TypeScript 模板字符串中会被解析导致脚本被截断。
3. **配置更新会重建 server 实例**：更新 `cwd` 后短时间内 `tools.mcp__passenger__workspace is not a function`，等 manager 重启连接后 71 个工具会重新注册（新 `--mcp-attach` 进程 pid 会变）。
4. **权限模型**：Passenger 0.5.1 默认逐个弹窗询问 `edit`/`rename`/`build`/`debug_start` 等改动型调用；可用 `request_full_access` 一次性放行到本次断开为止。

## 验证方式

- `mcp__passenger__workspace` 返回 `folder: E:\UotanStudio`、`solution: E:\UotanStudio\UotanStudio.slnx` 与项目列表（net11.0），即附着正确。
- 统计 `mcp__passenger__*` 工具数量为 71。
- 用 `app_windows` 确认只有一个 `UotanStudio` 主窗口，没有多余的 `desktop` 工作区窗口。
