---
id: "51661ebf-5726-4a90-8090-cfe069640436"
title: "HTC RUU 固件格式读取与解压兼容实现（UotanStudio，2026-11）"
description: "RUU ZIP 家族（普通/0x100 签名前缀/Htc@egi$ 加密/LaR@eZip 多段）的检测、元数据、AES-128-CBC 密钥搜索解密与有界解包；处理器注册、.ruu 文件关联到 img 图标、三份 GPL 参考仓 vendored、实测验证数字与三处未验证边界。"
status: "active"
created_at: "2026-11-27T09:23:26.169Z"
updated_at: "2026-11-27T09:23:26.169Z"
content_hash: "cd5c227dac4ab8a7eb170a186b7544df9180cbb7e8e9f3e5632db8d2bcadd8f0"
source_paths:
  - "UotanStudio.Firmware/VendorFirmware/Htc/Ruu/RuuFormatHandler.cs"
  - "UotanStudio.Firmware/VendorFirmware/Htc/Ruu/RuuFormat.cs"
  - "UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs"
  - "UotanStudio.Tests/Firmware/RuuFormatHandlerTests.cs"
  - "UotanStudio/Services/FileAssociationService.cs"
  - "UotanStudio.Tests/Services/FileAssociationServiceTests.cs"
  - "README.md"
  - "README-EN.md"
  - "reference/README.md"
  - "reference/_local-backup/pull-ruu.ps1"
session_ids:
  - "mnemon-review-v1-a5acc80d-a180-40fd-be68-b85e4a031352"
memory_body_ids:
  []
---

# HTC RUU 固件格式读取与解压兼容实现（UotanStudio，2026-11）

2026-11 完成的一次功能实现：为 UotanStudio 增加 HTC RUU 固件 ZIP 家族的只读检测、元数据读取与解压兼容。与既有酷派 CPB 处理器（文档 1d17fe25）同属「厂商固件格式处理器」模式，但格式与密码学路径完全不同。

## 格式识别与处理路径

处理器 RuuFormatHandler 实现 IReadonlyFormatHandler，按内容做检测，覆盖 RUU 的几种容器形态：

- 普通 ZIP；
- 带 0x100 签名前缀的 ZIP；
- 带 Htc@egi$ 加密头的加密包；
- LaR@eZip 多段容器。

加密数据在密钥表中搜索到正确密钥后，经 AES-128-CBC 流式解密，再交给 ZipContainer 解出条目。密钥表与密钥映射由上游 keydata.h / keymap.h 逐字节转生为 RuuKeydata.g.cs / RuuKeymap.g.cs（5952 / 6400 字节，已校验一致）。RUU 新代码只用 BCL 密码学原语，不依赖反射，因此不触发裁剪/AOT 警告。

所有偏移、长度、条目数均做边界与溢出校验；临时文件留在 %TEMP% 并在完成后删除；CancellationToken 贯穿全程。

## 改动文件

- UotanStudio.Firmware/VendorFirmware/Htc/Ruu/RuuFormatHandler.cs：IReadonlyFormatHandler 实现，按内容检测、元数据读取、解密/解包入口。
- UotanStudio.Firmware/VendorFirmware/Htc/Ruu/RuuFormat.cs：普通 ZIP / 0x100 前缀 / Htc@egi$ 加密头 / LaR@eZip 多段的解析。
- UotanStudio.Firmware/VendorFirmware/Htc/Ruu/RuuKeydata.g.cs 与 RuuKeymap.g.cs：上游密钥表与映射的逐字节转生。
- UotanStudio.Firmware/Application/Formats/FirmwareFormatRegistry.cs：注册处理器，.ruu 扩展名自动进入固件打开路由。
- UotanStudio/Services/FileAssociationService.cs：.ruu 加入已知/默认关联，映射到现有 img 图标（复用 img.png / img.ico，未新增图片）。
- UotanStudio.Tests/Firmware/RuuFormatHandlerTests.cs：检测、元数据、普通/签名/加密 ZIP 往返解包、负例。
- UotanStudio.Tests/Services/FileAssociationServiceTests.cs：.ruu 关联测试更新。
- README.md / README-EN.md：厂商包表格加入 HTC RUU。
- reference/README.md 与 reference/_local-backup/pull-ruu.ps1：三份参考仓条目/来源记录与更新脚本。

三份 GPL 参考仓库（ruuveal、unruu、HTC-RUU-Decrypt-Tool）vendored 到 reference/format/ruu/，保留上游 origin 与 HEAD。GPL 源码仅作行为对照，未编译、未链接进产品。

## 验证（已执行）

- 全量 dotnet build UotanStudio.slnx（Debug）：成功，0 警告 0 错误。
- 固件测试命名空间：4520 通过 / 0 失败；RUU 用例子集 7/7，文件关联 15/15，架构守卫与命名空间守卫均通过。
- dotnet format 的 whitespace --verify-no-changes 与 style --verify-no-changes：通过。
- NativeAOT dotnet publish UotanStudio.Desktop/UotanStudio.Desktop.csproj -c Release -r win-x64 --self-contained：成功生成发布目录 bin/Release/net11.0/win-x64/publish/。IL 警告（IL3053/IL2026/IL2104）全部来自既有第三方依赖（Semi.Avalonia.Dock、Common.Logging、Avalonia XAML、Makaretu.Dns），无一处指向 RUU 新代码。

## 未验证边界

- InstallShield 外层 .exe：RUU 安装包外壳需 libunshield 解出 rom.zip，本次未实现也未验证；当前仅处理内部 ROM ZIP 家族。
- 真实固件样本：无真实设备/厂商镜像，加密解密只做自造样本往返测试，未与真实 RUU 文件互验。
- 操作系统文件关联注册：.ruu 已接入应用内路由与图标映射，但系统级注册（注册表/桌面条目）需在实际安装环境验证，未声称已通过。

## 工作区与提交状态

工作区同时存在来自并行任务的既有改动，本任务只触碰 RUU 相关文件，未执行任何提交/推送。
