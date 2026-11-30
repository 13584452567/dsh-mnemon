---
id: "12785db6-b815-41e6-b98d-e5c337ce7e52"
title: "AGENTS.md 验证命令与测试类漂移修复（b795e0ca 之后）"
description: "测试套件精简提交后 23 份文档中 20 条失效测试引用的核验方法与逐条修正映射，以及 Services 并行 flake、AirPlay SocketException 两个不可用作门禁的测试族的实测证据。"
status: "active"
created_at: "2026-11-26T13:54:31.923Z"
updated_at: "2026-11-26T13:54:31.923Z"
content_hash: "9a21542f378d357aad6ec4362a1142264645ea3e4a34f3d53cce7a93a330e190"
source_paths:
  - "README.md"
  - "README-EN.md"
  - "UotanStudio/AGENTS.md"
  - "UotanStudio.Tests/AGENTS.md"
  - "UotanStudio.Comm/AGENTS.md"
  - "UotanStudio.Mcp/AGENTS.md"
  - "UotanStudio.Media/AGENTS.md"
  - "UotanStudio.Mirroring/AGENTS.md"
  - "UotanStudio.Pipeline/AGENTS.md"
  - "UotanStudio.RegexInfer/AGENTS.md"
session_ids:
  - "mnemon-review-v1-5cc51098-d934-4a94-b86a-0da1542f9b31"
memory_body_ids:
  []
---

# AGENTS.md 验证命令与测试类漂移修复（提交 b795e0ca 之后）

2026-11-26 维护：仓库各项目 `AGENTS.md` 与 README 中的定向测试命令，在测试套件精简提交后大面积指向已不存在的测试类。本文记录根因、权威核验方法、逐条修正与两个"不能当门禁"的测试族，供后续维护者复用，避免重新踩坑。

相关文档：CI 门禁与 AOT 基线见 `8f0f9aa4-fdbe-4528-80db-f059c76e3fed`（UotanStudio CI 门禁稳定性修复与 AOT 裁剪警告基线）。

## 1. 根因

提交 `b795e0ca`（*test: slim the suite by deleting redundant and gated classes*）一次性删除 311 个测试文件，但 23 份文档里的验证命令与叙述性引用没有同步更新。表现不是"某条命令写错"，而是整批 `--filter-class`/`--filter-method`/`--filter-namespace` 引用失效，配合 `--minimum-expected-tests 1` 会直接以零测试失败。

## 2. 权威核验方法（可复用）

1. 以测试宿主的权威清单为唯一事实来源：`dotnet test --project UotanStudio.Tests/UotanStudio.Tests.csproj --list-tests`（当前 6771 个测试 / 562 个测试类）落盘一份类清单。
2. **不要直接读大文件后比对**：远超工具输出截断阈值，会被静默截断从而产出大量假阳性（本轮第一次扫描出现 20 条 "BAD class"，其中多数是截断造成的误报）。
3. 改在 PowerShell/脚本内部完成聚合（读取类清单 → 建 `HashSet` → 逐文档正则抽取 `--filter-class`/`--filter-method`/`--filter-namespace` → 只打印结论行）。用聚合结果复扫后：`bad class refs: 0 | docs: 23`。
4. 抽取命令之外，还要核验文档正文里以代码标识符形式出现的类名（叙述性引用），否则只会修好命令、漏掉描述。
5. 修正后的命令要**实际执行**（至少 `exit=0` 与 `--minimum-expected-tests 1` 满足），静态比对不足以证明门禁可用。

## 3. 修正原则与映射

原则：门禁要么指向真实存在**且稳定**的测试，要么如实写"当前没有自动化覆盖"，绝不虚构替代测试。

| 文档 | 修正 |
| --- | --- |
| `UotanStudio/AGENTS.md` | 3 条失效命令 → 稳定的 `UotanStudio.Tests.Architecture`；`LocaleDictionaryTests`、`NodeCatalogReductionTests`/`NodeSchemaPortCoverageTests`、`ServiceRegistrationTests` 改为"目前无测试守护" |
| `UotanStudio.Tests/AGENTS.md` | `ChecksumServiceTests` 示例 → 真实存在的 `HashBoundaryGuardTests` 及其真实方法名；`"MCP tool generation"` collection 说明改为现存形态 |
| `UotanStudio.Comm/AGENTS.md` | `HeadlessControllerGatewayTests` → `Architecture.DependencyInjectionBoundaryGuardTests` |
| `UotanStudio.Pipeline/AGENTS.md` | 移除 0 测试的 `UotanStudio.Tests.Projects` 命名空间与失效类，正文说明该命名空间已空 |
| `UotanStudio.Mcp/AGENTS.md` | 3 条 → `Net11McpSearchTests`；注明工具目录/沙箱/HTTP 暴露无门禁 |
| `UotanStudio.Media/AGENTS.md` | 3 条 → 说明 `Tests.Media` 已无任何测试 |
| `UotanStudio.RegexInfer/AGENTS.md` | 2 条 → 说明本库已无自动化测试 |
| `UotanStudio.Mirroring/AGENTS.md` | `OhscrcpyProtocolTests` → `OhscrcpyControlChannelTests`；正文已删除类改为如实标注 |
| `README.md` / `README-EN.md` | `ChecksumServiceTests` → `ErofsTests` |

未改动（核验后本就有效）：`UotanStudio.Compress`、`UotanStudio.Hash`、`UotanStudio.Firmware`、`UotanStudio.Firmware.MagicGen`。最终全量扫描 23 份文档，失效引用 0 条。

## 4. 两个不可用作门禁的测试族（实测证据）

1. **`UotanStudio.Tests.Services` 整命名空间不能当门禁**：`WorkspaceDockEmptyDocumentPaneTests` 与 `WorkspaceDockWindowLifetimeTests` 在整命名空间并行执行时稳定失败 2–3 项（连续两次复跑均 `exit=2/2`），而单跑各自全通过（3/3、16/16）。属于并行执行下的窗口生命周期不稳，不是产品回归。
2. **`AirPlayReceiverSessionTests` 5 项在本机必失败**：异常为 `System.Net.Sockets.SocketException`（`TcpListener.Start` → `Socket.Bind` 被拒，本机套接字权限/防火墙限制），单独运行同样失败，故 `--filter-namespace UotanStudio.Tests.Mirroring` 不可作门禁；已替换为 `ScrcpyControlMessageTests`（17/17 通过）。

推论：`--filter-namespace` 粒度越大越容易被单个环境敏感用例拖垮；门禁优先选类级/方法级且不绑定套接字与窗口的测试。

## 5. 遗留与边界

- 本轮仅修改文档，未提交任何改动；工作区改动共 10 个文件（`31 insertions(+), 33 deletions(-)`）。
- 会话中另新建了 `ExplorerExpansionStateTests`，与被删除的同名类重名：原类覆盖捕获/还原与路径越界，新类聚焦"收起后不再展开"的回归点，语义不冲突但存在命名重复，是否合并/改名待用户决策。
- 结论均基于 Windows 本机 `net11.0|x64` 测试宿主；Linux/macOS 后端与真实设备行为未验证。
