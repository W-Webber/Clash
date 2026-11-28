# Clash_wrt.ini 规则后移审计

审计日期：2026-11-28（Asia/Shanghai）。抓取时间：2026年11月28日 21:35:47。

**结论：就“前置目标 IP 规则是否额外触发 DNS”而言，当前源满足国内规则后移的条件；但全部后移会扩大服务规则和通用国外规则的优先级，需按期望选择位置。**

检查对象是 Clash_wrt.ini 实际启用的 36 个远程规则源和 3 条内联规则。注释停用的源不在范围内。所有远程源均下载成功；没有修改 INI、README、OpenClash 备份或现有测试。

## DNS 检查

- 远程源共 48,263 条有效规则记录，按源计数，未跨源去重。
- 16 个源含目标 IP 规则，共 1,642 条：IP-CIDR 1,621 条、IP-CIDR6 15 条、IP-ASN 6 条。全部带有 no-resolve，缺失数量为 0。
- 另外 20 个源不含目标 IP 规则；部分除域名规则外还含 PROCESS-NAME。
- 内联 GEOIP,CN,no-resolve 也符合要求。因此包括内联规则在内，目标 IP 规则共 1,643 条，全部标记 no-resolve。
- 这排除了这些规则为了目标 IP 匹配而主动发起解析。已有真实 IP 时仍可匹配；正常域名匹配不受影响。
- 结论以转换后仍保留这些标记为前提；没有取得实际生成的 YAML。

| 序号 | INI 行 | 规则源 | 有效规则 | 目标 IP 规则 | 缺少 no-resolve |
| --- | --- | --- | ---: | ---: | ---: |
| 1 | 4 | blackmatrix7/AdvertisingLite.list | 38066 | 187 | 0 |
| 2 | 10 | W-Webber/Block.list | 1 | 0 | 0 |
| 3 | 16 | blackmatrix7/Google.list | 701 | 5 | 0 |
| 4 | 17 | blackmatrix7/GoogleDrive.list | 6 | 0 | 0 |
| 5 | 18 | blackmatrix7/GoogleEarth.list | 16 | 0 | 0 |
| 6 | 19 | blackmatrix7/GoogleFCM.list | 41 | 26 | 0 |
| 7 | 20 | blackmatrix7/GoogleSearch.list | 1 | 0 | 0 |
| 8 | 21 | blackmatrix7/GoogleVoice.list | 1 | 0 | 0 |
| 9 | 22 | blackmatrix7/Gemini.list | 13 | 0 | 0 |
| 10 | 23 | W-Webber/GeminiExt.list | 1 | 0 | 0 |
| 11 | 26 | blackmatrix7/OpenAI.list | 35 | 3 | 0 |
| 12 | 27 | blackmatrix7/Claude.list | 3 | 0 | 0 |
| 13 | 28 | blackmatrix7/Twitter.list | 33 | 6 | 0 |
| 14 | 29 | W-Webber/GrokExt.list | 1 | 0 | 0 |
| 15 | 30 | W-Webber/GH.list | 1 | 0 | 0 |
| 16 | 31 | W-Webber/APIHub.list | 1 | 0 | 0 |
| 17 | 32 | blackmatrix7/GitHub.list | 31 | 0 | 0 |
| 18 | 33 | blackmatrix7/TikTok.list | 35 | 0 | 0 |
| 19 | 34 | blackmatrix7/Telegram.list | 46 | 15 | 0 |
| 20 | 35 | blackmatrix7/Line.list | 24 | 16 | 0 |
| 21 | 36 | blackmatrix7/Nintendo.list | 126 | 1 | 0 |
| 22 | 37 | blackmatrix7/SteamCN.list | 17 | 0 | 0 |
| 23 | 38 | blackmatrix7/Steam.list | 69 | 12 | 0 |
| 24 | 39 | blackmatrix7/Epic.list | 15 | 0 | 0 |
| 25 | 40 | blackmatrix7/AppleMusic.list | 10 | 0 | 0 |
| 26 | 41 | liandu2024/YouTube.list | 1 | 1 | 0 |
| 27 | 42 | blackmatrix7/YouTube.list | 183 | 3 | 0 |
| 28 | 43 | blackmatrix7/HBO.list | 48 | 0 | 0 |
| 29 | 44 | blackmatrix7/Disney.list | 174 | 0 | 0 |
| 30 | 45 | blackmatrix7/Netflix.list | 1157 | 1119 | 0 |
| 31 | 46 | blackmatrix7/Spotify.list | 30 | 2 | 0 |
| 32 | 47 | liandu2024/Check.list | 62 | 2 | 0 |
| 33 | 48 | liandu2024/Proxy.list | 307 | 144 | 0 |
| 34 | 49 | blackmatrix7/Proxy.list | 6985 | 100 | 0 |
| 35 | 50 | W-Webber/Proxy.list | 15 | 0 | 0 |
| 36 | 51 | blackmatrix7/Docker.list | 7 | 0 | 0 |

