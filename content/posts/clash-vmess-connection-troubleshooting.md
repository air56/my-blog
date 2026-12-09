---
title: "Clash 节点超时排查：WebSocket 已连通，VMess 为什么还失败"
date: 2026-12-10
category: "计算机网络"
tags: ["Clash", "VMess", "WebSocket", "TLS", "Windows"]
description: "用 6 张现场截图和完整的 PowerShell 测试命令复盘一次 Clash 节点超时，定位 VMess 校时与 Windows 证书吊销检查。"
---

2026 年 12 月 9 日至 10 日，一台运行 Clash for Windows v0.20.39 的 Windows 11 电脑出现大量节点测速超时，浏览器也打不开 ChatGPT。关掉代理后电脑能访问百度，手机端代理仍然可用。电脑的系统时间后来被发现偏差一到两天。校时后的 HTTPS 请求进入证书吊销检查，在做了单项对照后，Google 测试端点返回了 `204 No Content`。

下面按现场顺序整理截图和 PowerShell 命令。命令中的节点域名、入口 IP、WebSocket Host 和路径要按自己的配置填写。示例使用本次的本地代理端口 `7890` 和节点端口 `16618`。

## 1. 从 Clash 日志定位超时，再测基础网络

日志里多条 `chatgpt.com:443` 连接报 `i/o timeout`，同时网易云音乐和 Microsoft 的连接仍然成功。日志中的 `128.121.243.77:443` 是这次失败的目标地址。测试远端代理入口时需要另外取节点配置的 `server` 和 `port`。

![Clash 请求日志，ChatGPT 连接超时，其他连接成功](/my-blog/images/clash-vmess-troubleshooting/01-clash-timeout.png)

*图 1。ChatGPT 连接报 `i/o timeout`，同一窗口里保留了其他成功连接作为对照。*

~~~powershell
# 退出 Clash 后测试基础连通性
Test-NetConnection www.baidu.com -Port 443
Test-NetConnection 1.1.1.1 -Port 443

# 替换为日志中超时的目标 IP，-d 关闭逐跳反向 DNS 查询
tracert -d 128.121.243.77
~~~

百度返回 `TcpTestSucceeded: True`。对 `1.1.1.1` 的测试同时出现 `PingSucceeded: True` 和 `TcpTestSucceeded: False`，说明收到了 ICMP 回包，但 TCP 443 握手失败。路由探测的星号只表示该次探测没收到回包，可能来自 ICMP 过滤或限速。切换到移动热点后，原先超时的目标仍不可达。

![PowerShell 显示百度 TCP 443 成功、1.1.1.1 的 ICMP 成功但 TCP 443 失败，以及路由探测输出](/my-blog/images/clash-vmess-troubleshooting/02-tcp-and-route.png)

*图 2。看 `TcpTestSucceeded` 判断端口是否可达。截图下方是 `tracert` 对同一超时目标的探测。*

## 2. 对比 DNS 结果，再测试配置中的真实入口

对同一个目标域名分别使用系统 DNS 和指定解析器。若要验证本地 DNS 缓存的影响，清缓存后再重复查询。清缓存只影响本机缓存，查询仍会发给配置的解析器。

~~~powershell
nslookup chatgpt.com
nslookup chatgpt.com 223.5.5.5

# 可选：清空 Windows DNS 客户端缓存后复测
ipconfig /flushdns
~~~

![使用系统 DNS 和指定的 223.5.5.5 解析 chatgpt.com，两组结果不同](/my-blog/images/clash-vmess-troubleshooting/03-dns-lookup.png)

*图 3。两次查询返回了不同的 IPv4 和 IPv6 地址，记录将这些结果标记为异常。判断异常需要结合实际连接结果，单靠不同解析器返回不同地址无法定性。*

订阅里有 30 个 VMess + WebSocket 节点，但只共用 3 个入口域名。把下面的示例地址替换成 YAML 里的三个 `server`。本次三个入口共用 `16618`。如果配置里的端口不同，按节点分别执行。

