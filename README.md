# YASA OSCP 漏洞复现与实践

这里记录我在 YASA OSCP 赛道里做的一些漏洞复现、公开研究材料和规则整理。

- `nday/`：N-day 漏洞复现报告，每个 CVE 一个目录，包含报告、截图和运行证据。
- `0day/`：公开披露后的 0day 材料。未公开的漏洞详情、PoC 和 CNVD 申请草稿不会放在这里。
- `rules/`：复现过程中整理的可复用 RuleConfig 和规则说明。
- `content/`：公众号、博客等文章发布链接索引。

所有内容仅用于合规的静态分析和漏洞复现，不含真实凭据、私有内网信息或对公网目标的攻击操作。

## 已收录

| 类型 | 报告 | 目标 | 状态 |
| --- | --- | --- | --- |
| N-day | [directus-CVE-2022-23080](nday/directus-CVE-2022-23080/README.md) | directus/directus v9.6.0（CVE-2022-23080） | 静态复现完成，1 finding |
| N-day | [casdoor-CVE-2022-24124](nday/casdoor-CVE-2022-24124/README.md) | casdoor/casdoor v1.13.0（CVE-2022-24124） | 静态复现完成，4 findings（同一链路） |
| N-day | [gradio-CVE-2024-1728](nday/gradio-CVE-2024-1728/README.md) | gradio-app/gradio 4.19.1（CVE-2024-1728） | 静态复现完成，1 finding |
| N-day | [directus-CVE-2023-26492](nday/directus-CVE-2023-26492/README.md) | directus/directus v9.22.4（CVE-2023-26492） | 静态复现完成，1 finding |
| N-day | [gogs-CVE-2024-55947](nday/gogs-CVE-2024-55947/README.md) | gogs/gogs v0.13.0（CVE-2024-55947） | 静态复现完成，1 finding |
| N-day | [gradio-CVE-2024-47167](nday/gradio-CVE-2024-47167/README.md) | gradio-app/gradio 4.44.1（CVE-2024-47167） | 静态复现完成，4 findings（2 SSRF + 2 伴随告警） |

## 提交说明

N-day 报告提交到 YASA Issue #57 时，在评论里附上对应报告的 GitHub 链接即可。每份报告包含漏洞编号、目标项目及版本、YASA 分析命令与输出、复现步骤截图，原始日志和 SARIF 放在各自的 `evidence/` 目录下。
