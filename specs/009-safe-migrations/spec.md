# Feature Specification: Compatible Database Changes During Deployment

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: change the schema without breaking the currently running application or its immediate rollback version; demonstrate an additive expansion, coordinated migration execution, visible deployment failure, and data-preserving image rollback through Git.

**Roadmap ID**: 009 — Compatible database changes during deployment

**Feature Directory**: `specs/009-safe-migrations`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of implemented migrations. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including migration version/outcome, old/new image digests, reviewed Git revisions, compatibility results, rollout status, and sanitized diagnostics.

### User Story 1 - Expand the schema before progressing deployment (Priority: P1)

An operator applies a compatible expansion while the current API and workers continue to use existing job data, then permits the new application version to become ready only after migration succeeds.

**Why this priority**: A migration must not turn a routine application update into incompatible storage or an incorrectly healthy deployment.

**Independent Test**: With the previous application version running and representative jobs stored, apply the expansion, verify old-version operations, and then deploy the new version against the expanded schema.

**Acceptance Scenarios**:

1. **AC-009-01 — Given** the previous compatible API and worker version running against the baseline schema with existing jobs, **When** the additive expansion is applied, **Then** old-version submission, retrieval, and processing still work, existing records remain accessible, and established job identity, input, and completed reports are preserved.
2. **Given** a successful expansion, **When** the new API and worker version starts, **Then** it supports existing records without the optional value as well as records containing that value, and readiness succeeds only after required migration completion is established.
3. **Given** two deployment attempts requesting the same migration concurrently, **When** migration execution is attempted, **Then** concurrency protection prevents overlapping conflicting execution, only one successful application of the change is recorded, and the other attempt observes completion or a visible bounded failure rather than duplicating the change.
4. **Given** an already recorded successful expansion and existing jobs, **When** deployment setup is repeated, **Then** the migration is not applied twice and data is neither reset nor lost.

---

### User Story 2 - Roll back the application while retaining expanded data (Priority: P1)

An operator restores the immediately preceding compatible image through a reviewed Git change while leaving the expanded database intact.

**Why this priority**: The rollback path must be demonstrated before an image change is assumed safe to reverse.

**Independent Test**: Run the new version against the expanded schema, create representative records, restore the previous image through Git, and verify old and newly created records plus processing behavior.

**Acceptance Scenarios**:

1. **AC-009-02 — Given** the new version running against the expanded schema, with jobs created before and after the expansion, **When** the previous compatible image digest is restored through Git and reconciled, **Then** the previous API and worker versions operate against the same expanded schema and all those records remain accessible without a down migration.
2. **Given** a new-version record containing an optional label, **When** the old version reads and processes it after rollback, **Then** the original job behavior works and the unknown additive value is not erased by ordinary old-version operations; when the new version is restored, the value remains available.
3. **Given** succeeded, failed, queued, or leased work at the version transition, **When** compatible old/new processes overlap or restart, **Then** stored terminal reports remain authoritative and feature 008's attempt limit, lease recovery, and stale-owner fencing continue to hold; image rollback does not reset attempt budgets or replay terminal work.
4. **Given** a rollback decision, **When** the operator follows the recovery instructions, **Then** they distinguish compatible image rollback from forward repair and data restore, identify their prerequisites and data implications, and do not claim a Git image revert reverses schema or data changes.

---

### User Story 3 - Detect migration failure and stop progression (Priority: P2)

An operator receives a visible migration failure and can decide how to recover without allowing a schema-dependent release to proceed or silently deleting data.

**Why this priority**: Failure reporting and a real rollout gate are essential when the happy-path migration does not complete.

**Independent Test**: In a disposable environment, force a migration failure and a separate timeout/concurrency-blocked case, then inspect migration outcome, rollout progression, existing records, and the documented recovery path.

**Acceptance Scenarios**:

1. **AC-009-03 — Given** a disposable lab with existing jobs, **When** a controlled migration failure occurs, **Then** the rollout fails visibly, the new schema-dependent release does not progress to successful readiness, diagnostics identify the migration and cause, and no existing job data is silently discarded.
2. **Given** blocked migration execution or an operation exceeding its permitted bound, **When** the documented timeout is reached, **Then** the attempt reports a bounded visible failure and does not continue deployment as though migration succeeded. An uncertain outcome must be inspected before retry.
3. **Given** a still-compatible previous version serving the expanded or unchanged schema after a failed deployment attempt, **When** health is inspected, **Then** its genuine readiness may remain healthy while the failed migration/new rollout remains visibly unsuccessful; always-healthy probes do not conceal the deployment gate failure.
4. **Given** a failed or uncertain migration, **When** recovery is attempted, **Then** the operator checks actual schema and migration tracking, follows documented repair/retry or compatible-image rollback decisions, and does not delete records, edit tracking to fake success, or run an automatic down migration.

### Edge Cases

