# Delivery Harness

[English](README.md) · **简体中文** | [Wiki in English](https://github.com/diudiu-tech/delivery-harness/wiki/English) · [中文 Wiki](https://github.com/diudiu-tech/delivery-harness/wiki)

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 3.5](https://img.shields.io/badge/Spring%20Boot-3.5.16-6DB33F?logo=springboot&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Delivery Harness 帮助即时配送团队处理超时、损坏等异常订单。客服收集证据，规则引擎按政策计算赔付建议，另一位审核人复核并决定如何处理。平台记录决定和依据，不直接付款。

[快速开始](#快速开始) · [架构](#架构) · [API 契约](docs/api/v2.md) · [配置](#配置) · [试点运行手册](docs/operations/pilot-runbook.md)

## 从哪里开始

| 目标 | 入口 | 操作指南 |
| --- | --- | --- |
| 建案、核验证据和复核赔付建议 | `/workbench/index.html` · `/api/v2` | [案件与复核](https://github.com/diudiu-tech/delivery-harness/wiki/Case-Review) |
| 评测候选配置并按范围灰度发布 | v2 工作台 | [评测与发布](https://github.com/diudiu-tech/delivery-harness/wiki/Evaluation-and-Release) |
| 观察补证如何改变决定 | `/index.html` · `/api/cases` · 仅限 demo | [单案基准](https://github.com/diudiu-tech/delivery-harness/wiki/Benchmark) |
| 验证旧客户端兼容性 | `/api/v1` · pilot 禁用 | [旧版兼容演示](#旧版兼容演示) |

[产品手册](https://github.com/diudiu-tech/delivery-harness/wiki)包含两个工作台的操作指南。仓库内保留[随代码版本更新的手册](docs/wiki/Home.md)。

## 环境要求

使用 JDK 17 和仓库自带的 Maven Wrapper。首次构建会下载依赖并启动嵌入式 PostgreSQL 测试实例。本地演示使用合成数据和内存 H2，重启后数据清空。无需启动模型服务或 Docker。

## 快速开始

在仓库根目录运行以下命令。全部演示账号及权限见[首次复核指南](https://github.com/diudiu-tech/delivery-harness/wiki/Getting-Started)。

```bash
./mvnw clean verify
HARNESS_MODE=demo HARNESS_DETERMINISTIC_ONLY=true java -jar harness-api/target/harness-api.jar
```

1. 打开 [v2 工作台](http://127.0.0.1:8080/workbench/index.html)，输入 `demo-agent-token`。为 `DEMO-002` 创建超时案件（`OVERTIME`），发起赔付建议，记下案件 ID。
2. 等待案件进入 `PENDING_REVIEW`。默认政策建议赔付 **20.00 元**，超过 10.00 元的主管审批线。
3. 切换到 `demo-supervisor-token`，找到同一案件并认领复核。核对证据、填写理由并批准。案件状态应为 `APPROVED`，付款状态仍为 `NOT_EXECUTED`。

要单独验证补证流程，可用演示客服令牌打开[单案基准](http://127.0.0.1:8080/index.html)。选择 `ORD-IM-DAMAGE-01` 和 `DAMAGED`，再补录 `DAMAGE_LEVEL=FULL`。案件会从等待证据转为升级复核，计算金额为 **48.00 元**。基准使用独立政策，案件与 v2 分开存储。

[组织试点](https://github.com/diudiu-tech/delivery-harness/wiki/Operations)需接入组织身份、持久数据库和只读订单源。扩大使用范围前，先验证权限、数据恢复和业务效果。

### API 入口

```bash
curl -fsS -H 'Authorization: Bearer demo-agent-token' http://127.0.0.1:8080/api/v2/session
```

在另一个终端运行上面的命令，确认当前身份。使用相同凭证访问 `GET /api/v2/openapi` 获取当前契约。[接口示例](https://github.com/diudiu-tech/delivery-harness/wiki/API)包含建案、幂等提交和查询。v2 案件返回顶层视图，版本资源使用记录包装。旧版接口见[兼容演示](#旧版兼容演示)。

### 可选模型与发布制品

使用 Docker Compose 在本机运行 Ollama 时，需为所选模型预留足够内存并单独下载模型权重。

```bash
docker compose up -d ollama
docker compose exec ollama ollama pull qwen2.5:7b
```

设置 `HARNESS_DETERMINISTIC_ONLY=false` 后重启应用，并选择 `deterministic_only=false` 的已发布运行配置。服务地址和主机白名单要求见[模型配置](docs/operations/pilot-runbook.md#4-模型开关预算与质量)。

版本发布提供可执行 JAR 和 SHA-256 校验文件。集成时固定已验证的构建和接口契约。

## 决策与运行约定

### 可信决策语义（破坏性变更）

时间轴保留秒级精度；缺少端点或时间倒序在可信输出中保持未知，不会被当作
零时长或确定的赔付依据。小于一分钟的正向超时也算超时，旧版分钟计数仍为
整数。模型引用会按实际使用的证据与政策快照核验；面向客户的话术由服务端
根据权威决定及复核状态生成。

只有模型不可用而确定性结果仍可用时，响应从 HTTP 502 改为 HTTP 200 +
`DEGRADED`。客户端必须检查执行状态和证据核验结果；缺失政策或事实不会
变成已批准的赔付。赔付方式统一为枚举 ID，退款不得超过已核实可退余额。
旧字段 `suggested_amount` 可能仅为候选金额；缺少确定依据时，
`authoritative_amount` 保持 `null`。审批阈值只使用 `HARNESS_REVIEW_APPROVAL_THRESHOLD` /
`harness.review.approval-threshold`，默认 `10.00`；旧
`harness.compensation.approval-threshold` 属性被替代。
设计取舍见 [ADR-0005](docs/adr/0005-trusted-workflow-output-contract.md)。

### 模型调用边界

模型调用使用一个覆盖上传、响应头、响应体及重试的总截止时间；响应体达到
1 MiB 即停止接收，取消会中断待完成调用。版本化运行绑定最多允许两次重试，
仅限连接/超时及 HTTP 429/502/503/504，且共享原截止时间；旧版调用不重试。
pilot 需要显式设置 `HARNESS_LLM_ALLOWED_HOSTS` 并使用 HTTPS（测试可显式
允许回环 HTTP），不跟随重定向。代码约束保持 system 优先级，可配任务提示词
使用更低优先级。

### 索引存储基础

平台记录和审计使用 JDBC 与 core 模块内的 Flyway 迁移；附件正文与索引元数据
分开存放。读取不提交事务，写入、乐观锁与审计共用事务。审计使用时间戳加事件
ID 排序并在 SQL 中按授权范围分页。默认 H2 仅为内存演示；持久化部署需配置
`HARNESS_DATABASE_URL`、用户名和密码。构建使用嵌入式 PostgreSQL 验证迁移、队列和存储，目标库仍需恢复演练。见 [ADR-0006](docs/adr/0006-indexed-metadata-and-separated-material-content.md)。

### 显式 API 身份（破坏性变更）

所有 `/api/**` 请求均需显式 bearer。本机 demo 提供小角色集合的
`demo-agent-token`、`demo-reviewer-token`、`demo-supervisor-token`、
`demo-admin-token`、`demo-publisher-token`，不会匿名授予全部权限。
`HARNESS_DEMO_IDENTITIES` 留空使用上述公开合成身份，`[]` 关闭默认身份；
demo 还校验明确的 Host/Origin 白名单。

pilot 验证 OIDC JWT 签名、issuer、audience、租户、角色和数据范围，拒绝
演示凭证；已认证 v1 请求返回 410。部署需设置 `HARNESS_OIDC_ISSUER`、
`HARNESS_OIDC_AUDIENCE`、`HARNESS_OIDC_JWK_SET_URI` 及浏览器白名单。
本地签名夹具测试不能代替真实组织 IdP 与授权验收。见
[ADR-0009](docs/adr/0009-oidc-identities-and-local-demo-access.md)。

### 只读订单源

v2 可通过显式 endpoint/host 配置接入 pilot 只读源，10 秒截止时间覆盖响应头
和响应体，接收上限为 1 MB；不重定向，也不在失败时回退合成订单。可退余额
缺失表示未知，零表示明确为零；分精度非法或超过订单金额会拒绝。
demo 继续使用合成夹具。`GET /api/v2/adapters/status` 仅返回源状态元数据，
不查询订单，不返回地址凭证。

### 案件、证据与独立复核

v2 队列在 SQL 分页前应用状态、精确订单/审核人、风险、投诉、城市和站点筛选，
附件正文不进入元数据查询。类型化、有界请求在写入前拒绝非法输入。
案件发起人和决定作者不能认领、批准或被分派自己的复核；旧数据缺少作者时
需重新分析。导出使用 `POST /api/v2/cases/{id}/export` 并写审计回执，GET
返回 405；复核不执行资金。见 [ADR-0007](docs/adr/0007-independent-case-and-decision-reviewers.md)。

### 持久执行队列

v2 分析入队前冻结订单证据和运行输入，使用幂等、容量边界、fence 和总截止时间。
心跳、截止时间和恢复使用独立调度器；完成事务锁定执行记录，避免正常心跳
引起版本冲突。恢复游标在租户与活动任务间按有界 SQL 页推进。
决定作者绑定提交者，复核结果仍为建议且 `NOT_EXECUTED`。见
[ADR-0008](docs/adr/0008-durable-queue-with-independent-schedulers.md)。

### 轻量记录列表

列表在 SQL 中直接读取摘要投影，不加载完整运行快照；记录与摘要在同一事务
更新，V8/V9 负责迁移与历史回填。摘要保留授权所需的政策、知识和证据范围，
不携带提示词或文档正文；详情仍需单独授权读取。见
[ADR-0010](docs/adr/0010-explicit-record-list-projections.md)。

### 版本化政策发布

v2 政策候选会校验统一赔付方式、公式、金额边界、币种和生效时间，创建者
不能发布自己的版本，需另一身份审核发布。已发布规则不可变，demo 默认政策
只在启动时载入，GET 不补种子；pilot 不载入合成政策。列表返回摘要，读取
完整规则需单独授权获取版本详情。政策发布不执行资金。

### 经过审核的知识版本

知识导入生成带数据范围、正文哈希和版本化分块的候选；需另一身份审核发布，
已发布正文不能原地修改。搜索与引用读取保持租户和范围隔离，返回确切版本及
哈希。知识是可能含提示词注入的参考资料，不能改变系统指令或赔付规则。
列表只返回元数据，读取正文需单独授权获取版本详情。

### 冻结运行配置

运行版本冻结政策、知识、模型与任务设置及其哈希。配置作者须与数据集作者、评测发起人和发布者分别独立。每个声明场景默认至少需要 2 条（demo）或 20 条（pilot）已度量且通过的结果。配置及路由支持撤回，详见[评测与发布](docs/wiki/Evaluation-and-Release.md)。pilot 没有已发布版本就拒绝执行，单个运行包上限为 512 KiB。
配置可见性同时检查政策与每份知识范围，宽范围政策不能暴露受限文档。
列表只返回保留授权范围的元数据，完整运行包需单独授权读取。
确定性模式不请求模型服务。

### 可复现结构化评测（评分契约变更）

v2 评测冻结数据集、运行配置与评分器哈希，按期望字段精确评分并对照确定性
基线；缺少标签标记 `NOT_MEASURED`，不能与旧词法评分混作同一口径。
发布门禁核对订单来源和人员分离，盲测期望值仍需独立审核。范围校验覆盖运行知识和
每条样本；进程重启的运行显式失败，并提示使用冻结快照重新评测。
GET 不补种子，合成评测数据只在 demo 启动阶段初始化。
评测结果分页保留样本编号、执行状态、候选与基线评分摘要，包括 NOT_MEASURED
与门禁失败代码；不返回完整证据或执行正文。V10 为已有结果回填这些元数据。

### 核验反馈闭环

结构化反馈绑定案件、决定版本、证据和运行配置；包括详情读取在内，案件范围
校验始终执行。更正需另一身份核验后才能作为评测标签，确认后可关联修复和
通过的冻结回归运行；原始投票不能成为盲测真值。摘要不带更正正文，读取
完整更正使用需授权的 `GET /api/v2/feedback/{id}`。

### 范围内运营指标与审计

运营统计在 SQL 中计数，仅抽取最多 1,000 条执行摘要计算耗时与费用；缺少金额、
币种或价格版本时费用保持未知，不合并不同币种或价格版本。审计使用时间戳加
事件 ID 的不透明游标，在 SQL 中按范围分页。这些是执行观测，不代表决定准确率
或业务效果已经验收。

### 人工建议例外

主管可以提出带依据、有上限的例外建议，但需另一合法主管复核。退款仍需
已核实可退余额，补送金额为零，所有金额受配置上限约束；请求 amount 必须为
JSON 数字。批准仍为建议状态 `NOT_EXECUTED`。五个公开 demo 身份只有一位
主管；完整例外复核需另外配置独立主管身份，不能让同一人自批。
本轮不包含支付渠道、资金台账、回调或实际删除。

### 自动生成的 API 契约

需认证的 `GET /api/v2/openapi` 从实际路由和 DTO 约束生成契约，测试导出
`harness-api/target/generated-api/openapi.v2.json` 并检查路由与 schema 一致。
见 [v2 迁移说明](docs/api/v2.md)，不维护手写 OpenAPI 快照。

### 决策工作台

在配置的回环地址打开 `/workbench/index.html`，显式输入演示凭证。工作台包含
服务端筛选队列、证据、独立复核、政策与知识发布、评测、范围内运营审计及
反馈核验；完整版本通过授权详情获取，不把列表摘要当成正文。凭证仅存内存，
切换身份会取消请求并清除数据与表单。页面使用 textContent、同源静态资源，
没有外部脚本或资金/删除入口。除 Maven 验证外，可运行
`node tools/check-workbench-state.cjs` 验证状态竞态和请求契约。

### 覆盖率验证

core 独立 LINE 覆盖率门槛统一为根 POM 的 `0.70`，正常 `./mvnw clean verify`
会强制执行；API 另生成 `target/site/jacoco-aggregate/` 跨模块报告。两份报告
分母不同，不能混作同一质量指标，更不能据此宣称生产就绪。见
[CONTRIBUTING](CONTRIBUTING.md)。

### 产品评审与运行手册

[PRD](docs/prd/delivery-harness-product-prd.md) 保持独立文档 PR #36 的联合评审提案状态。
另见[实现与验收映射](docs/implementation/delivery-harness-prd-implementation.md)、
[v2 契约说明](docs/api/v2.md)和[试点运行手册](docs/operations/pilot-runbook.md)。
M1–M3 代码验证与真实 IdP、源、PostgreSQL 和业务效果验收分开；FR-14 资金执行
及实际留存删除在 M2 后另立项。草稿 PR 不构成合并或上线授权。

### v0.3 harness 基准（仅 demo）

确定性单 Case 基准与平台并存，只在非 pilot 模式下注册（`@BenchmarkApi`）。它的
Case 存放在无范围隔离的有界 `InMemoryCaseStore`，没有租户与城市/站点校验，
`operator_id` 由调用方传入（`unauthenticated_operator_id`）。带范围的生产 Case
仍走 `/api/v2`。

- **三值证据**：基于 `sealed interface EvidenceValue<T>`（`Known` / `Unknown` /
  `Invalid`）的闭环 `EV-*` 快照，规范化 SHA-256 哈希（见 [ADR-0012](docs/adr/0012-three-valued-evidence-ledger-and-deterministic-snapshots.md)）。
- **单一真源 `PolicyBundle`**：`policy-v1.0.0.json` 启动即校验，承载基准使用的
  区间、阈值与路由矩阵（见 [ADR-0013](docs/adr/0013-single-source-policy-bundle.md)），
  与 `/api/v2/policies` 下的平台版本化政策相互独立。
- **确定性残差归因**：5 个候选延误因子，显式输出 `MULTI_FACTOR` / `UNDETERMINED`，
  不自动定责。
- **最小概率面**：可选抽取默认关闭（`harness.llm.extraction.enabled=false`），只产出
  待核实的 `ClaimedFact`，由 `ClaimVerifier` 确定性校验，且永不传入
  `SingleSourcePolicyEngine`（见 [ADR-0011](docs/adr/0011-minimum-probabilistic-surface-and-unidirectional-routing.md)）。
- **接口**：`/api/cases`、`/api/policies/active`，启用 `demo` profile 时另有
  `/api/demo/fixtures`。与所有 `/api/**` 一样需要显式 demo bearer token。
- **单 Case 页面**：`/index.html` 用密码框输入 bearer token，仅保存在页面内存中，
  在平台 CSP 下以文本节点渲染。

对真实模型运行冻结 IM 语料消融（`@Tag("live-llm")`，离线 CI 排除）：

```bash
HARNESS_LLM_ENDPOINT=http://localhost:11434 \
HARNESS_LLM_MODEL=qwen2.5:7b \
./mvnw -pl harness-core test -Dgroups=live-llm -Dtest=LiveLlmAblationReportTest
```

报告输出到 `harness-core/target/ablation-live-report.md`。只有当模型在留出集上的 F1
超过 `RegexSignalBaseline` 且豁免类信号误报为零时，才考虑启用抽取
（ADR-0011 退出条款）。

## 架构

```mermaid
flowchart LR
    UI["v2 workbench"] --> API["Spring MVC / bearer / scope"]
    API --> Cases["Cases and evidence"]
    Cases --> Source["Read-only orders"]
    API --> Queue["Durable executions"]
    Config["Versioned runtime"] --> Queue
    Queue --> Workflow["Timeline and rule engine"]
    Workflow --> Review["Independent review"]
    Workflow --> Model["Optional model"]
    Review --> Eval["Feedback and evaluation"]
    Eval --> Config
    Cases --> Store[("JDBC / Flyway")]
    Queue --> Store
    Review --> Store
    Demo["Single-case demo"] --> Bench["Evidence and policy bundle"]
    Bench --> Memory[("In-memory cases")]
```

详见[架构与数据流](https://github.com/diudiu-tech/delivery-harness/wiki/Architecture)及[模块划分决策](docs/adr/0004-three-maven-modules-instead-of-nine.md)。

## 模块说明

| 模块 | 实际职责 |
| --- | --- |
| `harness-common` | DTO、异常、JSON/文本工具和 Trace 上下文。无内部依赖。 |
| `harness-core` | v2 案件、队列、评测、版本与存储，工作流、工具和模型调用，以及独立单案基准。 |
| `harness-api` | Spring Boot 入口、认证、请求校验、HTTP 接口、两个工作台与契约生成。 |
| `llm-inference` | 可选的 Ollama 容器定义和冒烟测试。 |

## 配置

OIDC、数据库和订单源接入详见[试点配置](docs/operations/pilot-runbook.md)。

参照 [`.env.example`](.env.example) 在启动前设置环境变量。应用不会自动加载 `.env` 文件。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HARNESS_MODE` | `demo` | 组织试点使用 `pilot`，接入组织身份和指定订单源 |
| `HARNESS_DATABASE_URL` | 内存 H2 | 存储 v2 业务数据及审计事件的 JDBC 地址 |
| `HARNESS_DETERMINISTIC_ONLY` | `false` | 设为 `true` 关闭工作流模型调用。默认 demo 运行配置也会独立关闭模型调用 |
| `HARNESS_REVIEW_APPROVAL_THRESHOLD` | `10.00` | 对应 v2 主管审批线 `harness.review.approval-threshold` |
| `HARNESS_PUBLISH_MIN_SAMPLES_PER_SCENARIO` | demo 为 2，pilot 为 20 | 每个声明场景至少需要的已度量且通过的结果数 |
| `SERVER_ADDRESS` | `127.0.0.1` | 绑定地址；仅在有意隔离的远程/容器部署中显式设为 `0.0.0.0` |
| `SERVER_PORT` | `8080` | API 端口 |
| `HARNESS_LLM_ENDPOINT` | `http://localhost:11434` | OpenAI 兼容服务地址 |
| `HARNESS_LLM_MODEL` | `qwen2.5:7b` | 默认模型名 |
| `HARNESS_LLM_API_KEY` | 空 | 可选 Bearer Token，禁止提交真实值 |
| `HARNESS_LLM_TIMEOUT_SECONDS` | `120` | 单次模型调用的总时限（秒），包含响应体读取和重试 |
| `HARNESS_MAX_COMPENSATION_AMOUNT` | `50.0` | 建议式赔付金额上限检查 |

以下 Spring 配置项可在 `application.yml` 或 `--property=value` 中设置：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `harness.review.approval-threshold` | `10.0` | v2 建议金额达到该值时按高风险处理，批准需主管权限 |
| `harness.knowledge.seed.enabled` | `true` | 启动时载入合成规则库与案例库 |
| `harness.eval.seed.enabled` | `true` | 启动时载入初始评测用例 |
| `harness.observe.max-traces` | `500` | 内存 Trace 环形缓冲容量 |
| `harness.observe.max-feedback` | `1000` | 内存反馈记录上限 |
| `harness.observe.max-tool-invocations` | `2000` | 最近工具调用记录上限 |
| `harness.eval.max-cases` | `1000` | 内存评测用例上限 |
| `harness.eval.max-runs` | `200` | 内存保留的评测运行上限 |
| `harness.knowledge.max-documents` | `1000` | 内存知识文档上限 |
| `harness.knowledge.max-chunks` | `5000` | 内存知识切片上限 |

安装模型后可运行冒烟测试：

```bash
HARNESS_LLM_MODEL=qwen2.5:7b ./llm-inference/smoke-test.sh
```

## 测试

```bash
./mvnw clean verify
```

单元及 API 回归测试覆盖两条工作流。两条工作流都有基于桩模型传输层的端到端覆盖，因此测试不依赖 Ollama 和 Docker。其中最关键的一条是 `buildsDifferentEvidenceForDifferentOrders`：它断言两个不同订单会产生两份不同的 Prompt——其余所有度量都建立在这个性质之上。CI 会在每次 Push 和 Pull Request 上运行同样的 Maven 校验。

## 安全与数据处理

- 所有 API 都需显式 bearer，v2 业务资源另校验租户、角色及数据范围；匿名失败采用有界限流。组织授权与生产配额仍需部署验收。
- demo 仅使用合成数据。pilot 凭证和个人数据不得进入源码仓库。
- 导入的知识内容会影响 Prompt，应将知识导入视为 Prompt Injection 信任边界。
- 建议式检查器只识别少量短语和金额条件，不是完整策略引擎。
- 旧内存组件仍为有界演示存储；v2 审计和记录使用配置的数据库，备份及生命周期治理需部署验收。实际留存删除在 M2 后另立项目。
- 报告漏洞或部署衍生项目之前，请阅读 [SECURITY.md](SECURITY.md)。

## 已知限制

- demo 默认工具返回合成数据；pilot 提供有界只读订单适配器。ETA/运力仍为参考夹具，不能证明历史责任；真实源需单独验收。
- 检索是词法命中率，不是语义检索。中文按空白和标点切分而非分词，召回取决于查询与规则是否共享同一短语（见 [ADR-0003](docs/adr/0003-no-vector-retrieval-at-this-corpus-size.md)）。
- v2 案件、快照、复核、版本、评测、反馈和审计使用 JDBC；默认 H2 在内存，重启会丢失，需配置并验收持久库。旧 v1 知识、评测及 Trace 仍在内存。
- 旧 v1 评分为词法口径；v2 使用版本化精确字段期望与 NOT_MEASURED。合成回归不能证明业务准确率，仍需独立标注的真实流量。
- 旧 v1 的 modelVersion/promptVersion 仅为元数据；v2 冻结实际运行配置与哈希。实际供应商/模型版本及价格仍需单独验收。
- `needs_human_review` 与 `approval_required` 由 Guardrail 结果、解析是否成功、模型置信度和是否与基线一致推导得出。这是「如实报告」而非「授权」：系统不执行任何付款。
- Guardrail 会在工作流步骤和最终输出中返回通过/失败，但不能替代人工复核。
- JDBC/Flyway 已提供平台存储基础；旧版工作流知识、评测及 Trace 仍在内存。配置 PostgreSQL 后仍需单独验证迁移与恢复。

## 后续计划

- 验收组织 IdP 接入、撤权、密钥轮换及生产请求配额。
- 用版本化 Adapter 和契约测试替换 Mock 工具。
- 验证真实 PostgreSQL 迁移、执行计划、并发、备份与恢复。
- 治理长期 Trace、反馈与审计存储；实际留存删除在 M2 后独立设计。
- 根据经批准的真实源契约验收类型化输出、政策控制与脱敏。
- 用真实异常单构建标注评测集，度量 top-1 归因准确率并与确定性基线对比。若模型跑不赢基线，它就不该留在归因链路上。
- 验证实际部署升级时的可复现性与供应商/模型版本固定。
- 度量人工处理时长的前后差值。没有这个数，系统无法证明自己节省了什么。
- 在当前语料规模下，Embedding 与向量检索**刻意不在** Roadmap 上；重新开启的条件见 [ADR-0003](docs/adr/0003-no-vector-retrieval-at-this-corpus-size.md)。

## 旧版兼容演示

以下 v1 接口仅用于本机兼容验证。pilot 请使用 v2。

异常订单分析：

```bash
curl --fail-with-body \
  -H 'Authorization: Bearer demo-agent-token' \
  --request POST \
  --header 'Content-Type: application/json' \
  --data '{"order_id":"DEMO-001"}' \
  http://localhost:8080/api/v1/analyze/abnormal-order
```

赔付建议：

```bash
curl --fail-with-body \
  -H 'Authorization: Bearer demo-agent-token' \
  --request POST \
  --header 'Content-Type: application/json' \
  --data '{"order_id":"DEMO-002","complaint_type":"OVERTIME"}' \
  http://localhost:8080/api/v1/analyze/compensation
```

对于 `DAMAGED` 投诉，请传入 `"damage_level":"FULL"` 或
`"damage_level":"PARTIAL"`。证据不足时，权威金额保持未知并交人工复核；赔付金额始终由规则引擎决定，模型不能改写。

以下是 v1 分析响应的部分字段。

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "executionId": "...",
    "traceId": "...",
    "status": "SUCCESS",
    "steps": []
  },
  "traceId": "..."
}
```

同一个 Trace ID 也会写入 `X-Trace-Id` 响应头。

### v1 接口一览

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `POST` | `/api/v1/analyze/abnormal-order` | 执行异常订单分析 |
| `POST` | `/api/v1/analyze/compensation` | 生成赔付建议 |
| `POST` | `/api/v1/knowledge/ingest` | 导入并切分内存文档 |
| `POST` | `/api/v1/knowledge/search` | 检索内存规则、文档和案例 |
| `POST` | `/api/v1/eval/cases` | 添加内存评测 Case |
| `GET` | `/api/v1/eval/cases` | 查询评测 Case |
| `POST` | `/api/v1/eval/run` | 同步运行选定 Case |
| `GET` | `/api/v1/eval/run/{runId}` | 查询评测运行 |
| `GET` | `/api/v1/eval/run/{runId}/results` | 查询评测结果 |
| `GET` | `/api/v1/observe/trace/{traceId}` | 查询已记录的 Trace（如有数据） |
| `GET` | `/api/v1/observe/traces` | 查询 Trace 列表（如有数据） |
| `GET` | `/api/v1/observe/metrics` | 查询内存指标（如有数据） |
| `POST` | `/api/v1/observe/feedback` | 在内存中保存反馈 |
| `GET` | `/api/v1/observe/feedback` | 查询内存反馈 |

## 参与贡献

欢迎贡献。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，遵守[行为准则](CODE_OF_CONDUCT.md)，安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。

## 许可证

源代码使用 [MIT License](LICENSE)。单独下载的模型权重和第三方服务遵循各自许可证，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
