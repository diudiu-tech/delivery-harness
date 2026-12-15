# 架构与数据流

[产品手册](Home.md) / 系统设计

系统用一个 Spring Boot 应用提供静态工作台和 HTTP API。v2 按租户、角色、城市、站点处理业务请求。单案基准在同一进程提供可重复的合成实验，两者使用不同案件存储和政策来源。

```mermaid
flowchart TD
    UI["v2 workbench"] --> API["Bearer and scope checks"]
    API --> Cases["Case service"]
    Cases --> Orders["Read-only order source"]
    API --> Queue["Execution service"]
    Versions["Published runtime and route"] --> Queue
    Queue --> Worker["Frozen input and workflow"]
    Worker --> Rules["Timeline and compensation rules"]
    Worker --> Model["Optional model and citation checks"]
    Worker --> Review["Decision and independent review"]
    Review --> Feedback["Verified feedback"]
    Feedback --> Eval["Frozen evaluation and baseline"]
    Eval --> Versions
    Cases --> DB[("JDBC and audit")]
    Queue --> DB
    Review --> DB
    Demo["Demo single-case UI"] --> Bench["Synthetic evidence and policy bundle"]
    Bench --> Memory[("In-memory cases")]
```

## 模块分工

| 模块 | 阅读代码的起点 | 负责什么 |
| --- | --- | --- |
| `harness-api` | `gateway/platform`、`gateway/controller`、`static` | 身份、请求校验、端点注册、两个工作台、v2 契约生成 |
| `harness-core` | `platform/casework`、`platform/execution`、`platform/quality`、`platform/store` | 案件、任务、版本与评测、JDBC 事务和审计 |
| `harness-core` | `agent`、`runtime`、`tool`、`llm` | v2 冻结运行上下文、规则、工具与模型调用 |
| `harness-core` | `application`、`cases`、`evidence`、`policy`、`diagnosis`、`extraction`、`template` | 单案基准的证据、评估与人工处置 |
| `harness-common` | `common/dto`、`common/evidence`、`common/util` | 共享类型、证据值、异常、序列化与 trace 上下文 |

## 一次 v2 执行的持久化边界

1. 服务端校验案件范围，解析运行配置，重新读取订单并检查政策适用时间和范围。提交事务固定订单、材料版本、运行包、幂等键与任务配额。
2. worker 认领排队任务，取得本次写入凭据（fence）并维护租约。心跳、超时和恢复各自调度。任务完成时核对运行状态、fence 和截止时间，防止失效 worker 提交同一任务的结果。
3. 正常完成会记录执行结果、决定和复核，并释放配额。任务租约只管理执行所有权。案件发生人工变更时，仍需检查当前决定和证据关联，操作建议见[案件与复核](Case-Review.md)。
4. 数据写入和对应审计共用事务。列表走索引和摘要投影，材料正文独立存储，详情单独授权。审计按时间戳与事件 ID 排序，翻页时原样传回游标。

Flyway 迁移位于 core。V10 回填评测摘要，V11 将执行租约投影到独立列，使日常续租无需重写整个运行包，V12 为知识文档建立按范围隔离的版本链。升级和恢复见[部署与运行](Operations.md)。

## 模型能影响什么

v2 的金额由规则与已核实事实计算。可选模型输出要经过结构、引用和证据检查，客户说明来自服务端模板。模型不可用时，确定性结果可能仍然可用，调用方需读取降级原因和决定状态。

单案基准把确定性诊断和赔付判定分开。可选抽取只生成待核线索，可能推动人工检查，不能替代已核实证据。基准政策文件中的分钟取整和路由矩阵只约束该基准，不能外推到 v2 的秒级时间轴。

[架构决策索引](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/adr/README.md) · [v2 契约](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/api/v2.md)