## 域名优先级变化

从 openclash 备份配置的 GeoSite 下载地址取得数据并解码 CN 集合。该快照包含 110,258 条 CN 条目：RootDomain 109,688、Full 562、Regex 8。GeoSite SHA-256：`807f88fbdb144a41b3fc9fcb8a9d3fdbc45dee1e6c112a232cff91dda70f4055`。这不是从运行中的路由器导出的数据库。

模拟假设：正常 Fake-IP、没有真实目标 IP、不匹配本机进程规则、按源内及源间顺序执行域名规则，广告和屏蔽仍在最前，国内规则移到 GEOIP 和 FINAL 前。有限候选包含 CN 的明确域名/后缀及规则集中被 CN 覆盖的明确域名/后缀；不穷举子域名，不声称完整枚举正则与关键词交集。

共检查 117,025 个候选，找到 333 个优先级变化的具体样本；其中 145 个进入通用“国外”组、188 个进入专用服务组。这是样本统计，不是所有受影响网站的数量。全部变化及原始命中规则列在同名 JSON 的 domainSimulation.changes 中。

| 示例域名 | 当前组 | 全部后移后的组 | 首次命中规则 |
| --- | --- | --- | --- |
| `fonts.googleapis.com` | ➡️ 国内 | 🌏 Google & Gemini | `DOMAIN-SUFFIX,googleapis.com`（源 3，第 466 行） |
| `fonts.gstatic.com` | ➡️ 国内 | 🌏 Google & Gemini | `DOMAIN-SUFFIX,gstatic.com`（源 3，第 516 行） |
| `dl.google.com` | ➡️ 国内 | 🌏 Google & Gemini | `DOMAIN-SUFFIX,google.com`（源 3，第 315 行） |
| `download.microsoft.com` | ➡️ 国内 | 🌍 国外 | `DOMAIN-SUFFIX,microsoft.com`（源 34，第 3664 行） |
| `officecdn.microsoft.com` | ➡️ 国内 | 🌍 国外 | `DOMAIN-SUFFIX,microsoft.com`（源 34，第 3664 行） |
| `st.dl.pinyuncloud.com` | ➡️ 国内 | 🎮 SteamCN | `DOMAIN,st.dl.pinyuncloud.com`（源 22，第 14 行） |
| `music.apple.com` | ➡️ 国内 | 🎵 Apple Music | `DOMAIN-SUFFIX,music.apple.com`（源 25，第 17 行） |
| `speedtest.cn` | ➡️ 国内 | 🔧 测试工具 | `DOMAIN-SUFFIX,speedtest.cn`（源 32，第 23 行） |
| `hellogithub.com` | ➡️ 国内 | 📘 GitHub | `DOMAIN-KEYWORD,github`（源 17，第 38 行） |

- Google 列表含 googleapis.com、gstatic.com 后缀，因此字体域名可按预期回到 Google 组。
- blackmatrix7 Proxy 包含 microsoft.com 后缀，会接走原本命中 CN 的下载/Office CDN 域名；是否实际代理取决于“国外”组当前选择。
- 关键词规则也会扩大接管范围：例如 GitHub 的 DOMAIN-KEYWORD,github 会匹配 hellogithub.com。样本仅说明规则冲突，不据此判断网站运营方或访问可用性。
- baidu.com、bilibili.com 在本次域名模拟中仍进入国内组。translate.googleapis.com 不属于本次 CN 快照，已由 Google 的后缀规则覆盖；无法由字体域名的记录直接判定 Chrome 翻译失败原因。

## 建议位置

如果希望服务组优先，同时保留通用国外列表与 CN 重叠域名的国内优先级，建议：

```text
广告/屏蔽
Google、AI、GitHub、游戏、Apple Music、流媒体、测试工具等专用规则
GEOSITE,cn → 国内
通用国外/Proxy/Docker 规则
GEOIP,CN,no-resolve → 国内
FINAL → 漏网之鱼
```

