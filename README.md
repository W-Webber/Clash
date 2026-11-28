# Clash

为SubConverter转换不同代理工具的订阅文件格式提供自定义配置

本仓库使用的SubConverter镜像：asdlokj1qpi23/subconverter，Github仓库地址：https://github.com/asdlokj1qpi233/subconverter

asdlokj1qpi23/subconverter forked from tindy2013/subconverter，区别是asdlokj1qpi23/subconverter支持Surge 5和Singbox的解析


## 国内分流与独立兜底

所有六个 INI 使用服务规则优先的顺序：

1. 广告／屏蔽规则。
2. Google、GitHub、Microsoft、游戏、流媒体等专用服务及测试工具规则。
3. 国内纯域名规则 → `➡️ 国内`（默认 `DIRECT`）。
4. 通用国外／Proxy／Docker 规则。
5. `GEOIP,CN,no-resolve` → `➡️ 国内`，仅补充匹配已有真实目标 IP。
6. `FINAL` → `🐟 漏网之鱼`（默认 `港台日新韩-自动`，也可手动选择 `DIRECT`）。

2026-11-29 已将 Microsoft 分组和国内规则顺序同步到全部六个模板。`Clash_wrt_cdn.ini` 保留 jsDelivr 规则源；普通 Clash／Quantumult X 保留国内纯域名列表；Quantumult X 保留图标及其专用模板设置。

2026-11-28 已审计 `Clash_wrt.ini` 原有 36 个远程规则源：1,642 条目标 IP 规则均带 `no-resolve`；新加入的 Microsoft 列表不含目标 IP 规则。因此，在正常 Fake-IP 且没有真实目标 IP 的场景中，这些规则不会为了匹配而主动解析域名。此结论依赖转换结果保留标记，后续上游更新也需复核。详见 [原规则审计](reports/clash-wrt-rule-audit-2026-11-28.md) 和 [微软分类审计](reports/microsoft-rule-coverage-2026-11-28.md)。

国内域名位于通用国外规则之前，使两者重叠的域名优先进入国内组；位于专用服务之后，使服务组可以单独控制其出口。专用服务组选择 `DIRECT` 时仍直连；已有真实 IP 时，前面的 IP 规则仍可能命中。

所有 INI 都以 `GEOIP,CN,no-resolve` 和独立的 `FINAL` 结束。`no-resolve` 只禁止该规则主动解析，不会撤销前面已经发生的解析。只有域名且尚无真实 IP 时，末尾 GEOIP 不主动解析，未命中其他规则的连接进入漏网之鱼。

| 配置文件 | 国内域名集合 | 目标 |
| --- | --- | --- |
| `Clash_wrt.ini`、`Clash_wrt_cdn.ini`、`Clash_fn.ini` | 内联 `GEOSITE,cn` | Mihomo；需要 geosite.dat，启用 GeoSite 自动更新 |
| `Clash.ini`、`Template.ini`、`Clash_qx.ini` | blackmatrix7 China_Domain.yaml（clash-domain） | 兼容普通 Clash／Quantumult X；订阅重新转换时更新规则 |

普通 Clash 和 Quantumult X 不使用 Mihomo 的 `GEOSITE` 指令；两类国内集合覆盖范围不完全相同。纯域名源不包含会提前触发解析的 IP 规则。`86400` 是 subconverter 的规则源刷新设置，不等于客户端自动更新订阅。

## Microsoft 策略组

所有六个模板中的 `🪟 Microsoft` 使用 blackmatrix7 的 `Microsoft.list`，默认 `DIRECT`，可手动选择现有地区／自动／手动代理组。它位于现有 GitHub 规则之后、国内和通用国外规则之前。2026-11-28 审计的 Microsoft 总表已覆盖当时 Bing、MicrosoftEdge、OneDrive、Teams 子表的匹配范围，无需为同一出口重复添加。

GitHub 继续使用 `📘 GitHub`。Xbox 子表有两个 Microsoft 总表尚未覆盖的后缀；LinkedIn、Blizzard 也有独立规则。本次先建立微软总组，没有把这些不同业务自动归到默认直连的组。Copilot 子表含 OpenAI 和共享第三方服务，不能简单视作仅有微软域名的补充列表；以后拆分时需要逐项检查重叠和顺序。具体差异见 [微软分类审计](reports/microsoft-rule-coverage-2026-11-28.md)。

单个 Microsoft 组只能统一切换已命中的请求。若某项业务需要固定代理，具体规则和独立组应放在 Microsoft 总规则前。流量规则不会自动修改 DNS 策略：保留 `nameserver-policy` 的 `geosite:cn` 时，重叠域名可能继续采用国内解析；切换到代理并要求代理解析的业务，应在 OpenClash 面板添加相应 DNS 例外。

## OpenClash DNS 配套设置

仓库的 `openclash` 是 UCI 配置备份，不是 Mihomo YAML，也不会自动修改正在运行的路由器。这里只同步 DNS 相关项，其余配置保留。不要将整个备份盲目覆盖到不同路由器；可以按下面内容在面板逐项设置。

- 关闭“追加上游 DNS”，保留“自定义上游 DNS”，不启用 respect-rules。
- Cloudflare 的 `NameServer` 使用 HTTPS，地址 `1.1.1.1/dns-query`，指定 `港台日新韩-自动`，不勾选节点／直连域名解析。
- 两个运营商 DNS 放在 `Default-NameServer`，UDP，勾选节点域名解析和直连域名解析，不加入普通 `NameServer`。
- 在 OpenClash 面板启用 Nameserver-Policy，手动填写下面 `nameserver-policy` 下的 `"geosite:cn"` 映射，不包含 `dns:` 或 `nameserver-policy:` 外层。仓库不再提供单独的 DNS 策略文件；更新订阅不会自动应用这项面板设置。

