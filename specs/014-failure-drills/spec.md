# Feature Specification: Controlled Failure and GitOps Recovery Drills

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: practice diagnosing common local failures and recovering with evidence through five separate reversible drills, Git-based configuration recovery, retained persistent data, and verified healthy completion.

**Roadmap ID**: 014 — Controlled failure and GitOps recovery drills

**Feature Directory**: `specs/014-failure-drills`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of failure injection. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including selected environment, baseline state, expected and actual signals, diagnostic commands, Git/image revisions, recovery actions, data comparisons, and post-recovery job results. Actual commands and operational runbooks are deferred; none are supplied or executed in this draft.

### User Story 1 - Distinguish five local failure classes (Priority: P1)

An operator performs one reversible drill at a time in the selected lab environment and uses probes, events, structured logs, metrics, and reconciliation status to explain the observed symptom.

**Why this priority**: Recognizing different failure causes is the first step toward the appropriate recovery action.

**Independent Test**: From a healthy recorded baseline, perform each drill separately, compare observations with its defined signal, and fully recover before attempting the next drill.

**Acceptance Scenarios**:

1. **AC-014-01 — Given** an explicitly selected lab environment meeting the preconditions below, **When** each of the five drills is performed separately, **Then** its expected primary signal is demonstrated using recorded health, event/log, metric, or drift evidence, without assuming that every signal or alert fires for every drill.
2. **Given** a failure observation, **When** the operator follows its diagnostic sequence, **Then** they distinguish a broken readiness configuration from an unavailable database, a failed image pull/start from healthy old pods, stateless drift from changed Git intent, and worker loss from an API that can still accept queued work.
3. **Given** the selected namespace/Application and protected database/PVC identities, **When** the target is inspected before injection, **Then** a wrong environment or missing recovery prerequisite prevents the drill from starting; no unrelated namespace, cluster-wide control, or database data volume is targeted.
4. **Given** collection or reconciliation is delayed or unavailable, **When** expected observations are assessed, **Then** missing evidence is recorded as such rather than counted as a demonstrated failure signal or successful recovery.

### Required Separate Drills

All drills require a healthy baseline, recorded compatible image/schema versions, known persistent records/reports, working diagnostic access, a documented reversal, and a retained verified backup/recovery prerequisite under feature 013. They do not intentionally delete data, claims, namespaces, or the cluster.

| Drill | Additional precondition and injected condition | Expected primary signal | Recovery and required check |
| --- | --- | --- | --- |
| Broken readiness probe | Apply a controlled incorrect readiness configuration through reviewed Git intent; keep liveness separately meaningful | Readiness probe failures and unready workload/rollout; sync may succeed while health fails, and the process need not be dead | Correct/revert Git configuration, reconcile, and verify genuine readiness and job completion |
| Invalid image | Select a controlled invalid image reference through Git without changing schema | Image pull/start or rollout failure in workload events/status; healthy old pods do not prove the new image runs | Revert/correct the desired image in Git to a known schema-compatible digest and verify actual running identity and behavior |
| Database outage | Temporarily interrupt only the selected environment's database availability while retaining its PVC and data | Storage-dependent readiness/job failures, independent API liveness while the process remains live, and relevant sanitized storage diagnostics | Reverse the disruption, restore availability of the same stored database, reconcile any changed intent, and verify records and new work |
| Manual stateless drift | Directly change one harmless managed stateless field while Git remains unchanged | Observable difference from Git or controller correction evidence; automated self-healing may remove the difference quickly | Let Argo CD restore Git intent, verify the live field, and confirm no diagnostic mutation remains |
| Killed worker | Terminate a selected worker after an observable claim with remaining attempt budget, retaining another/replacement worker for recovery | Worker loss/progress interruption and eventual lease expiry/reclaim; the API may stay ready and no backlog alert is guaranteed for a short interruption | Restore worker availability, observe valid lease recovery and stale-owner fencing where exercised, and verify the job's authoritative terminal outcome without resubmission |

---

### User Story 2 - Recover desired configuration through Git (Priority: P1)

An operator restores the known intended application configuration through a Git correction or revert, or allows reconciliation to remove a transient direct mutation, and verifies both desired/live state and actual service behavior.

**Why this priority**: A live repair that leaves incorrect Git intent can be overwritten and cannot establish repeatable recovery.

**Independent Test**: Recover the broken readiness and invalid-image changes through reviewed Git, then compare the intended revision, effective desired configuration, live state, and a completed job.

**Acceptance Scenarios**:

1. **AC-014-02 — Given** a controlled broken rollout, **When** a reviewed corrective Git change or revert is merged and reconciliation completes, **Then** Argo CD's observed revision corresponds to the recovery change, effective live configuration matches desired state, and the actual image/readiness and application behavior are verified rather than inferred from sync alone.
2. **Given** a direct diagnostic mutation or temporary disruption, **When** recovery finishes, **Then** managed fields return to Git intent and every temporary operational change is accounted for; no undocumented live override or disabled self-healing remains.
3. **Given** a rollback image, **When** it is considered for recovery, **Then** its compatibility with the current schema and API/worker lifecycle is established using feature 009's contract; an image/Git revert is not represented as a schema reversal or data restore.
4. **Given** recovery cannot complete within the documented observation/abort boundary, **When** that boundary is reached, **Then** the drill is marked incomplete/failed, recovery remains the priority, and no subsequent drill begins until health is restored and verified.