对应当前文件第 47 行“测试工具”之后、第 48 行第一个“国外”规则之前。移动时应移走原第 13 行的国内域名规则，而不是保留两份。该位置仍会改变专用服务组的重叠域名归属；SteamCN、Apple Music、测试工具等组的实际选择需要符合使用意图。若只希望修复 Google 重叠，保留国内前置并增加 Google 域名例外，范围更小。

DNS 策略独立于此顺序：如果保留 nameserver-policy 中的 geosite:cn，转由服务组代理的重叠域名在需要本地真实解析时仍可能采用国内 DNS。需要代理解析的域名应配置相应例外。对被 fake-ip-filter 排除的域名、redir-host 或已经取得真实 IP 的连接，上述无解析匹配模拟不适用。

## 验证与边界

- 36/36 规则源下载成功；6 个自建远程列表与本地列表在统一换行并忽略首尾空白后相同。
- 1,642 条远程目标 IP 规则均为三段规则格式，最后一段严格为 no-resolve。没有嵌套 RULE-SET 或逻辑规则需要递归审计。
- 对 333 个变化样本和 3 个控制域名，用独立的逐条扫描方式核对首次匹配结果，336/336 一致。
- 尚未验证订阅转换器缓存、转换输出、路由器实际 GeoSite 版本、策略组选项、运行时 DNS 策略、真实连接和时延。不能据此保证所有 DNS 查询都不经过 Cloudflare，也不能承诺速度提升。
- 源会更新，后续新增 IP 规则可能改变结论。现有 tests/test_profiles.py 明确断言国内规则位于第三个位置；若实施后移，应同步调整该测试和 README。

技术依据：Mihomo 官方规则文档 `https://wiki.metacubex.one/config/rules/`，DNS 文档 `https://wiki.metacubex.one/config/dns/`；GeoSite 格式依据 V2Fly routercommon/common.proto。

## 来源与快照校验

配置 SHA-256：`88331c0b7e4f8dbcaa90af32e84007c5a61a3fb53153f20b619afe09b8ceee4e`。

GeoSite 地址：`https://testingcf.jsdelivr.net/gh/Loyalsoldier/v2ray-rules-dat@release/geosite.dat`。

- 源 1：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/AdvertisingLite/AdvertisingLite.list`
  SHA-256：`7bf42a2a6f030da08eebff3a8cfa5a3d65dabbd1c1caff8ec807f26d858c5a27`
- 源 2：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/Block.list`
  SHA-256：`5c1c4032cfa7b0cf04944143bb20e64825d858e7c02f8b8f6939a4c5a27d6095`
- 源 3：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Google/Google.list`
  SHA-256：`d563f32cb2c294860f4a70ccb63c9a49c3bf0fa27ff9e094f1368f2faf91595e`
- 源 4：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GoogleDrive/GoogleDrive.list`
  SHA-256：`7a65da91de1a31482825b65cdb25482220f2f9d4914bde5ab6ac35fdd97a7a3b`
- 源 5：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GoogleEarth/GoogleEarth.list`
  SHA-256：`1204beef8e1a628fca2a648301fe79fdb40cd2b3fbead3e6068bedfa908a9180`
- 源 6：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GoogleFCM/GoogleFCM.list`
  SHA-256：`9794f848f2935db94be703f797921f8c512a1ddd213c20c47c1f884dccbd82ca`
- 源 7：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GoogleSearch/GoogleSearch.list`
  SHA-256：`c35c6a5350ca6b2c1fb15147cc92c23739592dea9715125f767ed9b507878ade`
- 源 8：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GoogleVoice/GoogleVoice.list`
  SHA-256：`a3eee2e522719d448bd95bb3b55956d45166310f9780f57ff04b6e967a6f7b1c`
- 源 9：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Gemini/Gemini.list`
  SHA-256：`db8f69154426dca76792ab80b3ad6b0e2d078ebe0e52e76faec1724245a4ec49`
- 源 10：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/GeminiExt.list`
  SHA-256：`e880bb8994ff3122e1efdf7483ce21b6d2141168c89ead3f9d3c52bb78a72ecc`
- 源 11：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/OpenAI/OpenAI.list`
  SHA-256：`6f4047cdbf6953cf5d9b38c4ccd6da7bc6f1acb91b7a87134f25d5b8f5d2408b`
- 源 12：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Claude/Claude.list`
  SHA-256：`870e7e25d798e7f00338507f773b0eea4dfd15e25e9df0a27d5ae421ae1ab378`
