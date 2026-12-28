# 可见会话优先加载

状态：`local`。应用基线：`94707095c46a8b656f3a0e37ea8829fc5dbababe`。

登录后冷开已有会话时，`ChatRecord` 已经提前读取会话信息，但正文需要先知道用户的历史窗口大小。`RootLayout` 在首次等待配置时暂缓搜索能力探测和侧栏会话列表，保留侧栏导航、聊天区域和原有的认证、角色及会话查询。配置可用后，`Nav` 用 React 的 `useDeferredValue` 让正文预取先提交，再挂载列表。列表在渲染中创建查询时就可能触发未读提醒的全局读取，因此只等配置同时放行仍会抢占连接。

依赖 [history-window](../history-window/README.md) 的窗口策略及共享消息缓存。首次配置失败即放行侧栏，不等待正文响应。配置值 `0` 仍走完整读取，显式定位和关闭自动滚动沿用原有策略。新会话、搜索及其他路由不等待此窗口。

## 载荷与来源

[changes.patch](changes.patch) 是代码、测试及必要文档的标准 Git diff。路径范围以根 manifest.json 的 paths 为准。
本轮根据固定基线的 `ChatRecord`、实际侧栏消费者和 Chromium 轨迹更新，应用验证提交 `93a25710c9ef4e77e0ffc4161ee000d9f9693b5c`。`ChatRoute` 沿用上游顺序，两处观察者共用一次会话读取。单独移动 `initialConvoQuery` 的对照没有改变会话信息和正文的请求排位。后续若上游已在窗口就绪时优先提交正文，需同时核对请求时序、导航行为与性能预算后再淘汰。

## 维护与验证

先读当前调用方和 [行为映射](../../docs/status.md)，再按 [维护步骤](../../docs/maintenance.md) 适配。改动跨组共享文件时，保留其他组的 hunks 和依赖，不用整文件覆盖上游。

[tests.json](tests.json) 是非空可执行合同，在生成的应用 checkout 运行。入口预检：

```sh
python3 tools/patchset.py test --target /path/to/application --only loading-priority --tier all --plan
```

去掉 `--plan` 才执行检查；按 `focused`、`types`、`browser`、`project` 分阶段串行运行。没有该 tier 时工具报错，不记成功。共享测试文件可能同时覆盖其他组，失败需按当前选择排查。
`RootShell` 通过真实侧栏和共享缓存断言请求顺序与窗口参数，`Nav`、`ChatRoute` 和依赖组的 `Record` 覆盖面板、路由和预取去重。生产构建下还需核实种子正文为 LCP、发送前排队和三项预算。见[本轮验收](../../docs/status.md#v090-rc1-接口适配)。
