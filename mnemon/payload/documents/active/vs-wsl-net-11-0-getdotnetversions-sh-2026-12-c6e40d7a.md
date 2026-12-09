---
id: "c6e40d7a-02b0-4113-882f-7183675532d9"
title: "VS「默认 WSL 发版中未安装 .NET 11.0」弹窗：GetDotNetVersions.sh 检测逻辑与根因（2026-12）"
description: "Visual Studio 18 在 WSL 中检测 .NET 的脚本链路（GetDotNetVersions.sh = dotnet --list-runtimes）、Alpine 3.25 重建后丢失 /usr/local/bin/dotnet 的根因、诊断判据、修复与冷启动核验项，以及未重启 VS 的未验证边界。"
status: "active"
created_at: "2026-12-06T19:16:00.319Z"
updated_at: "2026-12-06T19:16:00.319Z"
content_hash: "641f5b7ad4474debb22518ae3ef9d497bbbc225af505feb6c0b9620ea816321e"
source_paths:
  - "AGENTS.md"
session_ids:
  - "mnemon-review-v1-e0c882c3-0589-48e7-b467-235101b6659d"
memory_body_ids:
  []
---

# VS「默认 WSL 发版中未安装 .NET 11.0」弹窗：检测逻辑与根因（2026-12）

范围：Alpine WSL 默认发行版与 Visual Studio 18 Community 的 .NET 探测链路。环境迁移与 vsdbg（调试器弹窗）见文档 `52cc328a-2887-4019-9f7d-b5b933a7e3f5`；本文只补充 .NET **版本**检测，不重复该文档内容。

## 1. VS 的实际探测方式（决定性证据）

- 脚本目录：`D:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\Extensions\4hp1mty1.mee\Scripts\`（含 `GetDistroInfo.sh`、`GetDotNetVersions.sh`、`HasDebugger.sh`、`LinkCert.sh`、`LinkUserSecrets.sh`、`UpdateDebugger.sh`、`WslRunner.bat`）。
- `Microsoft.VisualStudio.WslDebugging.Core.dll` 通过 `RunScriptSilently` / `ScriptsWindowsPath` 调用脚本；字符串中有 `dotNetResult` 与「The version of dotnet used by the project was not installed in WSL」。
- `GetDotNetVersions.sh` 全文实质只有一行：`set -e` + `dotnet --list-runtimes`。
- `WslRunner.bat` 就是 `%systemroot%\System32\wsl.exe %*`，非 0 退出时 `pause`。
- `GetDistroInfo.sh` 从 `/etc/os-release`（或 `/usr/lib/os-release`）读 `ID`/`PRETTY_NAME`/`VERSION_ID`，缺失时 `exit 10`。
- VS ActivityLog 与该检查无关（未启用/未记录），不要指望从日志取失败原因；也没找到任何 WSL/dotnet 相关缓存文件。

## 2. 根因

Alpine 3.25 重建后丢失了 `/usr/local/bin/dotnet -> /opt/dotnet/dotnet` 符号链接：SDK 文件仍在 `/opt/dotnet`（`dotnet`、`sdk/11.0.100`、`shared/Microsoft.NETCore.App/11.0.0`、`packs` 齐全），但非登录 shell 的 PATH 找不到 `dotnet`，于是 `GetDotNetVersions.sh` 直接失败，VS 判为未安装并缓存结论（用户重启 VS 前不会自动重测）。

## 3. 诊断判据（按序执行）

1. 以 VS 的方式执行：`wsl.exe -d <distro> bash --noprofile --norc -c 'dotnet --list-runtimes'`，或 `wsl.exe -d <distro> bash < GetDotNetVersions.sh`（两种都必须 RC=0）。
2. 逐项对照：`dotnet --list-sdks` 必须与仓库 `global.json` 的 SDK（11.0.100）匹配；运行时需有 `Microsoft.NETCore.App 11.0.0` 与 `Microsoft.AspNetCore.App 11.0.0`。
3. `GetDistroInfo.sh` 模拟输出须含 `"ID": "alpine"` 与 `VERSION_ID`。
4. 功能验证而非只看版本：`dotnet new console` → `build`（0 警告 0 错误）→ `run` 输出 `Hello, World!`。

## 4. 修复与持久化

- 恢复符号链接 `/usr/local/bin/dotnet -> /opt/dotnet/dotnet`，并写进 WSL 启动脚本（`/etc/local.d/05-dotnet-env.sh`，由 `rc-update add local default` 的 local 服务加载），避免重建发行版再次丢失。
- 环境变量：`/etc/profile.d/dotnet.sh` 设 `DOTNET_ROOT=/opt/dotnet`；注意 `/etc/environment.d` 在 Alpine 是**目录**，误建成文件会导致行为异常，需清理。
- `/tmp` 若挂成 `noexec`（`tmpfs ... noexec`）会让 `/tmp` 下的构建产物无法执行；改 fstab 后当前会话需 `mount -o remount,exec` 立即生效，冷启动验证。
- 冷启动核验项：`dotnet --list-runtimes`/`--list-sdks`、`mount | grep 'on /tmp '` 无 noexec、`/proc/swaps` 有 zram0、`/dev/kvm` 为 `crw-rw---- root:wsl-kvm`。

## 5. 未验证边界

修复后仅验证到「WSL 侧检测链路全部通过」；未在修复后重启过 Visual Studio，弹窗是否消失**未实测**。若重启后仍弹窗，说明 VS 还按项目 `TargetFramework`（net11.0）精确匹配运行时或特定 runtime pack，需另查。
