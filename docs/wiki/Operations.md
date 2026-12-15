# 部署、观测与恢复

[产品手册](Home.md) / 运行指南

## 选择运行方式

| 项目 | 本机 demo | 组织 pilot |
| --- | --- | --- |
| 身份 | 显式演示 bearer | 组织 IdP 签发的 OIDC JWT |
| 数据 | 合成订单、默认政策与评测种子 | 配置只读订单源并自行发布业务版本 |
| 存储 | 默认 H2 内存库 | 显式配置持久 JDBC，按目标 PostgreSQL 版本验证 |
| 入口 | v2、单案基准、旧 v1 | 业务 API 使用 v2，已认证 v1 请求返回 410 |
| 模型 | 默认 v2 配置为确定性，基准抽取默认关闭 | 建议先在确定性模式核对真实契约，再按批准范围启用模型 |

## 从空环境启动 pilot

1. 用 `HARNESS_MODE=pilot` 选择模式，禁用演示凭证。配置 `HARNESS_OIDC_ISSUER`、`HARNESS_OIDC_AUDIENCE` 与 `HARNESS_OIDC_JWK_SET_URI`。通过组织登录取得令牌，用 `GET /api/v2/session` 检查主体、租户、角色、城市和站点。分别测试跨范围访问、撤权与密钥轮换。
2. 配置浏览器 Host 与 Origin 白名单、TLS 网关、数据库地址和凭证。显式设置 `HARNESS_DATABASE_URL`，避免沿用默认内存地址。启动前备份，核对 Flyway history。真实凭证通过部署环境注入。
3. 配置 `HARNESS_ORDER_ENDPOINT` 和 `HARNESS_ORDER_ALLOWED_HOSTS`。先看 `GET /api/v2/adapters/status`，再用批准的样本核对实际订单。状态接口仅返回配置状态。验证时区、范围、数据新鲜度、可退余额缺失及零余额，覆盖 404、限流和超时。
4. 注入构建对应的 `HARNESS_BUILD_GIT_SHA`，设置 `HARNESS_DETERMINISTIC_ONLY=true` 并创建确定性配置。按[发布顺序](Evaluation-and-Release.md)准备政策、知识、合格评测和限定范围的路由。pilot 没有演示默认政策可供兜底。
5. 在隔离环境核对人员分工、人工例外与并发操作、回滚和恢复。先观察影子运行的金额差异、复核处理时间和未度量样本，再决定是否扩大范围。

## 看哪些信号

| 信号 | 解释和处置 |
| --- | --- |
| `GET /api/v2/metrics` | 总量按可见范围统计，延迟分位数和费用基于最近最多 1,000 个执行摘要。费用按币种与价格版本分组，未知费用不能按零合计 |
| `GET /api/v2/executions/queue-status` | QUALITY 或 ADMIN 查看队列。默认 2 个 worker、50 个等待位、总期限 15 秒。出现 429 时控制提交速度 |
| `GET /api/v2/audit-events` | 核对操作者、资源和时间顺序。相同时间的事件仍以事件 ID 区分 |
| `RUNTIME_ROUTE_CONFIG_UNAVAILABLE` | 检查选中路由和两个桶的配置，替换或撤回失效路由 |
| `PROCESS_RESTARTED` | 评测被进程中断，按冻结输入重试生成新运行。在线队列则按租约和截止时间恢复 |

## 恢复演练

在隔离副本恢复一致备份，检查迁移版本、案件与证据关联、材料哈希、审批历史、任务幂等和审计翻页。携带活动任务的备份还需核对租约恢复与执行次数。记录实际恢复点和用时。旧 PostgreSQL 安装若停在 V3，先查迁移历史再按[专门处置步骤](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/operations/pilot-runbook.md#postgresql-停在-v3-失败)处理。

仓库的 PostgreSQL 测试覆盖全新建库、旧时间戳升级、V3 失败恢复、知识范围拆分和队列执行。目标环境的容量、备份恢复时间、模型效果与组织授权需要单独记录。

[配置示例](https://github.com/diudiu-tech/delivery-harness/blob/main/.env.example) · [完整运行手册与订单契约](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/operations/pilot-runbook.md)
