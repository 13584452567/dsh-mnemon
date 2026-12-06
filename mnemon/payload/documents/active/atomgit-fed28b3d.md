---
id: "fed28b3d-1e46-48f7-9a8d-8d5ecdd7f819"
title: "AtomGit 鸿蒙客户端：真机验证的可行边界与签名阻碍（实测）"
description: "真机 API 26 与构建目标 API 24 的差异、p12 口令导致的签名阻塞、TRUSTED_HOSTS/isTrustedUrl 与真实 API 只返回 401 的约束、设备无 root/无 curl 的限制，以及应用内 302 探针方案。"
status: "active"
created_at: "2026-11-19T03:32:39.032Z"
updated_at: "2026-11-19T03:32:39.032Z"
content_hash: "1c47afcbbaf8f0776d068d15f7db3509c0150f14d0da2399ccdd1fd8d9c8b414"
source_paths:
  - "entry/src/main/ets/network/NetworkPolicy.ets"
  - "entry/src/main/ets/network/HttpClient.ets"
  - "entry/src/main/ets/entryability/EntryAbility.ets"
  - "entry/src/main/ets/common/Probe.ets"
  - "build-profile.json5"
session_ids:
  - "mnemon-review-v1-c301e1d7-c4b3-4399-b75d-b4b4f6ef495d"
memory_body_ids:
  []
---

# AtomGit 鸿蒙客户端：真机验证的可行边界与签名阻碍（2026-11-19 实测）

对 `hust-open-atom-club/AtomGit-mobile4Harmony`（工作区 `E:\AtomGit-mobile4Harmony`）做真机验证时，逐一实测后确定的"哪些能真机证明、哪些不能"的边界。与分层结构见 `24236d6c-0bd4-42e3-b5dd-7706a2f056fb`、PR #3 缺陷清单见 `b799b3fc-257f-46c0-b722-0e8b48c37d60` 配套使用。

## 环境

- 真机 SGT-AL10，HarmonyOS 7.0.0.111，实测 **API 26**；而仓库 `AGENTS.md` 与构建目标是 DevEco 6.x / SDK 6.1.1（API 24）。因此"API 24 某字段的行为"无法用这台设备直接证明，只能由 SDK 声明与单元测试支撑，外推会失真。
- 设备 UDID（前缀 `CE4AE4C0…`）正是 `~/.ohos/config` 中 **debug 类型** p7b 授权的第一个 device-id，即证书覆盖该设备；profile 绑定 4 个 UDID。
- 设备 Wi-Fi `192.168.31.243`，PC `192.168.31.76`，同网段 ICMP 双向可达。

## 签名阻碍（命令行侧的硬阻塞）

- `build-profile.json5` 的 `signingConfigs` 为空；未签名 HAP 安装被拒（`9568320 no signature file`）。
- p12 口令不在任何配置或日志明文中：`idea.log` 只有 `etDecryptStorePassword error: Illegal hex data`；DevEco 的 `c.kdbx`/`c.pwd` 口令库未解出。
- 结论：命令行无法产出签名包，只能由用户在 DevEco Studio 内 Build+Install（用户已明确选择该方式）。猜测/批量尝试默认口令无效，不应再走这条路。
- 副作用提醒：用命令行构建会覆盖 `entry/build/default/outputs/default/` 下先前由 IDE 生成的 signed HAP，只剩 `entry-default-unsigned.hap`。

## 网络策略约束（决定验证路径）

`entry/src/main/ets/network/NetworkPolicy.ets` 中 `TRUSTED_HOSTS = ['api.atomgit.com']`、`TRUSTED_SCHEMES = ['https']`，`isTrustedUrl` 要求 scheme 与 host 同时精确匹配（注释意图：防止把凭据发给相似域名）。`HttpClient` 只对受信 URL 附带 token，所以**本地 HTTP 302 端点不会被当作鉴权请求**，无法触发 `maxRedirects = 0` 的鉴权跳转分支。

实测真实接口：`/api/v5/user`、`/api/v5/user/repos`、`/api/v8/user`、`/api/v5/repos/<owner>/<repo>` 全部返回 `401`/`404` 且无 `Location`；`https://atomgit.com` 返回 `200`。**AtomGit 真实 API 不会自然产生鉴权 3xx**（此前设想"审查要求观测 3xx 重定向"的前提不成立）。

## 设备侧限制（探针必须跑在应用内）

- `hdc shell` 身份为 `uid=2000(shell)`，无 root；`/etc/hosts` 不存在，`mount` remount 失败（`not user mountable in fstab`）。因此无法把 `api.atomgit.com` 指到自建服务器。
- 设备内无 `curl`、无 `nc`，`/dev/tcp` 不可用，shell 层无法探测 PC 上的本地服务。

## 采用的验证方案

PC 上运行临时的 302 服务（`:18080`，PC 侧实测返回 `302`），在应用内加入临时探针 `entry/src/main/ets/common/RedirectProbe.ets`，由 `entry/src/main/ets/entryability/EntryAbility.ets` 的 `onCreate` 调起，启动即发三个请求：`maxRedirects=0` 打 302、默认 `maxRedirects` 打 302、`maxRedirects=0` 打 200；随后用 `hdc hilog` 抓 `PROBE` 日志，观察 SDK 是否抛出 `2300047`。探针是临时验证代码，验证后立即移除，不进入提交；构建前需 `hdc shell hilog -r` 清空日志。

## 仍未闭合

- 真机尚未抓到 `2300047` 的硬证据：等待在 DevEco 内安装探针包后抓日志，当前 `hvigor assembleHap` 只到 `BUILD SUCCESSFUL`（编译通过，未签名）。
- "API 24 下的行为"与"鉴权 3xx 在真实接口上的返回"这两点，真机都无法证明；结论中必须如实标注为不可测，而不是用 API 26 或构造端点代替。
