# Feature Specification: Durable Background Job Processing

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: complete accepted text_report jobs with deterministic character/word count reports, persist processing and attempts, and recover work safely when a worker disappears, with at most three attempts and one authoritative final outcome.

**Roadmap ID**: 008 — Durable background job processing

**Feature Directory**: `specs/008-background-worker`

## User Scenarios & Testing *(mandatory)*

These checks describe later verification, not executed tests or evidence of implemented processing. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including submitted text, expected counts, lifecycle/attempt observations, controlled failures, lease ownership changes, and rejected stale updates. Diagnostics must exclude secrets and unnecessary payload content.

### User Story 1 - Receive a deterministic text report (Priority: P1)

A developer submits valid text through the existing API, then retrieves its progress and completed character/word count report using the returned job identifier.

**Why this priority**: Completing accepted work turns the deployment PoC into a working asynchronous service.

**Independent Test**: Submit the defined text examples, retrieve each job until terminal, and compare its stored report against the exact expected counts.

**Acceptance Scenarios**:

1. **AC-008-01 — Given** an available API, initialized durable storage, and a functioning worker, **When** each valid input in the report examples below is submitted and processed, **Then** it reaches succeeded and its final report exactly matches the expected counts, while UUID, type, original text, and UTC creation timestamp remain unchanged.
2. **Given** a newly accepted job, **When** the acknowledgement is returned, **Then** it retains HTTP 202, the UUID, initial queued status, and creation timestamp; subsequent retrieval may already show running or a terminal state without requiring the client to observe every intermediate state.
3. **Given** a succeeded job, **When** the API and worker restart against the same database and the job is retrieved again, **Then** its terminal status and report remain unchanged and it is not eligible for new processing.
4. **Given** invalid submission input or a malformed/unknown identifier, **When** the existing endpoints are used, **Then** established validation and error behavior remain intact; invalid input is not accepted merely to become a worker failure.

#### Deterministic report examples

Count every Unicode scalar value in the submitted text, including whitespace and combining marks, without normalization or trimming. Count words as nonempty runs separated by Unicode whitespace; punctuation does not split a word. In this table, backslash escapes denote decoded input characters, not literal backslashes.

| Submitted text | Character count | Word count |
| --- | --- | --- |
| `Hello world` | 11 | 2 |
| `A🙂` | 2 | 1 |
| `e\u0301` (letter e plus combining acute accent) | 2 | 1 |
| `é` (single U+00E9) | 1 | 1 |
| `  Hi\t世界\n🙂  ` | 11 | 3 |
| `one\u2003two` (U+2003 whitespace) | 7 | 2 |
| `hello,world` | 11 | 1 |

---

### User Story 2 - Recover safely with competing or disappearing workers (Priority: P1)

An operator runs multiple workers against the same durable queue or loses a worker after it claims a job. Another eligible worker recovers work without permitting an old owner to overwrite the current attempt.

**Why this priority**: A worker restart or overlap must not permanently strand accepted jobs or corrupt their authoritative result.

**Independent Test**: Run two workers, submit multiple jobs, kill or pause a worker after claim, allow its lease to expire, and verify recovery and rejection of the old owner's updates.

**Acceptance Scenarios**:

1. **AC-008-02 — Given** two workers using the same database and multiple valid queued jobs, **When** they claim and process work concurrently, **Then** each claim establishes exclusive current ownership, persisted transitions are valid, and each succeeded job has exactly one authoritative final report despite possible repeated execution.
2. **AC-008-03 — Given** a worker has claimed a job, **When** it is killed before final commitment and its lease expires, **Then** another available worker reclaims the job within its remaining attempt budget and can finish it. No API resubmission or manual data edit is required.
3. **Given** the previous owner resumes after expiry, including after a replacement claim, **When** it attempts renewal, success, failure, or another state-changing update, **Then** the stale update is rejected and cannot change current ownership, attempt information, status, or final report.
4. **Given** a third claimed attempt expires without completion, **When** recovery evaluates the expired work, **Then** the job becomes failed with a safe exhaustion diagnostic, and no fourth attempt is started.
5. **Given** processing completes just before the worker disappears, **When** another worker inspects the job, **Then** a committed terminal outcome remains final; an uncommitted outcome is recovered through the lease/attempt rules rather than assumed successful.