~~~powershell
$nodeServers = @('node1.example.com', 'node2.example.com', 'node3.example.com')
$nodePort = 16618

foreach ($nodeServer in $nodeServers) {
  nslookup $nodeServer
  Test-NetConnection $nodeServer -Port $nodePort
}
~~~

三个入口都曾返回 `TcpTestSucceeded: True`，其中一个在手机热点上测通，另外两个在校园网上测通。记录每条结果所用的网络。如果同一入口换网络才恢复，优先对照该入口在两条网络上的解析结果和 TCP 状态。

## 3. 确认 7890 的监听进程，对比三种代理请求

这次本机的 `7890` 由 `clash-win64` 监听。启动 Clash 并选中要测试的节点，然后显式指定代理。逐条运行，保留 curl 的详细输出和 Clash 同一时间的请求日志。第三条要求该端口支持 SOCKS5，`socks5h` 会让代理端处理目标域名。

~~~powershell
Get-NetTCPConnection -LocalPort 7890 -State Listen |
  ForEach-Object { Get-Process -Id $_.OwningProcess }

# 经本地 HTTP 代理访问 HTTP
curl.exe -v -x http://127.0.0.1:7890 --max-time 20 http://www.google.com/generate_204

# 经本地 HTTP 代理建立 CONNECT 隧道，再访问 HTTPS
curl.exe -v -x http://127.0.0.1:7890 --max-time 20 https://www.google.com/generate_204

# 经本地 SOCKS5 代理访问 HTTPS
curl.exe -v -x socks5h://127.0.0.1:7890 --max-time 20 https://www.google.com/generate_204
~~~

校时前，显式 HTTP 测试得到 `502`，HTTPS 出现 TLS 握手错误。临时把节点域名换成已测通的 IPv4 地址后，故障仍存在。用明确指定端口的请求做对照时，可以暂时关掉 TUN 和 Mixin，避免其他流量接管或配置合并影响观察。

## 4. 直连 WebSocket，确认入口返回 101

这一步退出 Clash，包括 TUN。记录中的节点使用明文 `ws://`，因此直接向节点入口发送 WebSocket 升级请求。替换示例 IP 及 `ws-opts` 里的 Host 和 path。配置使用 `wss://` 时，按节点的 TLS 域名和 SNI 测试。

~~~powershell
$nodeIp = '203.0.113.10'
$nodePort = 16618
$wsHost = 'ws.example.com'
$wsPath = '/'

curl.exe -v --noproxy '*' --http1.1 --max-time 10 `
  -H "Host: $wsHost" -H 'Connection: Upgrade' `
  -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' `
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' `
  "http://${nodeIp}:${nodePort}${wsPath}"
~~~

~~~text
< HTTP/1.1 101 Switching Protocols
< Connection: upgrade
< Upgrade: websocket
~~~

![直连节点入口的 curl 日志，服务端返回 101 Switching Protocols](/my-blog/images/clash-vmess-troubleshooting/04-websocket-101.png)

*图 4。远端入口返回 `101 Switching Protocols` 并带上 WebSocket 升级响应头。*

