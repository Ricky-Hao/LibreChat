# 当前 agents SDK 与构建接线

状态：`keep`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

携带本地集成候选 `4.2.41-ricky.1` 的 tarball、源码差异、来源元数据、锁文件和 Docker 接线。`api` 与 `packages/api` 通过相对 `file:` 路径显式解析同一归档。SDK 源码由 `Ricky-Hao/agents` 维护，MCP 图片的应用接线见 [mcp-images](../mcp-images/README.md)。

依赖：无；以固定基线已有模块为前提。

## 载荷与来源

[changes.patch](changes.patch) 携带 SDK 与应用接线差异，路径范围由根 manifest 的 `paths` 指定。

| 项目 | 固定来源 |
| --- | --- |
| SDK 上游 v4.2.41 | `dd01492f02674e7b9bf8f7e8491f9caa7edc8ac5` |
| SDK 维护提交 | `205c1ec3c4a385a4f016c4c40fe618e064c75dfb` |
| SDK 完整重放 tree | `791f832f0263f8a1d561448be2935ea95ed399d3` |
| 本地 SDK 构建源码提交与 tree | `e34208977e65da35ab9203c47bbed5c13952f761` / `a4ad28bf2e1d79a61d0fe57e62472b5d1167281e` |
| `librechat-agents-4.2.41-ricky.1.tgz` SHA-256 | `04c1018f806db146d3b7f2306b44f9d45b3093ebdf038462e98253f72d894c90` |
| SDK 源码 patch SHA-256 | `95ac16b867a429147d6b0931bac70e2732e3b58b708473b51793ea3c286e920a` |

SDK 维护仓 `tools/release.py` 完整重放补丁后生成本地 `release/v4.2.41-ricky.1`，以 Node 24.22.1、npm 11.13.0 从干净源码构建。构建树省略重放时存在的上游 GitHub workflows。前版补丁 `061e22fef89260befa39f0e813f0b7e9f65ee846` 使用 `4.2.11-ricky.4`。应用 checkout 的 `vendor/README.md` 保存重建命令和历史来源。

上游 `81c2dac32765608852280f2b2c722fb1bd8b7759` 已在 outcome 夹具中使用 SDK 的 StepTypes。本组继续检查真实聚合结果，移除重复夹具改动。

旧消费接线及后续修正的 LibreChat 来源如下。

- [2480108fafe63a19bcb9b23097d891ca1e4efb23](https://github.com/Ricky-Hao/LibreChat/commit/2480108fafe63a19bcb9b23097d891ca1e4efb23)
- [43989aee5ca11c469492ff11edbf7d91d0c75895](https://github.com/Ricky-Hao/LibreChat/commit/43989aee5ca11c469492ff11edbf7d91d0c75895)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

相关组继续维护 summary 成功、失败与 retained history，Skill provenance，assistant phase 和 reasoning，schema-aware intent 与 SDK inner-call identity，协议错误、rich/multimodal/file delivery，run-scoped Langfuse identity/redaction，cache usage 以及前端 reset 和 append-only 合同。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。
仅在所选基线包含等价替代并补齐证据后改为 `upstream`/`replaced`；部分替代只移除被覆盖的责任。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only sdk --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：真实 SDK 来源与导出 smoke、浏览器合同及 API 类型检查通过；继续消费原有 `4.2.2-ricky.1`。项目门禁汇总见[根 README](../../README.md#验证)。
