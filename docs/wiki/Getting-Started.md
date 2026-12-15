# 在本机完成第一次复核

[产品手册](Home.md) / 快速开始

从仓库根目录使用 JDK 17 和 Maven Wrapper。下面的配置关闭在线工作流模型调用，单案基准的模型抽取默认也关闭。无需启动 Ollama 或 Docker。首次构建会下载依赖，测试会在本机启动临时 PostgreSQL 实例。

```bash
./mvnw clean verify
HARNESS_MODE=demo HARNESS_DETERMINISTIC_ONLY=true java -jar harness-api/target/harness-api.jar
```

在浏览器打开 [v2 决策工作台](http://127.0.0.1:8080/workbench/index.html)。默认只监听回环地址。所有 API 都要求 bearer，页面输入框只填令牌本身。下表中的公开身份仅用于合成 demo。

| 令牌 | 可用于 |
| --- | --- |
| `demo-agent-token` | 建案、上传材料、发起分析、跟进处理 |
| `demo-reviewer-token` | 核验他人材料、认领和处理普通复核 |
| `demo-supervisor-token` | 高风险批准、提出人工例外 |
| `demo-admin-token` | 编辑政策和运行配置、评测、查看审计 |
| `demo-publisher-token` | 独立审核发布、创建评测集和发起评测 |

## 用 DEMO-002 走一遍

1. 用 agent 建案，订单号填 `DEMO-002`，投诉选超时 `OVERTIME`。记下案件 ID，避免切换身份后选中同订单的另一张工单。
2. 选择赔付建议 `compensation_suggestion`，等分析结束。在默认演示配置中，权威建议为 20.00 元，达到默认 10.00 元主管审批线，案件进入 `PENDING_REVIEW`，风险为 `HIGH`。
3. 换 supervisor 登录。按订单号找到原案件，先认领，再复核证据、规则和金额，填写理由后批准。应看到 `APPROVED` 与 `NOT_EXECUTED` 同时存在。
4. 由有权限的操作者填写结案理由并关闭。需要存档时使用 [导出接口](API.md)。用 admin 查审计，核对操作人和案件 ID。

想看补证如何改变结论，打开 [单案基准](http://127.0.0.1:8080/index.html)，按[损坏样例](Benchmark.md)操作。它有独立的案件列表。

## 无法继续时

- 登录失败时检查 `GET /api/v2/session`。默认身份仅在 demo 使用。自定义 `HARNESS_DEMO_IDENTITIES` 会替换默认身份，`[]` 会关闭全部默认令牌。
- 修改端口时，把浏览器使用的完整来源（含端口）加入 `HARNESS_BROWSER_ALLOWED_ORIGINS`，同时核对 `HARNESS_BROWSER_ALLOWED_HOSTS`。
- 默认 H2 内存库随进程退出清空。要做重启恢复演练，先按[部署与运行](Operations.md)配置持久数据库。
- 同一人切换角色仍是同一身份。默认只有一个主管，人工例外需要另配一位独立主管才能完整复核。

[下一步，案件与复核](Case-Review.md)
