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
- [casdoor-CVE-2022-24124](casdoor-CVE-2022-24124/README.md)：Casdoor v1.13.0 `/api/get-organizations` `field` SQL 注入，YASA v0.3.3 命中 4 条等价 `GoSqlInjection` 链路。
- [gradio-CVE-2024-1728](gradio-CVE-2024-1728/README.md)：Gradio 4.19.1 `/queue/join` 文件路径任意文件读取，YASA v0.3.3 命中 1 条 `open` / `PythonPathTraversal` 链路。
- [directus-CVE-2023-26492](directus-CVE-2023-26492/README.md)：Directus v9.22.4 文件导入 SSRF（DNS rebinding 绕过），YASA v0.3.3 命中 1 条 `importURL -> axios.get` 链路。
- [gogs-CVE-2024-55947](gogs-CVE-2024-55947/README.md)：Gogs v0.13.0 文件更新 API 路径穿越 / 任意文件写，YASA v0.3.3 命中 1 条 `filePath -> os.WriteFile` 链路。
- [gradio-CVE-2024-47167](gradio-CVE-2024-47167/README.md)：Gradio 4.44.1 `/queue/join` 路径参数 SSRF，YASA v0.3.3 命中 2 条 `async_client.stream` / PythonSSRF 链路（另有 2 条伴随路径告警）。
