# 微软相关规则覆盖审计

审计日期：2026-11-28（Asia/Shanghai）。检查 blackmatrix7/ios_rule_script 的 Clash 分类目录、未截断的仓库树，以及 19 个相关业务／开发工具／游戏规则集。仓库树 SHA：`0b6897dc17e0c513d25449c935a9694818e32f0c`。

**结论：不只有 Microsoft.list。Microsoft 总表覆盖了当前 Bing、MicrosoftEdge、OneDrive、Teams 子表，但不能当作全部微软关联业务的完整总集。**

## 比较方式

按域名匹配语义比较，而非只看文本行是否相同。例如 Microsoft 的 DOMAIN-SUFFIX,microsoft.com 能覆盖 Teams 的 DOMAIN-SUFFIX,teams.microsoft.com。已有后缀或关键词能覆盖的域名条目视为覆盖；非域名规则按相同文本比较。

“覆盖”指本次规则快照的匹配范围，不代表列出了该业务所有实际端点、不代表独立组已经配置，也不代表所有列入的域名都归微软所有。共同 CDN、遥测和云租户域名可能影响其他业务；规则后续更新需重新审计。

## 分类及覆盖关系

| 规则集 | 条目数 | 被 Microsoft 覆盖 | 说明 |
| --- | ---: | ---: | --- |
| Microsoft.list | 670 | 670 | 本次接入；670 条规则，全部为域名／关键词／进程规则，无目标 IP 规则。 |
| Bing.list | 9 | 9 | 当前 9 条均由 Microsoft 覆盖；同出口无需重复添加。 |
| MicrosoftEdge.list | 4 | 4 | 4 个精确域名被 Microsoft 的父域后缀覆盖。 |
| OneDrive.list | 18 | 18 | 18 条均被覆盖，包括关键词和进程规则。 |
| Teams.list | 4 | 4 | 4 条被 Microsoft 的父域后缀覆盖。 |
| Xbox.list | 42 | 40 | 42 条中覆盖 40 条；缺少 xboxab.net、xboxservice.com 两个后缀。本次未额外接入。 |
| Copilot.list | 51 | 19 | 51 条中覆盖 19 条；另外 32 条含 OpenAI、共享第三方服务和 IP/ASN 规则，不宜全部并入默认直连组。 |
| GitHub.list | 31 | 0 | Microsoft 未覆盖；现有 GitHub 独立组继续管理。 |
| LinkedIn.list | 12 | 0 | 12 条均未被 Microsoft 覆盖；本次未新增该业务组。 |
| Blizzard.list | 62 | 0 | 62 条均未被 Microsoft 覆盖；适合按游戏用途另行管理。 |
| Npmjs.list | 3 | 0 | 3 条均被现有 GitHub 表覆盖；无需为覆盖 npm 重复添加。 |
| Electron.list | 1 | 0 | 1 条 electronjs.org；Microsoft 和 GitHub 均未覆盖。属于关联开发工具补查，不据此声明微软所有权。 |
| Battle.list | 8 | 0 | 8 条均被 Blizzard 覆盖。 |
| DiabloIII.list | 7 | 0 | 7 条均被 Blizzard 覆盖。 |
| Hearthstone.list | 4 | 0 | 4 条均被 Blizzard 覆盖。 |
| HeroesoftheStorm.list | 9 | 0 | 9 条均被 Blizzard 覆盖。 |
| Overwatch.list | 7 | 0 | 7 条均被 Blizzard 覆盖。 |
| StarCraftII.list | 8 | 0 | 8 条均被 Blizzard 覆盖。 |
| WorldofWarcraft.list | 8 | 0 | 8 条均被 Blizzard 覆盖。 |

Microsoft 总表还包括 Office、Azure、Windows Update、Skype、Minecraft/Mojang 等相关域名。当前 Clash 目录没有发现分别名为 Office、Azure、WindowsUpdate、Skype、Minecraft 的独立分类；这不等于完整覆盖这些业务的所有端点。Xbox 表也包含 Bethesda 等游戏域名。

## Copilot 的特殊情况

Copilot.list 包含 copilot.microsoft.com、sydney.bing.com 等微软域名，也包含 chatgpt.com、openai.com、oaistatic.com、oaiusercontent.com，以及 auth0.com、stripe.com、Cloudflare 验证和遥测等共享服务。它有 2 条 IP-CIDR 和 2 条 IP-ASN，全部带 no-resolve。

