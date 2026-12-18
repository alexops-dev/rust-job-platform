# Feature Specification: Durable Job Storage

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: Complete feature 002 description from [specify-prompts.md](../../specify-prompts.md#002-postgres-persistence): preserve submitted jobs across API restarts and make database failure visible.

**Roadmap ID**: 002 — Durable job storage

**Feature Directory**: `specs/002-postgres-persistence`

## User Scenarios & Testing *(mandatory)*

These checks are for later verification. None have been executed. During implementation, record commands and observable results in managed feature artifacts or a linked evidence note.

### User Story 1 - Retrieve accepted jobs after restart (Priority: P1)

A developer restarts the API without losing accepted jobs or changing their public representation.

**Why this priority**: A successful acknowledgement must mean the submitted work survives an API restart.

**Independent Test**: Submit a job, record its details, restart only the API against the same database, and retrieve it again.

**Acceptance Scenarios**:

1. **AC-002-01 — Given** an initialized available database, **When** a valid submission receives HTTP 202 and the API is restarted against the same database, **Then** retrieval returns HTTP 200 with the identical UUID, type, text, UTC creation timestamp, and `queued` status.
2. **Given** two accepted submissions containing identical text, **When** both are retrieved after restart, **Then** their distinct UUIDs identify separate unchanged records.
3. **Given** accepted Unicode text with newlines and leading/trailing whitespace, **When** it is retrieved before and after restart, **Then** it is preserved exactly and no processing or report appears.
4. **Given** the existing public contract, **When** valid, invalid-input, malformed-UUID, and unknown-UUID requests are repeated with durable storage, **Then** existing responses are preserved, including 404 for an unknown valid UUID after a successful lookup.

---

### User Story 2 - Initialize storage predictably (Priority: P2)

An operator initializes an external local database using documented prerequisites and can repeat setup without damaging jobs.

**Why this priority**: Repeatable initialization prevents reliance on undocumented manual changes.

**Independent Test**: Initialize an empty database, submit a job, repeat migration setup, and inspect the applied version and stored job.

**Acceptance Scenarios**:

1. **AC-002-02 — Given** an empty external local PostgreSQL database and valid configuration, **When** documented migration setup is followed, **Then** the baseline schema is initialized, its applied version is recorded, and submission/retrieval succeed.
2. **Given** completed initialization and an accepted job, **When** migration setup is repeated, **Then** no applied change is duplicated and the job remains unchanged and retrievable.
3. **Given** missing or invalid connection configuration, **When** setup or startup is attempted, **Then** diagnostics identify the problem without exposing credentials and the service does not report ready.
4. **Given** incomplete or failed baseline initialization, **When** readiness is checked and setup is retried using the documented procedure, **Then** readiness remains unsuccessful until storage is usable, failed changes are not silently skipped, and existing records are preserved. Migration ownership and missing-baseline startup behavior remain deferred in DC-002-02.

---

### User Story 3 - Diagnose and recover from unavailable storage (Priority: P2)

An operator distinguishes a live process from unavailable job storage, while developers receive understandable failures instead of false acceptance or misleading missing-job responses.

**Why this priority**: Storage outages must be visible without undermining successful submission guarantees.

**Independent Test**: Stop the database while the API runs, inspect health and job responses, restore the same database, and check recovery.

**Acceptance Scenarios**:

1. **AC-002-03 — Given** a running ready service with an accepted job, **When** the database becomes unreachable, **Then** readiness returns HTTP 503, liveness remains HTTP 200, and valid submission/retrieval attempts fail within the documented timeout.
2. **Given** a definite write failure before commit, **When** a valid submission is attempted, **Then** it receives a consistent structured error, never HTTP 202, and the failed write creates no accepted record.
3. **Given** unavailable storage, **When** a valid UUID is retrieved, **Then** the response reports storage failure rather than HTTP 404 claiming absence.
4. **Given** the same initialized database becomes reachable again, **When** documented recovery steps are followed, **Then** readiness returns HTTP 200, all previously accepted jobs remain unchanged, and a new valid job can be accepted and retrieved.
5. **Given** connection acquisition cannot complete, **When** a job operation is attempted, **Then** acquisition stops at its documented bound and returns a sanitized error instead of waiting indefinitely.

### Edge Cases

- Commitment followed by loss of the acknowledgement: a committed job may exist without the client receiving success. Retrying creates a distinct submission under feature 001; no deduplication guarantee is added.
- Connection loss with uncertain commit outcome: never claim confirmed success without confirmed commitment, or claim every failed response proves no record exists. Confirmed accepted records remain retrievable after recovery.
- Unavailable storage during startup or exhausted connections: do not report ready or accept jobs into temporary fallback storage; connection acquisition remains bounded.
- Partially failed initialization and repeated migration setup: preserve existing jobs, track applied changes accurately, and do not claim readiness against an unusable baseline.
- Concurrent identical submissions: preserve distinct identifiers without overwriting or corrupting records.
- Validation boundaries: preserve non-whitespace text of at most 10,000 Unicode scalar values, unmodified payloads, and the overview's maximum request body of 64 KiB; invalid submissions create no jobs.
- Shutdown during a storage operation: retain bounded graceful shutdown and acknowledge success only after confirmed commitment.
- Invalid credentials: diagnostics identify the problem without revealing passwords, secret-bearing connection strings, or internal stack traces.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-002-01**: Replace temporary job storage with PostgreSQL while preserving the feature 001 public contract: `POST /jobs` returns HTTP 202 for accepted jobs; `GET /jobs/{id}` returns HTTP 200 with the existing fields; unknown valid UUIDs return 404 after a successful lookup; invalid requests receive documented 4xx responses. Preserve UUID identity, UTC timestamps, input validation, error structure, concurrency correctness, and bounded graceful shutdown. Accepted jobs MUST survive API restarts against the same database, remain `queued`, and produce no results. This supersedes feature 001 FR-015 and its expected restart-loss behavior only; feature 001 remains unchanged. Acceptance: User Story 1 and validation/concurrency/shutdown edge cases.
- **FR-002-02**: The initial schema MUST be versioned in migrations with recorded applied versions. Contributor instructions MUST describe external local database prerequisites, initialization, migration invocation, inspection of applied versions, repeat setup, and safe recovery from failed initialization. Repeating setup MUST NOT duplicate an applied change or lose data. Readiness MUST remain unsuccessful until the baseline is usable. Migration ownership remains deferred in DC-002-02. Acceptance: User Story 2 scenarios 1, 2, and 4.
- **FR-002-03**: Submission success MUST be returned only after the record is confirmed committed. A definite failed write MUST NOT appear accepted or create an accepted record. An uncertain commit outcome MUST NOT be reported as confirmed success. Stored identifiers, type, text, timestamps, and queued state MUST remain unchanged after restart. Acceptance: User Story 1, User Story 3 scenario 2, and commitment edge cases.
- **FR-002-04**: `GET /health/ready` MUST return HTTP 503 when required storage cannot be reached or used. `GET /health/live` MUST remain independent of database availability and return HTTP 200 while the process runs. Storage failures MUST use the existing sanitized error structure, never false acceptance or a false missing-job response. Documented recovery after restoration MUST restore readiness and job operations without losing accepted records. Acceptance: User Story 3 scenarios 1–4.
- **FR-002-05**: Database connection configuration MUST come from the environment, with required inputs and missing/invalid-configuration behavior documented. Connection acquisition and storage-dependent job operations MUST have documented finite bounds; values and their relationship to graceful shutdown remain deferred in DC-002-01. Real credentials MUST NOT appear in source, logs, or public errors; examples MUST use placeholders. Acceptance: User Story 2 scenario 3, User Story 3 scenarios 1 and 5, plus later inspection of configuration examples and sanitized diagnostics using non-secret test values.

### Key Entities

- **Durable Job**: The existing job: UUID, type `text_report`, submitted text, status `queued`, and UTC creation timestamp. Durability changes storage lifetime, not the public representation.
- **Migration Record**: The applied baseline schema version, allowing setup to be inspected and repeated without duplicate changes.
- **Storage Availability**: Whether initialized required storage can support job operations, independently of process liveness.
- **Connection Configuration**: Environment-provided database connection information, including credentials that must remain private.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future acceptance targets, not observed results. No new performance or availability threshold is invented.

- **SC-002-01**: In all AC-002-01 cases, 100% of acknowledged jobs remain retrievable after API restart with identical identifiers, types, text, timestamps, and queued states; zero accepted records are lost or processed.
- **SC-002-02**: Initializing an empty database and repeating setup produces one recorded application of the baseline change, zero duplicate changes, and zero lost or altered jobs in AC-002-02.
- **SC-002-03**: Every AC-002-03 outage/recovery check shows unsuccessful readiness during the outage, healthy liveness while the process runs, and recovery of all previously acknowledged jobs plus acceptance of a new job after storage restoration.
- **SC-002-04**: Definite write-failure checks produce zero false acceptances, and all storage-dependent failure checks finish within the documented timeout. The time-bound measure remains incomplete until DC-002-01 is resolved.
- **SC-002-05**: All compatibility checks preserve established valid and invalid request behavior; invalid submissions create zero jobs, and storage failure never produces a false missing-job response.
- **SC-002-06**: Following only the eventual contributor instructions, an operator demonstrates initialization, applied-version inspection, repeat setup without data loss, outage diagnosis, and recovery of access to accepted jobs. Recorded outcomes cover every step, with zero real credentials exposed in inspected source, logs, or responses.

## Assumptions

- Provisional: one external local PostgreSQL database is supplied by the contributor, persists independently of the API, and stays private to the workstation. This feature does not provision it.
- Provisional: restart and outage recovery reconnect to the same intact database. Database deletion, corruption, and host loss require later recovery features.
- Provisional: documented operator steps may be needed after connectivity is restored; no automatic recovery timing or restart-free guarantee is assumed.
- Provisional: retries create distinct jobs as in feature 001; no idempotency key or deduplication is introduced.
- Public routes and the 64 KiB body limit come from the complete prompt and project overview. The managed feature 001 contract otherwise governs; its character limit is interpreted as Unicode scalar values per the overview.
- Existing feature 001 targets remain its baseline expectations. This feature invents no replacement performance targets; timeout choices must later be reconciled with its bounded shutdown behavior.
- The constitution is an unfilled template, not ratified governance. Placeholders and commented examples impose no decisions, and the file remains unchanged.
- PostgreSQL and public routes are supplied project constraints. Schema layout, tool versions, connection-management design, and migration tooling are deferred to later planning.

## Dependencies

- **Roadmap dependency: 001**, [Job API and process health](../001-job-api-health/spec.md), for public behavior, queued state, validation, errors, health, concurrency, and shutdown. Dependency implementation need not exist to draft this specification.
- [Feature map](../../feature-map.md) establishes roadmap ownership; [project overview](../../project-overview.md) supplies shared boundaries and named constraints.
- Later verification requires an external local database and environment-provided configuration. No initialization, migration, or acceptance check is run now.

## Out of Scope

- Worker execution, processing retries, status transitions beyond `queued`, and reports (feature 008).
- Distributed database availability, replication, production availability guarantees, and recovery from lost or corrupted database data.
- Docker Compose, container packaging, CI/CD, Kubernetes, GitOps, deployment, and provisioning.
- Rollout-compatible schema evolution beyond the baseline (feature 009), backup/restore, and disaster recovery.
- New public operations such as listing, updating, cancelling, or deleting jobs; authentication, a frontend, additional job types, and submission deduplication.
- Clarification sessions, plans, tasks, implementation, application tests, and changes to feature 001 or the constitution.

## Deferred Clarifications

- **DC-002-01 — Timeout bounds**: [NEEDS CLARIFICATION: What finite connection-acquisition and overall storage-operation timeout bounds should apply, including their relationship to the existing graceful-shutdown limit?] Affects FR-002-05, AC-002-03, User Story 3 scenario 5, and SC-002-04. No numeric value is assumed.
- **DC-002-02 — Migration and startup responsibility**: [NEEDS CLARIFICATION: Must the operator run migrations explicitly before API startup, or should startup apply baseline migrations, and what startup behavior is required when the baseline is missing?] Both options must preserve version tracking, repeatability, data, and not-ready behavior until storage is usable. Affects FR-002-02 and initialization/startup acceptance checks.

These choices are recorded for a later clarification pass. This draft is not ready for implementation; no clarification questions are being asked now.
