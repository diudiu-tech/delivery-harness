# 用单案基准验证决定依据

[产品手册](Home.md) / 单案基准

在 demo 中打开 [单案工作台](http://127.0.0.1:8080/index.html)，用 `demo-agent-token` 连接，选择合成订单和投诉类型。该页面调用 `/api/cases`，建案时同步生成一次评估。可以从 `GET /api/demo/fixtures` 获取 13 个可选订单。

## 先试三张单

| 订单和投诉 | 操作 | 应观察到的结果 |
| --- | --- | --- |
| `ORD-MERCHANT-01` / `OVERTIME` | 直接建案 | 18 分钟，命中 `COMP-002`，建议 5.00 元优惠券，等待人工决定 |
| `ORD-IM-DAMAGE-01` / `DAMAGED` | 先看缺失项，再人工补录 `DAMAGE_LEVEL=FULL` | 初始等待证据，补录后新增一次评估，金额 48.00 元，升级复核 |
| `ORD-OVERCAP-01` / `DAMAGED` | 补录全损 | 计算值 64.00 元，超过 50.00 元上限，返回 `EXCEEDS_CAP_ESCALATE`，没有可直接采用的金额 |

还可用 `ORD-ONTIME-01` 对照已知零金额，用 `ORD-MISSING-TS-01` 和 `ORD-CORRUPT-TS-01` 查看事实缺失与无效的差别。上述结果对应内置政策 `policy-v1.0.0`，不适用于租户自行发布的 v2 政策。

## 从证据读到处置

1. 看快照。每条 `EV-*` 证据区分已知、未知和无效。对照 `snapshotHash` 与 `policyHash` 判断两次评估是否使用相同输入和规则。人工补录追加新快照及运行，保留旧记录。
2. 看诊断。调度、到店、商户备餐、天气和剩余路途耗时分别计算。多个因素接近时可给出 `MULTI_FACTOR`，证据不足时可给出 `UNDETERMINED`。耗时偏差不能直接用来分配责任。
3. 看政策结论。区分符合、不符合、待补证、超限升级、无适用政策、超出业务范围。先看缺失和过期字段，再读 `calculatedAmount` 与 `actionableAmount`。后者缺失时不能把计算值当成已获准的金额。
4. 看人工记录。决定绑定最新 `run_id` 与 `expected_case_version`。改判要给原因码，超上限批准还需要 `exception_reason`。正金额批准进入 `APPROVED_PENDING_EXECUTION`。登记外部回执后才生成已办理话术并关闭。重开会启动新评估。

基准的文本抽取默认关闭。启用后，模型只能提供待核线索，校验器检查出处，规则引擎不接收模型给出的定价。带风险的文本可能直接跳过抽取。测试答案单独放在测试资源中。

## 与 v2 的区别

所有 API 仍需 bearer。基准中另填的 `operator_id` 是演示标记，不能证明操作者身份。案件存放在有界内存中，不按租户和站点隔离，重启后消失。pilot 不注册基准接口。多人处理、独立审批与审计请使用 [v2 工作台](Case-Review.md)。

[查看基准政策](https://github.com/diudiu-tech/delivery-harness/blob/main/harness-core/src/main/resources/policy/policy-v1.0.0.json) · [测试样例与期望](https://github.com/diudiu-tech/delivery-harness/blob/main/harness-core/src/test/resources/eval/labels.json)
