---
title: NTP 服务劫持
---

# NTP 服务劫持

针对NTP服务的检测有以下方案

### 1. NTP 劫持与统一对时

在路由器层面统一接管局域网内的对时请求，让所有设备的 NTP 包都路由到同一台上游服务器，消除不同设备默认 NTP 服务器的指纹差异。

首先需要开启 NTP 服务器并替换默认的候选 NTP 服务器，**务必删除 OpenWrt 默认的 `*.openwrt.pool.ntp.org`**，避免向上游暴露路由系统指纹，可改为单一上游如 `ntp.aliyun.com` 或 `time.windows.com`：

``` text
👉 系统 - 系统 - 时间同步

✔️ 启用 NTP 客户端

✔️ 作为 NTP 服务器提供服务

👉 绑定 NTP 服务器： lan

❌ 使用 DHCP 通告的服务器

👉 候选 NTP 服务器：删除所有 *.openwrt.pool.ntp.org，仅保留统一的单一服务器
```

接下来根据 OpenWrt 固件的防火墙架构，**二选一**配置劫持规则将内网 UDP 123 请求重定向到本地 NTP 服务：

#### 方案 A：OpenWrt 22.03+ / 24.10（fw4 / nftables）

使用具名 UCI 规则持久化配置（同时兼容 IPv4 与 IPv6）：

```bash
uci -q delete firewall.ntp_int
uci set firewall.ntp_int='redirect'
uci set firewall.ntp_int.name='Intercept-NTP-REDIRECT'
uci set firewall.ntp_int.src='lan'
uci set firewall.ntp_int.proto='udp'
uci set firewall.ntp_int.src_dport='123'
uci set firewall.ntp_int.target='DNAT'
uci set firewall.ntp_int.family='any'
uci commit firewall
service firewall restart
```

#### 方案 B：旧版 OpenWrt（fw3 / iptables）

```bash
iptables -t nat -N ntp_force_local
iptables -t nat -I PREROUTING -i br-lan -p udp --dport 123 -j ntp_force_local
iptables -t nat -A ntp_force_local -j DNAT --to-destination 192.168.1.1
```

其中 `192.168.1.1` 为 OpenWrt 网关地址，需要按实际情况填写。该命令仅对 IPv4 生效，且路由器重启或防火墙重载后会失效，如需持久化请写入 `/etc/firewall.user`


### 2. 加密代理转发

将 NTP服务 通过加密隧道转发至外部节点，使校园网出口处无法观察到 NTP 流量特征。

详见 [Campusinternet-TPROXY 配置说明](./config.md)