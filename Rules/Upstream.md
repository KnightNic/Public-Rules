# Surge 规则来源和许可

[来源清单](Upstream.json) 记录上游 URL、原始快照的 SHA-256、整合目标及筛选说明。SHA-256 对应上游原始文件。2026 年 12 月 14 日重建的规则另附所选原始条目与上游版本信息。各规则文件中的归属注释也随附保留。

| 上游及署名 | 许可文本 |
| --- | --- |
| [SukkaW/Surge，Sukka 与贡献者](https://github.com/SukkaW/Surge#license) | [AGPL-3.0](../Licenses/AGPL-3.0.txt)，特定文件的例外见上游说明 |
| [V2Fly/domain-list-community，V2Ray](https://github.com/v2fly/domain-list-community/blob/master/LICENSE) | [MIT](../Licenses/MIT.txt)，原始版权声明随许可证保留 |
| [blackmatrix7/ios_rule_script，blackmatrix7 与贡献者](https://github.com/blackmatrix7/ios_rule_script/blob/master/LICENSE) | [GPL-2.0](../Licenses/GPL-2.0.txt) |
| [VirgilClyne/GetSomeFries，VirgilClyne 与贡献者](https://github.com/VirgilClyne/GetSomeFries/blob/main/LICENSE) | [GPL-3.0](../Licenses/GPL-3.0.txt) |

## 2026 年 12 月 14 日更新

- `Network/Compatibility.list` 保留四条精确主机匹配。三个下载及更新主机来自 Sukka 的 [下载域名表](https://ruleset.skk.moe/List/domainset/download.conf)，`clientservices.googleapis.com` 来自 V2Fly 的 [Google 规则](https://raw.githubusercontent.com/v2fly/domain-list-community/20261212083538/data/google)。引用时使用 `DIRECT`。
- `Media/TikTok/Streaming.list` 和 `Media/TikTok.list` 使用同样的十二条规则。九条来自 Sukka [流媒体规则](https://ruleset.skk.moe/List/non_ip/stream.conf)，两条来自 Sukka [CDN 域名表](https://ruleset.skk.moe/List/domainset/cdn.conf)，一条来自 V2Fly [TikTok 规则](https://raw.githubusercontent.com/v2fly/domain-list-community/20261212083538/data/tiktok)。Sukka CDN 表中的点前缀转成 `DOMAIN-SUFFIX`，V2Fly 的精确主机条目转成 `DOMAIN`。引用时使用现有 TikTok 策略，国内字节系域名按国内规则处理。
- 原 SubStore 规则中的 Vercel 后缀已由 [Sukka Global](https://ruleset.skk.moe/List/non_ip/global.conf) 对应的 `Network/Global.list` 覆盖。采用独立策略的配置应先核对 `Global.list` 的出口再移除旧引用。

加工后的规则文件以可编辑文本提供。来源清单标注上游输入与筛选结果。再次分发时，请遵循相应上游许可的声明和对应源材料要求。
