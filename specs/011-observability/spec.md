# Feature Specification: Metrics and Operational Dashboards

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: explain service health, request failures, and queue progress using local Prometheus metrics, a versioned Grafana dashboard, correlated structured logs, and a documented backlog/stuck-work alert without leaking payloads or credentials.

**Roadmap ID**: 011 — Metrics and operational dashboards

**Feature Directory**: `specs/011-observability`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of installed monitoring. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including generated activity, observation windows, metric definitions, dashboard values, alert state transitions, and sanitized correlation examples. Synthetic sensitive test values must not become real leaked credentials.

### User Story 1 - Explain request behavior and queue progress (Priority: P1)

An operator uses local metrics and a dashboard to distinguish healthy traffic, slow or failing requests, growing queues, and workers making or failing to make progress in dev or staging.

**Why this priority**: Observability must explain actual service behavior before adding alerting or log investigation.

**Independent Test**: Generate known successful, invalid, unknown-job, and controlled storage-failure requests plus successful/failed jobs; compare observed activity to documented metrics and dashboard panels for the selected environment.

**Acceptance Scenarios**:

1. **AC-011-01 — Given** an otherwise quiet environment with healthy collection, **When** a recorded sequence of requests and jobs is generated, **Then** request counts, status/error categories, observed latency distributions, queue state, terminal job outcomes, and progress signals change consistently with that activity and their documented measurement scopes.
2. **Given** a controlled slow request and separate client-error/server-error cases, **When** the dashboard is inspected, **Then** the operator can distinguish the latency observation from the error classes, identify the affected route category and environment, and separate job failure from HTTP request failure without seeing submitted text.
3. **Given** dev and staging running independently, **When** only dev receives test traffic, **Then** dev's activity can be selected separately and is not misattributed to staging; any combined view explicitly identifies its aggregation scope.
4. **Given** worker retries, competing workers, or API/worker restarts, **When** metrics are reviewed, **Then** attempt activity is distinguishable from authoritative terminal job outcomes, durable queue state is not multiplied by exporter count, and process counter resets are explained rather than interpreted as data loss or negative activity.
5. **Given** an unavailable metrics source or storage-dependent observation, **When** the dashboard is viewed, **Then** missing/stale/failed observations are distinguishable from a healthy zero queue or a healthy idle worker.

---

### User Story 2 - Find stalled work and evaluate the alert (Priority: P1)

An operator stops workers while continuing to submit jobs, sees backlog and lack of progress, and inspects a local alert after its documented evaluation condition holds.

**Why this priority**: A live API alone does not establish that accepted work is being completed.

**Independent Test**: In a disposable environment, stop all workers, submit valid jobs, observe queue/progress metrics and alert evaluation, then restore workers and verify recovery and alert clearing.

**Acceptance Scenarios**:

1. **AC-011-02 — Given** healthy collection and an available database, **When** workers stop and accepted jobs remain queued, **Then** queue depth is visible, worker/progress observations show absence or staleness as defined, and the backlog/no-progress alert becomes firing after its documented sustained condition and evaluation window.
2. **Given** a firing backlog alert, **When** workers resume and drain the outstanding work, **Then** the alert clears after the documented evaluation/clearing behavior, job outcomes become visible, and the operator can confirm actual progress rather than mere process presence.
3. **Given** an empty queue with idle healthy workers, **When** the same alert is evaluated, **Then** absence of completions alone does not trigger a stuck-work alert.
4. **Given** missing queue observations or an unavailable collector/database, **When** the alert is evaluated, **Then** missing data is not silently treated as evidence of healthy zero backlog. The dashboard/runbook explains what can and cannot be concluded; a separate telemetry-outage alert is not required.

---

### User Story 3 - Correlate requests and jobs without exposing input (Priority: P2)

An operator follows a request identifier or accepted job identifier through relevant structured API/worker logs without logging payload text, credentials, or identifiers as metric labels.

**Why this priority**: Metrics locate a symptom; safe correlation helps explain a specific request, attempt, or job.

**Independent Test**: Use synthetic payload and credential markers, generate valid and invalid requests and processing/retry events, and inspect raw metric samples and structured logs across several distinct request/job identifiers.

**Acceptance Scenarios**:

1. **AC-011-03 — Given** many different job/request identifiers and synthetic sensitive markers, **When** raw metric labels, metric samples, and logs are inspected, **Then** no identifiers, raw identifier-bearing paths, payloads, or credentials occur in metric labels; payload/credential markers are absent from metric output and logs.
2. **Given** a valid submission and subsequent worker processing, **When** the operator follows its request and job correlation identifiers, **Then** relevant submission, claim/attempt, completion or failure events can be connected using structured log fields without printing submitted text or internal lease/credential tokens.
3. **Given** invalid input or an unknown route, **When** diagnostics are inspected, **Then** the request remains correlatable using a safe identifier and bounded route/error category, without echoing request bodies, raw path/query values, or sensitive error details.
4. **Given** the same bounded route/status/environment categories and an increasing number of unique job/request IDs, **When** exported label values are compared, **Then** those IDs create zero new application-defined metric label values or time series; explicit histogram buckets and bounded deployment-target metadata remain documented separately.

