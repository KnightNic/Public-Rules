# Clash 与 Surge 规则

这里提供可直接引用的规则快照。按需要选取规则集，策略名称和匹配顺序在客户端配置中指定。

## Surge

将 `Rules/` 放在配置文件同一目录下。在配置的 `[Rule]` 段引用规则。用 `RULE-SET` 加载 `.list`，用 `DOMAIN-SET` 加载 `.domains`。下例中的 `Proxy` 是你自己的策略名，`FINAL` 保持在规则末尾。

```ini
[Rule]
RULE-SET,Rules/Apple/Apple.list,DIRECT
DOMAIN-SET,Rules/Network/Speedtest.domains,DIRECT
RULE-SET,Rules/Network/Global.list,Proxy
FINAL,DIRECT
```

Bilibili 有国区和共享规则 `Bilibili-CN.list`，以及国际版规则 `Bilibili-Intl.list`。如需分别指定策略，请引用两份分开的规则。合并版 `Bilibili.list` 供使用单一策略时选用。

## Clash / Mihomo

`Clash/` 下的 YAML 均为 `classical` 类型的规则集。将 `Clash/` 放在客户端配置目录下，按需添加规则提供者。下例中的 `Proxy` 需替换为客户端中已定义的策略名。

```yaml
rule-providers:
  global:
    type: file
    behavior: classical
    path: ./Clash/Global.yaml

rules:
  - RULE-SET,global,Proxy
  - MATCH,DIRECT
```

`China.yaml` 提供国内规则，`Global.yaml` 提供代理规则，`GlobalTLD.yaml` 提供可选的顶级域后缀兜底规则。

上游归属与再发布核对项见 [来源和许可](Rules/Upstream.md)。