---

### User Story 3 - Prove preservation and write an incident account (Priority: P2)

An operator confirms that persistent records remain usable and new work completes after each recovery, then writes a short evidence-based incident account.

**Why this priority**: A green deployment status does not establish that data and processing survived the exercise.

**Independent Test**: After each recovered drill, retrieve known records/reports, complete a new known-input job, inspect desired state and health, and review the incident account against recorded evidence.

**Acceptance Scenarios**:

1. **AC-014-03 — Given** a recovered drill and the recorded baseline dataset, **When** known jobs are retrieved, **Then** their identities, original text, creation timestamps, and authoritative terminal reports remain intact; in-progress work may have advanced only through feature 008's valid transitions and attempt/lease rules.
2. **Given** the recovered environment, **When** a new valid job is submitted, **Then** it is durably accepted and completes with the exact expected report; readiness, workload health, current image, and relevant local alert/metric state are consistent with the healthy baseline or documented normal activity.
3. **Given** a completed drill, **When** its incident account is reviewed, **Then** it states preconditions, expected signal, observed symptom and cause, diagnostic commands/outcomes, recovery action, relevant Git/image/schema identities, data verification, elapsed observations, and any discrepancy or follow-up without exposing secrets or payloads.
4. **Given** dev and staging share a local cluster, **When** the selected environment recovers, **Then** the other's desired configuration and persistent data remain unchanged by the drill; any observed shared-capacity impact is recorded rather than claiming independent failure domains.

### Edge Cases

- Self-healing corrects stateless drift before an operator captures a screenshot: controller/event evidence can demonstrate correction; do not extend the disruption merely to fabricate a persistent fault.
- Git sync succeeds but a new rollout remains unhealthy, or old pods keep serving: inspect actual image and readiness, not just a single status.
- Wrong readiness configuration can hide a healthy process; a database outage should not itself fail API liveness. Keep those symptoms distinct.
- Automatic database workload replacement/reconciliation may shorten an outage. Record the actual mechanism and observed interval without disabling shared controls or pretending an unobserved alert fired.
- Text processing may complete too quickly to kill a worker after claim. The eventual controlled test method must make ownership observable without adding a public arbitrary-failure endpoint or modifying authoritative reports manually.
- A lost attempt consumes budget; use a test job with remaining attempts. Legitimately exhausted work is a terminal failed job, not proof that the entire environment is unhealthy.
- An outstanding old lease expires while a replacement runs: preserve fencing, reject stale updates, and never reset attempts to make the exercise appear successful.
- Missing scrape data or offline laptops delay observation; no fixed alert or recovery-time guarantee is implied.
- Shared-base Git changes can affect both environments. Target-local exercises must limit effective desired changes to the chosen environment.
- Missing backup/key/schema compatibility prevents a safe start. Actual data corruption would require the separately reviewed feature 013 recovery path, not improvised source overwrite or continued drills.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-014-01**: Provide five separate reversible lab drills for broken readiness, invalid image, database outage, manual stateless drift, and killed worker as defined above. Each MUST have an observable targeted condition, a reversal/recovery path, and no intentional persistent-data deletion. Run one drill at a time against the explicitly selected environment. Acceptance: User Story 1 and the required drill table.
- **FR-014-02**: For every drill, document preconditions, environment/resource identities, expected signals, diagnostic commands and observed output, recovery actions, and actual results in a short incident account. Include baseline/recovery Git and image/schema identities, data checks, elapsed observations, and deviations. Redact credentials, keys, payloads, and secret render output; do not fabricate signals or outcomes. Acceptance: AC-014-01, User Story 1 scenario 4, and User Story 3 scenario 3.
- **FR-014-03**: Recover changed desired deployment configuration through a reviewed Git correction or revert. Direct diagnostic mutations MUST be transient and fully reconciled back to Git intent; preserve automated sync/self-healing and record any temporary control changes and restoration. Verify observed revision, effective live configuration, actual image, and healthy behavior independently of sync status alone. Acceptance: AC-014-02 and User Story 2 scenarios 1–2.
- **FR-014-04**: After every drill recovery, verify known persistent records and authoritative reports, valid progression of unfinished work, and successful new job completion. Establish schema/image compatibility before image rollback; neither a Git revert nor image rollback restores database data or contracts schema. Keep feature 013's verified backup/recovery input available without invoking restore unnecessarily or overwriting the source. Acceptance: AC-014-03, User Story 2 scenario 3, and User Story 3 scenarios 1–2.
- **FR-014-05**: Restrict all disruptive experiments to the chosen lab environment, provisionally dev, with explicit target validation and protected database/PVC scope before starting. Define observation/abort and recovery boundaries consistent with existing timing contracts. Leave the environment genuinely healthy, configured as intended, with no pending diagnostic overrides after each drill; do not start another drill until this is verified. Record unexpected effects on shared-cluster resources rather than promising complete fault isolation. Numeric observation/abort criteria remain deferred in DC-014-01. Acceptance: User Story 1 scenario 3, User Story 2 scenario 4, and User Story 3 scenario 4.

