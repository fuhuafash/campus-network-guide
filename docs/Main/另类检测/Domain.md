---
title: 域名特征检测
---

# 域名特征检测

域名特征检测是网络出口 DPI 常用的终端指纹识别维度。即便现在普遍使用 HTTPS，网关探针依然能通过明文 DNS 查询、HTTP `Host` 字段以及 TLS 握手阶段的 SNI 提取目标域名，进而推断出终端操作系统类型。

## ❓ 什么是域名特征

现代操作系统联网后，即便不打开浏览器，也会在后台自动向厂商服务器发起连通性检测、系统更新、消息推送或时间同步请求。

这些系统服务的域名与特定操作系统强绑定，网关只需旁路监听以下三处就能识别终端类型：

1. 明文 DNS 查询：设备联网前默认通过 UDP/TCP 53 端口明文解析域名。
2. TLS 握手的 SNI：HTTPS 建立连接前的 `ClientHello` 握手包会明文携带目标域名。
3. 明文 HTTP 请求头中的 `Host`：网络连通性检测等服务为触发校园网认证页跳转，默认使用明文 HTTP 发起请求。

::: info
设备连上网后哪怕什么软件都不开，后台也会自动报家门。例如 Windows 会请求 `www.msftconnecttest.com`，iPhone 会连接 `captive.apple.com` 与 `*.push.apple.com`，安卓手机则会访问各自厂商的连通性检测接口。
:::

### 📄 常见操作系统的典型特征域名

| 操作系统 / 厂商 | 典型服务类型 | 常见特征域名 |
| --- | --- | --- |
| **Windows** | 网络连通性检测 | `www.msftconnecttest.com`、`ipv6.msftconnecttest.com` |
| **Windows** | 系统更新 / 推送 / 对时 | `*.windowsupdate.com`、`*.wns.windows.com`、`time.windows.com` |
| **Apple** | 门户连通性检测 | `captive.apple.com` |
| **Apple** | 消息推送 / 系统更新 / 对时 | `*.push.apple.com`、`mesu.apple.com`、`time.apple.com` |
| **原生 Android** | 网络连通性检测 | `connectivitycheck.gstatic.com`、`connectivitycheck.android.com` |
| **小米** | 网络连通性检测 | `connect.rom.miui.com` |
| **华为** | 网络连通性检测 | `connectivitycheck.platform.hicloud.com` |
| **vivo** | 网络连通性检测 | `wifi.vivo.com.cn` |

::: details 为什么用了 HTTPS 加密，网关依然能看到访问的域名？

TLS 加密保护的是握手完成后的应用层数据，如网页正文和 `User-Agent`。但在连接建立之初，仍有两处明文暴露点：

1. 传统 DNS 默认明文传输：未配置 DoH 或 DoT 时，发往 53 端口的域名解析记录对网关完全透明。
2. TLS SNI 字段默认明文：由于服务器常以单 IP 托管多域名，客户端必须在 TLS `ClientHello` 中明文声明目标域名即 SNI。

IETF 已于 2026 年 3 月发布 RFC 9849 标准的 ECH 即 Encrypted Client Hello，用于加密隐藏真实 SNI。但由于需要客户端、服务端与 DNS HTTPS/SVCB 记录三方协同支持，目前系统后台服务远未普及，SNI 依然是网关提取域名的主要来源。

### 参考资料

- IETF: [RFC 9849: TLS Encrypted Client Hello](https://www.rfc-editor.org/info/rfc9849/)
- Apple Support: [Use Apple products on enterprise networks](https://support.apple.com/en-us/101555)
- Microsoft Learn: [Connection endpoints for Windows 11](https://learn.microsoft.com/en-us/windows/privacy/manage-windows-11-endpoints)

:::

## 🔬 域名特征检测判断规则

校园网网关在出口持续采集同一公网 IP 对应的 DNS、HTTP `Host` 及 TLS `SNI`，并与操作系统特征域名库比对。

### 1. 正常直连

单台设备直连校园网时，系统后台高频触发的特征域名只归属于单一操作系统生态。

| 设备类型 | 捕获的高频特征域名 | 网关判定 |
| --- | --- | --- |
| **Windows 电脑** | `www.msftconnecttest.com`、`*.windowsupdate.com`、`time.windows.com` | ✔️ 唯一设备 |
| **iPhone** | `captive.apple.com`、`*.push.apple.com`、`mesu.apple.com` | ✔️ 唯一设备 |
| **小米手机** | `connect.rom.miui.com` | ✔️ 唯一设备 |

### 2. 挂载路由器

多台不同系统的终端经路由器 NAT 共享同一 IP 上网时，网关会在短时间窗口内捕获到多个互斥系统生态的域名请求：

| 下挂设备组合 | 同一 IP 下捕获的混合特征域名 | 网关判定 |
| --- | --- | --- |
| **Windows 电脑 + iPhone** | 同时出现 `www.msftconnecttest.com` 与 `captive.apple.com` / `*.push.apple.com` | ⚠️ 存在多系统特征，持续跟踪 |
| **Windows 电脑 + 华为/小米手机** | 同时出现 `*.windowsupdate.com` 与 `connect.rom.miui.com` / `connectivitycheck.platform.hicloud.com` | ⚠️ 存在多系统特征，持续跟踪 |