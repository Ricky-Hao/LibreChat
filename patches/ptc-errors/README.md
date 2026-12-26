# PTC 协议失败状态

状态：`keep`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

已知 ToolMessage/MCP 协议错误在 SDK 输出和 host trace 中保持失败；不把任意业务 status/error 字段当协议错误。

依赖：[ptc-invocation](../ptc-invocation/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [108c5670ff12aba15aa4c3bfa9a4591fea4e2ad8](https://github.com/Ricky-Hao/LibreChat/commit/108c5670ff12aba15aa4c3bfa9a4591fea4e2ad8)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

上游 SDK 4.2.2 对正常返回的结果仍标成功；仅有同名 status 字段不足以替代本组。

v0.8.9 在工具执行 observer 之前归一化协议错误及调用标识，应用继续收到可关联的失败事件。

v0.9.0-rc1 同步。内层调用在宿主 trace 和 SDK 结果共用协议错误识别，保持上游可调用工具范围与敏感参数预览策略。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。
仅在所选基线包含等价替代并补齐证据后改为 `upstream`/`replaced`；部分替代只移除被覆盖的责任。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only ptc-errors --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：PTC/MCP status focused 合同与 API 类型检查通过。项目门禁汇总见[根 README](../../README.md#验证)。
