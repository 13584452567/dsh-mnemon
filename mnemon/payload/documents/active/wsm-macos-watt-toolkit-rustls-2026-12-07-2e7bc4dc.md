---
id: "2e7bc4dc-cd35-45c9-a4ba-b5aca69bf672"
title: "WSM 安装 macOS 虚拟机失败根因：Watt Toolkit 证书拦截与 Rustls 信任库差异（2026-12-07）"
description: "WSM 三次安装 macOS 均因下载 OpenCore 报 UnknownIssuer 失败；证据表明 GitHub 流量被 Watt Toolkit 自签 CA 解密，而 Rustls 不读 Windows 信任库；含修复顺序与产品改进建议。"
status: "active"
created_at: "2026-12-06T20:54:36.490Z"
updated_at: "2026-12-06T20:54:36.490Z"
content_hash: "dcce9d830eccbd7825ad55e0a4093de4e25015d707e91bcbd1c82849aa4c064c"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-ae601955-0326-4109-bc74-bc6c8e2c1cd5"
memory_body_ids:
  []
---

# WSM 安装 macOS 虚拟机失败根因定位（2026-12-07）

对 `C:\Users\28319\Desktop\WSM-diagnostics-20261207-044816-175.txt`（8 KB / 119 行）的分析结论：失败点不在 WSM 自身，而在本机 TLS 环境被人为拦截。

## 失败点

三次尝试都在同一处失败：

```
wsm-default: downloading OpenCore 1.0.8
wsm-default: io: invalid peer certificate: UnknownIssuer
reims-ctl: https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.8/OpenCore-1.0.8-RELEASE.zip
           ... (gave up after 10 tries)
```

`UnknownIssuer` 是 Rustls 的措辞，含义是证书颁发者不在信任库，而非网络不可达。

## 三次尝试差异

| 尝试 | 时间 | 结果 |
|---|---|---|
| 1 | 03:43–03:48 | Apple recovery image 卡在 0% / 961 MB，`Peer disconnected` ×10 |
| 2 | 03:50–04:37 | Apple 下载成功（18.4 GB 到 100%），随后卡在 OpenCore |
| 3 | 04:44–04:47 | 复用已下载 installer，仍卡在 OpenCore |

第 2 次已完整写出 `macOS-Tahoe-26.7.3-25G342-offline-installer.img`（实测 18.34 GB），故 macOS 下载不是阻塞点，唯一阻塞点是 OpenCore 的 GitHub 下载。

## 根因：Watt Toolkit（SteamTools）自签 CA 的 MITM

- 直读 github.com TLS 证书：`Subject=CN=github.com`，`Issuer=C=CN, O=BeyondDimension, OU=Technical Department, CN=SteamTools Certificate`，有效期至 2027-01-27。
- `curl -k` 同一 URL 的响应头出现 `Server: WattToolkit`（决定性证据：流量被本地代理接管并重新签发）。
- 该根证书同时位于 `LocalMachine\Root` 与 `CurrentUser\Root`；分析时未发现 Watt Toolkit 进程在运行，但仍生效，说明拦截可能是常驻服务或残留根证书。
- 无系统代理配置（WinHTTP 为 Direct access、`ProxyEnable=0`、无 hosts 条目），排除常规代理设置因素。
- `oscdn.apple.com` 解析到 `CN=tzcdn.ksc-test.com`（Sectigo 签发），DNS 也被改写至国内镜像/CDN，因此 Apple 下载侥幸成功。
- 与本机 curl 的 `CRYPT_E_NO_REVOCATION_CHECK` 以及 oscdn 的 `SEC_E_WRONG_PRINCIPAL` 互相印证同一拦截路径。

关键机制：Windows 原生栈（git、PowerShell）信任该系统根证书，所以 `git ls-remote github.com` 正常；WSM 的 Rustls 只信任 Mozilla/webpki 内置根，不读 Windows 证书存储，故把该证书判为未知颁发者。

## 建议修复顺序

1. 关闭 Watt Toolkit 的 GitHub 加速（或整体退出），最直接。
2. 保留加速时，把 `github.com` / `objects.githubusercontent.com` 加入其直连白名单。
3. 临时移除该系统根证书后重试，但工具重启会重装，治标不治本。

## 产品侧改进建议（未实现，仅提议）

- 错误信息附带「检查是否启用了代理/加速器」提示，避免只暴露 `invalid peer certificate: UnknownIssuer`。
- 提供 `--ca-bundle` 或读取系统信任库的选项，让 WSM 能在 MITM/企业代理环境下工作。
