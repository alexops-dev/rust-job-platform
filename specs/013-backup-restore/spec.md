# Feature Specification: Database Backup and Verified Restore

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: recover application data from an independently stored logical backup, restore first into a clean isolated target, prove jobs and reports are usable, and record measured recovery evidence without production RPO/RTO guarantees.

**Roadmap ID**: 013 — Database backup and verified restore

**Feature Directory**: `specs/013-backup-restore`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of backups. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including source/target identities, backup status and recovery point, version compatibility, measured durations, record comparisons, fresh API/worker behavior, and failure outcomes. Evidence must exclude credentials, private keys, raw backup contents, and unnecessary submitted text.

### User Story 1 - Produce an independent identifiable backup (Priority: P1)

An operator explicitly creates a logical database backup, records what it represents, and stores it outside both the source repository and the cluster's data volume.

**Why this priority**: Recovery needs a usable independent data artifact, not only Git configuration or another copy inside the volume being recovered.

**Independent Test**: Prepare known completed and queued jobs, create a backup through the eventual documented operation, and inspect its identity, completion record, external location, and access/retention controls without exposing the data.

**Acceptance Scenarios**:

1. **Given** a database with known succeeded reports and accepted queued jobs at a recorded recovery point, **When** the explicit logical backup operation completes, **Then** an independently stored backup is identified with UTC timestamps, source environment, schema/migration version, application image version, completion status, and measured elapsed duration.
2. **Given** a backup location and operator instructions, **When** location, tracking, access, and retention are inspected, **Then** the backup is outside the source repository and cluster data volume, is not tracked in Git, has documented authorized access, and is governed by the selected retention policy.
3. **Given** backup failure, interruption, or a full/unwritable destination, **When** the attempt ends, **Then** its failure or incomplete state is visible, the artifact is not presented as a completed usable backup, and the original database and previous verified backups remain intact.
4. **Given** a completed backup awaiting restore, **When** its record is reviewed, **Then** completion and restore verification are separate statuses; a successful export alone is not claimed to prove recoverability.

---

### User Story 2 - Prove restoration before considering cutover (Priority: P1)

An operator restores the backup to a clean isolated database and compares stored jobs and reports before attaching API/worker consumers for functional verification.

**Why this priority**: A backup is valuable only when it can reconstruct usable application data without putting the source at risk.

**Independent Test**: Restore to a new isolated target, compare records before processing resumes, then run target-only API/worker checks and record a cutover decision without automatically changing the source.

**Acceptance Scenarios**:

1. **AC-013-01 — Given** a completed backup with known succeeded and queued records, **When** it is restored into a clean isolated target with workers initially stopped, **Then** UUIDs, types, original text, creation timestamps, stored lifecycle/attempt state, and authoritative reports match the backed-up recovery point before new processing begins.
2. **AC-013-02 — Given** a restored database that passed record comparison and a compatible API/worker image with target-specific credentials, **When** target-only consumers start, **Then** existing succeeded reports remain unchanged, eligible restored queued jobs complete under the existing attempt/lease rules, and a new submission reaches succeeded with exact expected counts.
3. **Given** an independently stored backup, versioned configuration, and externally held keys/credentials, **When** isolated recovery is prepared, **Then** the operator can identify which input reconstructs configuration, which restores data, and which restores authentication/decryption authority; GitOps alone is not treated as database recovery.
4. **Given** successful isolated restore verification, **When** the operator reviews cutover, **Then** the decision records verification outcome, intended target, compatible versions, source writes after the backup, accepted data-loss implications, consumer redirection/coordination, and fallback considerations. No source deletion or automatic production-style cutover is implied.

---

### User Story 3 - Reject unusable backups without damaging the source (Priority: P2)

An operator sees a clear failure for incomplete, corrupt, or incompatible backups and can retry safely in an isolated target.

**Why this priority**: Recovery exercises must expose failures rather than silently overwrite the working database or declare partial restoration successful.

**Independent Test**: Supply incomplete and corrupt copies to the isolated restore path, inspect failure/status, and verify source records and the independently held valid backup remain unchanged.

**Acceptance Scenarios**:

1. **AC-013-03 — Given** an incomplete or corrupt backup and an explicitly isolated target, **When** restore is attempted, **Then** it fails clearly without modifying the original database, switching application consumers, or reporting the target verified. Any partial target state is identified as unusable pending clean recovery.
2. **Given** a nonempty target or a target matching the source identity, **When** restore prerequisites are evaluated, **Then** the operation refuses routine restore rather than silently overwriting data or restoring into the source.
3. **Given** incompatible application/schema expectations or missing required credentials/decryption authority, **When** restoration or functional verification is attempted, **Then** failure is actionable and sanitized; no automatic destructive migration, credential reset, or success claim conceals the missing prerequisite.
4. **Given** a failed attempt and an intact valid backup, **When** a new clean isolated target is prepared and verification is repeated, **Then** the operator can distinguish the failed attempt from a successful verified recovery without altering the source.