- A migration applies but the process dies before reporting success: inspect durable migration/schema state before retrying; do not assume every failed invocation means no change occurred.
- Two reconcilers, API starts, worker starts, or operator invocations overlap: they must share the one migration execution contract, not become independent competing migration owners.
- An optional value is absent in old records or writes from the old version: the new version uses the backward-compatible absence/default behavior without requiring destructive backfill.
- Old processes encounter new-version records: optional data must not prevent existing job operations or be overwritten accidentally.
- The new image starts against the unexpanded schema: do not admit it as ready or allow migration-dependent processing to run before prerequisites are met.
- Migration failure leaves some additive effects: expose actual state and a safe next action without claiming transactional rollback or safe blind retry unless the later design establishes it.
- Schema locks can affect active operations: include bounded migration/lock waits and observable compatibility checks; no zero-downtime guarantee is inferred from additive design alone.
- Git revert restores images, not historical database contents; writes and reports made by the new version remain after compatible image rollback.
- API/worker version overlap must preserve feature 008's ownership and terminal-state semantics; compatibility is not only the ability to read a table.
- Destructive contraction, namespace/PVC deletion, or restoring an old database snapshot can remove data and are not routine rollback operations in this feature.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-009-01**: Demonstrate a versioned additive schema expansion using an expand/contract approach, provisionally an optional job label with absent/unset as a backward-compatible default. Existing records and old-version writes MUST remain valid without mandatory client input, destructive backfill, or changed report calculations. The new version MUST support both absent and present optional values. No new public label endpoint or required submission field is introduced by this example. Acceptance: User Story 1 scenarios 1–2 and User Story 2 scenario 2.
- **FR-009-02**: Define one migration execution responsibility/mechanism for deployment, with shared concurrency protection, finite execution and contention timeouts, durable applied-version tracking, actionable sanitized failure reporting, and explicit rollout ordering. Required expansion MUST complete before the new schema-dependent API becomes ready or its workers process work. Repeated setup MUST NOT duplicate an applied change, and overlapping invocations MUST NOT execute conflicting migrations concurrently. Mechanism/ownership and numeric bounds remain deferred in DC-009-01/02. Acceptance: User Story 1 scenarios 3–4 and User Story 3 scenarios 1–2 and 4.
- **FR-009-03**: Document and demonstrate the compatibility matrix below for the exact old and new API/worker image versions. Both versions MUST perform established job operations against the expanded schema, including reads of pre-expansion records and new-version records, without erasing additive data or breaking lease/attempt/result guarantees. Separate any destructive contraction into a future reviewed change after the rollback requirement is reconsidered. Acceptance: AC-009-01, AC-009-02, and User Story 2 scenarios 2–3.
- **FR-009-04**: A failed, timed-out, incomplete, or uncertain required migration MUST stop new-release progression and remain visible in migration and rollout status. Probes MUST represent genuine application readiness and MUST NOT bypass the migration gate. A compatible old version remaining healthy MUST NOT be confused with a successful new deployment. Acceptance: User Story 3 scenarios 1–3 and new-image/unexpanded-schema edge case.
- **FR-009-05**: Provide a recovery decision guide distinguishing compatible image rollback, forward repair/retry after inspecting actual state, and data restore when needed. State explicitly that image rollback neither reverses schema nor restores data, and prohibit automatic down migrations. Unsafe future changes require a separately reviewed recovery procedure and a verified usable backup with documented restore prerequisites before execution. This feature MUST NOT introduce or execute destructive contraction or claim a backup exists without evidence. Acceptance: User Story 2 scenario 4, User Story 3 scenario 4, and later review of the recovery guide.

### Required Compatibility Matrix

Old means the immediately preceding supported API/worker release, already supporting feature 008; new means the release demonstrating this expansion. Exact digests are recorded during later implementation. Rollback to a queued-only pre-worker release is not implied.

| Application version | Baseline schema before expansion | Expanded schema |
| --- | --- | --- |
| Old API and worker | Existing supported behavior | Required: submission, retrieval, processing, and durable results work; additive values remain intact |
| New API and worker | Not an eligible ready/processing deployment until expansion succeeds | Required: old records and absent/default optional values work, and present optional values are preserved |

New-version records on the expanded schema must remain usable by the old version. Terminal reports and attempt history stay intact; ongoing work may progress through valid lifecycle transitions rather than being frozen for comparison.

### Key Entities

- **Migration Version and Outcome**: The durable identity and observed state of an expansion, distinguishing applied, failed, incomplete, and uncertain execution from a successful rollout.
- **Compatibility Pair**: The exact old and new API/worker release digests and the schema versions on which their supported behavior is demonstrated.
- **Additive Job Value**: A provisional optional label whose absence is valid and whose presence must survive old-version operations without altering existing job semantics.
- **Rollout Gate**: Evidence that required schema prerequisites succeeded before the new application becomes ready or processes work.
- **Recovery Decision**: The chosen compatible image rollback, forward repair/retry, or separately justified data restore, including backup prerequisites and data implications where applicable.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that migrations or rollouts have run. No speed, availability, or zero-downtime target is invented.

