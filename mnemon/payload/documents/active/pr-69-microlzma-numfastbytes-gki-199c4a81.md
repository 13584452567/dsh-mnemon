---
id: "199c4a81-c271-4b18-aa7a-7a740d927112"
title: "PR #69 microlzma 验证：构建/互操作通过、numFastBytes 差异、GKI 挂载未验证"
description: "PR #69（microlzma 分支）实测：Windows/Alpine 631 测试、erofs-utils 帧比对与 bytesConsumed 单调性验证通过；唯一实质差异是 numFastBytes 轴缺失；GKI 5.10 QEMU 因 console/9p 环境限制未验证挂载。实施前分析见 c782409a、50739be4。"
status: "active"
created_at: "2026-12-11T00:03:24.836Z"
updated_at: "2026-12-11T00:03:24.836Z"
content_hash: "f0f6696d75ead2b819d0ad820f728d2d836a6be13d98a55c395f371290afc60d"
source_paths:
  - "UotanStudio.FileSystem/Erofs/Builder/ErofsBuilder.DenseCompression.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsCompression.cs"
  - "UotanStudio.FileSystem/Erofs/ErofsParser.DecoderContext.cs"
  - "reference/format/erofs/erofs-upstream/erofs-utils-master/lib/compressor_liblzma.c"
session_ids:
  - "mnemon-review-v1-c182cfe0-e403-40c3-919b-13574210bc84"
memory_body_ids:
  []
---

# PR #69 microlzma 验证结果：构建/互操作通过、numFastBytes 语义差异、GKI 挂载未验证

## 范围与目标

验证 LzmaNet PR #69（分支 `microlzma`，HEAD `e5e5fa0`）提出的 `MicroLzmaEncoder`/`MicroLzma` span API 能否替代仓库现有 EROFS MicroLZMA/LZMA-alone 后端，并评估迁移后是否仍满足 `UotanStudio.FileSystem` 现有构建需求。本文是 c782409a-dbdd-4bfb-b23c-0fa2c872630e（issue #68 API 契约评估）与 50739be4-9a71-4a05-9804-bcfa5d78c064（LzmaNet 替换风险核查）的实测后续：那两份是实施前分析、验收边界标注「未执行」，本文记录实际执行结果。未改动代码。

## 实测结果

### 构建与 PR 自带测试
- PR 分支 `microlzma`（HEAD `e5e5fa0`）构建：0 警告 / 0 错误。
- Windows（liblzma DLL 来自 Git 的 `liblzma-5.dll`）：631 total / 569 passed / 0 failed / 62 skipped；跳过项仅是需要 `xz` CLI 的用例。
- Alpine Linux 3.25 + .NET 11 + 系统 liblzma 5.8.5：631 total / 631 passed / 0 failed / 0 skipped。这是最关键结果——PR 声称的 liblzma `lzma_microlzma_encoder`/`decoder` 双向互操作全部真实通过：解码器互操作、编码器互操作、800 处单字节损坏判定一致性、各 preset/extreme/4 KiB–1 MiB 帧、非精确大小解码。

### erofs-utils frame comparison
- Alpine 安装 `xz-dev`，重编译 `/opt/uotan-erofs-gki/src` 的 erofs-utils 1.9.4（可用压缩器从仅 deflate 变为含 lzma），用 `mkfs.erofs -zlzma -b4096` 生成真实 LZMA 镜像（8192 字节、2 文件）。
- 独立 36 组参数探针（pcluster 4096/8192/16384/65536 × dict 4 KiB/64 KiB/8 MiB × preset 0/6/9）：`MicroLzmaEncoder.Encode` → `MicroLzma.Decode(exactSize:true)` 全部往返成功。
- 关键属性实测通过：`bytesConsumed` 随输入前缀单调不减——验证规划器二分查找所依赖的前提（见 `ErofsBuilder.DenseCompression.cs:195-225`）。

