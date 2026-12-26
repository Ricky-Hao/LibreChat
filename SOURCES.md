# 来源与许可证

应用上游为 [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)，fork 为 [Ricky-Hao/LibreChat](https://github.com/Ricky-Hao/LibreChat)。本分支按最终源码净差异提取，保留标准 Git diff 与相关测试，主要来源见各组 README。

| 用途 | 固定提交 |
| --- | --- |
| 当前应用基线，固定 upstream main | `94707095c46a8b656f3a0e37ea8829fc5dbababe` |
| 原始 fork 提取基线 | `f4154b649efa37e1345ccc517a4d8d1ed2178c82` |
| 完整 fork 源，含 PR #14 的 SDK 消费方修正 | `38c026db83d0ca12a067083b5c1551c1bca2754b` |
| 独立维护文档来源 | `2e79586e547131de06494bed2f3274f4745ca435` |
| SDK 维护分支，Ricky-Hao/agents | `205c1ec3c4a385a4f016c4c40fe618e064c75dfb` |
| SDK 本地 release 源 | `e34208977e65da35ab9203c47bbed5c13952f761` |
| SDK 上游 v4.2.41 基线 | `dd01492f02674e7b9bf8f7e8491f9caa7edc8ac5` |

SDK `4.2.41-ricky.1` 的源 tree 为 `a4ad28bf2e1d79a61d0fe57e62472b5d1167281e`。当前 tarball SHA256 为 `04c1018f806db146d3b7f2306b44f9d45b3093ebdf038462e98253f72d894c90`，源码 patch SHA256 为 `95ac16b867a429147d6b0931bac70e2732e3b58b708473b51793ea3c286e920a`。应用重放后，`vendor/agents.json`、`vendor/README.md` 与 `vendor/verify-agents.mjs` 提供准确消费和重建入口。SDK 由其维护仓的 `tools/release.py` 生成。

独立文档来源的状态和替代证据已转入 [状态映射](docs/status.md) 与各组说明；四份能力/SDK 指南随载荷。旧 merge-sync 推荐不作为当前流程。完整排除与文档调整见 [提取记录](docs/extraction.md)。运行和维护均不依赖原文档工作树路径。

LibreChat 源码及本补丁仓沿用根 [MIT LICENSE](LICENSE)，保留 `Copyright (c) 2026 LibreChat`。SDK 同属 MIT；打包依赖保留各自许可证和声明。补丁中的原文件版权与许可证声明继续有效，本说明不替换第三方许可条件。
