# sing-box 三平台 TUN 通用模板（脱敏版）

适用目标：支持 sing-box 1.14 配置格式的内核（含相应版本的 reF1nd 分支）。本套模板根据原配置整理，保留 DNS、FakeIP、DNS evaluate/respond、公共规则集、地区策略组和 Clash 模式，不含任何真实节点或订阅凭据。

> **这是配置模板，不是可直接联网的订阅。** 请替换占位节点、配置实际的 API 密钥后再使用。不同客户端的内核版本、构建选项和权限不完全相同；低于 1.14 的核心可能不识别本模板的部分新字段。

## 1. 选择文件

| 文件 | 平台 | 适配重点 |
|---|---|---|
| sing-box-windows-template.json | Windows | 自定义 TUN 接口名、strict_route、游戏进程规则、本地日志、Clash Dashboard |
| sing-box-android-template.json | Android | VpnService 管理接口，移除 Windows 进程名和不支持的 strict_route |
| sing-box-ios-template.json | iOS（非越狱） | NetworkExtension 管理接口，移除 Windows 进程名和不支持的 strict_route |

移动端保留原配置的 TUN platform.http_proxy（127.0.0.1:2080），实际支持由客户端决定。Windows 去掉该移动客户端专用设置；TUN 本身无需启用系统代理。三个模板都保留 2080 本地 mixed 入站和 9090 本地 Clash API，移动客户端不自动下载外部仪表盘。

Apple 与 Android 客户端的 TUN 及平台规则差异见官方文档：
- https://sing-box.sagernet.org/clients/apple/features/
- https://sing-box.sagernet.org/clients/android/features/
- https://sing-box.sagernet.org/configuration/inbound/tun/

## 2. 导入真实节点（必须）

在 outbounds 中，模板只保留 proxy、tw-proxy、us-proxy、hk-proxy、jp-proxy、remote、direct 策略组，以及五个占位节点。

每个占位节点使用 RFC 5737 文档保留 IPv4 地址 192.0.2.0/24 中的地址，不能用作真实服务节点。不存在从 proxy 到 direct 的自动降级，避免意外直连。direct 仅用于明确的直连策略。

### 方法 A：替换占位节点

搜索 `node-us-placeholder` 等标签，把对应的 Shadowsocks 占位对象整体替换成你的真实出站对象；保留原 tag（例如 node-us-placeholder），或同步更新相关地区 selector 的 outbounds/default。

示例（不是可用的真实节点）：

```json
{
  "type": "shadowsocks",
  "tag": "node-us-placeholder",
  "server": "YOUR_SERVER_HOST",
  "server_port": 443,
  "method": "aes-128-gcm",
  "password": "YOUR_NODE_PASSWORD"
}
```

协议、端口、加密方式、TLS、传输参数均应与真实服务端配置一致，不要机械照抄占位对象。可以按同样方法加入 VLESS、AnyTLS、Hysteria2 等内核支持的节点。

### 方法 B：向策略组添加真实节点

如果新增名为 us-node-01 的真实出站，把 us-proxy 修改为：

```json
{
  "type": "selector",
  "tag": "us-proxy",
  "outbounds": ["us-node-01"],
  "default": "us-node-01",
  "interrupt_exist_connections": true
}
```

当只有一个真实节点时，可让所有地区组共同引用该节点标签，并删除不用的占位节点。不要移除仍被 DNS、route 或 proxy 组引用的策略组。

原配置的 hk-proxy 使用 urltest；模板暂时调整为 selector，避免单个占位节点自动测速。添加多个真实香港节点后可按需求恢复 urltest。原来 reF1nd 的 providers 和订阅专用 DNS 被完整删除，避免泄露订阅及供应商信息；若需使用 providers，请自行增加适配对应分支的订阅配置。

## 3. 修改 API 密钥（必须）

把 `experimental.clash_api.secret` 中的 REPLACE_WITH_RANDOM_API_SECRET 替换为独立随机密钥，仅监听本机 127.0.0.1。不要把控制器暴露到公网。

