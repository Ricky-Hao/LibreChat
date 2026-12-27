# Subagent 初始化诊断

状态：`local`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

保留授权、模型、配置校验及安全失败分类。correlation/stage 诊断属于本地维护选择，可单独简化。

依赖：[sdk](../sdk/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [6febf7952e173fac7a89bd51517330c12638333f](https://github.com/Ricky-Hao/LibreChat/commit/6febf7952e173fac7a89bd51517330c12638333f)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

可减少诊断细节，但不能省掉授权校验或把原始错误、请求内容暴露给用户。

v0.8.9 按新模型查找接口传入 endpoint，保留选中子 agent 的鉴权、模型校验和安全诊断。

v0.9.0-rc1 同步。鉴权与模型复核随上游迁到 `agents/chat/subagents.ts`。保留初始化阶段分类，和上游 `agents/failures/subagent.ts` 共用安全错误描述，避免重复写入原始关联标识。

通过 `prepareSubagents` 列出子代理并实际调用 `resolve`，验证选中时复查权限、配置和模型，拒绝时不初始化，取消原因保持原对象，诊断不泄露输入。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only subagent-diagnostics --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：本组 2 项 focused 与 API 类型检查通过，保留初始化及安全错误分类断言。项目门禁汇总见[根 README](../../README.md#验证)。
