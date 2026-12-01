# CarWithin iOS 16.2 修复构建

本仓库是从 CarWithin 1.0.6 源码（AGPL-3.0）出发，为 **iOS 16.2 + TrollStore 安装** 做的修复构建。

## 改了什么（相对上游源码）

1. `App/NativeReceiver.swift` —— `/pair-verify` 分支开头加入守卫：
   本会话未完成 `pair-setup` 时返回 `470 Connection Authorization Required`，
   逼 iOS 走完整配对流程。
   背景：iOS 16.x 上接收端被跳过 `pair-setup` 直接走 `pair-verify`，
   随后 mediaserverd 报 `No supported authentication types` / `-71754`，
   在 `SETUP` 之前拆掉端点，导致永不出画。
2. `App/ReceiverConfiguration.swift` —— 「4K」档位改为 `2796×1290`
   （iPhone 14 Pro Max 内置屏原生像素；实测 iOS 只对这种尺寸的虚拟屏建立镜像显示）。
3. `App/BundledIdentity/` —— 放入 MFi 身份三件套（`certificate.p7b` / `leaf.cer` / `private.x963`），
   由 `Tools/generate_project.py` 打进 app 包根目录。**私有仓库，请勿公开。**

## 用法

1. 私有仓库 → Actions 标签 → `build-unsigned-ipa` → `Run workflow`
2. 构建完成（约 3–6 分钟）→ 下载 artifact `CarWithin-fixed-unsigned`
3. 解压得到 `CarWithin-fixed-unsigned.ipa` → TrollStore 安装

## 验收（syslog 判据）

- `Control pair-setup CU, type 0` 之后应有**三条**应答（409 / 69 / 159），且不出现 `Control pair-verify`
- `No supported authentication types` 与 `-71754` 消失
- 出现 `Video Stream configured for Codec Type: h264`
- 出现 `CARSessionScreenBecameAvailableNotification`
- App 日志出现 `CarPlay 首帧已到达（启动用了 x.x 秒）`

## 操作纪律

点「启动」前先把 App 停在主界面 **静止 60 秒**，让 `_airplay._tcp` 注册完成；
`0x4301` 早于 Bonjour 注册会让 mediaserverd 的 `FigRouteDiscoverer` 看不到端点。
