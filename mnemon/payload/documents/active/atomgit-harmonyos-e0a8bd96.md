---
id: "e0a8bd96-cdf9-40cc-8800-59f9ee2509be"
title: "AtomGit HarmonyOS 图标：官方素材重建、三处资源同步与打包验证"
description: "用 AtomGit 官方 PWA 素材重建应用/商店图标的处理细节、layered_image 三处资源同步点、构建中间产物导致旧图标的根因、DevEco 自带 hvigor 的命令行打包验证方法，以及同期登录改造暴露的安全与上架风险。"
status: "active"
created_at: "2026-11-23T20:23:00.404Z"
updated_at: "2026-11-23T20:23:00.404Z"
content_hash: "896ddc26fa76658032281d5a1b51e63d6016efa76b7c9317b4ea33cec26fc56a"
source_paths:
  - "docs/appgallery/store-assets"
  - "docs/appgallery/05-素材与截图.md"
  - "docs/appgallery/08-备案资质与开源合规.md"
  - "docs/appgallery/README.md"
  - "entry/src/main/resources/base/media/background.png"
  - "entry/src/main/resources/base/media/foreground.png"
  - "entry/src/main/resources/base/media/startIcon.png"
  - "entry/src/ohosTest/resources/base/media"
  - "AppScope/resources/base/media"
  - "AppScope/resources/base/media/layered_image.json"
  - "entry/src/main/ets/security/PasswordCipher.ets"
  - "entry/src/main/ets/security/TokenPairStore.ets"
  - "entry/src/main/ets/viewmodel/PassportLoginStore.ets"
  - "entry/src/main/ets/entryability/EntryAbility.ets"
session_ids:
  - "mnemon-review-v1-4c409979-c65b-4d16-99e3-54acd5cf5b55"
memory_body_ids:
  []
---

# AtomGit HarmonyOS 应用图标：官方素材重建、三处资源同步与打包验证

一次已完成任务的可复用记录：把商店图标与安装后图标统一为 AtomGit 官方品牌素材，并证明打包产物里确实是新图。
工作区：`E:\AtomGit-mobile4Harmony`（HarmonyOS ArkTS 客户端）。相关既有文档：`b799b3fc-257f-46c0-b722-0e8b48c37d60`（PR #3 审查清单，其 P2 第 8 条即下文的 2in1 告警）。

## 素材来源与品牌色（勿凭记忆描摹）

- 来源是官网真实引用的文件，而非临摹：`https://atomgit.com/manifest.webmanifest` 的 PWA 图标清单。
- `atomgit.com/_pwa/icons/icon-512-v1.png`（白底红标）→ 留档为 `docs/appgallery/store-assets/official-atomgit-512.png`。
- `atomgit.com/_pwa/icons/maskable-512-v1.png`（含遮罩安全区）→ 用于提取主体轮廓，保证圆形/圆角遮罩下不裁切。
- 品牌红从官方图采样得到：**RGB(218, 32, 62) = `#DA203E`**（alpha 最大 1.0）。
- 授权提示：该红色标识属 AtomGit/GitCode 品牌资产（CDN 域名为 `cdn-static.gitcode.com`），上架前需品牌方书面授权，已写入 `docs/appgallery/05-素材与截图.md` 与 `docs/appgallery/08-备案资质与开源合规.md`。

## 图层几何与图像处理要点

- 主体在 512 源图中的 bbox 为 (124,121,391,388)；放大到 1024 后为 174–849px，占画布 **65.9%**（验收标准：圆形遮罩下主体完整，安全区内）。
- 流程：先按“离白色的距离”从 512 源图提取 alpha → LANCZOS 放大到 1024 → 窄带锐化。结果是边缘干净、无白边。
- 关键版式：`background.png` = 纯白底层（1024，RGBA，red 0% / white 100%）；`foreground.png` = 红标透明前景（1024，red ≈20.9%，transparent ≈78.6%）；`startIcon.png` = 144×144 透明底（避免浅色启动页出现白方块）。
- 商店素材：`icon-1024.png`（默认上传版，白底红标）、`icon-216.png`、`icon-1024-red.png`/`icon-216-red.png`（红底白标满幅备选，需同时替换应用内资源）、`preview-round-mask.png`（圆形遮罩预览）。

## 必须三处同步的图标资源（易漏点）

HarmonyOS 分层图标 `layered_image` 由 `layered_image.json` 引用 `$media:background` 与 `$media:foreground`；`startWindowIcon` 另指 `$media:startIcon`。真正需要一致的是三组目录：