### Key Entities

- **Drill Definition**: A reversible condition, target scope, prerequisites, expected signals, diagnostic procedure, recovery action, and completion/abort criteria.
- **Baseline Record**: Selected environment, compatible Git/image/schema identities, known persistent jobs/reports, working health and collection, and verified external recovery prerequisites.
- **Incident Account**: A short sanitized record of expected versus actual symptoms, evidence, cause, corrective change, elapsed observations, recovery verification, and follow-up.
- **Recovery Verification**: Agreement between desired/live configuration, relevant health signals, preserved records/reports, and a successfully completed new job.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that drills have run. No production recovery-time, alert-delivery, availability, or zero-downtime guarantee is invented.

- **SC-014-01**: All five separate drills have complete definitions and later evidence of their expected primary signal; zero missing observations are represented as demonstrated signals.
- **SC-014-02**: Every broken desired-configuration rollout is recovered through a recorded reviewed Git correction/revert and verified against intended revision, effective live state, and actual application behavior; all direct diagnostic mutations are accounted for and reconciled.
- **SC-014-03**: After each recovered drill, 100% of sampled known records retain identity/input/creation time and immutable terminal reports; unfinished work follows valid lifecycle/attempt rules, and at least one new job completes with exact expected counts.
- **SC-014-04**: Each completed incident account includes every FR-014-02 field, contains zero secrets or raw payloads, and records discrepancies honestly. No subsequent drill starts before recovery verification passes.
- **SC-014-05**: All injections target only the selected lab scope, cause zero deliberate database/PVC deletions, and leave zero diagnostic overrides after successful recovery. The numeric observation/abort acceptance portion remains incomplete pending DC-014-01.

## Assumptions

- Provisional: use dev as the disposable selected environment, identified explicitly at execution. Staging and shared administration resources are not intentional injection targets.
- Provisional: representative known jobs include succeeded reports and eligible unfinished work. New smoke input Hello world yields 11 Unicode scalar values and two whitespace-separated words under feature 008.
- Provisional: broken probe/image desired changes use reviewed Git; manual stateless drift and process loss are temporary direct injections whose recovery is observed and reconciled. The exact method/commands belong in later planning/runbooks.
- Provisional: a retained verified backup and externally held keys/credentials are available before disruptive exercises; this draft does not claim either exists or authorize creating them now.
- Observation relies on functioning local diagnostic access and feature 011 collection. A short worker interruption need not trigger the backlog alert; evaluate only the signals actually expected under its documented window.
- Existing worker lease/retry, migration, and alert bounds remain unresolved dependencies; no new arbitrary timing value is introduced merely to fill the draft.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 009, 011, and 013**, [Compatible database changes during deployment](../009-safe-migrations/spec.md), [Metrics and operational dashboards](../011-observability/spec.md), and [Database backup and verified restore](../013-backup-restore/spec.md), for rollback compatibility, observable diagnostics, and verified external recovery prerequisites. Dependency code need not exist to draft these exercises.
- [Feature 007](../007-argocd-gitops/spec.md) supplies reviewed Git desired state, self-healing, private reconciliation, and protected persistence; feature 010 supplies environment identities while retaining shared-cluster failure risks. No drill may silently relax those boundaries.
- [Feature 008](../008-background-worker/spec.md) supplies worker-loss recovery, three total attempts, leases, stale-owner fencing, deterministic reports, and immutable terminal outcomes. Its timing and retrieval-format decisions remain inherited prerequisites; the worker drill does not claim exactly-once execution.
- [Feature 001](../001-job-api-health/spec.md) governs original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with established fields/results, unknown valid UUID 404 after successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health behavior, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- Feature 012 secret/key recovery and no-plaintext diagnostic boundaries remain in force. Open pruning, migration, timing, alert, backup-custody, and cutover decisions remain owned by their earlier specifications and are not silently resolved here.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Later cluster rebuild is not part of these targeted reversible drills; previous managed artifacts and ignore rules remain unchanged.

## Out of Scope

- Chaos platforms, production fault injection, real alert delivery, paging integrations, and cloud-provider outage tests.
- Deliberate data corruption/deletion, PVC/namespace/cluster destruction, node disaster recovery, automatic source overwrite, and the full cluster rebuild exercise.
- Schema contraction, incompatible historical image rollback, altered job processing semantics, public failure-trigger endpoints, or changes to environment permissions.
- Clarification sessions, plans, tasks, operational commands/runbooks, fault injection, Git changes, tests, process termination, database disruption, restores, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-014-01 — Observation and abort boundaries**: [NEEDS CLARIFICATION: What per-drill observation and abort/recovery criteria should apply, using the accepted lease/retry, rollout/migration, and scrape/alert timing bounds, so expected transient behavior is distinguishable from a failed recovery?] Affects FR-014-05, User Story 2 scenario 4, and SC-014-05. All five drills must be reversible and end with healthy verification, but numeric timing values are not invented while upstream bounds remain open.

This question is recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
