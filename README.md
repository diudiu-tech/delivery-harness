# Delivery Harness

**English** · [简体中文](README.zh-CN.md) | [Wiki in English](https://github.com/diudiu-tech/delivery-harness/wiki/English) · [中文 Wiki](https://github.com/diudiu-tech/delivery-harness/wiki)

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 3.5](https://img.shields.io/badge/Spring%20Boot-3.5.16-6DB33F?logo=springboot&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Delivery Harness helps delivery teams investigate late or damaged orders and review compensation suggestions. Agents gather evidence, rules calculate a suggested amount, and an independent reviewer decides how to proceed. The platform records the decision and its supporting evidence. It does not issue payments.

[Quick start](#quick-start) · [Architecture](#architecture) · [API contract](docs/api/v2.md) · [Configuration](#configuration) · [Pilot runbook](docs/operations/pilot-runbook.md)

## Choose a workflow

| Goal | Entry point | Guide |
| --- | --- | --- |
| Open a case, verify evidence and review a suggestion | `/workbench/index.html` · `/api/v2` | [Case review](https://github.com/diudiu-tech/delivery-harness/wiki/Case-Review) |
| Evaluate a configuration and roll it out by scope | v2 workbench | [Evaluation and release](https://github.com/diudiu-tech/delivery-harness/wiki/Evaluation-and-Release) |
| Explore how new evidence changes a decision | `/index.html` · `/api/cases` · demo only | [Single-case benchmark](https://github.com/diudiu-tech/delivery-harness/wiki/Benchmark) |
| Test a legacy client | `/api/v1` · disabled in pilot | [Legacy demo](#legacy-demo) |

The [English guide](https://github.com/diudiu-tech/delivery-harness/wiki/English) covers both workbenches. The detailed Wiki pages are in Chinese. A [versioned copy](docs/wiki/English.md) is included in this repository.

## Prerequisites

Use JDK 17 and the included Maven Wrapper. The first build downloads dependencies and runs an embedded PostgreSQL test instance. The local demo uses synthetic data and an in-memory H2 database that resets on restart. No model server or Docker daemon is needed.

## Quick start

Run these commands from the repository root. For the full list of demo accounts, see [Getting started](https://github.com/diudiu-tech/delivery-harness/wiki/Getting-Started).

```bash
./mvnw clean verify
HARNESS_MODE=demo HARNESS_DETERMINISTIC_ONLY=true java -jar harness-api/target/harness-api.jar
```

1. Open the [v2 workbench](http://127.0.0.1:8080/workbench/index.html) and enter `demo-agent-token`. Create an `OVERTIME` case for `DEMO-002` and request a compensation suggestion. Save the case ID.
2. Wait for `PENDING_REVIEW`. The default policy suggests **CNY 20.00**, above the CNY 10.00 supervisor threshold.
3. Switch to `demo-supervisor-token`, find the same case and claim the review. Check the evidence and approve with a reason. Expect `APPROVED` and payment status `NOT_EXECUTED`.

For a separate experiment, open the [single-case benchmark](http://127.0.0.1:8080/index.html) with the demo agent token. Select `ORD-IM-DAMAGE-01` and `DAMAGED`, then attest `DAMAGE_LEVEL=FULL`. The case moves from missing evidence to escalation with a calculated amount of **CNY 48.00**. The benchmark has its own policy and case store.

For a [pilot](https://github.com/diudiu-tech/delivery-harness/wiki/Operations), connect organizational identity, a persistent database and a read-only order source. Verify access, recovery and business outcomes before expanding use.

### API entry points

```bash
curl -fsS -H 'Authorization: Bearer demo-agent-token' http://127.0.0.1:8080/api/v2/session
```

Run the command above in a second terminal to verify the current identity. Request `GET /api/v2/openapi` with the same bearer for the current contract. The [API examples](https://github.com/diudiu-tech/delivery-harness/wiki/API) cover case creation, idempotent submission and polling. Cases return top-level views, while versioned resources use record envelopes. See [legacy demo](#legacy-demo) for v1 clients.

### Optional model and release artifacts

To run Ollama locally with Docker Compose, download the model separately. Allow enough memory for the selected model.

```bash
docker compose up -d ollama
docker compose exec ollama ollama pull qwen2.5:7b
```

Restart with `HARNESS_DETERMINISTIC_ONLY=false` and select a published runtime with `deterministic_only=false`. See the [model setup](docs/operations/pilot-runbook.md#4-模型开关预算与质量) for endpoint and host requirements.

Tagged releases provide a runnable JAR and SHA-256 checksum. Pin a verified build and its API contract when integrating.

## Decision and runtime behavior

### Trusted decision semantics (breaking changes)

Timeline calculations retain seconds. Missing endpoints and reversed timestamps
remain unknown in the trusted output; they cannot establish a zero-duration leg
or compensation eligibility. Positive subminute delays count as late; legacy
minute counters remain integers. Model citations are checked against the exact
evidence and policy snapshot. Customer messages are generated by the server
from the authoritative decision and review state.

When only the model is unavailable, a usable deterministic result returns HTTP
200 with `DEGRADED` instead of HTTP 502. Clients must inspect status and evidence
validation; missing policy or facts never become an approved compensation.
Compensation methods use canonical enum IDs, and refund amounts cannot exceed
the verified refundable balance. Legacy `suggested_amount` may remain a candidate;
`authoritative_amount` stays null until the required facts establish a decision.
Configure the single approval threshold with
`HARNESS_REVIEW_APPROVAL_THRESHOLD` / `harness.review.approval-threshold` (default
`10.00`); the old `harness.compensation.approval-threshold` property is replaced.
See [ADR-0005](docs/adr/0005-trusted-workflow-output-contract.md).

### Model call boundary

A model call has one deadline covering upload, headers, response body and retries.
Response bytes stop at 1 MiB; cancellation interrupts pending calls. Versioned
runtime bindings permit at most two retries for connection/timeout failures and
HTTP 429/502/503/504, within the original deadline; legacy calls do not retry.
Pilot requires an explicit `HARNESS_LLM_ALLOWED_HOSTS` allowlist and HTTPS
(explicit loopback HTTP is allowed for tests). Redirects are rejected. Code-owned
constraints remain system messages; configurable task prompts have lower priority.

### Indexed storage foundation

Platform records and audit events use JDBC and core-owned Flyway migrations.
Material bodies are separated from indexed metadata. Read helpers do not commit;
writes and audit events share one transaction with optimistic version checks.
Audit ordering uses timestamps and event IDs, with scoped SQL pagination.
The default H2 database is an in-memory demonstration; configure
`HARNESS_DATABASE_URL`, username and password for a durable deployment.
Embedded PostgreSQL tests cover migrations, storage and queue execution. Verify recovery against the target database. See [ADR-0006](docs/adr/0006-indexed-metadata-and-separated-material-content.md).

### Explicit API identity (breaking change)

Every `/api/**` request needs an explicit bearer. Local demo offers
`demo-agent-token`, `demo-reviewer-token`, `demo-supervisor-token`,
`demo-admin-token` and `demo-publisher-token` with separate roles. Blank
`HARNESS_DEMO_IDENTITIES` selects these public synthetic identities; `[]`
disables them. Demo also checks literal Host/Origin allowlists.

Pilot uses signed OIDC JWTs with issuer, audience, tenant, role and scope
validation; it rejects demo credentials and returns 410 for authenticated v1
requests. Configure `HARNESS_OIDC_ISSUER`, `HARNESS_OIDC_AUDIENCE`,
`HARNESS_OIDC_JWK_SET_URI` and the browser allowlists for your deployment.
Local JWT tests do not certify your IdP integration or permission grants.
See [ADR-0009](docs/adr/0009-oidc-identities-and-local-demo-access.md).

### Read-only order source

V2 can use a read-only pilot adapter with explicit endpoint/host configuration.
Its ten-second deadline covers response headers and body, with a 1 MB streaming
limit and no redirects or synthetic fallback. Refundable balance is explicit:
missing is unknown, zero is a known zero, and invalid precision or excess over
order amount is rejected. Local demo continues to use synthetic fixtures.
`GET /api/v2/adapters/status` returns metadata without probing orders or secrets.

### Cases, evidence and independent review

V2 case queues apply status, exact order/assignee, risk, complaint, city and
station filters in SQL before pagination. Material bodies remain separate from
metadata. Typed bounded requests reject invalid input before writes.
Case creators and decision authors cannot claim, approve or receive their own
review; missing legacy authorship requires a fresh analysis. Export uses
`POST /api/v2/cases/{id}/export`, records an audit receipt and executes no payment;
GET returns 405. See [ADR-0007](docs/adr/0007-independent-case-and-decision-reviewers.md).

### Durable execution queue

V2 analysis freezes order evidence and runtime inputs before enqueueing.
Idempotency, bounded capacity, fencing and absolute deadlines guard durable
execution state. Heartbeat, deadline and recovery schedulers are independent;
completion locks the execution row to avoid normal heartbeat conflicts.
Recovery advances a bounded global cursor across tenants and active tasks.
Decisions record the submitting identity and remain advisory, NOT_EXECUTED.
See [ADR-0008](docs/adr/0008-durable-queue-with-independent-schedulers.md).

### Lightweight record lists

Record list queries read explicit metadata projections rather than frozen
runtime bundles. Updates persist the full record and its summary atomically;
V8/V9 migrate and backfill existing rows. Summary projections preserve the
policy, knowledge and evidence scopes needed for authorization, and exclude
prompt/document bodies. Details require separate authorized reads. See
[ADR-0010](docs/adr/0010-explicit-record-list-projections.md).

### Versioned policy publication

V2 policy candidates validate canonical compensation methods, formulas,
amount bounds, currency and effective windows. Publication requires another
identity; the creator cannot publish their own version. Published rules are
immutable, and demo defaults are seeded at startup rather than GET requests.
Pilot starts without synthetic policy seeds. Policy lists use summaries;
fetch an authorized version detail to read its rules. This workflow authorizes
advisory policy use and executes no funds.

### Reviewed knowledge versions

Knowledge ingestion creates scoped candidates with content hashes and versioned
chunks. Another identity validates publication; published content cannot be
edited in place. Search/citation reads preserve tenant and scope boundaries and
return exact version/hash references. Knowledge is prompt-injection-sensitive
reference data, never authority to change system instructions or payment rules.
Lists contain metadata; authorized version details contain the source text.

### Frozen runtime configurations

Runtime versions freeze policy/knowledge/model/task settings and their hashes.
Publication requires an independent identity and matching passing evaluation
evidence on a gate-eligible, server-derived dataset whose author and evaluation
initiator also differ from the config author (see the
[v2 API notes](docs/api/v2.md#runtime-publication-gate)). The default minimum per declared scenario is two measured passing results in demo
and 20 in pilot. Published configs and routes can be withdrawn. Pilot execution fails closed without a published version. One bundle
is limited to 512 KiB. Configuration visibility includes every embedded knowledge
scope as well as policy scope; a broad policy cannot expose a restricted document.
Lists return scope-preserving metadata, and authorized detail reads return the
full immutable bundle. Deterministic mode requires no provider request.

### Reproducible structured evaluation (breaking score contract)

V2 evaluations freeze datasets, runtime bundles and scorer hashes, compare
exact expected fields against a deterministic baseline, and mark missing labels
NOT_MEASURED. These scores must not be compared with legacy lexical scores.
Review blind labels independently. The gate checks evidence provenance and author separation, but does not certify each expected value. Scope checks cover runtime knowledge and every sample.
Restarted runs fail explicitly with frozen-snapshot retry guidance. GET does not
seed defaults; synthetic evaluation datasets are initialized only in demo startup.
Result pages preserve sample IDs, execution status and both candidate/baseline
score summaries, including NOT_MEASURED and gate failure codes. They omit full
evidence and execution bodies; V10 backfills this metadata for existing results.

### Verified feedback lifecycle

Structured feedback binds the exact case, decision version, evidence and
runtime. Case scope authorization is unconditional, including detail reads.
Another identity verifies a correction before it can become an evaluation
label. Confirmed feedback can link a fix and a passing frozen regression run;
raw votes never become blind-set ground truth. List summaries omit corrections;
`GET /api/v2/feedback/{id}` requires authorization to view the full correction.

### Scoped operations and audit

Operations metrics count scoped rows in SQL and sample at most 1,000 explicit
execution summaries for latency/cost. Costs remain unknown unless amount,
currency and price version are all known; different groups are never combined.
Audit uses an opaque timestamp/event-ID cursor with SQL scope filtering.
These are execution observations, not decision-accuracy or business-effect claims.

### Advisory exceptions

A supervisor may propose a bounded, evidenced exception; another authorized
supervisor must review it. REFUND still needs verified refundable balance,
nonmonetary RESEND uses zero and all amounts respect the configured ceiling.
The typed amount is a JSON number. Approval remains advisory/NOT_EXECUTED.
The five public demo identities include one supervisor; a complete exception
review needs a second separately configured supervisor identity, as in pilot.
No payment channel, ledger, callback or irreversible deletion is included.

### Generated API contract

Authenticated `GET /api/v2/openapi` generates the contract from real routes and
DTO constraints; tests export `harness-api/target/generated-api/openapi.v2.json`
and check route/schema consistency. See [v2 migration notes](docs/api/v2.md).
No handwritten OpenAPI snapshot is maintained.

### Decision workbench

Open `/workbench/index.html` on the configured loopback origin and explicitly
enter a demo credential. The workbench provides server-filtered case queues,
evidence, independent review, policy/knowledge publication, evaluation, scoped
operations/audit and feedback verification. Versioned records fetch authorized
details rather than treating list metadata as full content. Tokens stay only in
memory; identity switches cancel requests and clear loaded data and forms.
The UI uses textContent and same-origin assets, with no external scripts or
payment/deletion controls. Run `node tools/check-workbench-state.cjs` for the
browser-state/serialization regressions alongside Maven API verification.

### Coverage verification

The single core-only LINE coverage floor is `0.70` in the root POM. Normal
`./mvnw clean verify` enforces it; the API module additionally publishes
`target/site/jacoco-aggregate/` for cross-module exercise. These reports use
different denominators and must not be presented as interchangeable quality or
production-readiness claims. See [CONTRIBUTING](CONTRIBUTING.md).

### Product review and operations

The [PRD](docs/prd/delivery-harness-product-prd.md) remains a joint-review proposal
from the separate documentation PR #36. See the [implementation/acceptance map](docs/implementation/delivery-harness-prd-implementation.md),
[v2 contract notes](docs/api/v2.md) and [pilot runbook](docs/operations/pilot-runbook.md).
M1–M3 code verification is separate from real IdP/source/PostgreSQL/business
acceptance. FR-14 funds execution and actual retention deletion require a new
project after M2 acceptance. Draft PRs do not authorize merging or deployment.

### v0.3 harness benchmark (demo only)

A deterministic single-case benchmark runs alongside the platform. It is
registered only outside pilot mode (`@BenchmarkApi`): its cases live in an
unscoped, bounded `InMemoryCaseStore` with no tenant or city/station checks and a
caller-supplied `unauthenticated_operator_id`. Scoped production cases stay on
`/api/v2`.

- **Three-valued evidence**: closed `EV-*` snapshots built on
  `sealed interface EvidenceValue<T>` (`Known` / `Unknown` / `Invalid`), with
  canonical SHA-256 hashing ([ADR-0012](docs/adr/0012-three-valued-evidence-ledger-and-deterministic-snapshots.md)).
- **Single-source `PolicyBundle`**: `policy-v1.0.0.json` is validated at startup
  and holds the benchmark's intervals, thresholds and routing matrix
  ([ADR-0013](docs/adr/0013-single-source-policy-bundle.md)). It is separate
  from the versioned platform policies under `/api/v2/policies`.
- **Deterministic residual diagnosis**: five candidate delay factors with
  explicit `MULTI_FACTOR` / `UNDETERMINED` outcomes and no automatic liability.
- **Minimum probabilistic surface**: optional extraction
  (`harness.llm.extraction.enabled=false` by default) yields only unconfirmed
  `ClaimedFact`s, which `ClaimVerifier` checks deterministically and
  `SingleSourcePolicyEngine` never receives
  ([ADR-0011](docs/adr/0011-minimum-probabilistic-surface-and-unidirectional-routing.md)).
- **Endpoints**: `/api/cases`, `/api/policies/active` and, with the `demo`
  profile, `/api/demo/fixtures`. Like every `/api/**` route they need an
  explicit demo bearer token.
- **Single-case page**: `/index.html` takes the bearer token in a password field,
  keeps it in page memory only, and renders through text nodes under the
  platform CSP.

Run the frozen IM corpus ablation against a real model (`@Tag("live-llm")`,
excluded from offline CI):

```bash
HARNESS_LLM_ENDPOINT=http://localhost:11434 \
HARNESS_LLM_MODEL=qwen2.5:7b \
./mvnw -pl harness-core test -Dgroups=live-llm -Dtest=LiveLlmAblationReportTest
```

The report is written to `harness-core/target/ablation-live-report.md`. Only consider
enabling extraction if holdout F1 beats `RegexSignalBaseline` and there are zero
false-positive exemption signals (ADR-0011 exit clause).

## Architecture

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

See the [architecture guide](https://github.com/diudiu-tech/delivery-harness/wiki/Architecture) and [module boundaries](docs/adr/0004-three-maven-modules-instead-of-nine.md).

## Modules

| Module | Responsibility |
| --- | --- |
| `harness-common` | DTOs, exceptions, JSON/text helpers, and trace context. No internal dependencies. |
| `harness-core` | Cases, queue, evaluation, versioning, storage, workflows, tools, model calls and the separate single-case benchmark. |
| `harness-api` | Spring Boot entry point, authentication, validation, controllers, both workbenches and contract generation. |
| `llm-inference` | Optional Ollama container definition and smoke tests. |

## Configuration

See [pilot setup](docs/operations/pilot-runbook.md) for OIDC, JDBC and the order adapter.

Use [`.env.example`](.env.example) as a reference. Set environment variables before startup. The application does not automatically load `.env`.

| Variable | Default | Description |
| --- | --- | --- |
| `HARNESS_MODE` | `demo` | Use `pilot` for organizational identity and the configured order source |
| `HARNESS_DATABASE_URL` | In-memory H2 | JDBC URL for v2 data and audit events |
| `HARNESS_DETERMINISTIC_ONLY` | `false` | Set to `true` to disable workflow model calls. The default demo runtime also disables them independently |
| `HARNESS_REVIEW_APPROVAL_THRESHOLD` | `10.00` | Maps to `harness.review.approval-threshold` for v2 supervisor review |
| `HARNESS_PUBLISH_MIN_SAMPLES_PER_SCENARIO` | 2 in demo, 20 in pilot | Minimum measured passing results for each declared scenario |
| `SERVER_ADDRESS` | `127.0.0.1` | Bind address; set `0.0.0.0` only for an intentionally isolated remote/container deployment |
| `SERVER_PORT` | `8080` | API port |
| `HARNESS_LLM_ENDPOINT` | `http://localhost:11434` | OpenAI-compatible base URL |
| `HARNESS_LLM_MODEL` | `qwen2.5:7b` | Default model name |
| `HARNESS_LLM_API_KEY` | empty | Optional bearer token; never commit a real value |
| `HARNESS_LLM_TIMEOUT_SECONDS` | `120` | Total model call deadline including body and retries |
| `HARNESS_MAX_COMPENSATION_AMOUNT` | `50.0` | Advisory maximum amount check |

Additional Spring properties, settable in `application.yml` or as `--property=value`:

| Property | Default | Description |
| --- | --- | --- |
| `harness.review.approval-threshold` | `10.0` | v2 suggestions at or above this amount are high risk and require supervisor approval |
| `harness.knowledge.seed.enabled` | `true` | Load the synthetic rule and case base at startup |
| `harness.eval.seed.enabled` | `true` | Load the starter evaluation cases at startup |
| `harness.observe.max-traces` | `500` | Size of the in-memory trace ring |
| `harness.observe.max-feedback` | `1000` | Maximum in-memory feedback records |
| `harness.observe.max-tool-invocations` | `2000` | Maximum recent tool invocation records |
| `harness.eval.max-cases` | `1000` | Maximum in-memory evaluation cases |
| `harness.eval.max-runs` | `200` | Maximum retained in-memory evaluation runs |
| `harness.knowledge.max-documents` | `1000` | Maximum in-memory knowledge documents |
| `harness.knowledge.max-chunks` | `5000` | Maximum in-memory knowledge chunks |

Run the model smoke test after installing the configured model:

```bash
HARNESS_LLM_MODEL=qwen2.5:7b ./llm-inference/smoke-test.sh
```

## Testing

```bash
./mvnw clean verify
```

Unit and API regression tests cover both workflows. Both workflows are covered end to end against a stub model transport, so no test requires Ollama or a Docker daemon. The load-bearing test is `buildsDifferentEvidenceForDifferentOrders`: it asserts that two different orders produce two different prompts, which is the property every other measurement depends on. CI runs the same Maven verification on every push and pull request.

## Security and data handling

- All APIs require bearer identities. Scoped v2 resources enforce tenant, role and data boundaries. Anonymous failures use bounded throttling. Organizational permission grants and production quota policy require deployment review.
- Use only synthetic data in demo. Keep pilot credentials and personal data out of source control.
- Ingested documents can influence prompts. Treat knowledge ingestion as a prompt-injection trust boundary.
- The advisory checker detects a small set of phrases and amount conditions; it is not a policy engine.
- Legacy memory stores are bounded demonstration components. V2 audit and records use the configured database; backups and lifecycle governance require deployment review. Actual retention deletion is excluded until a separate project after M2 acceptance.
- Review [SECURITY.md](SECURITY.md) before reporting a vulnerability or deploying a derivative.

## Known limitations

- Default demo tools return synthetic data. Pilot has a bounded read-only order adapter; ETA/capacity remain reference fixtures and do not establish historical responsibility. Real-source acceptance is separate.
- Retrieval is lexical term overlap, not semantic search. CJK text is split on whitespace and punctuation rather than segmented, so recall depends on the query and the rule sharing a phrase ([ADR-0003](docs/adr/0003-no-vector-retrieval-at-this-corpus-size.md)).
- V2 cases, snapshots, reviews, versions, evaluations, feedback and audit use JDBC. Default H2 is in memory and loses state on restart; configure and validate persistent storage. Legacy v1 knowledge/evaluation/trace components remain in memory.
- Legacy v1 scores are lexical; v2 uses versioned exact-field expectations and explicit NOT_MEASURED. Synthetic regression fixtures cannot establish business accuracy; that requires independently labelled real traffic.
- Legacy v1 modelVersion/promptVersion are metadata labels. V2 evaluation freezes the actual runtime configuration and hashes; deployment provider/model versions and real pricing still require independent validation.
- `needs_human_review` and `approval_required` are derived from guardrail outcome, parse success, model confidence and baseline agreement. This is reporting, not authority: nothing here executes a payment.
- Guardrails report pass/fail in workflow steps and the final output, but do not replace human review.
- JDBC/Flyway provides the platform storage foundation. Legacy workflow knowledge, evaluation and trace stores still use memory; a configured PostgreSQL deployment requires its own migration and restore validation.

## Roadmap

- Validate organization IdP onboarding, revocation, key rotation and production quotas.
- Replace mock tools with versioned adapters and contract tests.
- Validate real PostgreSQL migration, query plans, concurrency, backup and restore.
- Govern long-term trace, feedback and audit storage; design actual retention deletion separately after M2.
- Validate typed outputs, policy controls and redaction against approved real source contracts.
- Build a labelled evaluation set from real abnormal orders and measure top-1 attribution accuracy against the deterministic baseline. If the model does not beat that baseline, the model is not earning its place in the attribution path.
- Validate reproducibility and model/provider version pinning across actual deployment upgrades.
- Measure reviewer handling time before and after. Without it, the system cannot demonstrate that it saves anything.
- Embedding generation and vector retrieval are deliberately **not** on this roadmap at the current corpus size; see [ADR-0003](docs/adr/0003-no-vector-retrieval-at-this-corpus-size.md) for the conditions that would reopen it.

## Legacy demo

These v1 endpoints support local compatibility testing. Use v2 in pilot.

```bash
curl --fail-with-body \
  -H 'Authorization: Bearer demo-agent-token' \
  --request POST \
  --header 'Content-Type: application/json' \
  --data '{"order_id":"DEMO-001"}' \
  http://localhost:8080/api/v1/analyze/abnormal-order
```

Compensation suggestion:

```bash
curl --fail-with-body \
  -H 'Authorization: Bearer demo-agent-token' \
  --request POST \
  --header 'Content-Type: application/json' \
  --data '{"order_id":"DEMO-002","complaint_type":"OVERTIME"}' \
  http://localhost:8080/api/v1/analyze/compensation
```

For `DAMAGED` complaints, pass `"damage_level":"FULL"` or
`"damage_level":"PARTIAL"`. With insufficient evidence, the authoritative amount stays unknown and
requires manual review; the rule engine, not the model, remains authoritative.

A v1 analysis response includes the following fields.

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

The same trace ID is returned in the `X-Trace-Id` response header.

### v1 endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/analyze/abnormal-order` | Run abnormal-order analysis |
| `POST` | `/api/v1/analyze/compensation` | Generate a compensation suggestion |
| `POST` | `/api/v1/knowledge/ingest` | Ingest and chunk an in-memory document |
| `POST` | `/api/v1/knowledge/search` | Search in-memory rules, documents, and cases |
| `POST` | `/api/v1/eval/cases` | Add an in-memory evaluation case |
| `GET` | `/api/v1/eval/cases` | List evaluation cases |
| `POST` | `/api/v1/eval/run` | Run selected cases synchronously |
| `GET` | `/api/v1/eval/run/{runId}` | Read an evaluation run |
| `GET` | `/api/v1/eval/run/{runId}/results` | Read evaluation results |
| `GET` | `/api/v1/observe/trace/{traceId}` | Read a recorded trace, when populated |
| `GET` | `/api/v1/observe/traces` | List recorded traces, when populated |
| `GET` | `/api/v1/observe/metrics` | Read in-memory metrics, when populated |
| `POST` | `/api/v1/observe/feedback` | Store feedback in memory |
| `GET` | `/api/v1/observe/feedback` | List in-memory feedback |

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), follow the [Code of Conduct](CODE_OF_CONDUCT.md), and use [SECURITY.md](SECURITY.md) for security-sensitive reports.

## License

The source code is licensed under the [MIT License](LICENSE). Downloaded model weights and third-party services retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
