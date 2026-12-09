---
title: "Clash 节点超时排查：WebSocket 已连通，VMess 为什么还失败"
date: 2026-12-10
category: "计算机网络"
tags: ["Clash", "VMess", "WebSocket", "TLS", "Windows"]
description: "记录一次 Windows 下的 Clash 连接故障，按节点 TCP、WebSocket、VMess 时间校验和 TLS 吊销检查逐层定位。"
---

2026 年 12 月 9 日至 10 日，一台运行 Clash for Windows v0.20.39 的 Windows 11 电脑出现大量节点测速超时，浏览器也打不开 ChatGPT。关掉代理后，电脑能访问百度，手机端代理也能用。沿着连接路径逐段测试，最终发现电脑时钟偏差达到一两天。校时后，失败点变成了 Windows 的证书吊销检查。

## 先测实际节点入口

百度的 TCP 443 连通，说明电脑具备基本的外网连接。同一台电脑能 Ping 通 `1.1.1.1`，但连不上它的 TCP 443。两项测试使用不同协议，结果可以同时成立。`tracert` 的星号只表示探测未收到回复。换用手机热点后，原先失败的目标仍不可达。

Clash 日志里超时的是 `chatgpt.com:443` 对应的目标连接。要判断电脑能否连到代理服务器，需要从节点配置中读取 `server` 和 `port`。本次订阅的 30 个 VMess + WebSocket 节点共用 3 个入口域名。三个入口都曾连通 TCP `16618`，其中一个用手机热点测试，另外两个用校园网测试。每条结果只覆盖当时的入口和接入网络组合。

```powershell
# 将节点域名和端口换成实际配置值
$nodeServer = 'node.example.com'
$nodePort = 16618

Test-NetConnection www.baidu.com -Port 443
nslookup chatgpt.com
nslookup $nodeServer
Test-NetConnection $nodeServer -Port $nodePort
```

本次系统 DNS 返回了异常的目标地址。目标域名的解析结果和节点入口的解析结果应分别检查，入口是否可达以实际 `server:port` 的 TCP 测试为准。

## WebSocket 返回 101 后，检查 VMess 校时

本机 `7890` 端口由 `clash-win64` 监听。显式指定这个代理后，HTTP 请求返回 `502`，HTTPS 在 TLS 握手阶段失败。临时把节点域名换成已验证的 IPv4 地址，结果依旧失败。下面两条命令分别确认本地监听进程和显式代理请求，代理端口按本机配置替换。

```powershell
Get-NetTCPConnection -LocalPort 7890 -State Listen |
  ForEach-Object { Get-Process -Id $_.OwningProcess }

curl.exe -v -x http://127.0.0.1:7890 --max-time 20 https://www.google.com/generate_204
```

为了单独测试远端传输，退出 Clash（包括 TUN），按该节点的 Host 和路径直连入口。实测收到 `101 Switching Protocols`，说明入口接受了 WebSocket 升级。VMess 认证发生在升级之后。有了 `101`，排查可以继续往认证和后端转发走。[RFC 6455 握手规范](https://www.rfc-editor.org/rfc/rfc6455.html#section-4.2.2)

下面的命令适用于本次使用的明文 `ws://` 节点。入口、Host 和路径分别取自节点配置。使用 `wss://` 的节点还要按实际 TLS 域名和 SNI 测试。

```powershell
$wsHost = 'ws.example.com'
$wsPath = '/'
curl.exe -v --noproxy '*' --http1.1 --max-time 10 `
  -H "Host: $wsHost" -H 'Connection: Upgrade' `
  -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' `
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' `
  "http://${nodeServer}:${nodePort}${wsPath}"
```

只发升级请求时，收到 `101` 后连接仍可能保持打开，直到 curl 超时。这时以已经收到的升级响应判断该阶段是否通过。

随后发现电脑时钟偏差达到一两天。VMess 认证依赖客户端和服务器的实际时间同步，因此即使 TCP 和 WebSocket 都已连通，时钟偏差仍足以使认证失败。可以在 Windows 的「日期和时间」设置里启用自动设置时间并立即同步，也可以在管理员 PowerShell 中执行以下命令。[V2Ray 的 VMess 时间要求](https://www.v2ray.com/en/configuration/protocols/vmess.html)

```powershell
Get-Date
w32tm /query /status
Start-Service w32time
w32tm /resync
w32tm /query /status
```

## 校时后，用相同请求定位 TLS 错误

重新启动 Clash 并沿用同一代理端口发起 HTTPS 请求后，Windows 的 Schannel 返回 `CRYPT_E_REVOCATION_OFFLINE`（`0x80092013`）。这表示系统未能获取吊销检查所需的信息，证书吊销状态仍待确认。[Microsoft 错误码说明](https://learn.microsoft.com/en-us/windows/win32/wsw/windows-web-services-return-values)

保持代理和测试 URL 一致，只加 `--ssl-revoke-best-effort` 再发一次请求。使用 Schannel 的 curl 会在吊销列表分发点缺失或离线时继续握手，并保留其他证书检查。该参数用于这次诊断。[curl 参数说明](https://curl.se/docs/manpage.html#--ssl-revoke-best-effort)

```powershell
curl.exe -v --ssl-revoke-best-effort `
  -x http://127.0.0.1:7890 --max-time 20 `
  https://www.google.com/generate_204
```

这次收到了 `HTTP/1.1 204 No Content`。这条结果验证了当时选中的代理链路能够访问 Google 的测试端点。原记录的最终验收止于这条请求，浏览器访问 ChatGPT、其余节点测速以及默认证书校验仍需各自复测。

## 按最远成功点缩小范围

| 观测结果 | 已验证的范围 | 接下来检查 |
| --- | --- | --- |
| 节点 `TcpTestSucceeded: True` | 当前网络能建立到节点入口的 TCP 连接 | WebSocket Host、路径和握手响应 |
| 节点返回 `101 Switching Protocols` | WebSocket 握手通过 | VMess 的系统时间、订阅配置和后端转发 |
| 本地代理返回 `CONNECT 200` | 本地代理接受了这次隧道请求 | 隧道内的 TLS 握手和目标响应 |
| `CRYPT_E_REVOCATION_OFFLINE` | 请求进入证书吊销检查阶段 | 吊销信息分发点的可达性 |
| 目标端点返回 `204 No Content` | 该次 HTTPS 请求拿到了目标响应 | 用原应用和默认设置做最终验收 |

时钟偏差是本次 VMess 失败最有证据支持的解释。由于排查期间也改过配置，现有记录无法确认它是唯一原因。复测时可以先用原节点域名和最小配置建立基线，再逐项恢复 TUN、Mixin 等设置，每次用同一个 URL 对照。
