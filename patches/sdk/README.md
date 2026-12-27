# 当前 agents SDK 与构建接线

状态：`keep`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

携带本地集成候选 `4.2.41-ricky.2` 的 tarball、源码差异、来源元数据、锁文件和 Docker 接线。`api` 与 `packages/api` 通过相对 `file:` 路径显式解析同一归档。SDK 源码由 `Ricky-Hao/agents` 维护，MCP 图片的应用接线见 [mcp-images](../mcp-images/README.md)。

依赖：无；以固定基线已有模块为前提。

## 载荷与来源

[changes.patch](changes.patch) 携带 SDK 与应用接线差异，路径范围由根 manifest 的 `paths` 指定。

| 项目 | 固定来源 |
| --- | --- |
| SDK 上游 v4.2.41 | `dd01492f02674e7b9bf8f7e8491f9caa7edc8ac5` |
| SDK 维护提交 | `f1e5f350978395a552743d285dd5161514c3e848` |
| SDK 完整重放 tree | `c16b5aafb13720a983d82ac70a1640d7889c81ae` |
| 本地 SDK 构建源码提交与 tree | `5829874714248b76586959dc65dbbacdeebabaec` / `ab1c09ae1f5e2a3caf0a30f69762a43b3f452652` |
| `librechat-agents-4.2.41-ricky.2.tgz` SHA-256 | `272dc5a422c482a44aca7cfa596f979f59a7804f681d3015e666ab9af382aff4` |
| SDK 源码 patch SHA-256 | `93ec48a627c94412c82804f5dc54b0339b3f1076b2c791d5affeaf669852abea` |

SDK 维护仓 `tools/release.py` 完整重放补丁后生成本地 `release/v4.2.41-ricky.2`，以 Node 24.22.1、npm 11.13.0 从干净源码构建。构建树省略重放时存在的上游 GitHub workflows。应用 checkout 的 `vendor/README.md` 保存重建命令。以 `release.json` 为准，逐字节复制归档与源码 patch，旧版本从 Git 历史追溯。

上游 `81c2dac32765608852280f2b2c722fb1bd8b7759` 已在 outcome 夹具中使用 SDK 的 StepTypes。本组继续检查真实聚合结果，移除重复夹具改动。

旧消费接线及后续修正的 LibreChat 来源如下。

- [2480108fafe63a19bcb9b23097d891ca1e4efb23](https://github.com/Ricky-Hao/LibreChat/commit/2480108fafe63a19bcb9b23097d891ca1e4efb23)
- [43989aee5ca11c469492ff11edbf7d91d0c75895](https://github.com/Ricky-Hao/LibreChat/commit/43989aee5ca11c469492ff11edbf7d91d0c75895)
- [25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1](https://github.com/Ricky-Hao/LibreChat/commit/25a5ef32ffdaa44335faa0ef6f141c7a27ec57d1)

相关组继续维护 summary 成功、失败与 retained history，Skill provenance，assistant phase 和 reasoning，schema-aware intent 与 SDK inner-call identity，协议错误、rich/multimodal/file delivery，run-scoped Langfuse identity/redaction，cache usage 以及前端 reset 和 append-only 合同。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only sdk --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
