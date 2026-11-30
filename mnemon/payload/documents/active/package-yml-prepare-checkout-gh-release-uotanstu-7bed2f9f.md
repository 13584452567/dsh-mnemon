---
id: "7bed2f9f-9b5f-4069-83f4-7373b9abd693"
title: "package.yml prepare 无 checkout 时 gh 取不到 release 资产：根因与修复（UotanStudio）"
description: "package.yml 的 prepare job 无 actions/checkout，gh run list 无法推断仓库导致三个 workflow 全被跳过并 exit 1；修复方式（GH_REPO/--repo、不再吞错、收紧产物名正则、去 \\r、错误信息带 run id）、本地端到端与边界验证结果、jq 依赖与未触发真实 Actions 的边界，以及 CRLF/演练脚本相关的排障经验。"
status: "active"
created_at: "2026-11-17T16:49:58.329Z"
updated_at: "2026-11-17T16:49:58.329Z"
content_hash: "d466aa93f1e81410f6e0a9f938ae3e99f21af271881868e65f8f25d64bf75b8a"
source_paths:
  - ".github/workflows/package.yml"
session_ids:
  - "mnemon-run-v1-4332129f-8b63-4bbe-b9d9-a9d1d194ae45"
memory_body_ids:
  []
---

# package.yml `prepare` 在无 checkout 的 job 里找不到 release 资产（根因与修复）

## 背景与症状

`.github/workflows/package.yml` 的 `prepare` job **没有 `actions/checkout`**，工作目录里没有 `.git`。包装流程会先为 `release.yml` / `riscv-publish.yml` / `loongarch-publish.yml` 找最近一次成功运行，再列出该 run 的 `uotanstudio-*` 资产并据此组装平台矩阵。

实际表现：三个 workflow 全部被跳过，最后 `jq 'length' -eq 0` 判定「没有任何资产」并 `exit 1`。

## 根因

`fetch()` 里的 `gh run list` 没指定仓库：

```bash
gh run list --workflow="$1" --status=success --limit 1 --json databaseId -q '.[0].databaseId' || true
```

`gh` 只能靠 git 工作树推断仓库，在非 git 目录里报
`failed to determine base repo: failed to run git: fatal: not a git repository`。
该致命错误又被 `|| true` 吞掉，退化成空输出，于是打出**误导性**警告「没有成功的 release.yml 运行」，三个 workflow 全被跳过。

已核实：目标 run（如 `43839642564`，属 `Uotan-Dev/UotanStudio`，`release.yml` 的 `workflow_dispatch` 成功运行）带 4 个 `uotanstudio-1.0.0-beta.23-*` 资产；仓库范围查询 `repos/<owner>/<repo>/workflows/release.yml/runs?status=success&per_page=1` 返回的也正是它——资产一直存在，只是 `prepare` 从未找到。

## 改动（仅 `.github/workflows/package.yml`）

1. **补仓库上下文**：加 `GH_REPO: ${{ github.repository }}`，并给 `gh run list` 显式加 `--repo "$GITHUB_REPOSITORY"`，不再依赖不存在的 git 工作树。
2. **不再吞错**：`fetch()` 改为 `if out=$(...)` 捕获输出；失败时 `::warning::gh run list --workflow=$1 failed: <stderr>`，只有**成功但为空**才表示「没有成功运行」。列资产的 `gh api` 同样去掉 `|| true`。
3. **收紧产物名解析**：原 `sed` 的 RID 段用 `[a-z0-9-]+`，`uotanstudio-` 这类畸形名会解析出假 RID。改为
   `^uotanstudio-(.+-)?(win|linux|osx)-[a-z0-9]+(-[a-z0-9]+)*$`，
   正则校验后再用同构的 `sed -E` 取 `rid` / `ver`，并去掉版本尾部的 `-`。
4. **`name` 去 `\r`**：`name=${name%$'\r'}`，避免 CR 污染导致正则整行拒收。
5. **错误信息带实际查过的 run id**：`searched+=(“$wf#$run_id”)`，失败时能区分「没查到运行」与「运行里没资产」。

## 验证（本地实测）

- 用 stub `gh` 在**真实非 git 目录**跑 `prepare` 逻辑：修复前必现 fatal，修复后正常取到 run。
- 真实 GitHub API 端到端（`curl` 替身 + 真实 `jq`）：4 个资产全部解析为 `win-x64` / `linux-x64` / `osx-x64` / `osx-arm64`，版本统一 `1.0.0-beta.23`，矩阵键与下游 `has "$rid"` 一致。
- 边界：`win-arm64`、`linux-musl-x64`、`linux-musl-arm64`、`linux-riscv64`、`linux-loongarch64` 均正确；`unrelated-asset`、`uotanstudio-`、`uotanstudio-1.0.0-beta.23`（无 RID）均被拒。
- `bash -n` 通过；`TAG` 分支回归正常（6 条 release 模式，单一 base 版本）；文件仍为纯 LF（733 行 / 0 CRLF）。
- `has … && …` 在 `set -e` 下不会导致退出——既有矩阵构造代码安全，未被改动。
- riscv / loongarch 产物命名已核对（`uotanstudio-${ver}-linux-riscv64`、`…-linux-loongarch64`），与解析规则一致。

## 边界与未验证项

- 以上全部是本地演练，**没有推送或真正触发 Actions**；仓库纪律下不应擅自触发 workflow。
- `prepare` 仍依赖 `jq`（ubuntu-24.04 runner 自带）；若换精简镜像需自行安装。
- 改动只落在 `package.yml`；工作区里其它未提交改动（`FileAssociationService.cs`、`CheckUpdateWindow.axaml*`、`CFBundleDocumentTypes`/`MimeType` 等）保持原状。

## 可复用的排障经验

- 演练脚本与 workflow 不一致时，先怀疑演练脚本：本次两次误判分别是演练脚本覆盖 `PATH` 导致 `jq` 找不到、以及 `gh api … -q` 在某个调用形态下的占位符差异。
- Windows 上的 `jq` 会输出 CRLF；shell 循环读行时 `read` 会带上 `\r`，正则随即整行拒收——用 `${var%$'\r'}` 防御，或在 `od`/`cat -A` 下先确认行尾。
- `prepare` 这类无 checkout 的 job 访问 GitHub API 必须显式给出仓库（`--repo` / `GH_REPO`），任何「靠工作树推断」的 `gh` 子命令都会失败。
