---
id: "99bc016f-685e-4498-bce1-a9f404ada78e"
title: "qcom-ptool：GPT 预留扇区 6 vs 7 的实测差异"
description: "UEFI 规范下限推导（512B→34、4096B→6）、qcs6490-rb3gen2 端到端构建对比：分区整体后移 1 LBA、GPT 镜像 +4096B、CRC/头部字段变化、XML 常量自动跟随、gpt_empty 硬编码 0x22 与 checksums 清单失效风险，含未运行 pytest 的验证边界。"
status: "active"
created_at: "2026-12-09T19:03:59.235Z"
updated_at: "2026-12-09T19:03:59.235Z"
content_hash: "be0060a9dc5f6b9e89617d530d53fab7f7f33bb169f920f132956a19f00a101d"
source_paths:
  - "qcom_ptool/gpt.py"
  - "qcom_ptool/layout.py"
  - "tests/unit/test_gpt.py"
  - "tests/integration/checksums.sha256"
session_ids:
  - "mnemon-review-v1-dd2b664c-8bc3-4557-ae25-4394865a5dca"
memory_body_ids:
  []
---

# qcom-ptool：GPT 预留扇区 6 vs 7 的实测差异

## 范围与结论

问题：qcom-ptool 生成的 GPT 中，UEFI 规范下限 `FirstUsableLBA=6`（4096B 扇区）与 `7`（512B 扇区）在实机上是什么区别。

一句话结论：**在 4096 字节扇区下，6→7 只产生两个效果——每个 LUN 多占 1 个 LBA，以及所有分区整体后移 1 LBA。其余全部由代码自动推导（头部字段、CRC、XML 补丁常量都跟随），不需要额外改逻辑。** 若目标只是"满足规范"，则无需改动：6 恰好等于规范下限。

## 规范下限（UEFI 规范第 5 章，实测推算）

| 逻辑块大小 | 下限 LBA | 组成 |
| --- | --- | --- |
| 512 B | 34 | 1 MBR + 1 GPT 头 + 32 项（16 KiB 条目数组） |
| 4096 B | 6 | 1 MBR + 1 GPT 头 + 4 项（16 KiB 条目数组） |

条目数组容量 ≈ `2 + ceil(16384 / sector)`，与"≥16384 字节"的硬性要求一致。

## 实测对比（`qcs6490-rb3gen2`，4096B 扇区，71 个分区 / 6 个 LUN）

### 1. 分区起点全部 +1 LBA

```
reserve 6:  LUN0 efi@6      rootfs@131078
reserve 7:  LUN0 efi@7      rootfs@131079      ← 每个 LUN 的每个分区都后移 1
```

`fdisk`（WSL，util-linux）独立解析虚拟全盘镜像，结果一致：

| | 分区 1 起点 | 分区 1 结束 | 分区 2 起点 |
| --- | --- | --- | --- |
| reserve 6 | 6 | 131077 | 131078 |
| reserve 7 | 7 | 131078 | 131079 |

**关键点**：4096B 扇区下 `PERFORMANCE_BOUNDARY_IN_KB=4` 只折算为 1 LBA，对齐逻辑**无法吸收**这 1 LBA；512B 扇区下同一配置折算 8 LBA，偏移常被对齐填充吞掉（实测 `512/4/True` → 40 vs 40 相同）。因此 4096B 下偏移如实传导到每个分区。

### 2. 产物尺寸

| 文件 | reserve 6 | reserve 7 | 差值 |
| --- | --- | --- | --- |
| `gpt_main*.bin` | 24576 B (6 LBA) | 28672 B (7 LBA) | +4096 |
| `gpt_backup*.bin` | 20480 B (5 LBA) | 24576 B (6 LBA) | +4096 |
| `gpt_both*.bin` | 45056 B | 53248 B | +8192 |
| `gpt_empty*.bin` | 24576 B | 28672 B | +4096 |

盘上每 LUN 前后各多 1 LBA = 8 KiB，**6 个 LUN 共 48 KiB**；产物文件总计增加 122880 B。端到端构建 71 个文件宿主中 54 个 DIFF（全部 GPT 镜像 + patch/rawprogram XML），1 个 SAME。

### 3. 头部字段与 CRC

| 字段 | reserve 6 | reserve 7 |
| --- | --- | --- |
| `FirstUsableLBA` | 6 | 7 |
| `LastUsableLBA` | 1157 | 1158 |
| `AlternateLBA` | +5 | +6 |
| 备份数组 LBA | -5 | -6 |
| `NumberOfPartitionEntries` | 32 | 32 |
| 条目数组 CRC | `0xe631fa63` | `0xb7ecf8c4` |
| 头部 CRC | `0xb567c400` | `0x8a6b72a8` |

CRC 必然变化（嵌入 FirstUsableLBA 与每条目 First/Last LBA）。真实算法校验：两个镜像的头部 CRC 与数组 CRC **均通过**。

### 4. XML 补丁常量自动跟随

```
reserve 6 → NUM_DISK_SECTORS-6.      (LastUseableLBA)
reserve 7 → NUM_DISK_SECTORS-7.
reserve 6 → CRC32(NUM_DISK_SECTORS-5.,4096)
reserve 7 → CRC32(NUM_DISK_SECTORS-6.,4096)
```

没有漏改点，全部由 `primary_lbas` 推导。

## 两个实际问题

1. **`gpt_empty*.bin` 的 `FirstUsableLBA` 硬编码为 34**（`qcom_ptool/gpt.py:128` 的 `0x22`）。实测无论预留 6 还是 7，空 GPT 该字段恒为 34，与主 GPT 的 6/7 都不一致——既有遗留缺陷，改预留不会让它变差也不会修好。
2. **校验清单会失效**：`tests/integration/checksums.sha256` 覆盖 rb3gen2 的 58 个文件（含全部 `gpt_*.bin` 与 XML），改 7 后哈希全部需要重新生成；且属破坏性变更——已烧录设备不能直接复用新镜像的补丁偏移。

## 可改进方向（未实施，需用户确认）

真正值得改的是硬编码 `0x22` 与 `qcom_ptool/layout.py:42` 中"只认 4096、其余一律 34"的粗粒度判断，改为按 `2 + ceil(16384 / sector)` 计算并修正空 GPT 字段。涉及 `layout.py`、`gpt.py`、`tests/unit/test_gpt.py:54` 与校验清单。

## 验证边界

未运行 `pytest` 测试套件本身；结论来自直接调用库函数、端到端构建（`qcs6490-rb3gen2`，工作目录 `%TEMP%\ptool6v7`）以及产物的字节级/解析器级比对。依赖装在临时虚拟环境 `%TEMP%\qcom-venv`（仓库自带 `jsonschema`、`PyYAML` 依赖，直接运行缺 `jsonschema`）。WSL 环境有 `fdisk` 但缺 `sgdisk`/`sfdisk`。
