---
id: "2741e99d-5a88-4634-8ef9-f53b190a2377"
title: "dsh-mnemon 同步失败：文档被写成全 NUL 字节的根因、修复与验证"
description: "手动同步报 Documents payload identity does not match 的根因（文档文件全 NUL，sizeBytes 仍匹配）、数据位置、二进制扫描+镜像恢复步骤，及 parseDocumentIndex/checksums/base.json 的实跑验证与推送未验证边界。"
status: "active"
created_at: "2026-11-30T07:47:03.206Z"
updated_at: "2026-11-30T07:47:03.206Z"
content_hash: "4ec7ede84a644bb5c2200155315701c7e5733e72621445ba2de97c5733b79cda"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-19242ea4-6f7c-47d3-a302-2e98513fe417"
memory_body_ids:
  []
---

# dsh-mnemon 手动同步失败排查：文档文件写成全 NUL 字节（payload identity does not match）

## 症状
在 dsh-mnemon 页面点「手动同步」失败；报错指向 Documents payload 校验，信息形如
`Documents payload identity does not match <相对路径>`。远程仓库、网络、凭据都不是原因。

## 根因
本地 Documents 下有两份 Markdown 被写成了**全 NUL（0x00）字节**：长度与索引中的 `sizeBytes` 一致，但内容全零，典型的断电/崩溃/强杀写入损坏。

插件在导出前调用 `assertDocumentPayload`（`C:/Users/28319/.dsh/profiles/desktop/node_modules/dsh-mnemon/lib/index.js` 约 3534 行）：

```js
const frontmatterEnd = markdown.startsWith("---\n") ? markdown.indexOf("\n---\n", 4) : -1;
if (frontmatterEnd < 0 || !fm.includes(`id: ${JSON.stringify(document.id)}`))
  throw new Error(`Documents payload identity does not match ${document.relativePath}`);
```

全 NUL 后文件不再以 `---\n` 开头 → frontmatter 解析失败 → 抛出上述错误。**尺寸校验反而通过**，所以只看 sizeBytes 掩盖了问题。

当次命中的两份文档（均为 2026-10 / 11 的 UotanStudio 相关笔记）：
- `rkdl-rockusb-flash-528b-rkdeveloptool-2026-10-5cf3d40c.md`（5301 字节全 NUL）
- `uotanstudio-nativeaot-2026-10-27-b4c0eb13.md`（6283 字节全 NUL）

## 数据位置（便于下次排查）
- 文档与索引：`<workspace storage>/documents/{active,archived}/*.md` + `index.json`
- 同步镜像与远端缓存：`.mnemon/workspaces/<hash>/state/sync/git/mnemon`（含 `checksums.json`、`base.json`、`tombstones.json`）
- 运行时记忆：`state/.../runtime`（`version=1`，当次 11 条）
- 插件从磁盘实时读取：`readCurrentDocuments`（约 3731 行）每次 `readFileSync` 重建内存结构，因此修好文件即生效，无需重启进程。

## 修复步骤
1. 用**二进制**方式扫描（文本工具会隐藏 NUL）：对每个 `documents/**/*.md` 统计非零字节数，`nonzero==0 && len>0` 即命中。
2. 在同步镜像 `.mnemon/workspaces/.../state/sync/git/mnemon` 里找到同名完好副本，逐项核对 `id`、`sizeBytes`、`contentHash` 与当前 `index.json` 一致。
3. 先把坏文件备份到 `%TEMP%`（当次为 `%TEMP%\mnemon-corrupt-backup-20261130`），再用副本覆盖恢复（保留原长度与 frontmatter 中的 `id: "<uuid>"`）。
4. 全目录重扫确认没有其它全零文件，并确认 `tombstones.json` 中不含这两份文档（否则合并会被判为已删除）。

## 验证（当次实跑）
- 用插件真实 `parseDocumentIndex`（来自 `dsh-mnemon-source-contracts`）+ 同款 payload 校验：178 份文档，**0 失败**。
- 远端缓存包：`checksums.json` 89 个文件 **0 校验和不符**，84 份文档 payload **0 问题**。同步流程是「先 import 远端包，再导出推送」，两侧均已干净。
- 一致性：两份文档的 `documentVersion`（canonical JSON + sha256，忽略 `lastAccessedAt`）与 `base.json` 完全一致 → diff 判为未变更，不会误删/冲突（当次 178 份中 94 份为 base 之后新增，元数据变更 0）。
- 索引在排查期间自行从 177 增长到 178，证明读写路径正常。

## 未验证边界与后续
- **推送未验证**：本地 git 仓库没有 `origin`（`git ls-remote origin` 报 `'origin' does not appear to be a git repository`），远端地址只存在于插件配置，推送需要页面里配置的凭据；且同步入口是页面 RPC，agent 无法直接触发。
- 全 NUL 属磁盘写入层损坏信号；若再次出现，应检查磁盘健康，并回溯这两份文档的原始写入来源。
