# 账号快照传递

PiliPlus 主进程中的 LSPosed 注入代码读取 `files/hive/account.hive`。账号数据通过模块 Provider 回传，Provider 保留调用方 UID 检查；手动刷新请求保留一次性 nonce 和过期时间检查。

启动时先向模块的 `MainAccountStateReceiver` 发送显式 `CHECK_ACCOUNT_SNAPSHOT` 广播，只包含宿主包名。模块在尚未收到快照或刷新待处理时，向白名单宿主授予 `/settings` URI 的读取权限，再发送刷新请求。URI 授权同时建立 Android 包可见性，解决宿主未声明模块 Provider 查询时无法解析 authority 的问题。URI 授权仅允许 `/settings` 路径，不替代 Provider.call 内的 UID 检查。此路径不要求修改 PiliPlus APK。

账号快照不通过启动广播传输。宿主验证 nonce 后读取账号库，只有 Provider 返回 `accepted=true` 才视为读取和回传成功；文件暂未就绪或回传失败会进行一次延迟重试。Provider 查询错误单独记录，不再解释为快照已经是最新。

## 设备复核

1. 安装新模块 APK，重启 PiliPlus 主进程使 LSPosed 加载新代码。
2. 尚无快照时启动 PiliPlus，确认模块状态从等待快照变为已读取账号。
3. 在模块中请求刷新，确认 `dispatch_accepted=true`，并且 pending 状态清除。
4. 重启设备后重复第 2 步或手动刷新，确认重新授予 URI 权限后仍可回传。
5. 检查普通第三方包无法通过 Provider 上报或消费 nonce；确认空账号快照仍可正确反映退出登录状态。

0.1.18 已通过本地构建与 APK 签名校验，真机启动读取返回 dispatch_accepted=true，刷新等待状态清除；账号绑定返回 HTTP 200、业务码 0，状态为 bound。