- **SC-009-01**: Every required supported cell of the compatibility matrix passes representative submission, retrieval, processing, and stored-result checks, including old and new records; zero existing job identities, input values, authoritative terminal reports, or additive values are lost or corrupted.
- **SC-009-02**: Repeated and concurrent setup cases yield one recorded successful application of the expansion and zero duplicate or conflicting applications. Exact execution/coordination acceptance remains incomplete pending DC-009-01.
- **SC-009-03**: In AC-009-02, Git selects the documented previous image, the expanded schema remains in place, and 100% of sampled pre-expansion and new-version records remain accessible while feature 008's processing invariants hold; zero down migrations occur.
- **SC-009-04**: Every forced migration failure, timeout, or uncertain completion blocks successful progression of the new release and produces an identifiable diagnostic, with zero silent data loss and zero false rollout-success claims. Numeric timeout acceptance remains incomplete pending DC-009-02.
- **SC-009-05**: Following only the recovery guide, an operator can distinguish image rollback, schema repair, and data restore, identify when backup/restore prerequisites are mandatory, and explain why Git image reversion alone cannot recover deleted data. No unsafe change is represented as authorized without those prerequisites.

## Assumptions

- Provisional: use an optional job label as the illustrative expansion; unset/absent is valid for old records and old-version writes. The example is not a request for new public label-management features.
- Provisional: the rollback window covers one immediately preceding compatible API/worker release, not arbitrary historical versions. Exact release identities belong in later evidence.
- Provisional: the demonstration uses an intact local PostgreSQL database and representative queued, running, succeeded, and failed work. Legitimate processing transitions continue; terminal outcomes and original input remain immutable.
- Provisional: the prior image remains available by digest and the desired version is changed through reviewed Git under feature 007. Successful rollback does not depend on mutating tags.
- No migration coordination design, SQL, schema layout, runner type, timeout values, or versions are selected here. The single execution contract must reconcile earlier unresolved migration ownership rather than add another independent path.
- Verified backup and restore capability is a prerequisite for unsafe future changes, not a claim that the later backup feature is implemented or a reason to provision backups during drafting.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 008**, [Durable background job processing](../008-background-worker/spec.md), for the working API/worker lifecycle, deterministic reports, bounded attempts, leases, fencing, and authoritative terminal results. Schema compatibility must include these semantics, not reinstate queued-only behavior.
- [Feature 001](../001-job-api-health/spec.md) supplies original submission/retrieval, validation, error, health, and API-shutdown behavior; feature 002 replaces temporary storage and feature 008 replaces queued-only lifetime behavior. This feature changes neither public job meaning nor retry/report guarantees.
- Preserve HTTP 202 plus UUID on durable acceptance, HTTP 200 retrieval with existing fields/results, unknown valid UUID 404 after a successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, independent liveness, storage-aware readiness, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value text limit, and 64 KiB body limit.
- [Feature 007](../007-argocd-gitops/spec.md) supplies reviewed Git desired state, private reconciliation, visible sync/health, and protected persistence; feature 006 supplies immutable images. Its earlier baseline-compatible image revert is extended here with an explicit expanded-schema compatibility demonstration, without modifying that specification.
- Migration ownership remains unresolved in features 002, 005, and 007. This feature must establish one coherent deployment execution contract during later clarification/planning; it does not silently select or modify their mechanisms. Feature 008's timing and retrieval-format questions remain inherited prerequisites for final compatibility checks.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Dependencies are design prerequisites; implemented code is not required for this draft. Future backup/restore features remain separate.

## Out of Scope

- Destructive contract migrations, dropping/renaming required fields, irreversible data transformation, and automatic down migrations.
- Zero-downtime claims without measurement, production availability guarantees, and compatibility with arbitrary historical releases.
- Implementing backup/restore, executing unsafe changes, restoring snapshots, or treating image rollback as data recovery.
- New label-management endpoints, mandatory client input, job types, processing semantics, publishing policies, or public network exposure.
- Clarification sessions, plans, tasks, SQL, migration files, application code, manifests, tests, deployments, provisioning, or modifications to prior specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-009-01 — Single migration responsibility**: [NEEDS CLARIFICATION: Which single deployment migration execution responsibility should be accepted across baseline initialization and schema expansion, including coordination of operator, reconciliation, API, and worker starts before new-version readiness/processing?] Affects FR-009-02, concurrency/repeat-setup scenarios, and SC-009-02. One coherent owner and concurrency boundary are required; its execution design remains deferred.
- **DC-009-02 — Migration and contention bounds**: [NEEDS CLARIFICATION: What finite migration execution and concurrency/lock-wait timeouts should apply, and how should a timed-out or uncertain attempt be inspected and retried before rollout can resume?] Affects FR-009-02/04, User Story 3 scenario 2, and SC-009-04. Reconcile with earlier storage, shutdown, worker-lease, and deployment bounds; no numeric target is invented.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
