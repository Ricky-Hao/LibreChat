# 内部文件与交付附件指引

状态：`local`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

为模型提供简洁 workspace/scratch/delivery 指引，区分内部工具文件与交付附件。

依赖：[sdk](../sdk/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [0728119adf47df64f0856491559f9554fc1d6012](https://github.com/Ricky-Hao/LibreChat/commit/0728119adf47df64f0856491559f9554fc1d6012)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

描述与路径参数均保留各自可见的存储边界。只在路径参数展开内部文件和回调规则，区分 attached 项目与 managed 交付目录。沿用宿主对已加载工具定义的识别与升级。

这是模型指引，不是 collector 或秘密隔离保证；不能仅为它保留完整 fork SDK。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only file-guidance --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：tools focused 与 API 类型检查通过，保留文件指引及真实 SDK 消费合同。项目门禁汇总见[根 README](../../README.md#验证)。
