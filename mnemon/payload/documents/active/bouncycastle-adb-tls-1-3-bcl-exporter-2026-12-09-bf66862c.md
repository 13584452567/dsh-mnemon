---
id: "bf66862c-5e30-46ba-bcde-3948eea364bb"
title: "BouncyCastle 依赖评估：仅用于 ADB TLS 1.3 托管回退，短期保留、中期等 BCL exporter（2026-12-09）"
description: "仓库内 BouncyCastle 只承担 ADB 无线配对与安全连接的 TLS 1.3 托管回退栈（含 RFC 8446 exporter）；NuGet 无 MIT+成熟+纯托管的完美替代，SslStream 仍缺 exporter 且 Windows 无法出示 ephemeral CNG 密钥；含使用点清单、候选评估、决策与未验证边界。"
status: "active"
created_at: "2026-12-08T23:51:46.221Z"
updated_at: "2026-12-08T23:51:46.221Z"
content_hash: "2135afba2eb81c0393226a02e618395be10ee0fa95528a793bb6bb80d285b4b8"
source_paths:
  - "Directory.Packages.props"
  - "UotanStudio.Comm/UotanStudio.Comm.csproj"
  - "UotanStudio.Comm/Protocols/Adb/Pairing/AdbPairingConnection.cs"
  - "UotanStudio.Comm/Transports/Tcp/AdbTlsTransport.cs"
  - "UotanStudio.Comm/Protocols/Hdc/RsaTypeOneSignature.cs"
  - "UotanStudio.Tests/Devices/AdbTlsTransportTests.cs"
  - "UotanStudio/Models/OpenSourceProjects.cs"
  - "UotanStudio/Locale/Menu.resx"
  - "UotanStudio/Locale/Menu.zh-CN.resx"
  - "UotanStudio.Tests/Firmware/Architecture/FirmwareNamespaceFolderTests.cs"
session_ids:
  - "mnemon-review-v1-6cf0ef52-617c-4586-9c67-cde84b999515"
memory_body_ids:
  []
---

# BouncyCastle 依赖评估：短期保留、中期等 BCL exporter（2026-12-09）

本轮为一次依赖可替换性调研，未做生产代码改动。结论：BouncyCastle.Cryptography 在本仓库**只承担一件事**——ADB 无线配对与 Android 11+ 安全连接的 **TLS 1.3 托管回退栈**（含 RFC 8446 / RFC 5705 exporter）。它不是热点路径，也不是通用加密/摘要/签名库。NuGet 上**没有**「MIT 许可 + 成熟 + 功能完整 + 纯托管」的完美替代：唯一功能对等的 OpenTls13 是 AGPL-3.0 强 copyleft，BCL 的 SslStream 仍缺 exporter 且在 Windows 上无法出示 ephemeral CNG 密钥证书。建议短期保留、中期等 BCL exporter 落地。

## 项目内使用情况

