---
id: "fd43303c-33b1-4b48-a3ed-3ba7d9f6fc38"
title: "UotanStudio riscv64 原生资产覆盖评估（2026-11-16 修正）"
description: "riscv64 AOT 发布原生资产盘点修正：SkiaSharp 与 HarfBuzzSharp 钉定版本已含 linux-riscv64（ELF 实测），Onigwrap 1.0.10 为唯一功能性缺口，Porta.Pty、Tmds.LibC、System.IO.Ports 为特性级缺口；riscv-publish.yml、VERIFICATION.md、Desktop 的 AGENTS.md 三处过时记录待更新。"
status: "active"
created_at: "2026-11-16T08:56:03.994Z"
updated_at: "2026-11-16T08:56:03.994Z"
content_hash: "91fd1c27293ddc6729e5405a6f2abef636da4e32da794bdeb9106b144e3e5add"
source_paths:
  - ".github/workflows/riscv-publish.yml"
  - "VERIFICATION.md"
  - "UotanStudio.Desktop/AGENTS.md"
  - "Directory.Packages.props"
  - "UotanStudio.Desktop/UotanStudio.Desktop.csproj"
session_ids:
  - "mnemon-run-v1-fedeb3e9-7e52-40a2-b6f7-055243f85ce7"
memory_body_ids:
  []
---

# UotanStudio riscv64 原生资产覆盖评估（2026-11-16 修正）

> 评估对象：`dotnet publish UotanStudio.Desktop -c Release -r linux-riscv64`（NativeAOT，混合交叉发布，工作流 `.github/workflows/riscv-publish.yml`）。
> 修正背景：工作流与 VERIFICATION.md 原记录「SkiaSharp 无 linux-riscv64 原生库」为阻塞缺口；2026-11-16 用户指出 `skiasharp.nativeassets.linux.4.156.1.nupkg` 内含 riscv64 二进制，经本地 ELF 头实测证实属实，原记录过时。
> 关联文档：`7bfa005b-61f7-40f8-a0d8-4c81a9e001e8`（SSH.NET + FluentFTP NativeAOT 实测，win-x64 侧发布）。

## 1. 已验证事实（本地 NuGet 缓存 ELF 头实测，2026-11-16）

- `SkiaSharp.NativeAssets.Linux 4.156.1`（`Directory.Packages.props` 钉定版本）：
  - `runtimes/linux-riscv64/native/libSkiaSharp.so`（11,036,328 字节）——ELF64 machine=RISC-V（已验证）
  - `runtimes/linux-musl-riscv64/native/libSkiaSharp.so`（11,206,824 字节）——ELF64 RISC-V（已验证）
  - 另含 `linux-loongarch64` / `linux-musl-loongarch64`
- `HarfBuzzSharp.NativeAssets.Linux 14.4.0.101`（钉定版本）：`linux-riscv64` + `linux-musl-riscv64` + loongarch64 变体均存在。
- 脚注：清缓存前本地 4.156.0 的 `linux-riscv64/libSkiaSharp.so` 读出非合法 ELF（本地缓存损坏）；钉定的 4.156.1 合法，CI 每次从源拉取不受影响。同日已执行 `dotnet nuget locals all --clear`（四类缓存全清，损坏条目随之消失）。

## 2. Desktop 发布依赖图全量扫描（project.assets.json，153 包）

含 `runtimes/` 的原生资产包与 riscv64 覆盖：

| 包 | linux-riscv64 | musl-riscv64 | loongarch64 | 结论 |
| --- | --- | --- | --- | --- |
| SkiaSharp.NativeAssets.Linux 4.156.1 | YES | YES | YES | 覆盖 |
| HarfBuzzSharp.NativeAssets.Linux 14.4.0.101 | YES | YES | YES | 覆盖 |
| Onigwrap 1.0.10 | no | no | no | 唯一功能性缺口 |
| Porta.Pty 2.2.4 | no | no | no | pty/终端特性失效 |
| Tmds.LibC 0.2.0 | no | no | no | pty 依赖 |
| System.IO.Ports 11.0.0（按 RID 原生包组） | no | no | no | 串口失效 |

其余判定：

- `Avalonia.Angle.Windows.Natives` / `Avalonia.Native` / SkiaSharp 与 HarfBuzzSharp 的 macOS、Win32 包 / `Microsoft.Win32.SystemEvents` / `Microsoft.Windows.Console.ConPTY` / `System.Drawing.Common` / `System.Security.Cryptography.Pkcs`：win、osx 专属或 unix meta 包，与 linux-riscv64 无关。
- `Sdcb.SimdCodecs` 系列（1.4.0 / 2.0.0 及 abstractions、png、jpeg）：包内无 `runtimes/`，纯托管包装层。
- `runtime.*.runtime.native.System.IO.Ports` 组：`runtime.linux-riscv64.runtime.native.System.IO.Ports` 在 nuget flat container 不存在（404 实测）。
- UotanStudio.* 本地项目纯托管，AOT 无碍。

## 3. 修正后的结论

| 维度 | 原判定 | 修正后 |
| --- | --- | --- |
| SkiaSharp linux-riscv64 原生库 | 缺失（workflow、VERIFICATION.md 记录） | 4.156.1 已包含，ELF64 RISC-V 已验证 |
| riscv64 全量 AOT 发布阻塞缺口 | SkiaSharp | 无已知阻塞缺口（全量发布尚未实际执行过） |
| Onigwrap 1.0.10 | 第二缺口 | 唯一残留功能性缺口（13 个 RID 无 riscv64） |

发布 `-r linux-riscv64` 时 restore 与 publish 会自动把 `runtimes/linux-riscv64/native/libSkiaSharp.so` 复制进发布目录，GUI 渲染路径预期可通。

## 4. 功能性与特性级缺口明细

- **Onigwrap 1.0.10**（TextMateSharp 的原生依赖，宿主 CodeEditor 引用）：13 个 RID（linux-arm64 与 x64、musl、bionic、osx、maccatalyst、win）均无 riscv64 → 语法高亮软失败（CodeEditor try/catch 兜底，纯文本降级），非致命。
- **Porta.Pty 2.2.4 + Tmds.LibC 0.2.0**：仅 linux-arm64 与 x64 及 osx → 终端、pty 特性在 riscv64 失效。
- **System.IO.Ports 11.0.0**：对应 linux-riscv64 的 RID 原生包不存在 → 串口设备（UotanStudio.Comm 串口路径）在 riscv64 失效。

## 5. 待更新的过时记录（改前请复核行号）

- `.github/workflows/riscv-publish.yml`：头部注释与结尾 `::warning::SkiaSharp has no linux-riscv64 native assets...`
- `VERIFICATION.md` L85「SkiaSharp riscv64 原生库缺口未解」
- `UotanStudio.Desktop/AGENTS.md` L31 同句

## 6. 建议下一步

实际执行一次 riscv64 全量 Desktop AOT 发布（按 `riscv-publish.yml` 的混合交叉路径），把此前的 hello-world 闭环升级为全量验证，并以结果回填第 5 节三处文档。
