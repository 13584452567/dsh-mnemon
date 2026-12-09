---
id: "40513815-f1b0-4815-bd1b-52bcbcaa4818"
title: "AppImage CI 交叉打包修复与 riscv64/loongarch64 扩展（2026-12-07）"
description: "package.yml 的 appimage 矩阵：arm64 失败根因（工具架构不匹配）、用 APPIMAGETOOL_RUNTIME_FILE 解耦工具与目标架构、riscv64/loongarch64 的 runtime 来源与 hsqs 偏移 carve 方法、必须 ARCH=x86_64 的原因、本机四架构端到端验证结果与未验证边界。"
status: "active"
created_at: "2026-12-06T22:02:27.516Z"
updated_at: "2026-12-06T22:02:27.516Z"
content_hash: "1efb41bbbc201dec315d84b33b1e23d78a7602ba9628fb899171847828c9240a"
source_paths:
  - ".github/workflows/package.yml"
session_ids:
  - "mnemon-review-v1-705d7bab-e83f-4461-a76d-dbd26380e7ac"
memory_body_ids:
  []
---

# AppImage CI 交叉打包修复与 riscv64/loongarch64 扩展（2026-12-07）

> 范围：`.github/workflows/package.yml` 的 `appimage` job。修复 linux-arm64 产物构建失败，并把矩阵从 x64/arm64 扩到 riscv64 与 loongarch64。
> 提交：`015b88ef fix(ci): cross-package AppImages and add riscv64/loongarch64`（`-s` 签名，仅 1 文件 +24/-2，未推送）。
> 验证方式：全部在本机 x64（WSL）完成，未使用外部主机或 GitHub runner。

## 1. linux-arm64 失败的根因

CI 日志：

```
appimagetool-aarch64.AppImage: cannot execute binary file: Exec format error   (exit 126)
```

arm64 任务跑在 `ubuntu-24.04`（x64）上，却下载 aarch64 版 `appimagetool` 去执行 —— 纯工具架构不匹配，与应用包本身无关。

**修复原则：工具与目标架构解耦。** 所有 job 统一使用 x64 版 `appimagetool`，目标架构由 `APPIMAGETOOL_RUNTIME_FILE` 指定的内嵌 runtime 决定。依据是 appimagetool 源码：`fetch_runtime(arch)` 仅在未显式指定 runtime 时才按 `ARCH` 下载，指定后优先使用该文件。因此 `ARCH` 只影响产物命名/校验，真实架构来自 runtime。

## 2. riscv64 / loongarch64 的 runtime 来源

官方 `AppImage/type2-runtime` 只发布 x86_64、aarch64、i686、armhf，**没有** riscv64 与 loongarch64。

| 架构 | Runtime 来源 | 大小 | 备注 |
| --- | --- | --- | --- |
| riscv64 | `redpanda-cpp/appimage-riscv64` release `20230808.0` 的 `runtime-riscv64` | 303,424 B | 预编译 runtime，直接 curl |
| loongarch64 | 从 `msojocs/appimagetool-loongarch` 的 `appimagetool-loong64.AppImage` 中提取 | 684,496 B | 见下 |

loongarch64 的特殊处理：该工具本身是 loongarch ELF，x64 上既不能执行也不能 `--appimage-extract`。改用扫描 AppImage 中 squashfs 魔数 `hsqs` 得到 payload 起始偏移，偏移之前的部分即 runtime，用 `head -c` 提取。脚本内用 `python3` 动态求偏移，**不硬编码 684496**（该值在本机多次复现恒定，但上游更新会漂移）。

**关键约束（来自 redpanda README，演练中实测撞上）**：upstream appimagetool 无法识别 riscv64，不设 `ARCH=x86_64` 会报
`ERROR: Unable to guess the architecture of the AppDir source directory` / `A valid architecture with the ARCH environmental variable should be provided`。
故 riscv64 与 loongarch64 矩阵项都写 `"appimage_arch":"x86_64"`，真实架构由 runtime 决定。

## 3. 最终矩阵

```
linux-x64           appimage_arch=x86_64    runtime-x86_64        (type2-runtime)
linux-arm64         appimage_arch=aarch64   runtime-aarch64       (type2-runtime)
linux-riscv64       appimage_arch=x86_64    runtime-riscv64       (redpanda release url)
linux-loongarch64   appimage_arch=x86_64    runtime-loongarch64   (msojocs carve 分支)
```

每个矩阵项新增 `runtime_asset` / `runtime_url` 字段；`runtime_url` 为 `msojocs/loong64` 时走 carve 分支，为空时走 type2-runtime 默认 URL，其余走显式 URL。`tool_asset` 四项统一 `appimagetool-x86_64.AppImage`。

## 4. 本机端到端验证（x64 上跑 workflow 抽取出的同一份 shell 逻辑）

```
VERIFY uotanstudio-26.0.0-linux-x64.AppImage         => x86_64       (948,728 B)
VERIFY uotanstudio-26.0.0-linux-arm64.AppImage       => aarch64      (940,552 B)
VERIFY uotanstudio-26.0.0-linux-riscv64.AppImage     => riscv64      (307,520 B)
VERIFY uotanstudio-26.0.0-linux-loongarch64.AppImage => loongarch64  (688,592 B)
```

四个产物均由 appimagetool 报 `Success`，逐个用 `od` 读 ELF 头 `e_machine` 确认（62/183/243/258）。YAML 用 ruamel 严格解析通过。

**复现踩到的坑（对后续同类验证有用）**：
- WSL 中 `/tmp` 会随会话清空，准备（图标、runtime 下载/carve、工具解包）与构建必须在同一个脚本内完成。
- WSL 到 github.com 时通时断（同时间 Alpine 镜像返回 200），演练改为宿主机预下载依赖 + 在脚本内注入 `curl` 桩从本地复制。
- 桩源文件不可放在会被构建步骤 `rm -f` 清掉的路径，需独立 pristine 目录，否则第 2 个架构开始失败。
- 内联 `python3 -c` 处理 PNG 等含引号的脚本易被外层引号破坏，应写成独立文件。

## 5. 未验证边界

- **真实执行未验证**：只确认产物是正确架构的 ELF；AppImage 能否在 riscv64 / loongarch64 真机挂载运行（FUSE、glibc 版本、运行时依赖）无环境验证。
- **loongarch64 runtime 来源为社区预构建**，非官方签名 runtime。若需可审计来源，应基于 `type2-runtime` 的 `runtime.c` 自行交叉编译（Alpine v3.21+ 有 loongarch64 rootfs，需容器或真机）。
- 提交仅本地，未推送、未在 GitHub Actions 实跑。

## 相关文档

- UotanStudio loongarch64 真机 NativeAOT 发布与 GUI 冒烟验证（2026-11-20）：`a1173c46-a257-429b-8e58-21a61107f61c`
- UotanStudio riscv64 原生资产覆盖评估（2026-11-16 修正）：`fd43303c-33b1-4b48-a3ed-3ba7d9f6fc38`
