# 按 callee schema 处理 PTC intent

状态：`keep`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

仅在实际 callee schema 允许时去掉 UI intent，保留业务 intent、schema 校验与 rich results。该调用正确性与可选标签长度分开维护。

依赖：[sdk](../sdk/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [6febf7952e173fac7a89bd51517330c12638333f](https://github.com/Ricky-Hao/LibreChat/commit/6febf7952e173fac7a89bd51517330c12638333f)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

固定基线已含 stripIntentLabelsFromToolDefinitions；不再复制 helper，也不因此依赖 intent-labels。SDK 调用语义及 host handler 仍需保留。

v0.8.9 的 programmatic 输入遥测由当前执行入口转发。仍使用 SDK 调用标识，保留由工具 schema 决定的参数过滤。

v0.9.0-rc1 同步。结合 SDK 的参数投影和进程内调用标识，在新版 handler 中复用工具资格过滤，业务 intent 继续传给目标工具。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。
仅在所选基线包含等价替代并补齐证据后改为 `upstream`/`replaced`；部分替代只移除被覆盖的责任。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only ptc-invocation --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：handlers focused 合同与 API 类型检查通过，保留 callee schema、业务 intent 和 rich result 断言。项目门禁汇总见[根 README](../../README.md#验证)。
