---
id: "97e46e1c-c774-49f9-9eba-ba7cd7d64844"
title: "SSH.NET → SshSharp 替换：消除 BouncyCastle 的 NativeAOT 体积收益实测（2026-12）"
description: "UotanStudio 用零依赖 SshSharp 1.3.0 替换 SSH.NET，使 BouncyCastle 从 AOT 产物消失、exe 减 9.93 MB；含 Tmds.Ssh 陷阱、3 处迁移面、API 要点、验证状态与待决的主机密钥校验取舍。"
status: "active"
created_at: "2026-12-11T04:32:32.687Z"
updated_at: "2026-12-11T04:32:32.687Z"
content_hash: "b85fcd4624c6d18d6584f5646bea89658eea1d572feb5038c50e4003c9196e7a"
source_paths:
  - "UotanStudio/Services/Remote/SshRemoteFileSystem.cs"
  - "UotanStudio/Services/Remote/RemoteFileSystemService.cs"
  - "UotanStudio/Services/SettingsPersistenceService.cs"
  - "UotanStudio/UotanStudio.csproj"
  - "Directory.Packages.props"
session_ids:
  - "mnemon-review-v1-8148054c-9850-41b4-8276-dfdaf4ea3946"
memory_body_ids:
  []
---

# 用 SshSharp 替换 SSH.NET 以消除 BouncyCastle（NativeAOT 实测，2026-12）

## 结论

UotanStudio 的 SFTP/SCP 远程文件实现由 SSH.NET 2026.0.1 换成 **SshSharp 1.3.0**，BouncyCastle.Cryptography 从发布产物中彻底消失，NativeAOT win-x64 单文件 exe **161.19 MB → 151.26 MB（-9.93 MB，-6.2%）**。

| 指标 | 替换前 | 替换后 |
| --- | ---: | ---: |
| exe（NativeAOT win-x64，自包含，同样命令） | 169,015,296 B（161.19 MB） | 158,604,288 B（151.26 MB） |
| BouncyCastle 编译进产物 | 6.53 MB | 0（mstat 中无任何 `Org.BouncyCastle` 类型） |
| SSH 实现编译进产物 | 368 KB（`Renci.SshNet.*`） | 1,010.37 KB（`SshSharp.*`，436 个类型） |

## 归因：BouncyCastle 是被传递引入的

- 仓库代码零处直接使用：全仓 grep `BouncyCastle`/`Org.BouncyCastle` 命中 0 条。
- 依赖链
  ```
  SSH.NET 2026.0.1 → BouncyCastle.Cryptography 2.7.0
  ```
  在 `UotanStudio.Desktop` 的 `project.assets.json` 中，全图只有 SSH.NET 一个包引入它。
- SSH.NET 只被一个文件使用：`UotanStudio/Services/Remote/SshRemoteFileSystem.cs`（唯一 `using Renci.SshNet`），由 `UotanStudio/Services/Remote/RemoteFileSystemService.cs` 的 `RemoteProtocol.Sftp or RemoteProtocol.Scp` 分支实例化。
- mstat 显示该依赖极不划算：SSH.NET 自身仅 368 KB，BouncyCastle 6.53 MB（144 个命名空间）。其中大量是与 SFTP 无关的重型子系统：`Pqc.Crypto.Falcon`(211 KB)、`SphincsPlus`、`Cmce`、`Dilithium`、`NtruPrime`、`Hqc`、`Tls`(280 KB)、`Cms`(136 KB)、`Bcpg.OpenPgp`(124 KB)、`Pkix`(106 KB)。

## 托管 SSH 包选型（易踩坑点）

| 包 | net11.0 依赖 | 结论 |
| --- | --- | --- |
| Tmds.Ssh 0.90.1 | `net11.0` 组依赖 `BouncyCastle.Cryptography 2.7.0` | ❌ 换它一分钱都省不下 |
| **SshSharp 1.3.0** | `net11.0` 空 group，零依赖 | ✅ 采用 |

Tmds.Ssh 常被推荐，但 nuspec 明确写了 BouncyCastle 依赖；选型前必须看目标 TFM 依赖组，而不是只看包的描述。

## 迁移面（仅 3 处）

1. `Directory.Packages.props`：`SSH.NET 2026.0.1` → `SshSharp 1.3.0`。
2. `UotanStudio/UotanStudio.csproj`（`PackageReference` 行）：改包名。
3. `UotanStudio/Services/Remote/SshRemoteFileSystem.cs`：按 SshSharp API 重写，保留原有 `_operationLock` 串行化（`SftpClient` 非并发安全）、惰性连接复用、`IAsyncEnumerable` 目录枚举、递归上传/下载语义。

SshSharp 的接入要点：

- `SshClient.ConnectAsync(host, port, new SshClientOptions{...}, ct)`，SFTP 经扩展方法 `client.OpenSftpAsync(ct)` 得到 `SshSharp.Sftp.SftpClient`。
- `HostKeyVerifier` 是 **required 成员**，必须显式给出策略。
- `RemoteFileEntry.ModificationTime` 已是 `DateTimeOffset?`，直接传给接受 `DateTime` 的 API 时不可再包一层。
- 客户端只提供 `DisposeAsync`（无同步 `Dispose`）。

## 验证状态

- 全量 `UotanStudio.slnx` Debug 构建：0 警告 0 错误。
- `UotanStudio.Tests.Architecture`：11/11 通过。
- `dotnet format whitespace --verify-no-changes`：干净。
- AOT 发布成功，未出现新的裁剪/AOT 警告（既有 Avalonia/Dock XAML IL2026 与 `Tmds.LibC` "will always throw" 属既有基线）。

**未验证**：真实 SFTP 服务器的连接、目录浏览、上传/下载均未对真机跑过；`UotanStudio.Tests` 不覆盖远程文件系统，按项目规则属必须人工验证的范畴。

## 待决策：主机密钥校验

SSH.NET 原始实现**从不校验主机密钥**（默认接受任意密钥），而 SshSharp 强制显式策略。为对齐旧行为，迁移版写的是 `SshHostKeyVerifier.FromDelegate((_, _) => true)`——等于明文保留中间人风险，SshSharp 文档明确说"绝不要发布这种配置"。三个方向：

1. 保持现状（显式接受，与旧行为一致）——零风险迁移，但继承旧问题。
2. `StrictHostKeyChecking.AcceptNew` + 受管 `known_hosts`（置于 `AppPaths.Root` 下），首次记录、后续校验——推荐；代价是后续连接需处理密钥变更提示。
3. 给 `RemoteConnectionProfile` 增主机密钥字段，让用户显式钉住。

该决策影响安全语义而非体积，未代用户决定。

## 附带事实

- SCP 档位原本就走 SSH 的 SFTP 子系统（不是真正的 SCP 协议），SshSharp 保留这一语义；SshSharp 另有原生 SCP，若让 SCP 档位真正走 SCP 属于独立的行为变更。
- `RemoteConnectionProfile` 目前没有主机密钥字段；`RemoteProtocol` 枚举定义在 `UotanStudio/Services/SettingsPersistenceService.cs`。

## 相关文档

- `7bfa005b-61f7-40f8-a0d8-4c81a9e001e8`：SSH.NET + FluentFTP 的 NativeAOT 实测与火绒误报处置（选型与陷阱基线）。
- `d850e9e9-62b1-41c4-b910-6e9e6a5f51c4`：UotanStudio 发布体积归因，BouncyCastle 在其中被列为大件之一；本文给出该大件的实测消除路径。