最终 DNS 分工：

```yaml
dns:
  nameserver:
    - "https://1.1.1.1/dns-query#港台日新韩-自动"
  nameserver-policy:
    "geosite:cn":
      - "https://223.5.5.5/dns-query#➡️ 国内"
      - "https://223.6.6.6/dns-query#➡️ 国内"
  default-nameserver:
    - 202.102.224.68
    - 202.102.227.68
  proxy-server-nameserver:
    - 202.102.224.68
    - 202.102.227.68
  direct-nameserver:
    - 202.102.224.68
    - 202.102.227.68
```

上面是需要合并的 DNS 字段，保留实际配置的监听端口、Fake-IP 和 IPv6 设置，不是完整订阅。

上面的阿里 DoH 策略显式指定 `➡️ 国内`：组选择 DIRECT 时在本地查询，切为代理时查询也经过代理。阿里作为解析服务商仍能看到这些查询；节点／引导查询仍允许运营商 DNS 明文直连。

如果优先使用实测更快的运营商 DNS，并接受国内域名查询交给运营商，面板中的 Nameserver-Policy 也可以改为：

```yaml
"geosite:cn": ["202.102.224.68", "202.102.227.68"]
```

上述两种策略二选一。直接填写运营商 IP 的方案在当前 respect-rules: false 下不跟随国内组切换：即使把国内组切为代理，这些 DNS 查询仍直连。没有命中任何 DNS 策略的域名继续使用普通代理 Cloudflare nameserver。

`direct-nameserver` 处理最终选择 DIRECT 后的出口解析。对于正常获得 Fake-IP、随后提前命中国内直连规则的连接，可以只使用 direct-nameserver 完成目标解析，不必再配置 nameserver-policy。新增 GEOIP 的 no-resolve 只控制这一条规则，不能让客户端的真实 DNS 查询或其他 IP 规则免于解析。

此处保留 nameserver-policy，目的是让国内集合中的非 Fake-IP 查询也使用国内 DNS，例如被 fake-ip-filter 排除的域名、redir-host 模式或其他需要上游回答的查询。若接受这些查询仍使用普通代理 nameserver，可以在面板取消该策略；这属于简化配置与解析速度的取舍，并非 no-resolve 自动替代了策略。

IPv6 注意：按当前 Mihomo 实现，对未被过滤的普通 Fake-IP 域名，缺少 IPv6 Fake-IP 地址池时 AAAA 返回空答案，而不是必然改查真实 IPv6。被 fake-ip-filter 排除的域名走真实解析流程，是否返回 AAAA 还受 dns.ipv6 控制。因此不能仅凭“IPv6 Fake-IP 停用”判断是否需要 nameserver-policy；应核对实际内核和最终 fake-ip-filter。开启大陆绕过时，OpenClash 还可能把国内集合加入真实解析的过滤规则。

不配置 nameserver-policy 时，这些需要真实解析的查询仍走经过代理的 Cloudflare；保留策略则匹配国内集合后使用所选的阿里 DoH 或运营商 DNS。运营商 direct-nameserver 默认不遵循 nameserver-policy；不要误认为只要配置国内 DoH，直连出口就不会使用运营商 DNS。

### 优先级及切换注意事项

- 所有六个模板的专用服务规则均先于国内集合：Google、Microsoft、SteamCN、Apple Music 等重叠域名采用先命中的服务组，实际直连或代理由组选择决定。新增或调整服务规则时，应检查目标 IP 规则的 `no-resolve`，并为需要代理解析的重叠域名设置 DNS 例外。
- 国内组或兜底组切为代理，只影响真正进入 Mihomo 的流量。启用了 OpenClash“绕过中国大陆 IPv6”时，部分大陆 IPv6 连接可能在进入内核前就被放行；要让组切换对它们生效，需要同时调整 IPv6 绕过设置。仓库不自动更改此开关。
- Quantumult X 的 DNS 配置由该客户端另行管理；同步 INI 分组不代表它自动应用 OpenClash 的 DNS 策略。
- 转换后确认存在 `GEOSITE,cn,➡️ 国内`（Mihomo 模板），并以 `GEOIP,CN,➡️ 国内,no-resolve` 和 `MATCH,🐟 漏网之鱼` 结尾；普通 Clash 模板应展开国内域名规则，不能出现 GEOSITE。Quantumult X 使用其对应的 GEOIP / FINAL 语法，由 subconverter 转换。
- 更新路由器时先转换订阅，再应用配套 DNS 设置，确认策略组名完全一致。本文未声称已在实际路由器上做过性能或泄露测试。

## 审计报告

`reports/` 保存 2026-11-28 的检查快照，记录当时的源内容和实施范围；2026-11-29 的多模板同步以本 README 和当前 INI 为准。

- `clash-wrt-rule-audit-2026-11-28.json`：36 个规则源的数量、类型、`no-resolve` 检查、来源校验及域名归属模拟。
- `microsoft-rule-coverage-2026-11-28.json`：19 个相关分类的条目、覆盖关系、来源校验和代表域名匹配结果。

两个 JSON 是程序可读的审计明细，同名 `.md` 是便于阅读的报告。它们不参与订阅转换，也不被 OpenClash 加载；仅用于保留检查依据。删除审计文件不会影响 INI 的运行，但会失去对应明细，并需清理文档中的报告链接。

## 本地检查

```sh
python -m unittest discover -s tests -v
```

检查规则顺序、组引用、客户端兼容性，以及 UCI 备份中的 DNS 上游分工。该检查不访问订阅、不连接真实节点，不能替代实际转换和 Mihomo 运行验证。
