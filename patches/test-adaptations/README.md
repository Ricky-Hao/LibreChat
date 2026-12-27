# 现有测试合同的适配

状态：`local`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

保留 pinned drag 测量与 pagination 对齐、sender-seen/unread 时序、stream budget/recovery、activity fold 和滚动 fixture 的最终修正。

依赖：[history-window](../history-window/README.md), [intent-labels](../intent-labels/README.md), [stream-recovery](../stream-recovery/README.md)

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
最终源码来自 [`38c026db83d0ca12a067083b5c1551c1bca2754b`](https://github.com/Ricky-Hao/LibreChat/commit/38c026db83d0ca12a067083b5c1551c1bca2754b)；按净差异归组，包含截至该源的后续修正，不直接重放历史提交队列。
主要行为与后续修正追溯：

- [0f4e879e8621c3700811baeb4282739f9b863c6e](https://github.com/Ricky-Hao/LibreChat/commit/0f4e879e8621c3700811baeb4282739f9b863c6e)
- [306a7c14b7a378ddb53818dfb8cfe13461fb2dbf](https://github.com/Ricky-Hao/LibreChat/commit/306a7c14b7a378ddb53818dfb8cfe13461fb2dbf)
- [60663053cd91cee73fb70cf3566e74f360e055b9](https://github.com/Ricky-Hao/LibreChat/commit/60663053cd91cee73fb70cf3566e74f360e055b9)
- [c91134d292b56889925c937c6eedb27cbb4f48c7](https://github.com/Ricky-Hao/LibreChat/commit/c91134d292b56889925c937c6eedb27cbb4f48c7)
- [8e4f5049377b9f6dd095f9e3d0bfba87be5ce805](https://github.com/Ricky-Hao/LibreChat/commit/8e4f5049377b9f6dd095f9e3d0bfba87be5ce805)
- [ab2bdba833ceba7237130bb94335a8043ff6cfd7](https://github.com/Ricky-Hao/LibreChat/commit/ab2bdba833ceba7237130bb94335a8043ff6cfd7)
- [de74401aceb39e7551b72fa3463a86905552ae6a](https://github.com/Ricky-Hao/LibreChat/commit/de74401aceb39e7551b72fa3463a86905552ae6a)
- [3ef4373469dd15f5b0bf143548db6f93862e6f13](https://github.com/Ricky-Hao/LibreChat/commit/3ef4373469dd15f5b0bf143548db6f93862e6f13)

仅保留最终净差异，不逐个重放过期 fixture 提交；依赖当前实际测试消费的 history、intent 与 recovery 合同。

本基线保留当前 activity-fold 断言；上游 `0491d60ae6ae6c6606ea87d03a192968a185125c` 已删除 path 高亮调用和旧布局夹具。pinned helper 沿用 `scrollIntoView({ block: 'nearest' })`，等待 draggable 并在 hover 后检测命中，起拖后滚动再测量目标。unseen-replies 等 sender acknowledgment 后离开会话，再恢复 unread 夹具。

侧栏恢复测试在进入目标路由并观察到认证配置请求后释放配置。历史读取须等配置，并按 `recent` 请求。恢复仍验证第一次附着、终止预算、重连后的持久记录和会话身份。

v0.9.0-rc1 的 `UnifiedSidebar/ConversationsSection` 使用 `com_ui_chats` 命名滚动区域。拖拽场景与上游 `sidebar-single-scroll` 一样按 `Chats` 精确定位，继续检查未挂载、滚动后仍在视口外、拖放请求及重载持久化。

跨类型拖拽场景使用两个短标题，防止溢出提示框覆盖相邻放置目标。仍检查模型行上下两侧拒绝会话换位、同类会话可以换位，保留快速放置路径。另用上游 `vendor-chunk-paths.spec.ts` 和 tooling 配置检查生产分块路径。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only test-adaptations --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
2026-11-11：本组浏览器合同 47 个用例通过，无跳过或重试，包含完整 activity-fold、pinned drag、unseen-replies 与 streaming 回归。项目门禁汇总见[根 README](../../README.md#验证)。