### Edge Cases

- Retried attempts and at-least-once execution do not represent multiple authoritative completed jobs. Document which signals count attempts, process events, or persisted job states.
- A worker heartbeat shows presence, not successful job completion; a live worker can still be stalled. Progress and backlog must be considered together.
- Eligible queued work, retry-delayed work, active leases, and expired running work differ. Definitions must not hide delayed retries or unreclaimed work behind an apparently empty eligible queue.
- Multiple exporters observing the same environment database must not multiply logical queue depth or terminal-state totals in the dashboard.
- Counter resets, failed scrapes, stale data, and database observation failure must not look like queue drainage or negative request counts.
- Arbitrary paths, query strings, unknown methods, unsupported job types, and client-controlled error text must collapse to documented bounded categories, not become new label values.
- A request may fail before receiving a job ID; it still has safe request correlation. Repeated lookup requests for a job have distinct request IDs but may share the job correlation field in logs.
- Job IDs and request IDs are permitted in appropriate structured log fields, never metric labels. Do not copy those fields into metric exemplars or dashboard annotations containing sensitive input.
- Laptop suspension stops collection/evaluation; no alert delivery or exact wall-clock detection claim is made while the lab is offline.
- Shared monitoring may observe both environments but must not merge their data identities or grant an application access to the other environment's database.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-011-01**: Expose useful API request counts, latency distributions, and status/error categories plus queue depth, completed/failed job outcomes, and worker progress signals. Document units, observation boundaries, reset/restart semantics, and aggregation rules. Distinguish attempts from authoritative terminal outcomes, worker presence from successful progress, and missing observations from zero. Separate dev/staging views and avoid counting the same shared queue once per exporter. Acceptance: User Story 1 and metric definitions below.
- **FR-011-02**: Keep application-defined metric label names/value sets bounded and documented. Never label metrics with job IDs, request IDs, raw paths containing IDs, query values, payloads, credentials, or arbitrary error messages. Use route templates or a fixed unmatched category and bounded method/status/outcome categories. Unique user input MUST NOT expand application metric cardinality; declared collection-target metadata and histogram buckets must be separately understood. Acceptance: AC-011-03 and User Story 3 scenarios 3–4.
- **FR-011-03**: Provide local Prometheus scraping and a versioned Grafana dashboard with documented metric definitions, environment selection, request activity/errors/latency, queue/job outcomes, worker progress, and collection availability/freshness. Keep monitoring access private to the workstation and document setup, inspection, and local resource/retention configuration. The dashboard MUST be reproducible from its versioned definition rather than only a manual UI state. Exact resources, metric names, queries, versions, intervals, and retention values belong in later planning except alert timing explicitly deferred below. Acceptance: User Story 1, later inspection of versioned dashboard/definitions, and private-access review.
- **FR-011-04**: Emit structured API/worker logs with UTC event time, severity, environment/process context, safe event/outcome category, and relevant request/job/attempt correlation fields. Link accepted submission to later processing through job identity without requiring a request to remain active. Redact/omit payload text, bodies, credentials, secret-bearing connection strings, authorization material, lease tokens, and sensitive raw path/query values from both normal and failure logging. Safe summaries MUST remain useful without internal stack traces in public errors. Acceptance: User Story 3 and controlled sensitive-marker inspection.
- **FR-011-05**: Define a versioned local alert rule for sustained nonempty outstanding work with no authoritative terminal progress, provisionally scoped per environment. Document the queue/progress inputs, evaluation windows, persistence threshold, missing-data behavior, pending/firing/clearing states, and a diagnostic/recovery runbook. Empty idle queues MUST NOT trigger it merely because no jobs complete. Demonstrate firing with workers stopped and clearing after valid progress/recovery. External notification delivery is not required. Numeric thresholds/windows remain deferred in DC-011-01. Acceptance: User Story 2.

### Required Metric Definitions

The following are semantic requirements, not selected metric names or queries. Later documentation must enumerate the finite label schema and collection scopes for each.

| Observation | Required meaning and interpretation |
| --- | --- |
| API request count | Completed requests by bounded method, route template, and status/error category; define whether health/scrape requests are included and distinguish them from job traffic |
| Request latency | Distribution of elapsed time over the same documented request population, with units and bucket/summary interpretation; identify relative slowness without inventing a service-level threshold |
| Queue/work state | Environment-level durable job state totals: queued work including retry-delayed records, active running work, and expired/unreclaimed running work; distinguish eligible from delayed queued work where used for diagnosis |
| Job outcomes | Authoritative succeeded and failed job totals/state observations, explicitly distinct from attempt failures and repeat execution; document snapshot versus event semantics and restart limitations |
| Worker progress | Presence/freshness plus evidence of claims, outcomes, and authoritative terminal progress, sufficient to distinguish idle, missing, and stalled processing without job/worker-unique application labels |
| Collection status | Whether required observations are current, missing, stale, or unavailable; a failed database observation must not be exported/displayed as a valid zero queue |

### Key Entities