`101` 验证了入口接受 WebSocket 握手，VMess 认证和后端转发还发生在之后。测试只发送升级请求时，连接可能一直保持到 curl 超时，收到的 `101` 仍可用于判断握手结果。若升级本身失败，先检查入口、Host、路径和后端返回码。[RFC 6455 握手规范](https://www.rfc-editor.org/rfc/rfc6455.html#section-4.2.2)

## 5. 同步 Windows 时钟，保留默认 TLS 测试作为基线

检查日期时发现电脑系统时间偏差约一到两天。VMess 的认证依赖客户端和服务器的实际时间同步，较大的时钟偏差足以使认证失败。可以在 Windows「日期和时间」里打开自动设置时间并点击「立即同步」，也可以在管理员 PowerShell 中执行下面的命令。[V2Ray 的 VMess 时间要求](https://www.v2ray.com/en/configuration/protocols/vmess.html)

~~~powershell
Get-Date
(Get-Date).ToUniversalTime()
w32tm /query /status

Start-Service w32time
w32tm /resync

w32tm /query /status
Get-Date
~~~

确认 `w32tm /query /status` 有最近的成功同步时间后，启动 Clash 并重跑同一条 HTTPS 基线请求。

~~~powershell
curl.exe -V
curl.exe -v -x http://127.0.0.1:7890 --max-time 20 https://www.google.com/generate_204
~~~

~~~text
< HTTP/1.1 200 Connection established
* CONNECT tunnel established, response 200
* schannel: next InitializeSecurityContext failed: CRYPT_E_REVOCATION_OFFLINE (0x80092013)
~~~

![Windows 时间已同步，curl 的 CONNECT 返回 200，随后 Schannel 报 0x80092013](/my-blog/images/clash-vmess-troubleshooting/05-time-sync-and-revocation.png)

*图 5。截图上方有最近同步时间和 `Get-Date` 输出，下方依次出现 `CONNECT 200` 和证书吊销检查错误。*

此时本地代理已接受 CONNECT 隧道，curl 随后进入 TLS 握手。Schannel 报出的 `CRYPT_E_REVOCATION_OFFLINE` 表示无法取到证书吊销检查所需的信息，吊销状态仍待确认。这个错误有独立的排查路径，需要查看吊销列表分发点的可达性。[Microsoft 错误码说明](https://learn.microsoft.com/en-us/windows/win32/wsw/windows-web-services-return-values)

## 6. 只调整吊销检查参数，验证代理能否拿到目标响应

保持代理和 URL 一致，只增加 `--ssl-revoke-best-effort`。该选项适用于使用 Schannel 的 curl。它允许在吊销列表分发点缺失或离线时继续握手，并保留其他证书检查。这里用它做单次诊断。[curl 参数说明](https://curl.se/docs/manpage.html#--ssl-revoke-best-effort)

~~~powershell
curl.exe -v --ssl-revoke-best-effort `
  -x http://127.0.0.1:7890 --max-time 20 `
  https://www.google.com/generate_204
~~~

~~~text
> GET /generate_204 HTTP/1.1
< HTTP/1.1 204 No Content
< Content-Length: 0
~~~

![curl 经代理请求 Google generate_204，目标返回 HTTP 204 和 Content-Length 0](/my-blog/images/clash-vmess-troubleshooting/06-https-204.png)

*图 6。Google 返回 `204 No Content`，证明当时选中的代理链路成功完成了这次 HTTPS 请求。*

时钟偏差是这次 VMess 失败最有证据支持的解释。期间还调整过配置，靠最终的 `204` 无法确认唯一原因。完整验收还应使用默认 TLS 设置复测，并回到浏览器检查原先打不开的 ChatGPT，再单独跑节点测速。

## 看到这些结果时，下一步查哪里

| 观测结果 | 已验证的范围 | 下一步 |
| --- | --- | --- |
| `i/o timeout` 或 `curl: (28)` | 对应连接或请求超时 | 从日志确认是在连目标网站、节点入口还是本地代理 |
| 节点 `TcpTestSucceeded: True` | 当前网络能建立到节点入口的 TCP 连接 | 测 WebSocket Host、路径和握手 |
| 节点返回 `101 Switching Protocols` | WebSocket 升级成功 | 查 VMess 时钟、订阅配置和后端 |
| `502` | 这一轮代理 HTTP 请求收到错误响应 | 对齐 Clash 和 curl 日志，找出返回 `502` 的环节 |
| 本地代理返回 `CONNECT 200` | 本地代理接受隧道请求 | 看后面的 TLS 和目标站响应 |
| `curl: (35)` 和 `CRYPT_E_REVOCATION_OFFLINE` | TLS 握手走到证书吊销检查并报错 | 检查吊销信息分发点，再用同一请求对照 |
| 目标返回 `204 No Content` | 这次 HTTPS 请求拿到了目标响应 | 用浏览器原场景和默认设置做验收 |

恢复后将临时固定的节点 IP 换回原域名，保留 Windows 自动校时。若要恢复 TUN 或 Mixin，每次只打开一项，用相同的测试请求复查。
