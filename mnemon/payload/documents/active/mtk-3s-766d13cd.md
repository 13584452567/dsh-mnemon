---
id: "766d13cd-c660-468c-b042-09f5f9daab12"
title: "设备到达流水线实现交付与 MTK 真机探针（3s 预算）"
description: "DeviceArrivalPipeline 已完成实现交接：稳定键去重/抢占、3s 端到端预算与握手工作片、按协议分派、四条到达入口改接、6 个定向单测；含 %TEMP% 下不入测试集的 MTK 真机探针位置与用法、验证结果及真机 3s 未验证边界。"
status: "active"
created_at: "2026-11-24T09:19:37.934Z"
updated_at: "2026-11-24T09:19:37.934Z"
content_hash: "e306e3ae627da0a0ba6dcaeb55f6320847aef6260c604987c00e2ae50f1942b5"
source_paths:
  - "UotanStudio/Services/Devices/DeviceArrivalPipeline.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Discovery.cs"
  - "UotanStudio/Services/Devices/DeviceMonitorService.Monitor.cs"
  - "UotanStudio.Tests/Devices/DeviceArrivalPipelineTests.cs"
session_ids:
  - "mnemon-review-v1-1c62dfef-3fe8-4e96-8a4a-fcf0c20f9ef1"
memory_body_ids:
  []
---

# 设备到达流水线实现交付 + MTK 真机探针

本记录是已完成实现的可复用交接，覆盖 `DeviceArrivalPipeline` 落地与临时 MTK 探针。相关背景见：
- `d1b170b5-641c-4205-a025-d7bee6bfe168`：设备到达流水线改造方案（设计提案，实现前）。
- `c3a791bf-76d2-4488-ae3e-654a09039298`：MTK 热插拔根因与 Dbcc_name 最短信号路径。

## 实现内容

在 `UotanStudio.Services.Devices` 新增设备到达流水线，统一扫描后分类/握手编排：
- `UotanStudio/Services/Devices/DeviceArrivalPipeline.cs`：纯逻辑编排器。稳定键去重、高质量描述符抢占低质量路径信号；端到端 3s 预算（握手工作片 2.8s，常量 `DeviceArrivalPipeline.HandshakeBudget`）；握手走关键路径，详情采集在握手完成后旁路执行不阻塞列表；慢速 EDL 预算内未判定即上报 Unknown 并异步继续。
- `UotanStudio/Services/Devices/DeviceMonitorService.Arrivals.cs`：按协议分派。MTK 保留 VCOM/串口优先 → USB 精确键回退及原到达路径/COM 口 park 语义；紫光用会话握手稳定下载口；EDL 用 `ProbeAsync` 判定 Sahara/Firehose；其它协议握手后异步刷新列表。
- `UotanStudio/Services/Devices/DeviceMonitorService.Mtk.cs`、`DeviceMonitorService.Discovery.cs`、`DeviceMonitorService.Monitor.cs`：四条到达入口（USB Added、OS 到达路径、COM 口、扫描兜底）与 EDL 探测改接流水线；创建/释放流水线。
- `UotanStudio.Tests/Devices/DeviceArrivalPipelineTests.cs`：6 个单测覆盖去重、抢占取消、握手失败降级、握手先于详情完成、详情取消、分类在调用线程执行。

## 验证状态

- 全量 `dotnet build UotanStudio.slnx -c Debug`：0 错误 0 警告。
- `dotnet format` whitespace 与 style（改动文件）：均通过。
- 6 个定向单测：全部通过；重编译后基于最新 dll 重跑仍 6/6 通过。
- Devices 命名空间回归 571 项中 570 通过；唯一失败 `AdbTlsTransportTests` 在全量并发下 TLS 握手 2 分钟超时，单独运行通过，属既有并发不稳定用例，与本改动无关。
- 一次定向测试项目构建 exit 1 系并发构建抢占 bin 目录的瞬时失败；后台重跑确认 0 错误 0 警告，非代码问题。

## MTK 真机探针（临时，不入测试集）

位于 `%TEMP%\uotan-mtk-probe\`：`MtkProbe.csproj`（独立控制台项目，未注册到 `UotanStudio.slnx`，不会被 `dotnet test` 发现）、`Program.cs`、`README.md`。
- 直接复用生产的 `DeviceArrivalPipeline` 与 Comm 公共握手原语（`HandshakeMtkArrivalPathAsync` / `HandshakeMtkSerialPortAsync`），不另写协议。
- 监听两类真实到达信号：OS 到达路径（vid_0e8d + 已知 pid）与 COM 口出现（150ms 轮询）；从 T0 计时到握手完成，输出每条 total 耗时与是否在 3s 内。
- Ctrl+C 打印汇总：samples/ok/within3s 与 min/p50/p95/max。
- 探针编译 0 错误 0 警告；冒烟运行确认能启动、订阅事件、无运行期异常后已终止。
- 运行：`& "C:/Users/28319/AppData/Local/Temp/uotan-mtk-probe/bin/Debug/net11.0/MtkProbe.exe"`。用完可直接删除该临时目录。

## 未验证边界

- 真机 MTK 3s 窗口实测未做，需插入 BROM/preloader 设备执行探针量测 P50/P95。编排器已把每次到达的握手耗时、协议、成功与否写入日志，3s 预算为集中常量，便于按实测调整。
- 工作区原有 20+ 个无关并行改动（压缩、Net、Firmware、脚本、DD/ImageProbe 等）未触碰。
