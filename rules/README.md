# RuleConfig 与规则整理

这里放复现过程中沉淀下来的 YASA RuleConfig 或规则说明。

- Directus CVE-2022-23080：见 `nday/directus-CVE-2022-23080/evidence/rule_config_directus.json`。在 `rule_config_js.json` 基础上只改了 `TaintSource`（`importURL`，限定到 `importOne`）并新增了 `importOne` 自定义入口，sink 沿用已有的 `axios.get`。
