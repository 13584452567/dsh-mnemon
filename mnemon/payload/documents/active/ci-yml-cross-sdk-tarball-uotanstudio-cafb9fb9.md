---
id: "cafb9fb9-ac69-4f20-a411-f59ae0c7e4d8"
title: "ci.yml cross 作业工具链缓存命中导致 SDK tarball 缺失：根因与修复（UotanStudio）"
description: "cross 作业把 nuget-local/.toolchain-ready 当作整个 RUNNER_TEMP/cross 就绪而早退，导致缓存命中时 /work/sdk-x64.tar.gz 等 SDK tarball 从未下载、容器 tar 失败；修复方式（按消费者文件判定 feed 就绪、SDK tarball 独立于缓存、发布前前置检查）、不升缓存 key 的理由、6 个桩场景与 bash -n 验证结果，以及未触发真实 Actions 的边界。"
status: "active"
created_at: "2026-11-22T02:00:56.130Z"
updated_at: "2026-11-22T02:00:56.130Z"
content_hash: "15a2cbb4c520352b0b004dc3a9c4328e2bd922445169da793a4b5df26b904626"
source_paths:
  - ".github/workflows/ci.yml"
session_ids:
  - "mnemon-review-v1-1a7e3858-5c50-4f4f-8725-3e90500b9501"
memory_body_ids:
  []
---

# ci.yml `cross` 作业：工具链缓存命中导致 SDK tarball 未下载（根因与修复）

## 背景与症状

`.github/workflows/ci.yml` 的 `cross` 作业连续两次运行表现不一致：

- 运行 `44885895959`：两个 `cross` 作业成功，其 post 步骤把 `nuget-local` / `ilc-host-x64` / `home/.nuget` 写入工具链缓存。
- 运行 `44962197932`：命中该缓存后，两个 `cross` 作业都在容器阶段失败，报
  `tar (child): ... Cannot open: No such file or directory`，无法定位到具体缺失文件。

日志中可见命中缓存的运行打印 `Toolchain feed restored from cache; skipping downloads.`。

## 根因

`Download SDKs and artifacts` 步骤把 `nuget-local/.toolchain-ready` 这一个哨兵文件当成「整个 `RUNNER_TEMP/cross` 目录已就绪」，直接 `exit 0` 早退：

```bash
if [ -f "$work/nuget-local/.toolchain-ready" ]; then
  echo "Toolchain feed restored from cache; skipping downloads."
  exit 0
fi
```

但该缓存只包含 `nuget-local`、`ilc-host-x64` 与 `home/.nuget`。而 `Publish NativeAOT (cross container)` 生成的容器脚本仍要 `tar xzf /work/sdk-x64.tar.gz` 与 `/work/sdk-<arch>.tar.gz`——这两个 SDK 压缩包**从来不在缓存里**，于是缓存命中 = 必然缺件。哨兵只证明 NuGet feed 就绪，却被当成整个工作目录就绪。

## 修复（仅 `.github/workflows/ci.yml`）

改动最终以 `c4872850 ci: download the cross SDK tarballs when the toolchain cache hits` 提交（43 增 / 19 删）。

1. **去掉哨兵早退**，改为按「后续步骤真正消费的文件」判定 feed 是否就绪：`.toolchain-ready` **且** `ilc-host-x64/tools/ilc` **且** `ilc-host-x64/tools/libjitinterface_x64.so` 同时存在才算 `feed_ready=1`。
2. **两个 SDK tarball 独立于缓存**：`[ ! -s "$sdk" ]` 时下载，因此冷启动、缓存命中、部分缓存三种情形下都会就位；下载后补 `[ -s ]` 存在性检查，sha256 校验改为对 `$sdk_arch` 变量而非硬编码路径。
3. **缓存命中只下两个 SDK tarball**：`feed_ready=1` 时跳过 artifacts 包与 ILCompiler host pack 的下载和 `unzip`/校验；未命中或部分命中时四件全下并重建 host pack。
4. **发布前显式前置检查**：`Publish NativeAOT (cross container)` 在写 `container.sh` 之前逐个检查两个 tarball，缺失时报 `::error::The cross container needs $f but it is missing.`，不再让 `tar` 抛出难以定位的子进程错误。

## 关键决策：不升缓存 key

刻意没有把两个 SDK tarball 塞进缓存。理由：那需要升 key（约 +1 GB 缓存）且失去对现有缓存条目的兼容。当前写法无需升 key，因此下一次运行正好会复现「缓存命中」这条失败路径，可直接验证修复。

## 验证（本地实测）

- `yaml.safe_load` 解析 `ci.yml` 与 `package.yml` 通过；`jobs.cross.steps` 15 个步骤结构完整。
- 抽取改动后的 `download` / `prepare feed` / `stage` / `publish` 步骤脚本，Git Bash 下 `bash -n` 全部通过。
- Git Bash + 桩程序（假 `curl`/`unzip`/`file`/`docker`/`sudo`/`readelf`）跑 6 个场景全绿：
  - 冷启动 → 4 次下载 + 1 次解包，两个 SDK tarball 就位；
  - **缓存命中（原失败场景）→ 只下 2 个 SDK tarball**，artifacts/ilc 包与解包均跳过；
  - 部分缓存（有哨兵但缺 host pack 文件）→ 自动补全 4 件并重建 host pack；
  - artifact 下载失败 → 退出码 1 且报 `One or more downloads failed.`；
  - 发布前缺 tarball → 退出码 1、错误点名缺失文件、不生成 `container.sh`；
  - 两个 tarball 齐全 → 正常生成 `container.sh` 并完成暂存（容器仍解包 host SDK）。
- 演练环境漏掉作业级变量 `CROSS_IMAGE` 会让 publish 步骤以 `unbound variable` 失败——这是桩环境缺变量，不是脚本缺陷，补齐后通过。
- `ci.yml` 为纯 LF；`core.autocrlf=true` 下 git 给出 CRLF 提示但不影响仓库内容。

## 边界与未验证项

- 未在 GitHub 上实跑修复后的工作流，也未推送（仓库 Git 纪律：推送/触发 Actions 需用户明确同意）。真正转绿需要一次 `master` 推送或带 cross RID 的运行；缓存 key 未变，首次运行即会走到刚修好的命中分支。
- 未改动 `cross` 作业其余步骤（成功运行 `44885895959` 已端到端验证过），也未动工作区里无关的 `UotanStudio/Locale/Common.zh-CN.resx` 改动。
- 一次性桩夹具建在 `%TEMP%\uotan-ci-fix`，验证后已删除。

## 相关

- 同族排查：`package.yml` `prepare` 无 checkout 导致 `gh` 取不到 release 资产（document `7bed2f9f-9b5f-4069-83f4-7373b9abd693`）。
