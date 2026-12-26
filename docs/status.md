# 行为映射与替代边界

本表吸收独立文档提交 `2e79586e547131de06494bed2f3274f4745ca435` 的 26 行状态记录，并保留完整 fork 源 `38c026db83d0ca12a067083b5c1551c1bca2754b` 的来源信息。执行基线固定为 upstream main `94707095c46a8b656f3a0e37ea8829fc5dbababe`（v0.9.0-rc1）；原记录对 upstream dev `0eadbc45b1304b5986ce1c324bfda1421faaabfe` 的比较只作为历史来源。

`manifest.json` 是唯一执行顺序。本表按原行为记录顺序展示映射，目录内 README 记录完整来源 SHA、后续修正、依赖及维护合同，`tests.json` 指向生成应用中的实际检查入口。

| 原行为行 | 当前责任组 | 状态 | 保留或替代边界 |
| --- | --- | --- | --- |
| 1. Foreground/online stream recovery | [stream-recovery](../patches/stream-recovery/README.md) | keep | frozen-OPEN、attachment/epoch fence、缺失与读取失败、online rearm；上游局部 reconnect 不等价。 |
| 2. Terminal recovery budget | [stream-recovery](../patches/stream-recovery/README.md) | keep | 默认、自定义、零预算及已有 stream 的晚到策略；与恢复共用状态机，不退回固定 MAX_RETRIES。 |
| 3. Edited response prefixes and fold decisions | [retained-prefix](../patches/retained-prefix/README.md) | keep | 服务端 capture/admission、provenance、恰好一次投影、fold 三态、multipart/index/phase 及全部终态调用方。 |
| 4. Running subagent snapshots | [subagent-snapshots](../patches/subagent-snapshots/README.md) | keep | 稀疏 parent-message 快照、归属、memory/Redis 与客户端重建；不同于上游持久 task journal。 |
| 5. Auto-scroll on revisit and history replacement | [autoscroll](../patches/autoscroll/README.md) | keep | 显式发送与恢复 identity、导航 readiness、手动 detach 和历史替换后的 bottom-follow。 |
| 6. Summary/reasoning normalization and usable checkpoints | [summary-checkpoints](../patches/summary-checkpoints/README.md) | keep | 多块/空 reasoning、失败/空白/legacy stub 拒绝和保留不确定性的摘要指引。 |
| 7. SDK summary coverage consumers | [summary-checkpoints](../patches/summary-checkpoints/README.md) | keep | coverage.retainedFromMessageId 的消息/actor 存储、冷 parent-chain 读取、可信 warm overlay 和旧摘要 fallback；包含 PR #14 后续修正。 |
| 8. Skill source and assistant phases | [skill-provenance](../patches/skill-provenance/README.md) | keep | source identity/version、历史版本不确定性和 commentary/final 经转换、聚合及 reload 保真。 |
| 9. Schema-aware PTC intent | [ptc-invocation](../patches/ptc-invocation/README.md) | keep | 按实际 callee schema 去除 UI intent，保留业务 intent、校验与 rich result；基线已有的 helper 不重复携带。 |
| 10. PTC protocol error status | [ptc-errors](../patches/ptc-errors/README.md) | keep | 已知 ToolMessage/MCP 协议失败在 SDK 输出与 host trace 保持失败；任意业务 status/error 不算协议失败。 |
| 11. Direct external task callbacks | [task-callbacks](../patches/task-callbacks/README.md) | feature | 注册、owner/tenant/anchor、持久终态接收、幂等、过期、child-context 拒绝、清理及原会话续接。 |
| 12. PTC callback bridge | [task-callbacks](../patches/task-callbacks/README.md) | feature | 与 direct 共用注册与持久化；保留 opt-in/tool 绑定、inner-call identity、可信 host context 和 trace 脱敏，marker 不授予权限。 |
| 13. Bounded MCP message reads | [bounded-reads](../patches/bounded-reads/README.md) | feature | DB projection、wire budget、逐页授权、UTF-8 continuation、revision writes 和 DocumentDB 表达式；普通 pagination/preview 不等价。 |
| 14. Display history, lazy attachments and inactive-cache retention | [history-window](../patches/history-window/README.md) | feature | observer admission、paging/anchor、DB body 排除、鉴权懒读取、缓存所有权及 export/share/edit 完整调用；非硬 DOM/heap 上限。 |
| 15. Native mobile overlay dismissal | [native-overlays](../patches/native-overlays/README.md) | feature | CloseWatcher/Navigation API、层栈、受控/非受控 dialog、Forward 和匹配 FINAL sync；不恢复 synthetic history，不承诺不支持原生 API 浏览器的通用 Back 拦截。 |
| 16. Vendor chunk classification | [vendor-chunks](../patches/vendor-chunks/README.md) | upstream | 固定基线已含 #17921，采用上游第一层 node_modules 嵌套归组及 Windows 路径规范化，移除本地末段裁剪载荷；保留真实 config probe 合同。 |
| 17. MCP server-initiated ping responses | [mcp-ping](../patches/mcp-ping/README.md) | keep | 上游处理合法空 ping 响应。保留同 session 心跳、时钟偏移、重连与非 ping 空结果合同。 |
| 18. MCP 图片输入、按需读回与展示 | [mcp-images](../patches/mcp-images/README.md) | keep | 沿用 `imageAttachments` 与已解析 provider。保留视觉输入、文本回退和图片校验。普通前台根 Agent 可按同轮短引用读回原图，默认关闭。 |
| 19. Delayed sidebar focus | [sidebar-focus](../patches/sidebar-focus/README.md) | upstream | 采用固定基线的 opener/body guard 和 mobile drawer commit handoff。继续执行组件与浏览器测试。 |
| 20. Shared index retry helper | [index-retry](../patches/index-retry/README.md) | upstream | 基线已含 createIndexesWithRetry 与 retry.spec.ts；无载荷，callback 索引初始化调用方仍在 task-callbacks。 |
| 21. Intent label limits and mobile wrapping | [intent-labels](../patches/intent-labels/README.md) | local | 标签长度和窄屏呈现可单独放弃；保留上游 timing/error UI，与 invocation 正确性分开。 |
| 22. Subagent initialization diagnostics | [subagent-diagnostics](../patches/subagent-diagnostics/README.md) | local | correlation/stage 细节可简化，授权、模型、配置校验及安全失败分类仍须保留。 |
| 23. Internal files versus delivered artifacts | [file-guidance](../patches/file-guidance/README.md) | local | workspace/scratch/delivery 模型指引；不构成 collector 或秘密隔离保证，不单独作为保留完整 fork SDK 的理由。 |
| 24. Visible conversation loading priority | [loading-priority](../patches/loading-priority/README.md) | local | 提前可见会话查询，沿用 enabled 条件、不增加查询；独立于历史窗口，性能需实际 Lighthouse。 |
| 25. Devcontainer, fork image CI, build/test adaptations | [dev-environment](../patches/dev-environment/README.md)、[fork-image](../patches/fork-image/README.md)、[test-adaptations](../patches/test-adaptations/README.md) | local | 分别维护 Coder/locked setup、旧 rickyhao/dev 镜像入口兼容载荷和当前有效 fixture；活动镜像入口在补丁仓根，从 manifest 生成应用。保留基线 a11y workflow，不重放过期 fixture。 |
| 26. Vendored SDK, lock/build wiring and prior artifacts | [sdk](../patches/sdk/README.md) | keep | 携带当前消费的 4.2.41-ricky.1 本地候选、源码 patch、元数据、锁文件和构建接线。 |

