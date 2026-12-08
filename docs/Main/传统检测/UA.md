---
title: HTTP User-Agent 检测
---

# HTTP User-Agent 检测

HTTP User-Agent 简称 UA 检测，属于应用层终端指纹识别。受 HTTPS 端到端加密限制，网关探针只能解析明文 HTTP 流量中的 UA 字段。

## ❓ 什么是 User-Agent

User-Agent 是 HTTP 请求头中的一个字符串字段，用于向目标服务器标识发起请求的客户端类型、操作系统、浏览器版本及内核信息。

::: info
客户端在发起明文 HTTP 请求时，会在请求头带上 `User-Agent` 表明身份，例如运行在 Windows 11 上的 Chrome 浏览器或运行在 iOS 26 上的 Safari 浏览器。
:::

### 📄 常见操作系统的典型 UA 关键字

网关探针只需提取其中的操作系统核心关键字：

| 操作系统类型 | 典型 UA 关键特征 | 实际请求示例片段 |
| --- | --- | --- |
| **Windows 10/11** | `Windows NT 10.0; Win64` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64)...` |
| **Android** | `Android <版本号>` | `Mozilla/5.0 (Linux; Android 16; Pixel 9 Pro)...` |
| **iOS** | `iPhone OS + Version/<版本号>` | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_6 like Mac OS X)...` |
| **macOS** | `Macintosh; Intel Mac OS X` | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)...` |

::: details 为什么 iOS 26 和 macOS 26 UA 里的版本号对不上？

从 iOS 26 即 Safari 26.0 开始，Safari 的 UA 中 `iPhone OS` 后的系统版本号不再反映真实版本，而是固定为 `18_6`。这是 Apple 有意推行的版本冻结策略，用来削弱被动指纹追踪。

在 iOS 上，Chrome、Firefox 等第三方浏览器不受 Safari 26 此项冻结影响，仍会报告真实系统版本。但在桌面端及 Android 上，Chrome 等浏览器同样推行了 User-Agent Reduction 冻结或精简策略。

macOS 上的 Safari 从 macOS 11 Big Sur 即 2020 年起就已将系统版本冻结在 `10_15_7`，无论实际运行 macOS 15 还是 macOS 26，UA 中始终显示 `Intel Mac OS X 10_15_7`。

### 参考文章

- Apple Developer: [Safari 26 Release Notes](https://developer.apple.com/documentation/safari-release-notes/safari-26-release-notes)

:::

## 🔬 UA 检测判断规则

校园网网关通过在出口抓包明文 HTTP 流量，读取请求头部的 `User-Agent` 字段。

### 1. 正常直连

单台设备直连校园网时，抓到的明文 HTTP UA 操作系统特征保持一致。

| 设备类型 | 流量类型 | 抓取的明文 HTTP UA | 网关判定 |
| --- | --- | --- | --- |
| **Windows 电脑** | 明文 HTTP | `Windows NT 10.0` | ✔️ 唯一设备 |
| **Android 手机** | 明文 HTTP | `Android 16` | ✔️ 唯一设备 |

### 2. 挂载路由器

多台不同系统的设备通过路由器 NAT 共享同一个公网 IP 上网时，会暴露多种系统特征：

| 下挂设备组合 | 抓取的明文 HTTP UA | 网关判定 |
| --- | --- | --- |
| **Windows 电脑 + iPhone** | `Windows NT 10.0` 与 `iPhone OS` 混合出现 | ⚠️ 配合其他探针持续跟踪 |
