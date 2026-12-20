# SmartClash-Rules

[SmartClash](https://github.com/MrTager/SmartClash) 的国内直连分流规则集，供 [mihomo](https://github.com/MetaCubeX/mihomo)（Clash.Meta 内核）以 rule-provider 方式订阅。

## 背景

SmartClash 早期版本生成的配置只有 `MATCH,SMART` 兜底规则，国内站点（如 jihulab.com）也会被转发到境外节点，绕一圈回来导致访问卡顿。本仓库把「国内域名 + 国内 IP 段 → DIRECT」的规则集中维护，SmartClash 生成配置时自动订阅本仓库，国内流量直连、境外流量走代理。

## 规则文件

| 文件 | behavior | 内容 | 条目数（约） |
|---|---|---|---|
| `rules/direct.yaml` | domain | 国内域名直连 | 110,243 |
| `rules/cncidr.yaml` | ipcidr | 国内 IP 段直连（IPv4/IPv6） | 9,640 |
| `rules/custom-direct.yaml` | domain | SmartClash 定制补充（上游缺失的域名） | 持续补充 |
| `rules/foreign-ai.yaml` | domain | 国外 AI 网页与 API 域名走代理 | 持续补充 |

## 用法

任何 mihomo / Clash.Meta 内核都可以直接订阅本仓库：

```yaml
rule-providers:
  cn-domains:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/MrTager/SmartClash-Rules/main/rules/direct.yaml
    path: ./rules/cn-domains.yaml
    interval: 604800
  cn-ips:
    type: http
    behavior: ipcidr
    format: yaml
    url: https://raw.githubusercontent.com/MrTager/SmartClash-Rules/main/rules/cncidr.yaml
    path: ./rules/cn-ips.yaml
    interval: 604800
  cn-custom:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/MrTager/SmartClash-Rules/main/rules/custom-direct.yaml
    path: ./rules/cn-custom.yaml
    interval: 604800
  foreign-ai:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/MrTager/SmartClash-Rules/main/rules/foreign-ai.yaml
    path: ./rules/foreign-ai.yaml
    interval: 604800

rules:
  # Put overseas AI before China-direct rules: a domain can be present in both lists.
  - RULE-SET,foreign-ai,你的代理组
  - RULE-SET,cn-domains,DIRECT
  - RULE-SET,cn-custom,DIRECT
  - RULE-SET,cn-ips,DIRECT
  - MATCH,你的代理组
```

订阅时把 `foreign-ai` 放在国内直连规则之前；命中已有 OpenAI 域名时，不再继续尝试后面的国内规则。示例中的 `interval: 604800` 是客户端每七天检查上游一次，不是 GitHub 更新频率。改用其他刷新周期前，请考虑客户端缓存与上游请求频率。

### 维护国外 AI 域名

- 优先根据服务商公开文档添加专用主机名；使用精确域名，不把 `amazonaws.com`、`api.aws` 这类共享后缀整体加入代理。
- 同一服务的普通、双栈和流式入口分别按文档核对；例如 [Amazon Rekognition 官方表](https://docs.aws.amazon.com/general/latest/gr/rekognition.html) 分列 HTTPS 与 WSS。
- 增删条目后检查 YAML 语法、重复项与规则顺序，并验证已支持的 OpenAI 域名和非目标共享域名。区域与功能实际可用性以服务商文档为准。

## 数据来源与致谢

- 域名列表：[Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)（`release` 分支 `direct.txt`）
- 国内 IP 段：[Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)（`release` 分支 `cncidr.txt`），其上游为 APNIC 地址分配数据
- 上游列表原始来源：[felixon/dnsmasq-china-list](https://github.com/felixon/dnsmasq-china-list)、[17mon/china_ip_list](https://github.com/17mon/china_ip_list)

感谢以上项目的维护者。

## 许可证

[GPL-3.0](./LICENSE)。上游数据源（Loyalsoldier/clash-rules、dnsmasq-china-list）均为 GPL 系许可证，本仓库作为其衍生作品同样以 GPL-3.0 发布。
