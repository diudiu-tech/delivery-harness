# Delivery Harness field guide

[中文首页](Home.md) · [Repository overview](../../README.md)

Delivery Harness helps operations teams investigate delivery exceptions, calculate policy-based compensation suggestions and record independent reviews. The scoped v2 workbench is the entry point for teams. A separate single-case benchmark lets developers inspect how evidence changes a decision.

## Try it locally

Use JDK 17 from the repository root. Verification starts an embedded PostgreSQL instance. The following demo uses synthetic orders and an in-memory H2 database. It needs no model server.

```bash
./mvnw clean verify
HARNESS_MODE=demo HARNESS_DETERMINISTIC_ONLY=true java -jar harness-api/target/harness-api.jar
```

- **Team workflow.** Open [the v2 workbench](http://127.0.0.1:8080/workbench/index.html). Connect with `demo-agent-token`, create `DEMO-002` with complaint `OVERTIME` and request a compensation suggestion. The default rules produce CNY 20.00 and high risk. Switch to `demo-supervisor-token`, find the same case, claim the review and check the evidence before approving. Expect `APPROVED` and `NOT_EXECUTED`. The platform never sends funds.
- **Single-case benchmark.** Open [the benchmark](http://127.0.0.1:8080/index.html) with a demo bearer. Try `ORD-IM-DAMAGE-01` with `DAMAGED`. Attesting `DAMAGE_LEVEL=FULL` creates a new assessment and escalates the CNY 48.00 result. For `ORD-OVERCAP-01`, full damage produces a calculated CNY 64.00 with no actionable amount. The benchmark uses its own policy bundle and unscoped memory store. Its operator label is supplied by the caller. Pilot does not register these APIs.

## Integrate and operate

Use `GET /api/v2/session` to verify identity and `GET /api/v2/openapi` to retrieve the contract. Create a case, submit its current version to `POST /api/v2/executions` with an idempotency key and poll the returned status URL. Check the decision and evidence even on successful execution. Wait for active analysis to finish before proposing a manual exception. On a version conflict, re-read the case before taking further action.

Pilot uses signed OIDC tokens, scoped access, a read-only order adapter and a configured persistent database. Prepare policy and knowledge versions, evaluate the candidate and publish an explicit route. The default minimum is 20 measured passing samples per declared scenario in pilot and two in demo. Dataset author, run initiator and publisher must each differ from the configuration author. Independently check label provenance, compensation method and review requirements before release.

The [v2 contract](../api/v2.md) describes publication, withdrawal and error handling. The [operations runbook](../operations/pilot-runbook.md) covers deployment and recovery. The [architecture decisions](../adr/README.md) explain policy ownership, evidence and storage. The Chinese guides include [working API examples](API.md), [release checks](Evaluation-and-Release.md) and [benchmark fixtures](Benchmark.md).
