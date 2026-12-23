# Loon LocalDevVPN 回环插件

这个插件用 Loon 的 TUN 路由和 `[IP Rewrite]` `reflect`，把发往 `10.7.0.1` 的连接反射回本机，替代 `Loopback.conf` 的回环用途。

`include-tun = 10.7.0.1/32` 只把设备地址送进 Loon。`10.7.0.1 = reflect` 按目的 IP 匹配，因此这个地址上的所有端口都能使用同一条规则。无需为 RSD、RPPairing 或其他端口分别添加规则。

`10.7.1.1/32` 是 LocalDevVPN 的隧道接口地址，不是 SideInstaller 要连接的设备地址，所以插件没有包含它。

需要 Loon Build 1007 或更高版本。导入并启用插件后，打开 Loon TUN，再重新打开 SideInstaller。使用期间不要同时打开 WireGuard、LocalDevVPN 或其他 VPN。

## 下载

[直接下载插件](https://raw.githubusercontent.com/hpcll/loon-localdevvpn-multichannel/main/localdevvpn-multichannel.plugin)

## 依据

- [Loon General Configuration](https://nsloon.app/en/docs/General/)
- [Loon Plugins](https://nsloon.app/en/docs/Plugin/)
- [SideInstaller Loopback 说明](https://github.com/FrizzleM/SideInstaller#loopback)
