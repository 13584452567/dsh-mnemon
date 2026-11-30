---
id: "d850e9e9-62b1-41c4-b910-6e9e6a5f51c4"
title: "UotanStudio 发布体积归因与瘦身实测（NativeAOT win-x64，2026-11）"
description: "发布目录 324.67 MiB 逐层归因（PDB 38.3%、EXE 50%、XML 4.7%）、ILCompiler map 的 EXE 内部组成与程序集来源、brotli 可压缩性，以及剔 PDB/XML 与 IlcGenerateStackTraceData 的实测收益和未验证边界。"
status: "active"
created_at: "2026-11-21T21:35:00.513Z"
updated_at: "2026-11-21T21:35:00.513Z"
content_hash: "5ffb5940243921b72fc22b14c30639ba4da96dec7ab3844b084ffa84f9b22be5"
source_paths:
  - "UotanStudio.Desktop/UotanStudio.Desktop.csproj"
  - "UotanStudio.Desktop/AGENTS.md"
  - "AGENTS.md"
session_ids:
  - "mnemon-review-v1-89d6a3ff-9822-4154-a78d-7206d6bf9e8a"
memory_body_ids:
  []
---

# UotanStudio 发布体积归因与瘦身实测（NativeAOT win-x64，2026-11）

> 范围：`dotnet publish UotanStudio.Desktop -c Release -r win-x64` 产物的逐层体积归因（发布目录 → PE 节区 → ILCompiler map 节点 → 程序集），以及可实施缩减项的实测收益。
> 关联文档：`b4c0eb13-4c71-4066-b8eb-d5e87d096ba1`（NativeAOT 发布瘦身与本地构建加速，2026-10-27，DebugType/构建耗时）；`7bfa005b-61f7-40f8-a0d8-4c81a9e001e8`（远程传输库选型的体积代价）。
> 本文只记录实测数字与判断依据；本轮**未落地任何 csproj 改动**，实验产物（`artifacts/sizemap`、`sizeopt1`、`sizeopt2`、map 文件）已删除。

## 1. 发布目录构成（324.67 MiB）

| 类别 | 体积 | 占比 |
| --- | --- | --- |
| `UotanStudio.Desktop.exe`（NativeAOT 原生镜像） | 162.23 MiB | 50.0% |
| PDB 调试符号 | 124.45 MiB | 38.3% |
| 原生库（`libSkiaSharp` / `av_libglesv2` / `libHarfBuzzSharp` / `libonigwrap` / `libusb-1.0` / `conpty`） | 15.41 MiB | 4.7% |
| XML 文档注释（`GenerateDocumentationFile` 产物） | 15.21 MiB | 4.7% |
| 其它（licenses、`Assets` 图标等） | 7.37 MiB | 2.3% |

关键点：PDB 几乎全是**原生包自带的符号**——`libSkiaSharp.pdb` 95.20 MiB、`libHarfBuzzSharp.pdb` 23.54 MiB，托管程序集 PDB 合计仅约 5.7 MiB。也就是说 `UotanStudio.Desktop.csproj` 里 Release 的 `DebugType=none` 只影响托管产物，挡不住 NuGet 原生包的 PDB 被复制到 publish 目录。

## 2. EXE 内部（PE 与 map 归因）

该 exe 是**纯原生 PE**：CLR 目录为 0、无 single-file bundle 标记。6 个节区：`.text` 57.71 / `.rdata` 88.17 / `.data` 8.23 / `.pdata` 3.48 / `.reloc` 4.63 MiB。

用 `IlcGenerateMapFile` 产出的 336.4 MiB `UotanStudio.Desktop.map.xml` 按节点聚合，可归属 150.42 MiB：

| 组成 | 体积 | 占比 |
| --- | --- | --- |
| `MethodCode`（约 269k 个方法） | 53.74 MiB | 35.7% |
| `ResourceData`（zstd 帧） | 27.34 MiB | 18.2% |
| `ConstructedEEType`（约 193k 个类型） | 23.41 MiB | 15.6% |
| `GCInfo` / `ArrayOfFrozenObjects` / `Metadata` | 22.70 MiB | 15.1% |
| 泛型字典 + 反射表 + 接口分派 + RVA 常量 | 14.61 MiB | 9.7% |
| 堆栈跟踪映射 | 1.28 MiB | 0.8% |

