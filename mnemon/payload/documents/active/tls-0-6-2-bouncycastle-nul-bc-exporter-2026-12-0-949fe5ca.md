---
id: "949fe5ca-1375-4bb9-8432-4ba9921c528a"
title: "TLS 0.6.2 替代 BouncyCastle 可行性实验：剥 NUL 不行、一行补丁可行且与 BC exporter 字节互通（2026-12-09）"
description: "三组临时实验验证 ADB 配对能否用 TLS 0.6.2 摆脱 BouncyCastle：剥离 label 尾随 NUL 会改变 exporter 字节导致配对失败；fork 放宽 EngineCore 的 label 校验一行补丁可过握手；补丁版 exporter 与 BC 客户端/服务端逐字节一致。含补丁位置、交叉验证结果、迁移面与未验证边界。"
status: "active"
created_at: "2026-12-09T00:11:52.228Z"
updated_at: "2026-12-09T00:11:52.228Z"
content_hash: "7407811d83052fd12c0763f9528b6abe506107bcc2fb0ace8152a8a86a46c073"
source_paths:
  - "UotanStudio.Comm/Protocols/Adb/Pairing/AdbPairingConnection.cs"
  - "UotanStudio.Comm/Transports/Tcp/AdbTlsTransport.cs"
  - "UotanStudio.Tests/Devices/AdbTlsTransportTests.cs"
session_ids:
  - "mnemon-review-v1-be712c07-fc1e-4b4b-9021-7a77a2d601e2"
memory_body_ids:
  []
---

# TLS 0.6.2 替代 BouncyCastle 可行性实验（2026-12-09）

本轮为依赖替换可行性调研，**未改动任何生产代码**；所有实验在 `%TEMP%` 下的临时目录完成并已清理（`nulcheck`、`tls-fork-poc`、`tls-fork-run`、`cross-poc`）。结论是：ADB 配对**不能**靠「剥掉 label 尾随 NUL」使用原版 TLS 0.6.2；但可以维护一个仅一行校验改动的 MIT fork，补丁版的 exporter 字节与当前 BouncyCastle 实现互通。相关背景（BC 只承担 ADB TLS 1.3 回退栈、SslStream 缺 exporter、Windows ephemeral CNG 限制）见文档 `bf66862c-5e30-46ba-bcde-3948eea364bb`。

## 实验 1：剥离 NUL 会算出完全不同的密钥 ❌

用同一 exporter secret 做 RFC 8446 `HKDF-Expand-Label`，只改 label：

| label | 前 16 字节 |
| --- | --- |
| `"adb-label\0"`（10 字节，AOSP 实际值） | `DA5A350F9077BF50D3CF379849462694` |
| `"adb-label"`（9 字节，剥离 NUL） | `DD9F63AF5AACA8642EF030DEC87C2789` |

`adbd` 侧用 `sizeof(kExportedKeyLabel)`=10 字节算 exporter，若客户端发 9 字节版本，SPAKE2 双方密钥必然不一致，配对必定失败。因此「绕开校验、悄悄剥 NUL」这条路不存在——要么字节完全一致，要么连不上。

## 实验 2：给 TLS 0.6.2 打一行补丁即可通过 label 校验 ✅

克隆上游源码（MIT），只改 `EngineCore.cs:1209` 的一处 label 校验：

```diff
- label.ContainsAnyExceptInRange((byte)0x20, (byte)0x7e)
+ label.ContainsAnyExceptInRange((byte)0x00, (byte)0x7f)
```

警告文案相应改为 “ASCII characters”。`dotnet build` 通过（0 警告 0 错误）。本地 TLS 1.3 + mTLS + 临时 RSA 证书握手后：

```text
TLS handshake OK: Tls13
Exporter with NUL label: OK 03C492F3...
```

RFC 5705 原文只要求 label 为 ASCII，`0x00..0x7f` 符合规范；上游的 `0x20..0x7e` 属于过度限制。临时 fork 路径示例：`C:\Users\28319\AppData\Local\Temp\tls-fork-poc\TLS\src\Tls\EngineCore.cs`。

## 实验 3：补丁版 exporter 与 BouncyCastle 逐字节一致 ✅（决定性证据）

交叉实现测试：BC 客户端 ↔ 补丁版 TLS 服务端，同一条 TLS 1.3 连接两端各自导出：

```text
BC client    : 4FD6B61F096E16404B1DC48B063820A2
TLS server   : 4FD6B61F096E16404B1DC48B063820A2
CROSS MATCH  : True
```

另做 BC↔BC、TLS↔TLS 自环对照均 match，确认测试装置可信。这证明补丁版产出的 64 字节与当前 BC 完全互通，`adbd` 侧可据此算出同样的 SPAKE2 密钥。（补丁版本地环回：`client=93902BFA… / server=93902BFA… match=True`；BC 本地环回：`client=0B7EAF9C… / server=0B7EAF9C… match=True`。）

## 迁移面与风险

- **必须 fork/vendor**：上游包原样不可用；需维护本地补丁版（MIT 允许，但要自行跟进上游更新）。
- **改动不止一处**：除 `EngineCore.cs` 校验外，还需把 `UotanStudio.Comm/Protocols/Adb/Pairing/AdbPairingConnection.cs` 与 `UotanStudio.Comm/Transports/Tcp/AdbTlsTransport.cs` 从 BC 的 `TlsClientProtocol`/`TlsFatalAlertReceived` 迁到 `TlsStream`/`TlsException`（告警类型映射、测试断言都要换），并处理 `TlsStream` 全异步 I/O 与现有同步 `Stream` 语义的衔接。
- **未验证**：真机配对、NativeAOT publish、全量测试均未做；尤其 `TlsStream` 异步模型与 ADB 全双工帧读写的契合度需单独验证（相关死锁风险见文档 `b3f83b64-e6de-4c4f-b765-00d33be373e2`）。
- **潜在收益**：摆脱 BC 依赖；TLS 0.6.2 原生 net11.0 TFM、全异步（可能消除 BC 回退「读占线程池、写阻塞调用线程」的痛点）；上游持续更新。

## 建议

- 若目标是「零 fork、纯靠 NuGet 现成包替换 BC」：做不到——原版包与剥 NUL 都不可行。
- 若接受维护一个 MIT 库的小补丁：技术上已验证成立（握手、mTLS、exporter 字节互通三项均过）。优先向上游提 issue/PR 请求放宽 label 校验（改动一行，理由充分：符合 RFC 5705），被采纳后即可直接用正式包。
- 注：本轮工作区里的大量 `git status` 改动来自之前就存在的并行工作，与本次实验无关；实验产物已全部清理。