可以使用 Python 生成密钥：

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

## 4. 启动注意事项与 DNS 结构

原配置的公共 DNS、hosts 预定义、IPv4 优先、AAAA 抑制、广告拦截、FakeIP、evaluate/respond 和缓存策略均保留。节点专用 DNS（airport-*）已删除。

- 国内规则及 Direct 模式主要使用 local DNS。
- Global 模式 DNS 使用 cloudflare；Google 与 Cloudflare DoH 都保留原来的 us-proxy 固定出站，**应优先配置好 us-proxy**。
- TUN 的指定规则采用 FakeIP，Global DNS 仍优先于 FakeIP，保持原行为。
- 公共规则集下载和 Windows 控制面板下载使用 http-proxy（us-proxy），所以首次启动前必须先配置一个可用美国代理组节点，或者将该组暂时指向一个实际可用节点。
- 首次加载若无法下载规则集，可按实际网络可达性把 route.default_http_client 临时改为 http-direct，下载完成后再调整回 http-proxy；Windows 面板的 external_ui_http_client 可同样调整。不要将所有代理策略组设置为 direct 作为临时解决方式。
- 原 geoip、geosite 及反广告公共 URL 均保留；个别远程资源不可访问时需要根据日志排查可达性。

## 5. 路由规则的调整

- DNS 53 端口优先劫持，随后 sniff、DNS 协议识别及 QUIC/STUN 拒绝。
- 保留原 UDP 443、QUIC、STUN 拒绝策略并提前至模式规则之前。**这意味着三个模式下都会拒绝命中的流量**；它可能影响 WebRTC、部分游戏或实时通信。若只需要阻止 QUIC，可将整个组合规则替换为 `{"protocol":"quic","action":"reject"}`，但依赖嗅探成功。
- 私网直连、NTP 直连、IPv6 和 DoT 拒绝及广告拦截仍处于模式规则之前，Global 并非毫无例外的全量代理。
- Direct/Global 优先于普通国内、国外、Steam 及业务分流规则。
- Windows 版修正第一条 Nexon 规则的整体取反问题，改为“指定游戏进程 AND 非 Nexon 域名”，并将其置于模式规则之后。移动端删除该 Windows 专属规则，不假设 Android 游戏包名，也不为非越狱 iOS 添加进程匹配。
- 原有针对个人内部地址的单独端口拒绝规则已删除，不把个人局域网规则带到通用模板。
- 保留现有 Steam 直连、YouTube/Google/Gemini 美国代理、Claude/AI/金融/加密货币台湾代理等分流逻辑；其他访问由 proxy 兜底。
- 日志级别统一设为 info，便于初始配置检查；需要深入排查时调整为 debug。

## 6. 导入和验证

Windows：以管理员权限运行支持该配置的 sing-box 内核，先检查后启动。

```powershell
sing-box check -c .\sing-box-windows-template.json
sing-box run -c .\sing-box-windows-template.json
```

Android/iOS：在支持相应 sing-box 配置版本的客户端中新建/导入本地配置，完成节点和 API 密钥替换后，授予 VPN 权限并启动。Android 如需应用分流，另行添加真实 package_name，客户端及安装来源会影响权限支持。本模板未添加包名规则。

建议依次验证 Rule 模式的国内直连与国外代理、Global 模式的 proxy 组选择、Direct 模式的非例外流量直连，以及 DNS 解析、Steam 下载、游戏连接。切换模式后关闭旧连接重新测试。

## 7. 脱敏与检查范围

真实服务器、原节点用户名/密码/UUID/证书相关参数、订阅/供应商配置、原 API 密钥、供应商专用 DNS 及个人局域网过滤规则均未纳入输出；留下的是公共服务域名和公共规则集地址。占位节点不是用户的真实节点。

交付前通过了严格 JSON 解析、路由规则集引用、selector/outbound/DNS 标签引用、平台字段差异及旧节点/订阅凭据信息的检查。当前环境未安装可运行的对应内核，也未进行真实设备连接或网络性能测试；实际导入时仍须使用客户端的配置检查功能。