---

### User Story 3 - Bound failure and stop workers gracefully (Priority: P2)

An operator can inspect repeated failures and stop workers without indefinite ownership, unbounded retry loops, or blocking unrelated work.

**Why this priority**: Failure isolation and bounded shutdown keep the queue understandable and recoverable.

**Independent Test**: Use controlled retryable and permanent processing failures alongside valid jobs, observe attempts and delays, and stop a worker with in-flight work.

**Acceptance Scenarios**:

1. **AC-008-04 — Given** a controlled retryable failure and other valid jobs, **When** processing repeatedly fails, **Then** there are at most three total attempts, retries respect the documented finite delay, and the exhausted job reaches failed with a safe diagnostic while unrelated valid jobs can succeed.
2. **Given** a controlled retryable failure that stops occurring before exhaustion, **When** the next eligible attempt runs, **Then** the job succeeds within its remaining budget and has one authoritative final report and inspectable prior attempt outcomes.
3. **Given** invalid persisted work that bypassed normal submission validation, **When** the worker evaluates it, **Then** it reaches failed with a safe diagnostic rather than crashing the worker indefinitely or poisoning unrelated jobs.
4. **Given** a worker owning in-flight work, **When** graceful termination is requested, **Then** it stops claiming new work, completes owned work only while its ownership remains valid and within the shutdown bound, and otherwise leaves unfinished work recoverable through bounded lease expiry. It does not renew indefinitely to avoid termination.
5. **Given** unavailable storage during processing or renewal, **When** ownership cannot be confirmed or renewed, **Then** the worker does not claim successful completion without a durable authoritative update; expired ownership cannot later commit stale work after connectivity returns.

### Edge Cases

- A worker claims and crashes without starting computation: the successful claim still consumes an attempt. An exhausted expired third attempt is failed, never reclaimed as attempt four.
- At lease expiry or a claim/renewal race, only one authoritative owner may succeed; an expired owner cannot revive its old lease, even before another worker reclaims the job.
- A paused worker may still be computing while a replacement processes the same job. Repeated execution is permitted; conflicting authoritative outcomes are not.
- Stale failure updates must be fenced as strictly as stale success and renewal updates; an old owner cannot fail a newer successful attempt.
- Completion and final report become authoritative together; retrieval must not expose succeeded without its complete report or a report paired with a non-success status.
- A retryable failed attempt returns to queued with a persisted next-eligible time; it must not be immediately reclaimed in a tight loop or remain permanently running.
- Valid existing queued records from features 002–007 become eligible for processing without resubmission; established submission validation still applies to new requests.
- API restart, worker restart, and overlapping workers preserve stored input, attempts, terminal results, and ownership rules against the same intact database.
- Emoji sequences may contain several scalar values; combining marks count separately. Whitespace counts toward characters but splits words. No normalization, grapheme counting, punctuation splitting, or locale-specific segmentation is added.
- A client may observe queued followed directly by succeeded; durable transitions remain inspectable even when polling misses them.
- With no available workers or inaccessible database, wall-clock completion is not guaranteed. Recovery requires restored storage and an available worker; lease expiry alone does not execute work.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-008-01**: Process valid queued text_report jobs and durably store a deterministic report containing character and word counts as defined above. Preserve submission/retrieval routes, acknowledgement, job identity, original text, and creation timestamp; extend retrieval with processing status and completed results. Reports MUST be exposed only with succeeded status. Existing queued jobs MUST be eligible without resubmission. Exact additive response fields remain deferred in DC-008-02. Acceptance: User Story 1 and report examples.
- **FR-008-02**: Persist lifecycle transitions and attempt information sufficient to inspect attempt number, start/outcome, retry eligibility, and terminal outcome. Support queued → running → succeeded or failed, with running → queued for eligible retries/recovery. Limit each job to three total successful claims, including claims abandoned by worker loss, not three retries after an initial attempt. Retryable failures MUST use a persisted finite delay; exhausted work MUST reach failed and MUST NOT start attempt four. Terminal outcomes MUST be immutable. Timing bounds remain deferred in DC-008-01. Acceptance: User Story 2 scenarios 2 and 4 and User Story 3 scenarios 1–2.
- **FR-008-03**: Claim eligible work atomically with a finite lease and attempt-specific ownership. Only the valid unexpired current owner may renew or change an owned attempt. Expired work MUST be recoverable within the remaining budget, while every stale state-changing update, including success, failure, renewal, and retry scheduling, is rejected even if the old owner resumes. Renewals MUST be bounded and MUST NOT perpetually strand a job. Use the existing PostgreSQL durable queue; no broker is added. Acceptance: User Story 2 and User Story 3 scenarios 4–5.
- **FR-008-04**: Guarantee one authoritative final report for each succeeded job and one authoritative terminal outcome per job under at-least-once processing. Completion status and report MUST become authoritative together, and no stale or duplicate execution may overwrite them. A failed job MUST have a safe diagnostic and no successful report. Do not claim exactly-once execution. Acceptance: AC-008-02, stale-owner scenarios, completion/disappearance cases, and repeated terminal retrieval.
- **FR-008-05**: Support graceful worker termination: stop new claims, bound shutdown and lease renewal/expiry, finish only valid owned work within the bound, and leave unfinished work recoverable. Invalid persisted work and repeatedly failing jobs MUST reach failed without blocking unrelated work or exposing stack traces, credentials, or full payloads in failure diagnostics. Provide documented API and worker process operation and safe inspection of attempts, ownership, terminal outcomes, and failures. Graceful/timing and public representation choices remain deferred below. Acceptance: User Story 3, AC-008-03, and later review of sanitized diagnostics and operating instructions.