| 位置 | 用途 | 依赖形态 |
| --- | --- | --- |
| `Directory.Packages.props:70` | 版本锁定 `2.7.0`（MIT；NuGet 最新即 2.7.0，发布 2026-07-30） | 集中版本管理 |
| `UotanStudio.Comm/UotanStudio.Comm.csproj:15` | 唯一生产项目引用 | PackageReference |
| `UotanStudio.Comm/Protocols/Adb/Pairing/AdbPairingConnection.cs:92` | 配对通道：`TlsClientProtocol` + `BcTlsCrypto` 完成双向自签 TLS 1.3，`NotifyHandshakeComplete` 用 `m_context.ExportKeyingMaterial("adb-label\0", …)` 导出 64 字节通道绑定密钥；与 SPAKE2 密码拼装后经 BCL HKDF 派生 AES-128-GCM 密钥加密 PeerInfo | 真实运行时依赖 |
| `UotanStudio.Comm/Transports/Tcp/AdbTlsTransport.cs:461` | `_adb-tls-connect` 安全连接：默认走 SslStream；Windows 上证书私钥是内存派生的临时 CNG 密钥、Schannel 拒绝出示时回退 BC TLS 1.3，并用 `TlsFatalAlertReceived`/`AlertDescription` 识别设备拒绝主机密钥 | 真实运行时依赖 |
| `UotanStudio.Comm/Protocols/Hdc/RsaTypeOneSignature.cs:12` | 仅注释提到 `RsaBlindedEngine`，实现用 `BigInteger.ModPow` + 自实现盲化 | 不依赖 BC 包 |
| `UotanStudio.Tests/Devices/AdbTlsTransportTests.cs:6` | 测试用 `TlsFatalAlertReceived`/`AlertDescription` 构造告警 | 测试依赖 |
| `UotanStudio/Models/OpenSourceProjects.cs:214` + `UotanStudio/Locale/Menu.resx:922` | 关于页致谢（MIT）；描述已过时：写成「AVB RSASSA-PSS 和 PKCS#1 v1.5 签名验证」，实际 AVB 验证走 `System.Security.Cryptography.Pkcs`，BC 现在只用于 TLS | 元数据 |
| `UotanStudio.Tests/Firmware/Architecture/FirmwareNamespaceFolderTests.cs:79` | 命名空间白名单正则中的 BouncyCastle 条目 | 架构门禁 |

## 为什么不能直接换成 BCL SslStream

两个硬性缺口，代码注释已记录：

