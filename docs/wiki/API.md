# v2 接口集成

[产品手册](Home.md) / API

接口前缀为 `/api/v2`。使用 bearer 请求 `GET /api/v2/openapi` 获取运行实例生成的 OpenAPI 3.1 契约。构建测试也会生成 `harness-api/target/generated-api/openapi.v2.json`。以下示例使用本机 demo、curl 和 jq。

## 从建案到查询决定

```bash
base=http://127.0.0.1:8080/api/v2
auth='Authorization: Bearer demo-agent-token'
curl -fsS -H "$auth" "$base/session" | jq .
ticket=$(curl -fsS -H "$auth" -H 'Content-Type: application/json' \
  -d '{"order_id":"DEMO-002","complaint_type":"OVERTIME"}' "$base/cases")
case_id=$(jq -er .id <<<"$ticket")
body=$(jq -c '{case_id:.id,expected_case_version:.version,scenario:"compensation_suggestion"}' <<<"$ticket")
job=$(curl -fsS -H "$auth" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: ${case_id}-analysis-1" -d "$body" "$base/executions")
job_id=$(jq -er .execution_id <<<"$job")
for attempt in {1..25}; do
  status=$(curl -fsS --max-time 5 -H "$auth" "$base/executions/$job_id" | jq -er .execution_status) || break
  echo "$status"
  case "$status" in
    QUEUED|RUNNING) sleep 1 ;;
    *) break ;;
  esac
done
```

使用 Bash 运行。建案返回 201 和顶层 `id`、`version`。提交分析返回 202。上例最多查询 25 次。若仍在排队或运行，保留任务 ID，稍后继续查询。看到 `SUCCESS` 或 `DEGRADED` 后再读取案件。

```bash
curl -fsS -H "$auth" "$base/cases/$case_id" | \
  jq '{status,risk_level,decision,review,evidence_snapshot_id}'
```

执行请求超时可用原键和完全相同的正文重试。相同键更换正文会冲突。不要为重试重新建案。案件、执行和审计列表用 `cursor`，质量列表用 `next_cursor`。版本资源常用 `id/version/data` 包装，列表摘要不包含完整正文。

## 常用操作

下表路径相对于 `/api/v2`。大括号替换为对应资源 ID。不要把案件版本、决定版本和复核版本混用。

| 请求 | 使用规则 |
| --- | --- |
| `GET /cases` | 可按订单、投诉、状态、风险、审核人、城市、站点筛选 |
| `POST /cases/{id}/evidence` | 提交文件哈希、类型、字节数及内容或 HTTPS 引用 |
| `POST /materials/{id}/review` | 提交材料版本、理由及 `VERIFY` 或 `REJECT` |
| `POST /executions/{id}/cancel` | 取消后重新读取任务和案件，确认最终状态 |
| `POST /reviews/{id}/claim` | 传入复核记录的 `expected_version`，认领后重新读取版本 |
| `POST /reviews/{id}/actions` | 传入 `action`、`reason`、`expected_version`、`decision_id`、`decision_version` 和 `evidence_snapshot_id`，转派另传 `target_user_id` |
| `POST /cases/{id}/close` | 提交案件的 `expected_version`、理由和可选外部凭证 |
| `POST /cases/{id}/export` | 返回脱敏详情并写审计，GET 返回 405 |
| `GET /eval/runs/{id}/results` | 读取样本编号、执行状态、候选和基线评分摘要 |
| `GET /audit-events` | 审计员或管理员按授权范围读取，游标保持原样 |

## 错误处理

400 检查字段和 JSON 类型。401 检查令牌。403 检查角色、职责分离及浏览器来源。404 也可能表示资源超出可见范围。409 先刷新版本和关联证据。422 读取具体业务错误码。429 降低速率并保留原请求键。上游失败时保留 trace ID，不要用合成订单代替真实源。

旧 `/api/v1` 仅供兼容演示，pilot 对已认证的 v1 请求返回 410。`/api/cases` 是[单案基准](Benchmark.md)，使用独立的响应结构。接入业务系统请按 [v2 迁移说明](https://github.com/diudiu-tech/delivery-harness/blob/main/docs/api/v2.md) 实施。