### GKI 5.10 QEMU 互操作（未完成，环境限制）
- 内核 `Linux version 5.10.270-android13-4-...` 在 QEMU 正常启动（需 `console=ttyS0 earlycon=uart8250,io,0x3f8,115200`）。
- erofs-utils 生成的 LZMA 镜像作为 virtio-blk 盘挂载给内核。
- 未拿到 `EROFS_MOUNT_OK` 与文件内容哈希：init 用户态输出始终无法回传——串口只显示内核日志、该 GKI 内核未编入 9p（`request_module fs-9p succeeded, but still no fs?`）、`/dev/kmsg` 用户态写入被内核过滤。静态 init 单独验证可正常写 kmsg/运行（`GKI_BOOT_OK v11`/`EROFS_MOUNT_OK` 来自独立 rootfs 验证），但整链 harness 取不到结果。类似竞态（多后台任务竞争写 `/tmp/init.c`）、脚本缓存问题均已排除，最终判定为 console/内核配置环境限制。
- 结论：这是环境限制，不能写成通过；需在能正常回传 init 输出的 harness 中补做。

## 对现有仓库需求的满足度

| 仓库需求（来源） | PR API | 结论 |
|---|---|---|
| 固定输出填帧 + `bytesConsumed`（planner 二分查找，`ErofsBuilder.DenseCompression.cs:195-225`） | `Encode(input, output, out consumed)` | 满足，单调性实测通过 |
| lc/lp/pb = 3/0/2 | `MicroLzmaOptions.Lc/Lp/Pb` | 满足 |
| 字典 = 按帧封顶的 2 的幂 4096…8 MiB（`ErofsCompression.cs:896` `ResolveLzmaDictionarySize`） | `DictionarySize` | 满足 |
| 解码精确大小 + 可选部分解码 | `Decode(..., exactSize)` | 满足（`ErofsParser.DecoderContext.cs:38`） |
| Extreme / level 109 | `Extreme` 布尔 | 满足 |
| 状态复用（探测器跨 probe 复用） | `MicroLzmaEncoder` 实例 | 满足 |
| numFastBytes（按等级 32…1024，`ErofsCompression.cs:676/801/918-919`） | 无 | 唯一实质差异，见下 |
| 8 MiB 字典上限由调用方校验 | 库只校验到 512 MiB | 符合 maintainer 设计 |

## 唯一实质差异：numFastBytes

PR 的 `MicroLzmaOptions` 只暴露 preset/extreme/lc/lp/pb/dict；`FromPreset` 隐含 nice_len/match finder/cut，但无 fast-bytes 轴。仓库当前把 EROFS level 1–9 映射到 `numFastBytes = 32..1024`（`ErofsCompression.cs:918-919`，表 `LzmaNumFastBytesByLevel = [32,64,128,128,256,384,512,768,1024]`），这是鉴权过的构建行为。换用 PR 后该维度不可表达——压缩字节会变（用户已允许重标定），但 `CompressionLevel` 中 LZMA 分支的部分语义（fast-bytes）丢失，等级语义退化。

缓解事实：erofs-utils 自身 `setlevel` 只调用 `lzma_lzma_preset`（preset/extreme），不单独设置 fast-bytes（`compressor_liblzma.c:70-92`）。按库对库等价性，PR API 与上游 erofs-utils 对齐；numFastBytes 是本仓库历史上的额外调优。

## 结论

- API 形状足以支撑 EROFS 构建器，与上游 erofs-utils 能力集对齐，frame comparison 证据充分（含 bytesConsumed 单调性）。
- 迁移主要工作是消化 numFastBytes 语义退化，或向 maintainer 申请增加该选项。
- GKI QEMU 挂载验证本环境未取到结果，不能据此宣称通过；需在仓库外、能正常回传 init 输出的 harness 中补做并标注未验证边界。
- 所有探针、PR 克隆与 WSL 临时产物已清理（`%TEMP%` 下 microlzma-verify / lzmanet-microlzma / dsh-gki-v10 等目录已删除）。

## 相关文档
- `c782409a-dbdd-4bfb-b23c-0fa2c872630e` — issue #68 MicroLzma API 契约评估与英文回复要点（本文前置分析）。
- `50739be4-9a71-4a05-9804-bcfa5d78c064` — LzmaNet API 契约实测与替换风险（字节兼容 / 非 2 的幂字典 / 流式退化）。
