# Shadowrocket / Clash / Mihomo 规则配置

提供**国内直连、海外走代理**（`cn-direct`）的分流规则，适用于 Shadowrocket 与采用 Clash / Mihomo 内核的客户端：中国域名和中国 IP 直连，其余流量走代理。

## Shadowrocket

在 Shadowrocket 的「配置」页点击右上角「+」，选择「扫描二维码」或「从 URL 导入」。通过 URL 或二维码导入的配置可使用客户端的更新功能。

### 国内直连，其他代理

![cn-direct QR](https://api.qrserver.com/v1/create-qr-code/?size=260x260&margin=12&data=https%3A%2F%2Fraw.githubusercontent.com%2FPeterLooper%2Frules-config%2Fmain%2Fcn-direct.conf)

```text
https://raw.githubusercontent.com/PeterLooper/rules-config/main/cn-direct.conf
```

分流顺序：局域网直连 -> Apple Intelligence 等专项规则 -> GFW / 代理域名走代理 -> 中国域名直连 -> 中国 IP（`no-resolve`）直连 -> 其余走代理。

导入后，在首页选择中国大陆以外的节点，并将「全局路由」设为「配置」。

## Clash / Mihomo

以下文件用于支持覆写、混入或合并配置的 Clash / Mihomo 客户端。导入后使用客户端的“替换规则”或同等功能；不要追加到原有 `MATCH` 规则之后。

### 国内直连，其他代理

```text
https://raw.githubusercontent.com/PeterLooper/rules-config/main/clash-cn-direct.yaml
```

文件会创建 `PROXY` 策略组并收集订阅中的节点。导入或刷新后，在 `PROXY` 中选择节点。

推荐使用「规则」模式，不要使用「全局」模式。全局模式会跳过分流规则并让所有流量经过当前节点。

配置包含 DNS 与虚拟网卡设置。若客户端自己的“DNS 覆写”覆盖了配置文件，请关闭该覆写、重新加载配置或重启内核。浏览器的“安全 DNS”是独立设置，必要时关闭或重启浏览器后再测试。

## 规则范围

- 中国域名和中国 IP 规则来自持续维护的远程规则集。
- Shadowrocket（`cn-direct.conf`）为防止规则匹配阶段触发本地 DNS 泄露：
  - 使用自带 `no-resolve` 的 `ChinaIPs` 与 `GEOIP,CN,DIRECT,no-resolve`，未命中域名规则的海外域名直接交由代理远端解析；
  - 本地 `dns-server` 收敛为阿里 / DNSPod 加密 DoH（`https://223.5.5.5/dns-query`、`https://1.12.12.12/dns-query`），`fallback-dns-server` 为 `223.5.5.5, 119.29.29.29`，关闭 `dns-direct-system` 与 `dns-fallback-system`，不再混入 `system` 和明文海外 UDP DNS；
  - 关闭 `ipv6`（`ipv6 = false`），避免 iOS 蜂窝/Wi-Fi 环境下的 AAAA 或 IPv6 绕过泄露。
- Clash / Mihomo（`clash-cn-direct.yaml`）使用 `fake-ip` + 代理 DoH，保留 `ChinaIPs` 与 `Loyalsoldier/geoip` 双栈规则集（均带 `no-resolve`）及 `GEOIP,CN` 兜底；远程 `rule-providers` 默认每 24 小时更新一次。

## Apple Intelligence

Apple Intelligence 的专用中继域名优先于普通 Apple 服务、中国域名和 IP 规则匹配，两份配置保持一致，均走 `PROXY`（需选择中国大陆以外的节点）。

覆盖 Apple Intelligence 中继与 Private Cloud Compute 已列出的入口，包括 `apple-relay.apple.com`、Cloudflare / Fastly 中继及 `cp4.cloudflare.com`。普通 Apple 服务沿用既有规则。

请使用「规则」模式。规则只控制网络路径，不改变 Apple Intelligence 的设备、账号或地区可用条件，也不保证覆盖所有第三方 AI 集成请求。

端点参考：[Apple 企业网络使用清单](https://support.apple.com/en-us/101555)。

## Shadowrocket 失败处理

`cn-direct.conf` 设置 `udp-policy-not-supported-behaviour = REJECT`，当所选代理不支持 UDP 时拒绝对应代理 UDP 请求，不回退为直连；设置 `dns-direct-fallback-proxy = false`，禁止直连 DNS 失败后转用代理解析。

这两个字段仅用于 Shadowrocket，不写入 Clash / Mihomo YAML。

## 海外 AI 与数字货币交易平台

海外 AI 和交易平台的专项域名规则优先于通用中国域名与 IP 规则，均走 `PROXY`。海外 AI 平台上提供的中国模型也按平台域名分流；直接访问中国 AI 产品则沿用中国 AI 规则。

覆盖 ChatGPT / OpenAI、Claude、Gemini / AI Studio、Copilot、Grok、Perplexity、Mistral、Cohere、Poe，以及模型 API、AI 编程、图像、视频、音频和内容创作平台。交易平台覆盖 Binance、OKX、Bybit、Coinbase、Kraken、Gate、BitMart、CoinEx、BingX、BitMEX、Deribit、Bitunix、LBank、Coincheck、bitbank、Poloniex、Bitkub（`bitkub.com`）、Binance TH（`binance.th`）、Orbix（`orbixtrade.com`）和 Bitazza（`bitazza.com`）等。

只匹配列出的域名，不能保证穷尽全部平台、第三方登录、共享 CDN 和新增接口。不将共享云 ASN、通用登录/CDN 域名或宽泛关键词整段接管。专项规则随本仓库配置更新，现有中国域名/IP 远程规则集继续按原机制更新。

核对来源为各平台官方主页，以及 [OpenAI](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket/OpenAI)、[Claude](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket/Claude)、[Gemini](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket/Gemini) 清单中的专用端点；未整体引用这些清单。

## 中国 AI 产品

DeepSeek、豆包/扣子、Kimi、千问、腾讯元宝、智谱、文心/千帆、讯飞星火和硅基流动的已核实产品域名及部分 API 地址，优先于通用域名与 IP 规则匹配，均走 `DIRECT`。这里只匹配列出的域名及其子域名；第三方登录、搜索、云存储或 CDN 请求仍可能按其他规则分流。

## 更新

- Shadowrocket：在「配置」列表中对通过 URL 导入的配置使用「更新」，更新后断开并重连。
- Clash / Mihomo：刷新覆写或重新加载配置；远程规则集会按 24 小时周期更新。
- 本地文件导入可能没有更新入口，建议使用本 README 中的 Raw URL 或二维码。

## 常见问题

### 某个应用仍然异常

应用可能使用海外 CDN、私有域名或特殊接口。请在客户端的请求记录中查找实际命中域名，再补充精确规则。

### 为什么 DNS 检测仍然显示异常或与出口国家不同

请依次排查：
1. Shadowrocket 首页「全局路由」是否为「配置」，且更新配置后已断开重连；
2. Shadowrocket「设置 -> DNS」中是否有客户端侧手动覆写；
3. 浏览器是否开启了自带的「安全 DNS（DoH）」，或 iOS 是否开启了「iCloud 专用代理（Private Relay）」。

## 更新记录

### 2026-12-30

- 修复 iOS Shadowrocket `cn-direct.conf` 的 DNS 泄露问题：移除不带 `no-resolve` 的 `Loyalsoldier/geoip/release/surge/cn.txt`，将 `GEOIP,CN,DIRECT` 改为 `GEOIP,CN,DIRECT,no-resolve`。
- 收敛 Shadowrocket DNS 设置：改用阿里 / DNSPod 加密 DoH（IP 字面量）与国内备用 DNS，关闭 `dns-direct-system`、`dns-fallback-system` 与 `ipv6`。
- 移除不再使用的回国模式配置（`back-cn.conf`、`clash-back-cn.yaml`）。

### 2026-11-02

- 国内直连模式为 `gspe19-cn-ssl.ls.apple.com` 和 `gspe11-2-cn-ssl.ls.apple.com` 增加精确直连规则，改善 Apple 地图及「查找」底图加载。
- 同步 Shadowrocket 与 Clash / Mihomo 配置；保留 Apple Intelligence 的海外代理规则，不改变其他 Apple 服务策略。

### 2026-10-11

- 补充 Bitkub、Binance TH、Orbix 和 Bitazza；保留币安、Bybit、欧易的既有域名规则。
- 同步补充海外 AI 应用、专用 API 和数字货币交易平台域名，均走代理。
- 专项规则优先于通用中国域名和 IP 规则；保留中国 AI、Apple Intelligence 和既有 Web3 分流。
- 采用精确域名与域名后缀匹配，避免共享云网段和宽泛关键词影响无关服务。

### 2026-10-04

- 增加 Apple Intelligence 专用优先规则走代理，覆盖中继和 Private Cloud Compute 入口。
- Shadowrocket 明确代理 UDP 不支持时拒绝请求，并关闭直连 DNS 失败后的代理回退。
- Shadowrocket 与 Clash / Mihomo 规则同步补充中国 AI 产品及 API 域名；豆包、扣子和火山引擎沿用已有规则。
- AI 专项规则置于通用 GFW、中国域名及 IP 规则之前，不改变既有优先规则。

### 2026-09-26

- 补充中国 IPv6 网段规则；保留原有 IPv4 规则与 GeoIP 兜底。

### 2026-08-24

- 引入 `ChinaIPs` 作为中国 IPv4 规则源，并新增通用 Clash / Mihomo 覆写文件。

### 2026-08-22

- 增加字节跳动国内 / 海外、抖音与 TikTok 的优先分流。
