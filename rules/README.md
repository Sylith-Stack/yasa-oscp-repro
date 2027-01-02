# RuleConfig 与规则整理

这里放复现过程中沉淀下来的 YASA RuleConfig 或规则说明。

- Directus CVE-2022-23080：见 `nday/directus-CVE-2022-23080/evidence/rule_config_directus.json`。在 `rule_config_js.json` 基础上只改了 `TaintSource`（`importURL`，限定到 `importOne`）并新增了 `importOne` 自定义入口，sink 沿用已有的 `axios.get`。
- Casdoor CVE-2022-24124：见 `nday/casdoor-CVE-2022-24124/evidence/rule_config_casdoor.json`。在 `rule_config_go.json` 基础上新增 `GetOrganizations` 自定义入口和 scoped `TaintSource` `field`，sink 复用默认 `*Session.And`。
- Gradio CVE-2024-1728：见 `nday/gradio-CVE-2024-1728/evidence/rule_config_gradio.json`。在 `rule_config_python.json` 基础上新增 `save_file_to_cache` 自定义入口和 scoped `TaintSource` `file_path`，sink 复用默认 `open`。
- Directus CVE-2023-26492：复用 `nday/directus-CVE-2022-23080/evidence/rule_config_directus.json`（`importOne` 入口 + `importURL` source，复用 `axios.get` sink）；CVE 证据在 `nday/directus-CVE-2023-26492/evidence/`。
- Gogs CVE-2024-55947：见 `nday/gogs-CVE-2024-55947/evidence/rule_config_gogs.json`。在 `rule_config_go.json` 基础上新增 `UpdateRepoFile` 入口、scoped `TaintSource` `filePath` 和 `os.WriteFile` sink。
- Gradio CVE-2024-47167：见 `nday/gradio-CVE-2024-47167/evidence/rule_config_gradio_47167.json`。在 `rule_config_python.json` 基础上新增 `async_save_url_to_cache` 入口、scoped `TaintSource` `url` 和 `async_client.stream` SSRF sink。