- 源 13：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Twitter/Twitter.list`
  SHA-256：`64c836f2431ca0d4728cc545bb74280ee50c886e346040012e6cdd2f3eee3f97`
- 源 14：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/GrokExt.list`
  SHA-256：`098756713ac3f6bd13331849cc5585c4c8c26fbd7363d9cf594d3c4952a33a6e`
- 源 15：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/GH.list`
  SHA-256：`3d4715b94a6dc00d911ebc197a374327f605d16b1835e769e036e4e71b128d91`
- 源 16：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/APIHub.list`
  SHA-256：`bd8f0825f622eacfaf4c1e281a2d85bc82ece39a5e8c858b6a59ffa468ae36fe`
- 源 17：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/GitHub/GitHub.list`
  SHA-256：`ced8ab0ecda5775d04ec8ee6a57b282181108565331a6a1d85e9a26fee25d79b`
- 源 18：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/TikTok/TikTok.list`
  SHA-256：`ddf8e51eadb481849cd8146e7f1b55143c5bac1d3399f706445d5996c613085f`
- 源 19：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Telegram/Telegram.list`
  SHA-256：`0e99a027795b51c495e3bd97c854b147898c5e598ece47bd79515a419aab25e1`
- 源 20：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Line/Line.list`
  SHA-256：`d13bdaa601bdf37d20dfaf04c2561a06eb9067a81fcd407183730272a0264c92`
- 源 21：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Nintendo/Nintendo.list`
  SHA-256：`ca3cf3ea5051ed220c255fbccbdd93e477f1c558e26ada6bf3dbcc2ba0487da2`
- 源 22：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/SteamCN/SteamCN.list`
  SHA-256：`82c144434e9199c524d95caa8e3659c9f6f1de9fd23b223a58b5d3c821923936`
- 源 23：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Steam/Steam.list`
  SHA-256：`290ebccc4be56defc7d36f85d8c9777101548a4f2147ca29fe50b794c6a8dec7`
- 源 24：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Epic/Epic.list`
  SHA-256：`8f5fcadadd967023aa81273803de80beb2ceadd9af4e9352b565b3b00ccf464d`
- 源 25：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/AppleMusic/AppleMusic.list`
  SHA-256：`75415ad38f805f78d18030886a0ff485562fab9a0a6cc24d84a4e707e7bad837`
- 源 26：`https://raw.githubusercontent.com/liandu2024/clash/refs/heads/main/list/YouTube.list`
  SHA-256：`1649ffb28448c48559095bf492ec88db41d3f70d03b9012023469fe1b6a755f2`
- 源 27：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/YouTube/YouTube.list`
  SHA-256：`a8e4819c3ee2ba71c06873769310ec012a3aa2e8fc54843168ae6edef6e75280`
- 源 28：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/HBO/HBO.list`
  SHA-256：`74bf275159bfe78198aab5be922348893d8623f4d3531c039eefb898b0b9163a`
- 源 29：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Disney/Disney.list`
  SHA-256：`8ac935cbe8c975ce285879c098859b93badf309c0d321a55291f486c54820f9e`
- 源 30：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Netflix/Netflix.list`
  SHA-256：`9ceac35682ac97d17223d90e08c4e56b52c072b1698d746a2d22444110318b57`
- 源 31：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Clash/Spotify/Spotify.list`
  SHA-256：`0832138646a9425340a62743e0a1f847f681b571b1d28d07372a97dd6fd46efd`
- 源 32：`https://raw.githubusercontent.com/liandu2024/clash/refs/heads/main/list/Check.list`
  SHA-256：`19c9272be350f34fa3267f9fa048d012147e4689724c7dcda04a127588053b90`
- 源 33：`https://raw.githubusercontent.com/liandu2024/clash/refs/heads/main/list/Proxy.list`
  SHA-256：`8ba2b0bf760e795b4721a85cab160875691ed15de6b2b69ad4543bad5546d708`
- 源 34：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Proxy/Proxy.list`
  SHA-256：`9d64e0fe06a55eea536c999c9a05ef35734772c140bf33d38bbec5a69f361f38`
- 源 35：`https://raw.githubusercontent.com/W-Webber/Clash/refs/heads/master/list/Proxy.list`
  SHA-256：`8dd18397063d72aa35c2c6e3f488f33751d41250fd13b98e59e6c03eba179d29`
- 源 36：`https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rule/Clash/Docker/Docker.list`
  SHA-256：`2a608ae68e9984677e76da00cf5d76a361e112e75fe5a5d27c65a5117aeadb31`
