---
id: "92122323-ef85-41f4-8b7c-55174178e538"
title: "CI 资源仓库检出失败：SHA-256 对象格式与 tarball 替代方案（UotanStudio）"
description: "actions/checkout 检出 uotan-dev/uotanstudio.assets 失败于 'mismatched algorithms: client sha1; server sha256'（仓库为 SHA-256 对象格式）；改为 gh api tarball + tar 解压的三处 ci.yml 改动、prepare 工具无 git 调用的等价性论证、本地验证结果（21 frames/25 rows、Release 0 警告 0 错误、format 通过、Assets 87/87）、不重建仓库的取舍与未推送/未实跑边界。"
status: "active"
created_at: "2026-12-06T19:49:52.953Z"
updated_at: "2026-12-06T19:49:52.953Z"
content_hash: "e9e3364caa9677b65bce681f57b20399a7b8e233805a32f5018873a0334962cc"
source_paths:
  - ".github/workflows/ci.yml"
  - "tools/prepare-embedded-assets.cs"
session_ids:
  - "mnemon-review-v1-1c86fb0d-a2f5-4db3-9ca2-a54e42078ea6"
memory_body_ids:
  []
---

# CI 资源仓库检出失败：SHA-256 对象格式与 tarball 替代方案（UotanStudio）

## 症状

推送后 CI 全部 job 失败，`Checkout embedded assets`（`actions/checkout@v5` 指向 `uotan-dev/uotanstudio.assets`）报：

```
fatal: mismatched algorithms: client sha1; server sha256
The process '/usr/bin/git' failed with exit code 128
```

重试 3 次后 job 失败。此前的「资源仓库空」问题已随推送消失，这是**另一个**独立故障。

## 根因

`git ls-remote` 返回的 `main` 是 64 位 SHA（`5f64cc69…48b0`），说明 `uotan-dev/uotanstudio.assets` 是以 **SHA-256 对象格式**创建的仓库。`actions/checkout` 用常规 SHA-1 初始化本地仓库，握手时算法不匹配，`git fetch` 直接失败。

本地最小复现，错误与 CI 逐字一致：

```powershell
git init
git fetch --depth=1 https://github.com/uotan-dev/uotanstudio.assets main
# fatal: mismatched algorithms: client sha1; server sha256
```

关键判据：**仓库内容本身是完好的**。用其 tarball 跑 `prepare --check --source` 得到 `21 frames and 25 manifest rows match the source`。

## 修复（仅 `.github/workflows/ci.yml`）

`tools/prepare-embedded-assets.cs` 中**没有任何 git 调用**（grep 计数为 0），只读 `index.json` 与帧文件，`RunSource` 完全不碰 `.git`；因此用归档包替代检出语义等价。

三处相同的 `actions/checkout`（gate、build 含 musl 容器路径、cross）统一替换为：

```yaml
      - name: Download embedded assets
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          set -euo pipefail
          mkdir -p .assets-source
          gh api "repos/uotan-dev/uotanstudio.assets/tarball/main" | tar -xz --strip-components=1 -C .assets-source
          test -f .assets-source/index.json
```

末尾保留 `index.json` 存在性断言，避免静默降级成空资源目录。已确认第 373 与 814 行的两个 `prepare` 调用分别位于 `build` 与 `cross` job 内，均已被上述下载步骤覆盖。

提交：`d73f34a3 ci: download embedded assets as an archive`（27 增 / 21 删，单文件），按仓库约定 `git commit -s` 带 `Signed-off-by: Zi_Cai <zicai@openatom.club>`。

## 验证（本地实测）

- `gh api` + `tar --strip-components=1` 完整复现 CI 步骤：5.4 MB，`index.json`、`frames/`、`LICENSES/` 到位。
- `prepare --check --source`：**21 frames / 25 manifest rows 与源一致**，且与现有缓存一致。
- `dotnet restore` + `dotnet build UotanStudio.slnx -c Release`：**0 警告 0 错误**（约 1 分 17 秒）。
- `dotnet format` whitespace 与 style：均通过（`WS_EXIT=0`）。
- `Assets` 命名空间定向测试：**87/87 通过**，确认内嵌 ohos/device 与 delivery 负载未受损。
- API 配额：5 次 tarball 请求后剩余 4961/5000，8 个并行 job 无压力。
- 临时目录已清理，`git status` 仅 `.github/workflows/ci.yml` 一处修改。

## 关键取舍：不重建资源仓库

SHA-1 与 SHA-256 只能在建库时选定，无法原地转换；走原生 git 克隆的唯一正确做法是**删除并重新创建** `uotan-dev/uotanstudio.assets`，会丢失现有提交与 URL 稳定性，属破坏性操作，未获授权不得执行。因此选择 tarball 方案：成本最低且不动远端。

代价：该步骤走 GitHub API（每个 job 约 1 个配额单位）。

## 边界与未验证项

- 提交已落库（`master...origin/master [ahead 1]`），但**未推送**；推送会触发 CI，需用户明确授权。修复后的 workflow 未在 GitHub 上端到端跑过。
- 未触碰用户的 `UotanStudio.Desktop/Properties/` 未跟踪目录及其它无关改动。
- 排障经验：`.github/workflows/ci.yml` 使用 CRLF 换行，按字符串匹配做替换会以 `unexpected occurrence count 0` 失败；应先确认行尾，或直接用带 `replace_all` 的编辑工具。

## 相关

- 同族 CI 排障：document `cafb9fb9-ac69-4f20-a411-f59ae0c7e4d8`（cross 作业工具链缓存命中导致 SDK tarball 缺失）。
- 同族 CI 排障：document `7bed2f9f-9b5f-4069-83f4-7373b9abd693`（package.yml `prepare` 无 checkout 时 `gh` 取不到 release 资产）。