map 中方法/类型节点名形如 `Assembly_Namespace_Type_Method`（`S_P_CoreLib` 即核心运行库），按已知程序集前缀做最长匹配即可归因。主要来源：

- 类型：`S_P_CoreLib` 11.98 MiB、`System.Text.Json` 2.92 MiB、`Irihi.Iconica.TDesign` 1.71 MiB、`System.Linq` 1.49 MiB、`Avalonia.Base` 1.35 MiB、BouncyCastle 0.31 MiB。
- 方法代码：核心运行库、Avalonia、`UotanStudio.Firmware`(3.12 MiB)、`UotanStudio.Comm`(1.94 MiB)，以及第三方 BouncyCastle、`Semi.Avalonia`、Ursa、SharpCompress、DiscUtils、ModelContextProtocol。
- `FieldRvaData` 1.70 MiB 集中在 BouncyCastle 的 `__PrivateImplementationDetails` 常量表（4 张合计约 0.87 MiB）。

内嵌资源明细：`fonts` 9.42 MiB（原始 15.38）、`ohos/device` 3.32、`drivers/*` 约 3.5、`delivery` 0.80。**未验证**：map 的 `__embedded_resourcedata` 是单节点，与清单 19.79 MiB 差约 7.5 MiB，未拆到单个资源。

## 3. 可实施缩减项（按确定性排序）

1. **发布时剔除 PDB：约 -124.45 MiB（发布目录 -38.3%）**。加 `-p:CopyOutputSymbolsToPublishDirectory=false`，或发布后删除。运行时零影响，仅失去符号化调试。
2. **不发布 XML 文档：-15.21 MiB**。`GenerateDocumentationFile` 是编译期需求，产物无需随包；用 `-p:CopyOutputXmlDocumentationToPublishDirectory=false`。注意这两个属性若作为全局 `-p:` 传入会影响所有被引用项目——本轮曾用 `-p:GenerateDocumentationFile=false` 全局传参导致发布失败，正确做法是只作用于入口工程。
3. **`-p:IlcGenerateStackTraceData=false`：实测 -2.76 MiB（-1.7%）**。真实发布对比 162.23 → 159.47 MiB。代价不是零：NativeAOT 异常堆栈只剩地址、没有方法名，属于需要维护者拍板的取舍（项目把异常写进 `LogService`，通常可接受）。
4. **驱动资源改按需下载：约 -3.5 MiB**。资源已按目标平台门控，但 Windows 包仍带全部压缩帧；项目已有 `UotanStudio.Net` 与 `AppPaths` 基础设施可承载。

前三项合计约 -142 MiB（-44%），前两项对性能与行为完全无影响。

## 4. 需要代价的方向

- **整镜像外部压缩**：实测 brotli-5 下 `.text` 57.71 → 18.51 MiB（32.1%）、`.rdata` 88.17 → 40.23 MiB（45.6%），整包约 162 → 54 MiB。代价是启动时解压到磁盘/内存映射，首次启动变慢；适合安装包渠道（MSIX/绿色包），对免安装即用是负优化。注意 brotli-11 压 88 MiB 会超过 120 s 超时，量化请用低质量参数。
- **裁依赖**：BouncyCastle（约 4 MiB 方法 + 0.87 MiB 常量表）、SharpCompress、DiscUtils、`System.Text.Json` 都是大件；替换为 BCL 或已有 `UotanStudio.Compress`/`UotanStudio.Hash` 门面属于砍功能面，需逐项确认调用点。

## 5. 未验证边界

- `MetadataUpdaterSupport` / `EventSourceSupport` / `DebuggerSupport` / `UseSystemResourceKeys` 等组合开关**未完成实测**（实验被提前终止），不得按"已验证有效"计入；叠加效果与是否引入新的 IL2026/IL3050 也未验证。
- PDB/XML 关闭后的真实发布包未产出，减幅来自目录实测而非端到端对比。
- 任何真实设备与 GUI 冒烟均未执行。
- 采样时的 AOT 校验状态：该次发布未因裁剪新增硬失败，但存在既有的 Avalonia/Dock XAML IL2026 警告（`TypeUtilities.TryConvert` 等）与 `Tmds.LibC`/`MicroCom` "will always throw" 提示，可作为后续警告基线参考。
