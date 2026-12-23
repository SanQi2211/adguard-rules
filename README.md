# dns-rules

用于维护个人及家庭网络环境的 DNS 规则集合，  
主要服务于 AdGuard Home、Clash 等网络组件。

## 目的

- 维护稳定、可控的域名白名单（Allowlist）
- 避免开发、Git、容器相关域名被误拦截
- 支持通过公网 URL 进行规则订阅
- 保持规则简单、可审计、可回滚

## 规则说明

### AdGuard Home

- `adguard-allowlist.txt`  
  使用 AdBlock Allow 语法（`@@||domain^`），  
  通过「DNS 封锁清单」订阅以实现白名单效果。

### Clash

- `clash-direct.txt`  
  域名直连规则，适用于 `DOMAIN-SUFFIX` 匹配。

## 使用方式

### AdGuard Home