### Key Entities

- **Job**: Existing UUID, type, original text, UTC creation timestamp, and durable status, now extended from queued-only behavior to running/succeeded/failed and bounded retry eligibility.
- **Text Report**: The immutable authoritative character and word counts for a succeeded job, computed from unchanged input.
- **Attempt**: One successful claim numbered one through three, with persisted start, ownership, outcome, and any retry eligibility. A crash does not erase its budget consumption.
- **Lease**: Finite current ownership for an attempt, with expiry and bounded renewal; expiry invalidates the owner and permits recovery or exhaustion handling.
- **Processing Diagnostic**: A sanitized reason for attempt failure or terminal failure, without secrets, internal stack traces, or unnecessary submitted text.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that processing exists. No throughput, completion-speed, or availability target is invented.

- **SC-008-01**: Every report example reaches succeeded under available storage/workers and matches both expected counts exactly; repeated retrieval and restart preserve 100% of final reports and original public job fields.
- **SC-008-02**: In all two-worker and stale-owner cases, each succeeded job has exactly one authoritative final report, zero conflicting authoritative terminal outcomes, zero accepted stale updates, and no invalid lifecycle transitions.
- **SC-008-03**: Every controlled post-claim worker loss is recovered without resubmission or manual data editing when storage and a worker are available: remaining-budget jobs complete or retry, and exhausted third attempts fail with no fourth claim. Numeric recovery/expiry limits remain incomplete pending DC-008-01.
- **SC-008-04**: Controlled repeated retryable failures consume at most three attempts and terminate failed with a safe diagnostic; controlled transient failures may succeed within the budget, and unrelated valid jobs still complete. Retry-delay verification uses the bounds to be resolved in DC-008-01.
- **SC-008-05**: Every controlled graceful stop accepts zero new claims after shutdown begins and ends within the documented bound, with owned work either durably completed under valid ownership or recoverable after lease expiry. Exact timing verification remains incomplete pending DC-008-01.
- **SC-008-06**: Compatibility checks preserve valid acknowledgement and original retrieval fields, reject invalid submissions without creating jobs, and distinguish malformed, unknown, and unavailable-storage cases. Diagnostics reveal zero secret values or internal stack traces; additive result/progress response assertions remain incomplete pending DC-008-02.