| 位置 | 文件 | 备注 |
| --- | --- | --- |
| `entry/src/main/resources/base/media/` | background / foreground / startIcon | 主 HAP，`module.json5` 的 `icon`/`startWindowIcon` |
| `entry/src/ohosTest/resources/base/media/` | 同上三件 | **最易遗漏**：测试 HAP 的 `module.json5` 也声明了 icon 与 startWindowIcon |
| `AppScope/resources/base/media/` | background / foreground | 应用级 `app.json5` 的 `icon` |

同步后应逐个做像素校验（红/白/透明占比）并核对 SHA256 一致，而不能只看文件名。

## “设备上图标没变”的真实原因：构建中间产物残留

- `entry/build/default/intermediates/res/**/resources/base/media/foreground.png` 与 `entry/.test/**` 中存着旧图标副本（旧哈希 `D11CC44A…`），仅替换源资源后不重新构建，安装包里仍是旧图。
- 正确的修复路径是重新构建让中间产物刷新，而不是手工删缓存（另注意 `.agents/worktrees/<id>/` 下存在其他 worktree 的副本，属他人工作区，不要动）。
- 构建后中间产物 `foreground.png` 哈希会变化（源 `9090DE0F73CA` → 中间产物 `93C849E69B65`），因为构建会重采样，**不要用哈希相等判断是否打进去**；应解包 HAP 比对图像内容。

## 命令行构建（仓库未 vendored hvigorw 时的可行做法）

仓库没有 `hvigorw`/`hvigor/hvigor-wrapper.js`，`DEVECO_SDK_HOME` 也为空，但本机装有 DevEco Studio，可直接用其自带工具链：

- hvigor 入口：`C:\Program Files\Huawei\DevEco Studio\tools\hvigor\bin\hvigorw.js`（用其自带 `node.exe` 运行）。
- hdc：`C:\Program Files\Huawei\DevEco Studio\sdk\default\openharmony\toolchains\hdc.exe`（不在 PATH 上）。
- 构建结果：`BUILD SUCCESSFUL in 29 s 482 ms`，产物 `entry/build/default/outputs/default/entry-default-signed.hap`。
- 打包会把 1024 分层资源降采样到 512；解包 HAP 得到 `resources/base/media/foreground.png` 为 512×512、红色占比 20.8%（源图 20.9%），`startIcon.png` 144×144、20.3% —— 这是“打包内容正确”的有效证据。
- 未完成的验证：`hdc list targets` 为空，无设备连接，**未做真机安装验证**。需用户在 DevEco 里 Run，或 `hdc install -r <signed.hap>`。

## 构建顺带暴露的两个上架风险（与图标无关）

1. `entry/src/main/ets/entryability/EntryAbility.ets:169` 使用了 2in1 不可用的 API，而 `module.json5` 声明了 `2in1` 设备类型 —— 与既有文档 `b799b3fc-257f-46c0-b722-0e8b48c37d60` 第 8 条同源，尚未修复。
2. `entry/src/main/ets/security/PasswordCipher.ets` 使用对称加解密 API（`createSymKeyGenerator`/`convertKey`/`createCipher`），构建给出“并非所有设备支持该 API 能力（isSupported）”与“可能抛异常需特殊处理”告警，登录流程需降级或版本判断。

## 同期登录改造带来的安全观察（谁接手都需要知道）

- 登录改为 AtomGit Passport 账号口令 + 图形验证码（`entry/src/main/ets/viewmodel/PassportLoginStore.ets` 调用 `security/PasswordCipher.ets`）；旧的通知页占位 `ComingSoonView` 已删除，另新增中文本地化。
- `PasswordCipher.ets` 里以**源码内硬编码的 AES-128 密钥与 IV**（AES-CBC/PKCS7）做口令可逆加密，仅用于组装 Passport 请求字段（`fields.set('password', encryptedPassword)`），未见口令落盘。硬编码密钥本身是提审与安全评审的风险点；**密钥与 IV 的具体值不在此文档复述**。
- 访问令牌走 `AssetSecretStore`（`TokenPairStore`），非明文落盘。
- 由此推得：`docs/appgallery` 下的隐私政策、商店文案与隐私标签关于“账号口令传输/验证码”的表述已过期，需在登录流程稳定后同步；上次只加了“复核记录”标注改动，没有擅自改写隐私政策。

## 收尾清单

- [x] 三处资源同步 + 像素/SHA256 校验
- [x] 真打包验证 HAP 内图标内容
- [ ] 真机安装确认桌面图标与启动图
- [ ] 品牌授权确认
- [ ] 隐私政策/商店文案/隐私标签随新登录流程更新
- [ ] 2in1 API 与加解密能力兼容性修复