不能因为文件名是 Copilot 就把整份列表无条件交给默认直连的 Microsoft 组。现有 OpenAI 组已覆盖其中一部分；以后建立 Copilot 独立组时，应逐项评估共享域名和优先级。本次没有把 Copilot 额外接入微软组；copilot.microsoft.com 本身仍由 Microsoft 总表的 microsoft.com 后缀覆盖，默认会采用 Microsoft 的 DIRECT，若需要代理应单独设置例外。

## 本次实施

仅修改 Clash_wrt.ini：

- 在 GitHub 后加入 Microsoft.list → 🪟 Microsoft。
- 添加 select 策略组，首选 DIRECT，并提供与现有服务组一致的地区／手动／自动选择。
- 将 GEOSITE,cn 放在测试工具之后、第一个通用国外规则之前；末尾 GEOIP,CN,no-resolve 和 FINAL 保留。
- 保持现有 GitHub 和 OpenAI 组；Bing、MicrosoftEdge、OneDrive、Teams 同出口时不重复添加。Xbox、LinkedIn、Blizzard 等不自动归入默认直连微软组。
- 同步 README 和现有检查；其他五个订阅模板及 OpenClash 备份未修改。

Microsoft 总表的 670 条规则为 DOMAIN 1、DOMAIN-SUFFIX 663、DOMAIN-KEYWORD 4、PROCESS-NAME 2，没有目标 IP 规则，不新增规则匹配阶段的 DNS 解析触发项。其他 18 个审计列表中出现的目标 IP 规则也均带 no-resolve。

## 验证

11 项 unittest 检查全部通过；git diff --check 通过。以下载的原有规则快照、Microsoft 总表和 GeoSite CN 快照模拟 12 个域名的首次匹配，结果如下：

| 域名 | 命中组 | 命中规则 |
| --- | --- | --- |
| `fonts.googleapis.com` | 🌏 Google & Gemini | `DOMAIN-SUFFIX,googleapis.com` |
| `fonts.gstatic.com` | 🌏 Google & Gemini | `DOMAIN-SUFFIX,gstatic.com` |
| `github.com` | 📘 GitHub | `DOMAIN-SUFFIX,github.com` |
| `npmjs.org` | 📘 GitHub | `DOMAIN-SUFFIX,npmjs.org` |
| `chatgpt.com` | 👽 OpenAI | `DOMAIN-SUFFIX,chatgpt.com` |
| `download.microsoft.com` | 🪟 Microsoft | `DOMAIN-SUFFIX,microsoft.com` |
| `officecdn.microsoft.com` | 🪟 Microsoft | `DOMAIN-SUFFIX,microsoft.com` |
| `onedrive.live.com` | 🪟 Microsoft | `DOMAIN-SUFFIX,live.com` |
| `teams.microsoft.com` | 🪟 Microsoft | `DOMAIN-SUFFIX,microsoft.com` |
| `edge.microsoft.com` | 🪟 Microsoft | `DOMAIN-SUFFIX,microsoft.com` |
| `baidu.com` | ➡️ 国内 | `GEOSITE,cn` |
| `bilibili.com` | ➡️ 国内 | `GEOSITE,cn` |

模拟假定正常 Fake-IP、没有真实目标 IP、不命中本机进程规则，按当前 INI 的规则源顺序执行。没有执行实际订阅转换、路由器部署或运行时 DNS 测试；转换器缓存、规则去重和路由器实际 GeoSite 版本可能影响结果。

DNS 策略仍独立于流量规则。已有 geosite:cn 解析策略可能继续为转入服务组的重叠域名选择国内 DNS；切换为代理并要求代理解析的业务，需要在 OpenClash 面板增加相应 DNS 例外。

## 来源及校验

完整条目、覆盖该条目的 Microsoft/GitHub/Blizzard 规则和下载校验信息见同名 JSON。

- Bing：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Bing/Bing.list`
  SHA-256：`4b9fe5e5f0cef4c4b09a2e109ca4db00f1cc67ec45aae5c50fca3bdb72b61968`；抓取时间：2026-11-28T14:37:19.697Z
- Blizzard：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Blizzard/Blizzard.list`
  SHA-256：`0ccab4f1bb94504abc671f4c901cbccf3a8e4f871c1f8d30b785c87c7a58b446`；抓取时间：2026-11-28T14:37:19.664Z
