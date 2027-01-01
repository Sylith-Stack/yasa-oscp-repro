# N-day 复现报告

每个 CVE 单独建一个目录：

```text
<项目名>-<CVE编号>/
├── README.md       # 复现报告
├── assets/         # 复现截图
└── evidence/       # 原始日志、SARIF、scan_summary、RuleConfig
```

目前收录：

- [directus-CVE-2022-23080](directus-CVE-2022-23080/README.md)：Directus v9.6.0 媒体导入 SSRF，YASA v0.3.3 命中 1 条 `importURL -> axios.get` 链路。
