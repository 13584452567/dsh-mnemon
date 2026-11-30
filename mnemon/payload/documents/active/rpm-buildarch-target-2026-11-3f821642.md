---
id: "3f821642-7c96-4e65-a4a2-148973f18d56"
title: "rpm 跨架构打包：BuildArch 才是报错根因，--target 足够（2026-11）"
description: "rpmbuild 报 'No compatible architectures found for build' 的根因是 spec 的 BuildArch 与构建架构不匹配，而非缺 rpm/platform 目录；含最小 spec 判定矩阵、四架构端到端实测与 makepkg --nodeps 的未验证边界。"
status: "active"
created_at: "2026-11-17T17:32:22.456Z"
updated_at: "2026-11-17T17:32:22.456Z"
content_hash: "bb6ab138d741626c97da0271bac3ced2e53ae33dfe6d6444c7bf466bc619732f"
source_paths:
  - ".github/workflows/package.yml"
session_ids:
  - "mnemon-run-v1-facee562-76a1-4d13-aa37-7e67337e76fe"
memory_body_ids:
  []
---

# rpm 跨架构打包：`BuildArch` 与 `--target` 的真实关系（2026-11）

## 1. 结论

`rpmbuild` 报 `error: No compatible architectures found for build` 的**唯一触发条件**是 spec 中声明了 `BuildArch:` 且该值与 rpm 判定的构建架构不兼容；**与 `rpm/platform` 目录是否齐全无关**，也与是否加 `--target` 无关。指定目标架构应只依赖 `rpmbuild -bb --target "$ARCH"`。

工作流 `.github/workflows/package.yml`（Build RPM 步骤）的最终写法：

- 删除 spec 中的 `BuildArch: $ARCH`；
- 保留 `rpmbuild -bb --target "$ARCH" --define "_topdir ..."`；
- 删除此前"复制宿主 platform 目录并 sed 改写 `%_arch`/`%_build_arch`"的 workaround。

## 2. 被推翻的旧诊断

上一轮认为失败原因是缺少 `$ARCH-linux` 平台目录，于是加了 `cp -r` + `sed` 补目录。实测证明该诊断错误：

- Alpine 3.24 的 rpm 4.19.1.1 **自带** `loongarch64-linux` 平台目录（共 70 个架构目录，含 loongarch64、riscv64）；
- `/usr/lib/rpm/rpmrc` 中已有 `loongarch64` 的 `arch_canon`、`arch_compat`、`buildarchtranslate` 等条目；
- 在此环境下 `rpmbuild` **仍然**报 `No compatible architectures found for build`。

补目录只是恰好让某些症状消失，并不触及根因。

## 3. 判定矩阵（最小 spec，不进入 `%install`）

用不含 `%prep`/`%install` 内容的最小 spec 才能干净观察架构判定，避免 `%install` 里的发行版差异污染结果：

| spec / 命令 | 结果 |
| --- | --- |
| 无 `BuildArch`，`-bb` | OK，`t-1.0-1.x86_64.rpm` |
| 无 `BuildArch`，`--target loongarch64` | OK，`t-1.0-1.loongarch64.rpm` |
| 无 `BuildArch`，`--target riscv64` | OK，`t-1.0-1.riscv64.rpm` |
| `BuildArch: loongarch64`，`-bb` | **ARCH-ERROR** |
| `BuildArch: loongarch64`，`--target loongarch64` | **ARCH-ERROR** |
| `BuildArch: riscv64`，`--target riscv64` | **ARCH-ERROR** |
| `BuildArch: x86_64`（与宿主一致） | OK |
| `BuildArch: noarch` | OK |

即：`BuildArch` 与宿主架构一致时不报错，不一致时无论 `--target` 写什么都报错；`--target` 本身是安全且充分的架构指定手段。`--target loongarch64` 能让 `rpm --eval '%{_arch} %{_target_cpu} %{_build_arch} %{_target_platform}'` 正确解析为 loongarch64，说明 target 机制在宿主为 x86_64 时依然有效。

## 4. 端到端实测

在 Alpine 3.24（WSL 2）中按工作流原样执行 Build RPM 步骤，全部 rc=0：

```text
loongarch64  uotanstudio-1.0.0-1.loongarch64.rpm
riscv64      uotanstudio-1.0.0-1.riscv64.rpm
aarch64      uotanstudio-1.0.0-1.aarch64.rpm
x86_64       uotanstudio-1.0.0-1.x86_64.rpm
```

`rpm -qp` 校验：`uotanstudio 1.0.0-1 arch=loongarch64`。

提交：`58454a36 fix(ci): let rpmbuild derive the loongarch64 rpm target from --target`（在 `854a51c2` 之上，−10 行，含 `Signed-off-by`）。YAML 仍为 715 行、0 行注释，12 个脚本块语法检查全通过。

## 5. 验证边界

- **`makepkg --nodeps` 未端到端验证**：Alpine 无 docker/podman，无法运行 makepkg。依据仅限官方 man page（"Do not perform any dependency checks"），属静态确认。
- **Alpine 需要 GNU 工具才能跑通 `%install`**：busybox 的 `xargs` 不支持 `-d`、`rm` 缺所用参数，导致 `/usr/lib/rpm/brp-*` 失败。安装 `findutils`/`coreutils` 后通过。这是 Alpine 本地差异，Ubuntu CI runner 自带 GNU 工具，不应视为工作流缺陷。
- 该结论在 rpm 4.19.x 上验证；Ubuntu runner 的 rpm 版本可能有差异，但 `BuildArch` 与构建架构绑定这一语义是 RPM 的稳定行为。

## 6. 可复用的排查方法

1. 先用**最小 spec**（无 `%install` 内容）隔离架构判定，避免把 `%install` 的发行版差异误判成架构问题。
2. 区分两类错误：`No compatible architectures found for build`（架构判定阶段）与 `Bad exit status from /var/tmp/rpm-tmp.* (%install)`（脚本阶段）。
3. 用 `rpm --eval '%{_arch} %{_build_arch} %{_target_platform}'` 观察 rpm 实际认定的架构，而不是假设平台目录决定一切。
4. 结论需在真实 rpm 环境跑通产出文件并用 `rpm -qp` 核对 arch，再写进工作流。
