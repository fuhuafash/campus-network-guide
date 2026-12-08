---
title: Campusinternet-TPROXY 配置说明
---

# Campusinternet-TPROXY.yaml 配置说明

该配置文件适用于 ShellCrash 的 TPROXY 透明代理模式，基于 Mihomo 内核，专为校园网多设备防检测设计。它在路由器层对敏感流量做加密代理、域名嗅探、DNS 加密与特征隔离，同时兼顾国内直连、游戏低延迟与海外 AI 分流。

::: info 快速开始
使用前请在 `proxy-providers` -> `Global-ISP` 的 `url` 字段填入订阅链接，否则无法拉取节点。
:::

## 配置文件详情

### 1. 加密 DNS 阻断明文泄露

`default-nameserver`、`proxy-server-nameserver`、`direct-nameserver` 与 `nameserver` 全部采用 DoH 或 DoT，避免网关窥探域名解析记录。

### 2. 代理微信与 QQ 流量

校园网 DPI 设备常通过分析微信、QQ 的心跳包与外层通信特征，统计同一 IP 下的活跃终端。

配置通过 `WeChat` 规则集以及 `weixin.qq.com.cn`、关键字 `wx`、`qq` 将相关流量导向海外节点，隐藏应用层终端特征。

### 3. 代理操作系统特征域名

不同品牌手机联网后会自动请求各自的连通性检测域名。配置将这些域名统一纳入 `特征域名` 策略组转发，避免同一 IP 下出现多个互斥生态：

| 终端生态 / 厂商 | 被代理的特征域名 |
| --- | --- |
| **Apple** | `captive.apple.com` |
| **原生 Android / Google** | `connectivitycheck.gstatic.com`、`clients3.google.com`、`www.gstatic.com` |
| **小米** | `connect.rom.miui.com` |
| **华为 / 荣耀** | `connectivitycheck.platform.hicloud.com`、`connectivitycheck.platform.hihonorcloud.com` |
| **vivo / OPPO** | `wifi.vivo.com.cn`、`conn1.oppomobile.com`、`conn2.oppomobile.com` |
| **三星 / 高通** | `connectivity.samsung.com.cn`、`www.qualcomm.cn`、`www.qualcomm.com` |

### 4. 可选：NTP 对时流量代理

配置中预留了一条被注释的规则：

```yaml
# NTP服务
# - AND,((NETWORK,UDP),(DST-PORT,123)),Switch
```

若校园网存在针对默认 NTP 服务器如 `time.apple.com`、`time.windows.com` 的检测，取消该行注释即可将 UDP 123 流量转入代理。

## 🧭 策略组说明

| 策略组名称 | 类型 | 作用说明 |
| --- | --- | --- |
| **Switch** | `select` | 主切换组，用于未匹配的兜底 TCP 流量 |
| **Fallback** | `fallback` | 自动故障转移组，按 `香港 → 新加坡 → 日本 → 美国` 顺序选择可用地区 |
| **Global-ISP** | `select` | 展开订阅中的全部原始节点，供手动选择 |
| **CN** | `select` | 国内直连组 `DIRECT` |
| **WeChat&QQ** | `select` | 校园网防检测专用，代理微信与 QQ 流量 |
| **特征域名** | `select` | 校园网防检测专用，代理各系统连通性探测域名 |
| **Apple Intelligence** | `select` | 代理苹果智能与 iCloud Private Relay 域名，已排除香港节点 |
| **AI** | `select` | 基于 `category-ai-!cn.mrs` 代理海外 AI 服务，已排除香港节点 |
| **HongKong / Singapore / Japan / USA** | `url-test` | 各地区自动测速组，正则过滤掉 `Premium` 高倍率节点 |

## 📋 分流规则说明

1. 局域网与基础直连：放行局域网 IP `GEOIP,LAN,DIRECT,no-resolve`，并将 `bing.com` 与 `SteamCN` 导向 `CN` 直连。
2. 游戏与反作弊直连：将《三角洲行动》、腾讯反作弊 `anticheatexpert.com`、GCloud 联机框架及 WeGame 域名强制 `DIRECT`，避免高延迟或触发风控。
3. 反监控与安全上报拦截：屏蔽小米安全/反诈引擎 `flash.sec.miui.com`、`fraud-detection.engine.miui.com`、`detection-aigc.engine.miui.com`、信通院 `eps.caict.ac.cn` 及第三方遥测域名。
4. 防检测代理规则：依次匹配 `WeChat&QQ` 与 `特征域名`。
5. AI 与苹果生态分流：将 Apple Intelligence 域名及 `AI` 规则集导向非香港地区节点。
6. 国内流量直连：通过 `China` 规则集与 `GEOIP,CN` 将大陆流量分流至 `CN`。
7. 未匹配流量兜底：
   * `NETWORK,udp,DIRECT`：其余 UDP 流量直连，降低代理服务器负载。
   * `MATCH,Switch`：其余 TCP 流量走 `Switch` 代理。