1. **exporter 缺失**：ADB 配对必须用 TLS 通道绑定密钥（RFC 5705 / 8446 §7.5）。.NET 的 `SslStream.ExportKeyingMaterial` 提案 [dotnet/runtime#112529](https://github.com/dotnet/runtime/issues/112529)（2025-02 提出）状态仍为 `open` / `api-approved`、2026-10 仍在推进；检查本机 `Microsoft.NETCore.App.Ref` 的 `11.0.0` 与 `10.0.15` 参考程序集，均**不含** `ExportKeyingMaterial`。该 issue 的用例包括 XMPP SASL/SCRAM channel binding（label `EXPORTER-Channel-Binding`），与 ADB exporter 同源。
2. **Windows Schannel 限制**：临时 CNG 密钥无法作为客户端证书出示，`RequiresManagedTls`（`AdbTlsTransport.cs:423`）按 `RSACng.Key.IsEphemeral` 在握手前决定回退——握手一旦写字节就无法重来。

## 性能视角

- 两条路径**不是热路径**：配对是一次性用户操作；TLS 升级每条连接一次握手，之后 ADB 帧走已建立的记录层。真正问题不是算法慢，而是 `AdbTlsTransport.cs:29` 记录的语义缺陷——BC 用单个信号量串行化读写，常驻读取会阻塞全双工 ADB 的每次写入，因此被迫用「读取放线程池、写入放调用线程」的阻塞式 I/O，超时靠 socket deadline（`ApplyReadTimeout`/`ApplyWriteTimeout`）而非 CancellationToken（详见关联文档 b3f83b64）。
- 每次握手 `new SecureRandom()` + `new BcTlsCrypto(...)` 并 `DotNetUtilities.GetKeyPair` 转换密钥，有分配开销，相对一次非对称握手可接受。
- 未跑 BenchmarkDotNet；候选性能数字均为作者自测/自述，非本仓库实测。

## NuGet 候选评估

| 包 | 版本/许可 | 匹配度 | 关键判断 |
| --- | --- | --- | --- |
| **OpenTls13** | 2.1.0 / **AGPL-3.0-or-later** | 功能全覆盖 | 唯一完整候选：`TlsConnection(Stream, …)` 可在已有流上按 ADB 协议顺序驱动握手；`TlsCertificate` 支持 mTLS；`ExportKeyingMaterial(label, context, length)` 为公开 API；纯 C#、零传递依赖、net8/9/10（net11 可引用 net10 TFM）、NativeAOT-friendly；内部 vendored BC 优化曲线/packed-limb 实现，作者称握手 ~5–7 ms / ~1.05 MB、批量 90–100 MB/s、分配比早期降约 10×。**但 AGPL 强 copyleft 与项目 MIT 生态冲突**，需合规评审；2026-05 才创建、外部互操作未验证（未与 adbd/OpenSSL 交叉测试）、默认不验证服务端证书、DLL 约 4.5 MB |
| TLS | 0.6.2 / MIT | 待验证 | 「Fully managed TLS and DTLS」，有 net11.0 TFM，2026-12-03 发布；依赖 `CryptoBase`/`CryptoBase.X509`/`Microsoft.Extensions.Logging.Abstractions`/`System.Threading.RateLimiting`；公开资料未确认 exporter 与客户端证书 API，未验证 ADB 互操作 |
| SharpDTLS | 0.1.0 / MIT | 否 | 版本 0.1.0，且**依赖 BouncyCastle.Cryptography**，不构成替换 |
| Rebex.Tls | 8.0.9820 / 商业付费 | 部分 | TLS 1.3 完整、有 net11.0 TFM、宣称 fast & efficient；闭源商业授权与 MIT 生态不符，exporter API 未确认 |
| NSec.Cryptography / Geralt | MIT | 否 | 只是 libsodium 原语封装，不是 TLS 栈；NSec 依赖原生 libsodium，Geralt 需 net10+ |
| FluentFTP.GnuTLS / FluentFTP.BouncyCastle | — | 否 | FTP 库专用集成，前者走原生 GnuTLS |
| BCL SslStream | 内置 | 否（当前） | 零依赖、OS 硬件加速，但缺 exporter + Schannel ephemeral key 限制 |

## 建议

1. **短期（推荐）**：保留 `BouncyCastle.Cryptography 2.7.0`。顺手修正 `Menu.resx:923` 与 `Menu.zh-CN.resx:923` 的过时描述为「ADB 无线配对与安全连接的 TLS 1.3 托管实现」。非热点路径，替换收益小于风险。
2. **中期**：跟踪 dotnet/runtime#112529。一旦 `SslStream.ExportKeyingMaterial` 发布且 Windows ephemeral 证书问题解决，迁回 BCL 即可顺势**完全移除 BC 依赖**（含测试引用、白名单条目、关于页条目）。
3. **若合规接受 AGPL 并决心替换**：OpenTls13 是唯一值得做 POC 的候选，但必须先验证——与真实 adbd 的配对握手互操作、出示 `rsa_pss_rsae_sha256` 客户端证书、`"adb-label\0"` exporter 输出与 BC 逐字节一致、全双工读写与超时语义、Release win-x64 NativeAOT publish 无新增裁剪/AOT 警告；这些本次**均未执行**。

## 验证与未验证边界

- 已跑基线：`dotnet build UotanStudio.Comm.csproj -c Debug` 成功（0 警告/0 错误）；`AdbTlsTransportTests` 6/6 通过。
- **未验证**：真实设备配对、Linux/macOS 后端、NativeAOT 发布、OpenTls13 的 POC 互操作与性能实测——均不写成已通过。
- 工具说明：本次 `web_fetch` 因 `fs-quality-fetch` provider 未注册不可用，改用 web_search 与 NuGet 注册 API / GitHub API 直接查询；另有 pwsh 脚本因参数缺失失败过一次，重试成功。

## 关联文档

- `1a938c45-c97d-4c43-98ad-de5dad94a08e`：ADB 无线调试 TLS 不能钉扎服务端证书（adbd 每次握手重建证书）。
- `b3f83b64-e6de-4c4f-b765-00d33be373e2`：BC 托管 TLS 信号量串行化读写导致全双工死锁及阻塞式 I/O 修复。
- `8d80767c-a89a-4634-a807-3e98c962ed3e`：ADB 无线配对连接端口的 AOSP GUID 实例名链路。