### Edge Cases

- Writes occur after the backup recovery point: later jobs or lifecycle changes are not promised restored. Record the snapshot boundary or an honestly described observation interval, not merely backup file completion time.
- The initial demonstration pauses submissions and workers around creation of the known recovery dataset. State this operating condition and any interruption instead of inferring online or zero-downtime backup guarantees.
- Restored queued jobs legitimately change after workers start: compare exact snapshot state before processing, then verify valid progression rather than demanding they remain queued forever.
- Restored running work may contain historical leases/owners: document how existing expiry, fencing, and three-attempt limits apply; never reset budgets or allow source workers to connect to the target accidentally.
- A completed backup may still be corrupt, missing required data, or incompatible: only successful restore and functional checks establish its verified status.
- Database roles/credentials or encrypted configuration may not be contained in the chosen logical backup scope. Record required external authentication, ownership, permissions, and key prerequisites explicitly.
- A local backup outside the cluster volume can still share the laptop's physical disk. This meets local independence only as documented and does not promise survival of workstation loss.
- Backups contain submitted data and may contain sensitive configuration. Git-secret encryption alone does not establish backup confidentiality; apply the selected backup access/protection policy.
- Target GitOps reconciliation or migration automation must not reconnect source consumers, prune protected storage, or mutate the restored schema before compatibility is assessed.
- Retention cleanup must distinguish failed/incomplete, completed-unverified, and verified backups and must not silently remove the only known verified recovery copy.
- Dev/staging backups and targets remain identified separately; restore is not an implicit workflow for copying development data into staging.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-013-01**: Provide an explicit logical PostgreSQL backup operation with source environment/database identity, UTC start/end timestamps, schema/migration and application image versions, completion status, measured duration, and a documented recoverable snapshot boundary or justified observation interval. Distinguish failed/incomplete, completed-unverified, and restore-verified artifacts. Use safely supplied credentials and exclude secret values from logs/evidence. Record backup scope and external role/authentication prerequisites without assuming all cluster state or credentials are included. Acceptance: User Story 1 scenarios 1, 3–4 and recovery-point/credential edge cases.
- **FR-013-02**: Store backup artifacts outside Git, the source repository, and the cluster data volume. Define local retention, authorized access, sensitive-data protection, available-storage handling, and safe cleanup that protects the only known verified copy. Document the shared-host failure limitations of local storage. Exact destination/retention/protection choices remain deferred in DC-013-01. Acceptance: User Story 1 scenario 2 and storage/retention edge cases.
- **FR-013-03**: Restore first to a clean explicitly identified isolated target, with no routine overwrite of a nonempty database or the source. Compare restored records/reports before enabling processing, then use compatible API/worker consumers and independently supplied target credentials to verify existing and new work. Failure MUST leave the source untouched, prevent a verified-success claim, and identify any partial target. Document the cutover decision and source-write implications; actual cutover requires a separate explicit operator choice. Cutover policy remains deferred in DC-013-02. Acceptance: User Story 2 and User Story 3.
- **FR-013-04**: State explicitly that GitOps restores declarative configuration, not database contents. Explain the separate recovery inputs: versioned configuration, retained data backup, compatible application/schema versions, and externally held credentials/decryption authority. Do not equate image/Git rollback, secret reconstruction, PVC recreation, or a successful sync with restoration of historical job data. Acceptance: User Story 2 scenario 3 and recovery-input inspection.
- **FR-013-05**: Record actual backup, isolated restore, and functional-verification start/end times and elapsed durations, with dataset scope and operating conditions, plus the backup's recoverable data point and known excluded later writes. Do not invent production RPO/RTO targets or report measured timings as guarantees. Incomplete/corrupt backup failures MUST be observable without damage to the source. Acceptance: AC-013-01/02/03, User Story 1 scenario 1, and inspection of later recovery evidence.

### Key Entities

- **Logical Backup**: Independently stored data artifact associated with a source environment, schema/application version, recovery point, status, and protection/retention policy.
- **Recovery Record**: Sanitized backup/restore/verification timestamps, measured durations, dataset conditions, snapshot boundary, comparisons, and outcome; contains no raw payload dumps or credentials.
- **Isolated Restore Target**: A clean separate database and target-only consumers/credentials, explicitly distinct from the original database and other environments.
- **Verification Dataset**: Known queued work and completed reports, with identifiers and expected state at the backup boundary; compared before resumed processing.
- **Cutover Decision**: The operator's documented decision on target verification, version compatibility, post-backup writes, data-loss implications, consumer coordination, and fallback, distinct from automatic source deletion.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that backup or recovery has occurred. No production recovery-point, recovery-time, speed, or availability guarantee is invented.

