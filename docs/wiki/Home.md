# Delivery Harness 产品手册

Delivery Harness 帮助配送客服、审核人和策略团队处理异常订单。客服提交订单与投诉，系统冻结证据、标出缺失事实并按政策计算建议。审核人可以要求补证、批准或驳回。质量团队用同一批冻结样本比较运行配置，再决定是否发布。

**先选工作台。** 团队处理案件使用 v2。想看一条订单如何从证据得到建议，可以先用单案基准。两个入口分别保存案件，订单号相同也不会同步决定。

| 任务 | 入口 | 从这里开始 |
| --- | --- | --- |
| 本机跑通一张工单 | `/workbench/index.html` | [启动、身份与首案](Getting-Started.md) |
| 核对证据、接手复核、补证或结案 | `/api/v2/cases` | [案件与复核](Case-Review.md) |
| 验证时间缺失、损坏和超限处理 | `/index.html`，仅限本机演示 | [单案基准](Benchmark.md) |
| 发布政策、知识和运行配置 | v2 版本管理与评测 | [评测与发布](Evaluation-and-Release.md) |
| 接入工单系统或排查接口错误 | `GET /api/v2/openapi` | [接口集成](API.md) |
| 理解规则、模型、存储和任务恢复 | 三个 Maven 模块 | [架构与数据流](Architecture.md) |
| 接入组织身份与订单源、验证恢复 | `HARNESS_MODE=pilot` | [部署与运行](Operations.md) |

## 如何解读结果

| 看到的结果 | 可以确认的事实 | 下一步 |
| --- | --- | --- |
| HTTP 202 | 分析已受理 | 轮询返回的 `status_url` |
| `SUCCESS` 或 `DEGRADED` | 执行已完成，后者有步骤降级 | 核对决定状态、证据和失败步骤 |
| `INSUFFICIENT_EVIDENCE` | 当前事实不足 | 查看缺失项并补证，未知金额不能填零 |
| `APPROVED` 且 `NOT_EXECUTED` | 人工已批准建议，平台没有付款 | 按组织流程处理，保留外部凭证 |
| 评测 `COMPLETED` | 本次计算已结束 | 查看硬门禁、逐场景样本数和标签质量 |

## 验证范围

本手册依据 [main 的 b818067](https://github.com/diudiu-tech/delivery-harness/commit/b818067d2822b54b3872ac1fa8d5c829bdd6d23d) 整理。v2 已具备分权处理、持久队列、版本发布和审计能力。默认 demo 使用合成数据和内存库。pilot 的组织身份、订单契约、数据库恢复和业务效果需要在目标环境验收。v0.3 指单案基准的开发里程碑，当前构建版本为 0.2.0。

[English guide](English.md) · [版本化接口契约](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/api/v2.md) · [架构决策](https://github.com/diudiu-tech/delivery-harness/tree/main/docs/adr) · [运行手册](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/operations/pilot-runbook.md)
