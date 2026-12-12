---
id: "fefbb46d-f508-4115-91d4-f734480a335e"
title: "UotanStudio Compress 方法契约重构与交付提交记录（2026-12-10）"
description: "已完成并验证的压缩库重构交接：新增 Contracts 能力接口与 Methods/<Format> 布局、注册表与 CompressionService 路由、下游命名空间/实例迁移、CI updater 资源夹具自包含修复，以及四个分类提交与验证结果。"
status: "active"
created_at: "2026-12-10T01:53:09.741Z"
updated_at: "2026-12-10T01:53:09.741Z"
content_hash: "0bc5d0c3ddf1d7e550d14dd680705ea9d9b78552230cd7af7f5113caa697e60f"
source_paths:
  - "UotanStudio.Tests/Delivery/EmbeddedUpdaterAssetTests.cs"
  - "UotanStudio.Compress/AGENTS.md"
  - "UotanStudio.Compress/README.md"
  - "UotanStudio.Compress/CompressionMethods.cs"
  - "UotanStudio.Compress/CompressionService.cs"
  - "UotanStudio.Compress/Methods/Registry.cs"
  - "UotanStudio.Desktop/Properties/launchSettings.json"
session_ids:
  - "mnemon-review-v1-15fd0ae8-cfb7-42f9-b357-6eb921899309"
memory_body_ids:
  []
---

# UotanStudio Compress 方法契约重构与交付提交记录（2026-12-10）

这是已完成、仅本地提交（未推送）、工作区干净的一次性交接。范围：`UotanStudio.Compress` 核心抽象、全仓下游调用方迁移、测试夹具 CI 修复、桌面 launchSettings 独立提交。

## 提交顺序（master，均未推送）

1. `6a157d15 fix(tests): make the updater asset fixture self-contained`
   - `UotanStudio.Tests/Delivery/EmbeddedUpdaterAssetTests.cs`：原来读取被 gitignore 的 `reference/resource/uotanstudio.assets`，新 checkout/CI 没有该目录，导致 `LocalAssetSourceTransport` 在读 delivery catalog 时即失败，测不到 delivery tool service 或缓存复用。
   - 改为在测试 temp root 下生成合成资源仓库：zstd 帧内一个带必需 Edify 符号的最小 ELF updater stub，加一份从这些字节推导 digest/length 的 `index.json`。三个测试断言同一个合成 catalog，保持无网络 I/O，`Dispose` 清理临时文件。
   - 移除了静态 `_currentRoot` 字段，改为实例字段 `_repositoryRoot` 由 `CreateAssetRepository(_root, _updater)` 返回。
2. `367b21f4 refactor(compress): group codecs behind method contracts`（44 files，+591/-441，含 rename detection）
   - 新增 `UotanStudio.Compress/Contracts/`：能力接口 `ICompressionMethod`、`IByteArrayCompressor`、`IByteArrayDecompressor`、`IStreamCompressor`、`IStreamDecompressor`、`IIncrementalCompressionSource`、`IIncrementalDecompressionSource`、`IFormatDetector`、`IBlockCodec`。
   - 新增 `CompressionMethods.cs` 与 `Methods/Registry.cs`：按格式解析到单例 method；`CompressionService` 经这些接口路由数组条目，保留既有 legacy/unsupported-format 行为。
   - 所有实现迁入 `Methods/<Format>/`（Brotli、Bzip2、Deflate、Gzip、Lz4、Lzma、Lzop、Xz、Zlib、Zstd），codec 与 compressor 同目录；删除 `Compressors/DeflateReadStream.cs` 与 `Internal/CompressionLevelMapper.cs`。
   - zlib 由 SharpCompress 改为 in-box `ZLibStream` / `ZLibDecoder`（含移除 SharpCompress 专用 deflate level mapper），与其余 BCL-backed 格式的 level 映射一致。
   - 格式域原始原语仍为 public，供 filesystem cluster、boot 组件、OTA delta、厂商容器使用；只移动命名空间/目录。同步更新 `UotanStudio.Compress/AGENTS.md` 与 `README.md`。
3. `9327a260 refactor: follow the compression method layout`（32 files，+102/-98）
   - 下游调用方跟进 `Methods/<Format>` 命名空间与单例 `Instance` 调用：宿主、Firmware、FileSystem、Comm、Pipeline、Benchmarks、Tests。
   - Squashfs zlib 与 DTBO zlib 从直接 BCL 压缩流改为走公共 `CompressionService`，由库负责 zlib 实现。
   - Comm guide 指向移动后的 `Lz4BlockCodec`。
4. `a9e21a62 chore(desktop): add local launch profiles`（1 file，+11）
   - 新增 `UotanStudio.Desktop/Properties/launchSettings.json`：IDE 启动的 project 与 WSL profile；WSL profile 不写死发行版，无机器特定目标。

## 验证证据（均针对提交后状态）

- `dotnet build UotanStudio.slnx --nologo -c Debug -m`：0 warnings、0 errors，全部项目编译通过。
- `dotnet format UotanStudio.slnx whitespace --no-restore --verify-no-changes` 与 `style --verify-no-changes`：通过。
- `EmbeddedUpdaterAssetTests`：3/3 通过。
- 四个提交的 `git log` 消息均为英文 Conventional Commit，带 `Signed-off-by: Zi_Cai <zicai@openatom.club>`，无 `Co-authored-by`、无 AI 生成标记；`=== BAD TRAILERS === none`。

## 未验证边界

- 未执行 NativeAOT `dotnet publish -c Release -r win-x64 --self-contained`；未做性能基准与真实设备/硬件验证。最终 slnx Debug 构建、format 与定向测试已通过，但不能据此声称 AOT 或性能验证通过。
- 改动只在本地提交，未推送远程。

## 相关文档

- NuGet 替换可行性与 EROFS 裁决见 `c5d33ce7-5057-409b-b61f-21c37b240fc8`、`e08861d8-51ce-4afa-ac7e-39a0b0114b14`。
- 压缩/文件系统格式域原语的不可信输入与字节保真约束仍以 `UotanStudio.Compress/README.md`、`AGENTS.md` 及根目录 `AGENTS.md` 为准。
