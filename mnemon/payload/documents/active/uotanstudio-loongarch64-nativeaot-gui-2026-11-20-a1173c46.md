---
id: "a1173c46-a257-429b-8e58-21a61107f61c"
title: "UotanStudio loongarch64 真机 NativeAOT 发布与 GUI 冒烟验证（2026-11-20）"
description: "在 Deepin 23.1 loongarch64 真机（192.168.89.14）本机编译 UotanStudio.Desktop NativeAOT 成功并完成 X11 GUI 冒烟验证：需手动补放 skiasharp.nativeassets.linux 4.157.0 的 linux-loongarch64 原生库，并安装 fonts-inter 解决 glyphTypeface 创建失败；附 CI 打包建议与未验证边界。"
status: "active"
created_at: "2026-11-19T18:40:29.514Z"
updated_at: "2026-11-19T18:40:29.514Z"
content_hash: "ca6acb8258b462ef6d5acf5ab5c56d9d4576789c563843dad991d82867d335d6"
source_paths:
  - ".github/workflows/loongarch-publish.yml"
  - "UotanStudio.Desktop/UotanStudio.Desktop.csproj"
  - "artifacts-loongarch64-smoke.png"
session_ids:
  - "mnemon-review-v1-bb24129f-ab42-451f-9a1c-d699d4895afb"
memory_body_ids:
  []
---

# UotanStudio loongarch64 真机 NativeAOT 发布与 GUI 冒烟验证（2026-11-20）

## 构建环境与方式（远端本机编译，非交叉）
- 目标机：192.168.89.14，深之度 Deepin 23.1（Preview），loongarch64，X11（非 Wayland），非 root。
- loongson/dotnet 社区 SDK 11.0.100（原生 loongarch64），`dotnet --info` 显示 RID: linux-loongarch64。
- `Private.SourceBuilt.Artifacts.11.0.100-rtm.26529.118` 提取 8 个运行时/ILCompiler 包作本地 feed。
- `dotnet publish -c Release -r linux-loongarch64 --self-contained true`，ILC 原生编译约 40 分钟。
- restore 经华为云 NuGet 镜像（mirrors.huaweicloud.com/repository/nuget，该远端唯一可达源）+ 1.3GB 离线包缓存。

## 产物
- `/tmp/uotan-build/out/UotanStudio.Desktop`：189,599,168 字节，ELF 64-bit LSB pie executable, LoongArch，interpreter /lib64/ld-linux-loongarch-lp64d.so.1，stripped；输出目录 20 个文件 / 约 200MB，Release + DebugType=none（与 CI 一致）。

## 运行期修复（GUI 冒烟中实测发现）
1. **libSkiaSharp.so 缺失**：NativeAOT publish 不会自动复制 SkiaSharp 原生资产。SkiaSharp.NativeAssets.Linux 4.157.0 实际含 `runtimes/linux-loongarch64/native/libSkiaSharp.so`（ELF64 LoongArch 实测）与 `linux-musl-loongarch64`；手工复制 SkiaSharp + HarfBuzzSharp（14.4.0.200，含 loongarch64 变体）的 .so 到输出目录后解决。注意远端解包路径出现 `runtimes\linux-loongarch64\native` 反斜杠形式，cp 前需按实际路径确认。
2. **Inter 字体缺失**：`Could not create glyphTypeface. Font family: Inter ...` 崩溃（TextBlock 渲染路径）；安装 `fonts-inter`（4.0~beta7+ds-1，Debian 仓库有）后解决。

## 最终结果
- 窗口 "UotanStudio 固件刷写工具"（1440x722）成功显示，中文渲染、菜单、停靠面板正常，进程稳定运行；截图已存仓库：`artifacts-loongarch64-smoke.png`。

## 对 CI（loongarch-publish.yml）的建议
- 打包步骤把 `skiasharp.nativeassets.linux` 包内 `runtimes/linux-loongarch64/native/*.so`（及 HarfBuzzSharp 同 RID）一并放入产物；现有 "SkiaSharp 缺 loongarch64" 的 workflow 注释已过时。
- 发布说明附带 fonts-inter 依赖说明，或启动时对缺 Inter 字体环境给出提示。

## 未验证边界
- 仅验证 GUI 主窗口静态渲染；设备连接、烧录等功能未手工测试。
- --managed-device-shell / --mcp-headless / --mcp 三种无头模式未测（AGENTS.md 手工冒烟项）。
- GitHub Actions loongarch-publish.yml 当日产物未与本机直连编译产物做对比。

相关文档：UotanStudio riscv64 原生资产覆盖评估（2026-11-16 修正），id fd43303c-33b1-4b48-a3ed-3ba7d9f6fc38（同族 RID 原生资产盘点方法与结论）。