## Assumptions

- Provisional: three attempts means the original attempt plus at most two further claims; worker crashes and expired claims consume budget. Terminal failure caused by exhaustion needs no fourth execution attempt.
- Provisional: permanent invalid persisted work fails immediately; controlled retryable execution failures use the remaining budget and finite retry delay. A test failure is a verification facility, not a new public failure-trigger endpoint.
- Provisional: failed retryable attempts return to queued with a next-eligible time; terminal succeeded/failed jobs are not automatically requeued and no manual retry endpoint is added.
- Provisional: the original HTTP 202 queued acknowledgement describes acceptance, not a promise that later retrieval will still be queued. Progress/results are additive; existing identifiers, payloads, and creation timestamps remain unchanged.
- The report uses Unicode scalar-value counting and Unicode-whitespace splitting from the overview. Input is neither trimmed nor normalized, and punctuation remains part of a word.
- Provisional: API and worker are separate process modes in one codebase, per project direction. Exact deployment resources, claim/fencing mechanism, schema, versions, and commands belong in later planning.
- Recovery assumes an intact database, restored access, and at least one functioning worker. No fairness, queue ordering, uninterrupted service, or permanent outage recovery guarantee is introduced.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 007**, [Argo CD deployment reconciliation](../007-argocd-gitops/spec.md), establishes the learning/deployment stage. Dependency implementation need not exist to draft processing; runtime correctness depends on durable storage and available workers, not continuous repository access.
- [Feature 001](../001-job-api-health/spec.md) defines existing submission, retrieval, errors, health, and graceful API shutdown. This feature explicitly supersedes its FR-006 and queued-only acceptance expectations, plus equivalent queued-only statements in features 002–007, only by adding processing transitions and results. Earlier specifications remain unchanged as records of their own stages.
- Feature 002's replacement of temporary storage remains in effect. Preserve confirmed durable commitment before HTTP 202, UUID identity, HTTP 200 retrieval with original fields, unknown valid UUID 404 after a successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, concurrency correctness, independent API liveness, storage-aware readiness, and bounded API shutdown.
- Preserve the overview's non-whitespace input requirement, 10,000 Unicode scalar-value text limit, and 64 KiB request-body limit. Existing queued records require no client resubmission; no worker execution is added to the submission request itself.
- Earlier migration ownership, startup/storage bounds, protected persistence, image delivery, and ignored-workflow choices remain dependencies. Do not resolve them silently or import future feature 009's rollout-compatible migration design.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and named project constraints. Processing implementation and eventual deployment can be planned later without rewriting prior features.

## Out of Scope

- External side effects, arbitrary user code execution, a message broker, scheduled jobs, and a web UI.
- Exactly-once execution, new job types, submission deduplication, listing, cancellation, deletion, manual requeue endpoints, and configurable unlimited retries.
- Production queue availability, database-loss recovery, automatic schema rollback, and rollout-compatible schema evolution beyond this feature's processing data needs.
- New public exposure, automatic deployment PR creation, and changes to prior publishing or pruning policies.
- Clarification sessions, plans, tasks, application code, manifests, migrations, tests, worker execution, deployments, provisioning, or modifications to prior specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-008-01 — Retry, lease, and shutdown timing**: [NEEDS CLARIFICATION: What finite retry-delay policy, lease duration/renewal cadence and maximum renewal period, recovery observation bound, and worker shutdown bound should apply consistently with existing storage-operation and API-shutdown limits?] Affects FR-008-02/03/05, recovery and graceful-stop scenarios, and SC-008-03/04/05. Values are not invented in this draft; renewal must not make abandoned or stuck work permanently unrecoverable.
- **DC-008-02 — Additive retrieval representation**: [NEEDS CLARIFICATION: Which additive public fields and timestamp semantics should represent the two report counts, processing progress, terminal diagnostics, and any public attempt information while retaining all existing retrieval fields?] Affects FR-008-01/05 and public response assertions. Counts and lifecycle meanings are fixed above; attempt/lease inspection must exist for operators but does not imply exposing internal ownership tokens publicly.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
