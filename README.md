# Loon LocalDevVPN 多通道插件

用 Loon 替代 LocalDevVPN 的本机回环配置。

插件覆盖 `10.7.0.0/24` 网段内的所有主机地址，并对每个地址执行 `reflect`。导入插件后，断开并重新连接 Loon，让 TUN 路由重新下发。

需要 Loon Build 1007 或更高版本。