- Copilot：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Copilot/Copilot.list`
  SHA-256：`12773330de34b84b7fd2f3f2af598480ea62d8574d8e9b8ae9d011a53c044d39`；抓取时间：2026-11-28T14:37:19.666Z
- GitHub：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/GitHub/GitHub.list`
  SHA-256：`ced8ab0ecda5775d04ec8ee6a57b282181108565331a6a1d85e9a26fee25d79b`；抓取时间：2026-11-28T14:37:19.793Z
- LinkedIn：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/LinkedIn/LinkedIn.list`
  SHA-256：`660570f6613cc81ad4c590b18550a5235b1e7636ecc3ef3f90b8edf600f30134`；抓取时间：2026-11-28T14:37:19.849Z
- Microsoft：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Microsoft/Microsoft.list`
  SHA-256：`241e998fe692f1ad0cec29b66b95769bee656f4beb3b5ccd47f15b8e8935d5dc`；抓取时间：2026-11-28T14:37:19.780Z
- MicrosoftEdge：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/MicrosoftEdge/MicrosoftEdge.list`
  SHA-256：`a5225ab53e53abf024ae88047e38e3e0ae267577f2e64e0392769d800264ac26`；抓取时间：2026-11-28T14:37:19.758Z
- OneDrive：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/OneDrive/OneDrive.list`
  SHA-256：`cf4f6b24e434b6c6033b70fc88cf7e33f5aaa0f353f6963ced770f5fa1ae6c9b`；抓取时间：2026-11-28T14:37:19.658Z
- Teams：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Teams/Teams.list`
  SHA-256：`798202ddb4c44c7d3661fa7c304646e58d9296e2678e39a5ea575a2c79f50a3f`；抓取时间：2026-11-28T14:37:19.882Z
- Xbox：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Xbox/Xbox.list`
  SHA-256：`8112c4b70412939a028de87b4c871e40b62aa30eda197034a55b5980297af134`；抓取时间：2026-11-28T14:37:19.818Z
- Npmjs：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Npmjs/Npmjs.list`
  SHA-256：`f34fcf2718fd12aacc5b7922a0d1bef2cefc6904e70fb3b939dbe8c288f5f5cd`；抓取时间：2026-11-28T14:38:57.045Z
- Electron：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Electron/Electron.list`
  SHA-256：`e03bb72a6aa546a453bd8557bd6ac0f2a126e7bf2e5dda5339911f5626f88a01`；抓取时间：2026-11-28T14:38:57.145Z
- Battle：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Battle/Battle.list`
  SHA-256：`719a6f7de4ac6cc7420e95895d611d889eed35de02a757d4085a6f55c39e79e4`；抓取时间：2026-11-28T14:38:57.068Z
- DiabloIII：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/DiabloIII/DiabloIII.list`
  SHA-256：`5a42c7ee9ddfcdf93054fc564cae47c81d6088b85458b8dc0fa2951cc0b2db66`；抓取时间：2026-11-28T14:38:57.088Z
- Hearthstone：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Hearthstone/Hearthstone.list`
  SHA-256：`7834815c4637f563b33442326ba41f6b998c88dfd3bda7b9709beb404a61ccfa`；抓取时间：2026-11-28T14:38:57.117Z
- HeroesoftheStorm：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/HeroesoftheStorm/HeroesoftheStorm.list`
  SHA-256：`9c40434694f83c1f276e70e88c599d8cdaf87ef51ece5c337105be0ffbeb7eee`；抓取时间：2026-11-28T14:38:57.082Z
- Overwatch：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Overwatch/Overwatch.list`
  SHA-256：`d619987cbdcb8305232beb3add648c148b0e3195c2a612c9a5de20fa798e7a49`；抓取时间：2026-11-28T14:38:57.096Z
- StarCraftII：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/StarCraftII/StarCraftII.list`
  SHA-256：`186381321faacaecdcde1a1f99e6a218633ba071b32e4e4c2e51e0f207a0aef8`；抓取时间：2026-11-28T14:38:57.103Z
- WorldofWarcraft：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/WorldofWarcraft/WorldofWarcraft.list`
  SHA-256：`3764d67f1272dcd9645c0bd79eeb5a66d89b871d9c6c34c0ea33c67679ecbede`；抓取时间：2026-11-28T14:38:57.102Z
