---
id: "52cc328a-2887-4019-9f7d-b5b933a7e3f5"
title: "WSL Alpine 开发环境：/dev/kvm 持久化、GKI 内核与 VS WSL 调试器配置（2026-12）"
description: "WSL Alpine（D:\\CodeEnv\\WSL，稀疏 VHDX）迁移后的 /dev/kvm 权限根因与 OpenRC 持久化、KVM 加速验证、六个 GKI 内核、.NET 11 与 VS vsdbg（linux-musl-x64）安装过程与边界。"
status: "active"
created_at: "2026-12-06T18:09:13.714Z"
updated_at: "2026-12-06T18:21:25.906Z"
content_hash: "0a808c4f622dbe285ee4b5abc2ac17b7535e4417889af72f0549646e681906d8"
source_paths:
  - "AGENTS.md"
  - "tools/gki-fs-lab"
session_ids:
  - "mnemon-review-v1-a041fec6-a263-4801-bdd2-83714d0b700d"
  - "session-8af7a673-1512-4aa0-bf63-433278ce154f"
memory_body_ids:
  []
---

# WSL Alpine 开发环境：/dev/kvm 持久化、GKI 内核与 VS WSL 调试器配置（2026-12）

范围：UotanStudio 的 WSLeval 文件系统内核验收依赖 WSL Alpine + QEMU（见 AGENTS.md「构建与验证」）。本文记录本轮把该环境从旧位置迁移到 `D:\CodeEnv\WSL` 后的设备权限修复、KVM 加速验证与 Visual Studio WSL 调试器安装，供环境重建/复发时照做。与 F2FS GKI 往返验证结论见文档 `34836e58-8171-4896-8965-ee504e29271f`（该文档记录的「QEMU TCG，无 /dev/kvm」边界已被本文的 KVM 验证取代）。

## 1. /dev/kvm 权限丢失：根因与持久化

现象：迁移后 `/dev/kvm` 从 `crw-rw---- root:993` 变成 `crw------- root:root`，组权限丢失，把用户加进组也无效。

根因：WSL 启动时按 `/etc/wsl.conf` 或 udev 规则重建设备节点。实测该 Alpine 中二者都不存在（`NO_UDEV` / `NO_WSLCONF`），因此需要在系统启动阶段显式重设权限。

修复与持久化（三步）：
- 临时：`chown root:993 /dev/kvm && chmod 660 /dev/kvm` → 恢复 `crw-rw---- root wsl-kvm 10,232`。
- OpenRC（主）：新建 `/etc/local.d` 启动脚本：
  `#!/bin/sh` / `[ -e /dev/kvm ] && chown root:993 /dev/kvm && chmod 660 /dev/kvm` / `exit 0`；执行 `rc-update add local default` 使 `local` 服务加入 default 运行级（核验时服务状态显示 `[ stopped ]` 属正常——它在下次启动触发）。
- 登录兜底：`/etc/profile` 末尾追加 `[ -e /dev/kvm ] && chown root:993 /dev/kvm 2>/dev/null && chmod 660 /dev/kvm 2>/dev/null`。

## 2. KVM 加速验证通过（改变验收边界）

QEMU `-enable-kvm` 启动 GKI 内核 `5.10.270-android13-4-02749-g62d09ae61135-ab16813000`（SeaBIOS rel-1.16.0 / iPXE），成功输出 Linux 内核日志，`QEMU_EXIT: 0`。结论：该 WSL Alpine 现在可用 KVM 加速；后续 GKI 内核验收应按 `acceleration=kvm` 记录，仅在 KVM 不可用时退回 TCG 并标注 `acceleration=tcg`。

## 3. 环境与工具清单（本轮结果）

- 发行版：Alpine v3.17，软件源切到清华 TUNA 镜像；默认 WSL 分发版为 Alpine（WSL 2，注册表 GUID `{81ae734c-81ff-4f58-9ea7-3de5db8f2892}`）。
- 磁盘：`D:\CodeEnv\WSL\Alpine\ext4.vhdx`，1,917,845,504 B，属性 `Archive, SparseFile`（稀疏属性在写入后仍保持）。
- 六个 LTS GKI 内核（带 KVM）：`D:\CodeEnv\WSL\gki-kernels\bzImage-{5.10,5.15,6.1,6.6,6.12,6.18}`。
- 工具链：gcc/g++/cmake/make/git/sudo/bash、QEMU、erofs-utils、.NET SDK 11、C++ 调试器（gdb/lldb/valgrind/strace/ltrace）；后补装 `curl 8.9.0-r0`（VS 调试器安装脚本依赖）。
- 清理：迁移中途的临时文件（gki-bzImage*、gki-kernels*.tar、dotnet-sdk-11 tar.gz、Alpine-export.tar、Ubuntu2204-220117.appx）均已删除。

## 4. Visual Studio WSL 调试器（vsdbg）安装

弹窗：「默认 WSL 分发版中未安装所需的 Visual Studio 调试程序」。

调查路径（VS 18 Community，`D:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\Extensions\...\Microsoft.VisualStudio.WslDeb...`）：
- `HasDebugger.sh`：仅检查 `[ -d $HOME/vsdbg/ ]`，存在即 echo true。
- `UpdateDebugger.sh`：
  `curl -sSL https://aka.ms/getvsdbgsh -o /tmp/getvsdbgsh.sh` 后
  `cat /tmp/getvsdbgsh.sh | /bin/sh /dev/stdin -v latest -l $HOME/vsdbg`。
- `getvsdbgsh`（21,081 B）明确支持 Alpine：`uname -m = x86_64` 且读到 `ID=alpine` 时设 `__RuntimeID=linux-musl-x64`，下载 `vsdbg-linux-musl-x64.tar.gz`。因此不是糊弄检查，musl 版调试器可真正运行。

执行结果：以 `zicai` 用户在 `/home/zicai/vsdbg` 安装 `vsdbg 18.10.10709.3`（linux-musl-x64）。验证：`HasDebugger.sh` 逻辑返回 `true`；直接运行 `/home/zicai/vsdbg/vsdbg` 返回 `Error: Unknown switch '--version'`，说明二进制在 Alpine 上能启动（仅参数不支持）。

## 5. 边界与未决项

- 安装脚本首次失败的原因：`curl` 未装 + PowerShell 传递 here-doc 时的 BOM 前缀（`bash: line 1: set: command not found` / `curl: command not found`）。改用 `bash -c` 单行命令后成功。PowerShell 用 `ReadAllText` 读脚本再把文本管道给 bash 会保留 BOM，导致首行 `command not found` 噪声；这是传参假象，VS 自身直接执行脚本不受影响，不必追查。
- 未决：若 VS 实际用 root（而非 zicai）连接 WSL，仍需给 root 的 `$HOME/vsdbg` 装一份；本轮结束时助手已建议用户点「确定」或重启 VS 复验弹窗，但未收到确认。
- KVM 加速仅在本机 WSL 上验证，不代表真实设备/厂商内核表现。
