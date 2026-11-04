# MiPush 状态栏图标身份修复

## 原因

新版 Manager 的 IconPackProvider.query 不再返回单条图标，SystemUI 改为读取整个图标索引。旧模块对 query URI 的别名替换因此失去作用。

模块在 NotificationManagerEx.notifyDetailed 入口设置的 Bilibili 图标来源，会被 Manager 后续的 NotificationLocalStateSupport.markTarget 覆盖为 PiliPlus。SystemUI 按 PiliPlus 包名查询索引时未命中，设备表现为状态栏透明占位。

## 实现

仅在 XMSF 作用域 Hook Android INotificationManager.Stub.Proxy.enqueueNotificationWithTag。限定目标包为 PiliPlus 正式版、debug 或 dev，且通知频道以 mipush_ 开头，覆盖 Manager 子通知和分组摘要。

在最终 Binder 提交前，将 target_package、miui.targetPkg、xmsf_target_package 设为 tv.danmaku.bili。通知实际发布包仍为安装的 PiliPlus，通知图标像素、频道和点击路由不在此 hook 中修改。SystemUI 可直接使用 Manager 的 Bilibili 图标索引，无需安装官方 Bilibili APK，也无需增加 SystemUI 作用域。移除了失效的 IconPackProvider.query hook。

## 验证

0.1.19（20）使用本地凭据配置构建，编译及 APK 签名校验通过，已安装并重启 XMSF/PiliPlus。

真实新私信触发后，日志出现 final icon identity，随后 SystemUI 查询 tv.danmaku.bili 返回 HIT。用户确认状态栏图标正常，模块账号快照状态已接收，账号绑定仍为 bound。

当前真机验证覆盖此次设备上的 Manager 版本；其他 AOSP 版本仍需实际验证最终 Binder seam 和其 SystemUI 图标策略。