另有 [contributor-guidance](../patches/contributor-guidance/README.md) 文档载荷（local），保存应用 AGENTS 和 PR template 的净差异。根 AGENTS 负责补丁仓自身维护。合并三对行为、拆出环境/镜像/测试责任并保留贡献指南后，原清单共 26 条目、24 份载荷。

随后新增 [file-search-provisioning](../patches/file-search-provisioning/README.md)（keep）：纯代码／MCP PTC 不无条件向量化附件；实际内层文件搜索先准备再重载工具，无 RAG 配置时定义、加载、上下文与 callback 一致停用搜索。保留任务 callback、权限、Agent／用户 scope、失败、重试和取消。

后续新增 [pinned-drag](../patches/pinned-drag/README.md)（local），修复固定会话已在拖拽预览中换位、放置时仍保存旧顺序的竞态。当前清单共 28 条目、25 份载荷，包含 `keep` 12、`feature` 4、`local` 9 和 `upstream` 3。

## 替代证据

替代提交均为 `94707095c46a8b656f3a0e37ea8829fc5dbababe` 的祖先。

| 责任组 | 上游提交 | 固定基线中的证据与剩余责任 |
| --- | --- | --- |
| vendor-chunks | `fc3b86acbc0a5290154b25f7a0091641667cd14b` [#17921](https://github.com/LibreChat-AI/LibreChat/pull/17921) | Vite 按第一层 `node_modules` 分类并规范化 Windows 分隔符。`vendor-chunk-paths.spec.ts` 执行真实配置探针。 |
| mcp-ping | `413456941ccc079f5b132b245fbfa7a7bf756a60` [#18020](https://github.com/LibreChat-AI/LibreChat/pull/18020) | `connection.ts` 删除 `lastPingTime` 与空响应拦截。`MCPConnectionPing.test.ts` 用真实 SDK 覆盖 ping 和 client liveness。本组仍携带 Streamable HTTP 会话、时钟偏移、重连与普通空响应测试。 |
| mcp-images | `9554046d5a2d36f120f87766ffffcf08b0bc7042` [#18000](https://github.com/LibreChat-AI/LibreChat/pull/18000) | Agent 与 Responses 回调经 `getImageAttachmentContent` 接收展示附件。载荷同时处理未知 provider 文本过滤和执行时的端点别名，并以第二次 Responses 请求验证自定义端点的视觉输入。 |
| sidebar-focus | `fa9031ae74f32e21c42d26c082a6b704b2e9bfd6` [#18001](https://github.com/LibreChat-AI/LibreChat/pull/18001) | `OpenSidebar.tsx` 保留桌面主动焦点及移动 drawer handoff，`OpenSidebar.spec.tsx` 覆盖组件行为，`c380c9e5d53eecf1569da2e151a9188e11a628a6` 补浏览器证据。 |
| index-retry | `e2b2839375d5e8052dec4785bf3117ce27aa67dc` | 上游有 `createIndexesWithRetry` 与 `retry.spec.ts`。callback 索引调用方继续由 `task-callbacks` 维护。 |

## v0.9.0-rc1 接口适配

从 `061e22fef89260befa39f0e813f0b7e9f65ee846`（应用基线 `d4e85d2205c78413ee27d631d7e3b7313556f21d`）和 SDK `4.2.11-ricky.4` 迁移。上版 `patches` 的 run `46637913943` attempt 1 于 2026-12-26 09:10 UTC 经负责人复核为 completed/success，镜像为 `ghcr.io/ricky-hao/librechat:sha-061e22fef89260befa39f0e813f0b7e9f65ee846@sha256:f4b13cb86fc72619408cdc1fe0b8f631335f59f087083777307187d7ac4cdc59`。这条记录仅指上版。本轮交付本地候选。

- SDK 升至 `4.2.41-ricky.1`，两处依赖、根锁和 Docker 使用同一 tarball。保留上游 Node 24.24.0 镜像及字体、静态资源步骤。
- 消息与摘要读取接入新版 history 和 playground 发布一致性检查。保留可见性、ownership、Azure 文件处理、惰性附件与取消信号。Skill 元数据和历史阶段跟随新版载体。
- 中止保存接入 `agents/stop.ts`，使用保留前缀投影后的路径。子代理聚合复用上游计时、Skill 标识和嵌套处理，继续维护运行时快照、归属及可恢复内容。延迟初始化保留配置变化拒绝。
- PTC 与 callback 共用新版工具加载与执行上下文，保留内层权限、错误、回调绑定、幂等及脱敏。文件搜索沿用上游文件归属检查，按需准备资源。MCP 图片继续限定前台有效读回，保留上游非视觉文本占位及附件。
- 聊天路由使用带 readiness 的滚动控制，嵌入列表保留上游逻辑。保留重访、恢复预算、离屏行重用、原生弹层和拖拽合同。上表已替代项继续由上游提供。

### 本地验收（2026-12-26）

- [SDK 候选](../patches/sdk/README.md) 已用正式工具从维护提交生成，归档及源码 patch 与 vendor 逐字节一致。上游 SDK 套件通过 2,966 项，`formatAgentMessages.test.ts` 的一项连续 assistant 消息用例在固定上游已标为 `it.skip`，不计通过。另通过离线追踪测试及实际安装后的 25 个导出路径检查。
- 28 个依赖闭包和完整 `check`、`apply` 通过。独立生成应用的 373 个路径与清单一致，重放 tree 和本地应用提交 `c941b55d88531672e58eb4e7544a486179664dd4` 的 tree 均为 `39e9105203cc4bd531ee133354625f28ddd1c441`。应用提交仅用于本地审阅和确定项目检查范围。
- 按合同执行，失败项修复后复验，按最终有效结果去重。57 项 focused 含 130 个 Jest 套件、8,038 项测试，以及 SDK、开发环境、旧镜像工作流和文档检查。6 项 types 使用上游脚本的 `tsc --noEmit` 路径。10 项 browser 共 90 个 Playwright 用例（含 3 个生产分块探针），单 worker、零重试。主仓上述业务合同无跳过或待办。
- 在干净应用提交上，以固定基线为比较起点跑完 2 项 project。静态检查、Lighthouse 历史与性能用例均通过。模拟每次查询 250 ms 延迟时，三次 LCP 中位数 3,773 ms，CLS 中位数 0.000217，参考 CPU 最低 TBT 184 ms。原 pre-push 在本地检查相同提交范围，通过类型、未使用 i18n 键与依赖等慢速检查。原钩子排除的配置迁移测试另用一次性 PostgreSQL 16 和内存 Mongo 跑完 88 项。ESLint 配置本身未受差异影响。
- 生产构建、独立 `npm ci --omit=dev` 的两端 SDK 加载、5 项客户端构建回归及额外 86 项模型请求、传输和消息预览测试通过。Node 24.22.1、npm 11.13.0，本地 Chromium 与隔离服务。没有构建 Docker 镜像、调用线上模型或验收生产持久化服务。本轮无远端发布或部署记录。

## v0.8.9 接口适配（历史）

- SDK 消费迁至 `4.2.11-ricky.1`。更新 programmatic telemetry、tool execution observer 和初始化模型调用，保留 intent、inner-call identity、错误分类、host 回调及模型授权。[SDK 来源](../patches/sdk/README.md)
- 合并上游配置、queued turns、Responses 和 stream steering 新入口，保留 bounded reads、终态恢复、消息 ACL/retained prefix 及子 agent 归属和重连快照。
- 历史窗口通过独立 API 模块和聊天包的宿主接口保留延迟读取，与上游 `loadHistoryRows` 共存。自动滚动接入延迟加载聊天界面，intent 标签接入聊天包的计时组件，原生 overlay 保留路由和移动端关闭行为。
- 构建接线使用 v0.8.9 的 Node 和 workspace 路径。其余应用能力沿用对应的 manifest 分组及合同。

## 延续的贡献状态与验证边界

文档来源记录：[#15906](https://github.com/LibreChat-AI/LibreChat/pull/15906) 为 draft，与未合入的 [#15966](https://github.com/LibreChat-AI/LibreChat/pull/15966) 重叠；保留仍需的预算/恢复更新，覆盖核实后再退役重复贡献。[#15955](https://github.com/LibreChat-AI/LibreChat/pull/15955) 未合入且已含原生 overlay 重写。已关闭未合入的 [#15864](https://github.com/LibreChat-AI/LibreChat/pull/15864) 动态密码消息不在本分支载荷；[#15851](https://github.com/LibreChat-AI/LibreChat/pull/15851) 已合入，无独立重放。这里只吸收既有状态记录，不执行外部评论或贡献整理。

原始历史审计及其测试计数仍可从 [固定应用源](https://github.com/Ricky-Hao/LibreChat/blob/38c026db83d0ca12a067083b5c1551c1bca2754b/docs/fork-audit.md) 读取，不转为本阶段 pass。上一轮 `e6567c7a681ce67869dce31486a21d3a25d6931b` 在 2026-11-11 的验收完成 71 项去重合同：54 项 focused、6 项 types、9 项 browser 和 2 项 project 全部通过。去重后 106 个 Jest suites、6074 个 tests 及 80 个 Playwright tests 通过；生产构建、固定基线 static-checks 和两个 Lighthouse 场景通过，原有失败及修正后补跑见[根 README](../README.md#历史验收2026-11-11)。loading-priority 的调用顺序本身仍不能证明性能改善，当时的 Lighthouse 只证明当时的实验场景满足原预算。

业务验收[应用提交 `4ab9f9c44fdeab80d4f99dddf9e7ac7944f53f79`](https://github.com/Ricky-Hao/LibreChat/commit/4ab9f9c44fdeab80d4f99dddf9e7ac7944f53f79) 与当时正式重放共用 tree `dcc8f4edc32c510e7eea8e9b514ef0117c02c90c`。原 pre-push 完整检查通过，普通 push 已成功；原门禁跳过的配置迁移测试、缺少 depcheck 的依赖检查及未涉及的 ESLint 配置检查见根 README，不计入已运行通过项。

CI 采用阶段仅更新贡献指引载荷中的应用 `AGENTS.md`。当时的[应用提交 `c81e3483feffc4e6ae50298dcf081139c1b3a98f`](https://github.com/Ricky-Hao/LibreChat/commit/c81e3483feffc4e6ae50298dcf081139c1b3a98f) 与正式重放共用新 tree `c00edf8153e549ffc044609af4a21c9eb409dc5f`；业务实现、锁文件和 Dockerfile 未变，复用既有真实验收及生产构建。新增根 CI 的 actionlint、触发/权限/checkout/context/metadata 结构检查、13 项工具自测和两 job 重放脚本的本地模拟通过，71 项合同入口计划明确为 `NOT RUN`。文档差异、格式和链接通过，应用文档增量经原 hooks 普通提交、推送；不将这些本地结果计为 GitHub Actions 或镜像发布成功。

全新 Devcontainer/Envbuilder 环境、可选 Compose、真实 Redis/provider 与 Safari/Firefox 没有新增验收证据。镜像发布和首次部署的后续实际结果见下节；本阶段未实测登录后的真实模型、工具、子 agent、PTC callback、Langfuse 或长期稳定性。

## CI 采用与首次部署（2026-11-11）

默认分支已由负责人切换为 `patches`，远端 `HEAD` 符号引用也已独立核实。补丁版本 `08f1af9cfd6179adfdad0934ec73306dc07cc399` 完成以下真实 CI；均为 attempt 1、`completed/success`：

| 运行 | 触发方式 | 完成时间（UTC） |
| --- | --- | --- |
| [#30 / 43026513891](https://github.com/Ricky-Hao/LibreChat/actions/runs/43026513891) | push `patches` | 2026-11-11 13:15:50 |
| [#31 / 43028307670](https://github.com/Ricky-Hao/LibreChat/actions/runs/43028307670) | workflow_dispatch，`patches` | 2026-11-11 13:28:50 |

首次部署使用 #31 产物。validate 日志记录固定 base `e6567c7a681ce67869dce31486a21d3a25d6931b`、generated tree `c00edf8153e549ffc044609af4a21c9eb409dc5f`；publish 构建 `linux/amd64`，发布 `rickyhao-dev` 和 `sha-08f1af9cfd6179adfdad0934ec73306dc07cc399` 标签，OCI index digest 为 `sha256:7501ee56289016e84518bc301a4a36df8bf246e269a040885a9c8516d5467658`。CI 实际范围为维护工具自测、重放、合同入口 `--plan` 和 Docker 构建；业务测试仍标记 `NOT RUN`，完整业务验收沿用前节证据。

首次部署用完整 SHA 标签加上述 index digest 固定镜像，已核对其 amd64 manifest 映射。K8s 专家于 2026-11-11 14:09/14:12 UTC 独立验收：rollout 完成，Deployment Available，Pod Ready、零重启；实际 `BUILD_COMMIT` 为 `08f1af9cfd6179adfdad0934ec73306dc07cc399`，`BUILD_BRANCH=patches`，SDK 为 `4.2.2-ricky.1`。内外首页、`/livez`、`/readyz` 均返回 200，有效配置与 build 匹配，匿名用户接口返回 401；配置、环境、数据卷、Mongo 与 Meili 保留。详细部署、digest 映射及回退证据保存在部署仓[2026-11-11 日期记录](https://git.rickyhao.com/RickyHao/k8s-config/src/branch/main/maintenance/librechat-patches-20261111.md)，长期操作入口为[LibreChat 部署文档](https://git.rickyhao.com/RickyHao/k8s-config/src/branch/main/librechat/README.md)。

今后采用[上游同步默认流程](maintenance.md#上游同步默认流程)：固定 upstream main 完整 SHA → 有序补丁重放与验证 → `patches` → CI 镜像 → digest 部署。旧 `rickyhao/dev` 和旧 merge-sync 文档仅保留历史与兼容来源；每轮合并、push、发布和部署按当次授权执行。