- **Metric Definition**: A signal's meaning, units/type, finite label schema, population/scope, reset semantics, freshness, and aggregation behavior.
- **Dashboard Definition**: Versioned local Grafana views of service/queue/progress observations with environment scope and data freshness visible.
- **Correlated Log Event**: Structured safe context connecting request or job/attempt activity without copying submitted input or secrets.
- **Alert Evaluation**: The environment-specific backlog/no-progress condition, evaluation window, pending/firing/clearing state, and missing-data interpretation.
- **Verification Observation**: Recorded synthetic activity and corresponding sanitized metric/log/dashboard/alert evidence, not assumed production guarantees.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable targets, not claims that monitoring exists. No throughput, response-time, availability, or alert-detection threshold is invented.

- **SC-011-01**: In AC-011-01, all controlled requests/jobs are accounted for consistently with the documented populations and observation windows, with zero unexplained duplicate logical queue totals or conflation of attempt failures and terminal jobs.
- **SC-011-02**: An operator can identify the controlled slow-request, request-failure, and stalled-work cases using the versioned dashboard and definitions, distinguish dev from staging, and explain missing telemetry versus genuine idle/zero activity.
- **SC-011-03**: Worker-stop verification shows nonempty outstanding work and the intended alert firing after its configured sustained condition; worker recovery/drainage clears it and empty idle queues do not fire. Numeric timing/threshold acceptance remains incomplete pending DC-011-01.
- **SC-011-04**: Across all sensitive-marker and high-identifier-diversity cases, metric labels contain zero forbidden values and unique request/job IDs add zero application-defined series; raw metric output and inspected logs reveal zero payload or credential markers.
- **SC-011-05**: All sampled accepted jobs can be connected from submission to relevant processing/outcome logs using safe correlation identifiers, including retried work; missing job IDs do not prevent correlation of rejected requests. Dashboard and monitoring access require zero public endpoints or third-party notification services.

## Assumptions

- Provisional: one local Prometheus/Grafana monitoring setup may observe both dev and staging, with explicit environment scope. Shared telemetry does not weaken application/database isolation.
- Provisional: the initial alert observes outstanding nonterminal work and no terminal progress over a sustained interval. This is a backlog/stall diagnostic, not a promise to detect every individual stuck job while other jobs finish.
- Provisional: authoritative job totals may be durable state snapshots while request/attempt activity may be process counters. Definitions must disclose those differences; no exactly-once durable metric-event delivery guarantee is added.
- Provisional: metric/log observations are eventually visible while the lab, storage, and collection remain available. Offline laptops have no continuous collection or notification guarantee.
- Provisional: log correlation does not require full tracing or a centralized log-search backend; documented access to structured API/worker logs is sufficient.
- Monitoring retention, collection cadence, histogram buckets, resource sizing, metric names, and queries are planning choices; alert timing must be explicitly resolved before its acceptance threshold is complete.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 010**, [Dev-to-staging promotion](../010-environment-promotion/spec.md), for environment identities, separate workload/database scopes, private local access, and independent desired configuration. Dependencies need not be implemented to draft observability.
- [Feature 008](../008-background-worker/spec.md) supplies persisted lifecycle/attempt state, leases, bounded retry behavior, safe diagnostics, and one authoritative final outcome. Telemetry must explain those semantics without changing them or claiming exactly-once execution. Its timing and public-representation choices remain inherited dependencies.
- Features 007 and 009 supply observed reconciliation/health and migration failure gates; monitoring does not replace genuine readiness or turn an incomplete migration into a healthy rollout. Their ownership/protection and migration timeout questions remain open.
- [Feature 001](../001-job-api-health/spec.md) supplies original API/error/health behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with existing fields/results, unknown valid UUID 404 after a successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health semantics, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- Payloads remain available only through established job retrieval where required; this feature does not copy them into telemetry or change that public response contract. Local monitoring endpoints supplement the API without introducing public access.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and named project constraints. Existing ignore rules and the upstream shared-workflow/publication choices remain unchanged; later encrypted secrets, backup, and failure-drill capabilities are not assumed implemented.

## Out of Scope

- A full tracing backend, public dashboards or metric endpoints, third-party SaaS, external notification delivery, and paging integrations.
- New service-level objectives, production availability guarantees, zero-loss telemetry, unlimited metric/log retention, and detection of every stuck job under all traffic patterns.
- New job types, processing semantics, public operations, data access permissions, credential-rotation workflows, or changes to environment/persistence ownership.
- Clarification sessions, plans, tasks, instrumentation code, dashboards, alert rules, scrape configuration, manifests, tests, generated traffic, installations, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-011-01 — Backlog alert evaluation bounds**: [NEEDS CLARIFICATION: What outstanding-work threshold, no-terminal-progress observation window, sustained firing duration, evaluation cadence, and clearing behavior should the local backlog alert use, accounting for retry delays, lease recovery, scrape freshness, and missing data?] Affects FR-011-05, AC-011-02, User Story 2, and SC-011-03. Nonempty backlog without progress must be observable and empty idle queues must not fire, but numeric values are not invented. Align the eventual rule with feature 008's unresolved retry/lease timing.

This question is recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
