# 运行中 subagent 快照

状态：`keep`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

保留稀疏 parent-message 恢复快照、归属、memory/Redis 路径、tool timing 及客户端重建。

依赖：[retained-prefix](../retained-prefix/README.md), [skill-provenance](../skill-provenance/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [78115aeb5fe93685469c5f4f1d3140cb66300fd2](https://github.com/Ricky-Hao/LibreChat/commit/78115aeb5fe93685469c5f4f1d3140cb66300fd2)
- [ba9632da922312e4d64903a755083a0c756cdba6](https://github.com/Ricky-Hao/LibreChat/commit/ba9632da922312e4d64903a755083a0c756cdba6)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

retainedSubagentContent.ts 负责运行快照；上游 subagentContent.ts 是持久 task journal，职责不同，不能按名字相近替换。

v0.8.9 兼容终态与 detached child 事件，继续按调用 occurrence 绑定父消息和重连快照。

v0.9.0-rc1 同步。复用上游 `feedSubagentAggregator` 的计时与 Skill 标记，兼容旧的消息创建事件，并保留稀疏父消息内容和重复边界保护。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。
仅在所选基线包含等价替代并补齐证据后改为 `upstream`/`replaced`；部分替代只移除被覆盖的责任。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only subagent-snapshots --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：本组 4 项 focused、4 项 types 与浏览器恢复用例通过；Recovery 使用真实内容注册和 host providers，保留增量与重试断言。项目门禁汇总见[根 README](../../README.md#验证)。