- **SC-013-01**: Every completed backup record identifies source, versions, timestamps, status, recoverable point/boundary, scope, and measured duration; failed or incomplete artifacts yield zero verified-recovery claims.
- **SC-013-02**: In AC-013-01, 100% of the known records/reports included at the backup boundary match in the fresh target before processing resumes, with zero lost identities, altered inputs, or changed authoritative terminal reports.
- **SC-013-03**: In AC-013-02, restored queued work progresses under existing retry/lease rules and new submissions complete with exact deterministic counts; previously completed reports remain unchanged and target consumers make zero writes to the original database.
- **SC-013-04**: All corrupt/incomplete and wrong/nonempty-target cases fail visibly, produce zero source-database changes, and never mark a partially restored target verified; failure evidence contains zero credentials or private keys.
- **SC-013-05**: An operator following the eventual instructions can locate an eligible independently stored backup, verify authorized access, explain its retention and host-failure limits, distinguish configuration/data/key recovery, and record a cutover decision supported by measured durations and stated post-backup data exclusions. Exact storage-policy and cutover assertions remain incomplete pending DC-013-01/02.

## Assumptions

- Provisional: one environment database is backed up and restored per exercise; dev/staging source and target identities remain explicit and separate.
- Provisional: the initial demonstration uses a controlled write-quiescent dataset, with submissions and workers paused long enough to establish known completed and queued states. Online backup under active writers is not claimed verified by that exercise.
- Provisional: compatible application images and schema prerequisites are available; target verification does not silently apply unrelated migrations, reset attempts, or rewrite authoritative reports.
- Provisional: the operator supplies safe database credentials and feature 012's external decryption authority where required. Database data backups and private-key backups are separate recovery artifacts.
- Independent storage means outside the repository and cluster data volume; it may still be local to the workstation. Off-host or disaster-resistant storage is not implied without evidence.
- Logical export format/tool versions, exact backup scope, commands, target creation, integrity-check mechanism, and measured dataset size belong in later planning/evidence. No script, dump, target, or recovery measurement is generated now.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 008 and 012**, [Durable background job processing](../008-background-worker/spec.md) and [Encrypted GitOps secrets](../012-encrypted-secrets/spec.md), for persisted jobs/reports/attempts and externally recovered authentication/decryption authority. Dependency implementation need not exist to draft this feature.
- Preserve feature 008's deterministic reports, bounded attempts, leases/fencing, and immutable terminal outcomes after restoration. Recovery does not claim that jobs acknowledged after the backup boundary are present or undo accepted source writes automatically.
- Features 007, 009, and 010, where present, supply protected persistence, compatible schema/application versions, migration failure gating, and isolated environments. Restore verification must avoid accidental source modification or automatic cutover through reconciliation. Their open migration, pruning, timing, and environment choices remain inherited dependencies.
- [Feature 001](../001-job-api-health/spec.md) governs original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with established fields/results, unknown valid UUID 404 after successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health behavior, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value text limit, and 64 KiB request-body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Later cluster-failure drills and repeatable rebuild may use verified backups, but are not executed or assumed implemented here. Existing specs and ignore rules remain unchanged.

## Out of Scope

- Point-in-time recovery, managed backup services, cross-region replication, automatic deletion of the source database, and production RPO/RTO guarantees.
- Automatic cutover, automatic source overwrite, data merging/replay of post-backup writes, continuous replication, and a workstation-loss recovery guarantee for same-host backups.
- Cluster provisioning, automatic decryption-key escrow, destructive schema migration, and changes to job semantics or environment permissions.
- Clarification sessions, plans, tasks, backup files, restore commands/scripts, data/key/credential inspection, backup/restore tests, actual cutover, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-013-01 — Local backup custody and retention**: [NEEDS CLARIFICATION: Which external-to-repository/cluster destination, authorized access and sensitive-data protection policy, and local retention/cleanup rules should apply, including protection of the only verified backup?] Affects FR-013-02, storage/retention acceptance, and SC-013-05. Backups must be independently stored; no destination, retention interval, or confidentiality mechanism is invented.
- **DC-013-02 — Cutover and post-backup writes**: [NEEDS CLARIFICATION: What explicit operator criteria should permit cutover after isolated verification, including handling of source writes after the recovery point, coordination of API/workers and GitOps, and the fallback decision?] Affects FR-013-03, User Story 2 scenario 4, and SC-013-05. Restoration verification is mandatory before considering cutover; automatic source deletion/overwrite and silent loss of later writes are excluded.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
