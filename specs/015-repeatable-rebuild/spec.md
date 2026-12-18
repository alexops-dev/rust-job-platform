# Feature Specification: Rebuild the Lab from Versioned Configuration

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: recreate a deleted local lab from source control, externally held keys, and a verified backup, with repeatable bootstrap, explicit manual prerequisites, protected repeated setup, and separately named destructive teardown.

**Roadmap ID**: 015 — Rebuild the lab from versioned configuration

**Feature Directory**: `specs/015-repeatable-rebuild`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of rebuild capability. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including checkout revision, prerequisite checks, selected lab identities, bootstrap results, external backup identity/recovery point, restore comparisons, image/schema versions, and completed-job evidence. Records must exclude secret values, private keys, and raw backup/payload contents.

### User Story 1 - Set up repeatably from a clean checkout (Priority: P1)

A developer follows documented host and account prerequisites, supplies external private inputs, and runs clearly named setup operations without relying on hidden files or resources from a previous checkout.

**Why this priority**: Repeatable setup must establish what Git can recreate and what the operator must supply independently.

**Independent Test**: From a clean checkout on the documented local platform, follow prerequisites, bootstrap the lab, record resource identities, and repeat setup with known stored jobs present.

**Acceptance Scenarios**:

1. **Given** a clean checkout and documented external prerequisites, **When** the contributor follows the named setup stages, **Then** the local runtime, kind lab, cluster prerequisites, pinned non-HA Argo CD, externally supplied key access, and environment Applications become inspectable without undocumented machine-local manifests or secret files.
2. **AC-015-01 — Given** an already configured lab with known jobs, **When** non-destructive setup runs twice against that lab, **Then** resources are recognized rather than duplicated or replaced, accepted data remains intact, and no secret identity, database credential, namespace, PVC, or cluster is reset merely because setup was repeated.
3. **Given** missing tools, stopped/unavailable runtime, inadequate capacity, incompatible configuration, or conflicting existing resources, **When** setup checks prerequisites and existing state, **Then** it identifies the blocking condition and recovery action without deleting resources, silently assuming ownership, or claiming success.
4. **Given** required account/repository access, registry availability, external keys, or backups, **When** setup instructions are reviewed, **Then** manual steps, local platform/architecture support, required privileges, private input sources, and network dependencies are explicit. Any aggregate setup entry point states those prerequisites rather than claiming an unconditional one-command rebuild.

---

### User Story 2 - Replace a disposable cluster and recover known data (Priority: P1)

An operator deliberately removes the selected disposable lab, reconstructs its declarative resources from Git, and restores known data from separately held verified backups before resuming job processing.

**Why this priority**: Recovery must demonstrate configuration, secret authority, and database contents as separate inputs that survive cluster deletion.

**Independent Test**: Verify external recovery inputs and known dataset, explicitly tear down the selected disposable cluster, rebuild it, restore into clean isolated database targets, compare records before workers resume, and complete new work.

**Acceptance Scenarios**:

1. **AC-015-02 — Given** an explicitly selected disposable lab, recorded known jobs/reports, compatible release/schema versions, externally held keys, and verified backups outside the deletion scope, **When** the separately named destructive teardown and subsequent rebuild are deliberately invoked, **Then** declarative resources are reconstructed from the recorded Git revision, required secret resources are recovered using external authority, and database contents are restored from the corresponding external backups rather than inferred from GitOps sync.
2. **Given** clean restored targets with processing initially held, **When** known backed-up records are compared, **Then** identifiers, original text, creation timestamps, persisted attempt state, and authoritative reports match the declared recovery point. Queued work may advance only after that comparison and the established lease/retry safeguards apply.
3. **Given** verified data and compatible API/worker consumers, **When** normal environment operation resumes, **Then** known records remain accessible, eligible work progresses, and a new submission completes with exact expected report counts through private workstation access.
4. **Given** dev and staging configuration, **When** resources and recovery evidence are inspected, **Then** namespace/Application/database/credential/PVC separation is preserved and each recovered dataset maps to its own environment; a backup from one is not silently copied into the other. Exact data-recovery coverage remains deferred in DC-015-01.
5. **Given** the named destructive operation, **When** its documented target and consequences are evaluated before invocation, **Then** it explicitly identifies the disposable cluster/resources and local data at risk, excludes external backups/keys and unrelated labs from removal, and cannot be reached as an automatic repair branch of ordinary setup.

---

### User Story 3 - Recover safely from missing authority or interrupted setup (Priority: P2)

An operator sees an actionable failure when required keys or recovery inputs are missing and can resume preparation without setup erasing existing data or pretending an incomplete rebuild is healthy.

**Why this priority**: Repeatability must cover partial and blocked attempts, not just a successful first run.

**Independent Test**: Attempt setup without the decryption key against a lab containing known data, verify preservation and visible failure, then supply the key and rerun non-destructive setup. Exercise a separate interrupted/failed restore only in disposable targets.

**Acceptance Scenarios**:

1. **AC-015-03 — Given** an existing lab with known records and the private decryption key unavailable, **When** setup reaches its key/decryption prerequisite, **Then** it fails clearly without erasing data or replacing credentials. Cached/live resources do not count as successful fresh decryption; the failure identifies the missing external input without displaying it.
2. **Given** a missing, corrupt, unverified, or version-incompatible backup, **When** replacement prerequisites or restore validation are assessed, **Then** destructive replacement does not proceed without verified recovery inputs, and any failed isolated restoration is not reported as usable or switched into service automatically.
3. **Given** a partly completed non-destructive bootstrap, **When** the blocking condition is corrected and setup is repeated, **Then** completed resources are recognized and progress resumes without duplication, arbitrary storage reset, or untracked live overrides.
4. **Given** restored data and pending migrations/reconciliation, **When** the application is being resumed, **Then** schema compatibility and data verification gates remain visible; API readiness and worker processing do not race ahead of required restore/migration completion. The shared recovery ordering contract remains deferred in DC-015-02.

### Edge Cases

- A resource shares the expected name but belongs to another lab: identify the conflict and stop rather than adopt, delete, or replace it silently.
- Repeating setup changes credentials against an existing volume: this is not routine setup; retain current secret/account consistency and use feature 012's separate rotation procedure if needed.
- Deleting the cluster destroys local database state even when earlier pod replacement retained it. Preserve backups and keys outside that deletion scope and state the actual data consequences.
- A clean checkout lacks ignored local files: declare required external inputs and do not depend on untracked manifests, decrypted content, or stale generated artifacts.
- Desired applications reconcile before data restoration: new claims/writes or schema changes must not invalidate the clean-target restore and snapshot comparison. An apparently healthy empty database is not proof of recovered data.
- Restored backups may predate current Git schema expectations: select compatible immutable images and follow feature 009's accepted ordering; do not silently contract schema or fake migration success.
- Restored running jobs retain attempt/lease history; apply existing expiry/fencing and do not reset budgets or reprocess terminal reports to obtain a passing demonstration.
- Git/registry/network or local storage provisioning is unavailable: report the actual dependency failure, not a fictional self-contained setup or completed rebuild.
- A key backup exists but cannot decrypt the current ciphertext, or database credentials have rotated since backup: verify the actual recovery prerequisites and matching account state rather than treating possession of any key/file as sufficient.
- Backups retain only their recovery-point data. Later accepted source writes are not promised recovered; a successful rebuilt lab is not a production disaster-recovery or zero-data-loss guarantee.
- Shared workstation capacity can affect both environments; namespace separation is not independent hardware or cluster availability.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-015-01**: Provide clearly named, repeatable bootstrap operations covering runtime readiness, kind lab setup, required cluster prerequisites including local persistent storage, pinned non-HA Argo CD, externally supplied key/bootstrap authority, and environment Applications. Document inputs, completion/inspection criteria, and dependency ordering for each stage. Rebuild shared declarative state from recorded versioned configuration, not hidden local state. Exact commands/scripts, versions, and implementation structure belong in later planning. Acceptance: User Story 1 scenarios 1 and 4 and User Story 2 scenario 1.
- **FR-015-02**: Detect existing resources and validate required tools, runtime availability, platform/architecture support, capacity, configuration, target identity, and external key/recovery inputs. Fail actionably and without secret exposure for unmet prerequisites or conflicting state. Repeated setup MUST preserve existing resource identities/data and MUST NOT silently adopt unrelated resources, regenerate incompatible credentials, reset storage, or rebuild the cluster as a repair action. Acceptance: AC-015-01, AC-015-03, and User Story 1 scenario 3/User Story 3 scenario 3.
- **FR-015-03**: Separate non-destructive setup from an explicitly named destructive teardown with documented target scope, data-loss consequences, and external recovery prerequisites. Ordinary setup MUST NOT invoke teardown automatically. Deliberate replacement MUST exclude external backups/keys and unrelated environments/clusters from its removal scope. Require explicit selection of the disposable lab before the destructive operation, without adding an approval request during this draft-only phase. Acceptance: User Story 2 scenario 5 and User Story 3 scenario 2.
- **FR-015-04**: Rebuild declarative resources from Git and secret resources from encrypted content plus external authority, then recover database contents from corresponding verified external backups using feature 013's clean isolated restore and verification contract. Compare known records before enabling processing, establish compatible schema/image prerequisites, and verify old records and new job completion before claiming successful rebuild. Preserve environment separation, attempts/leases, and immutable terminal outcomes. Exact recovery coverage and restore/migration/reconciliation coordination remain deferred in DC-015-01/02. Acceptance: AC-015-02 and User Story 2 scenarios 2–4/User Story 3 scenario 4.
- **FR-015-05**: Record manual prerequisites honestly, including host-installed software, account/repository/registry access where needed, external keys and backups, operator permissions, network access, and local platform/capacity limitations. Distinguish Git-recreated configuration, recovered secret authority, and restored data. An aggregate setup entry point MUST disclose these requirements and MUST NOT be described as unconditional one-command recovery. Record actual setup/rebuild/verification outcomes and incomplete steps rather than mark capabilities implemented merely because configuration applied. Acceptance: User Story 1 scenario 4, missing-input scenarios, and later inspection of recovery instructions/evidence.

### Key Entities

- **Lab Identity**: The selected disposable cluster plus its namespaces, Applications, databases, persistent resources, and ownership boundaries.
- **Bootstrap Stage**: A named operation with documented prerequisites, existing-state detection, expected result, failure diagnosis, and safe rerun behavior.
- **Versioned Recovery Configuration**: The recorded Git revision, pinned component references, environment overlays, and compatible application image identities needed to reconstruct intended resources.
- **External Recovery Inputs**: Verified environment-specific data backups, their recovery points/versions, private decryption authority, and independently supplied authentication prerequisites kept outside teardown scope.
- **Rebuild Evidence**: Stage outcomes, previous/new lab identities, restore comparisons, compatibility gates, and successful known/new job behavior, with secrets/payloads excluded.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that a lab has been rebuilt. No installation-speed, availability, production RPO/RTO, or zero-data-loss target is invented.

- **SC-015-01**: AC-015-01 performs two setup invocations against the intended lab with zero duplicate resources, zero unintended identity/credential replacements, zero destructive repair actions, and 100% of sampled existing records/reports preserved.
- **SC-015-02**: AC-015-02 reconstructs declared resources from the recorded Git revision and external inputs, restores 100% of the known dataset included at each selected backup point, and completes at least one new job per recovered environment with exact expected counts. Exact required environment/data coverage remains incomplete pending DC-015-01.
- **SC-015-03**: Missing-key and other unmet-prerequisite cases fail with an actionable diagnostic, expose zero private-key/credential values, erase zero existing records, and generate zero false claims of successful fresh decryption or verified recovery.
- **SC-015-04**: Documentation and later evidence identify every required manual input, clearly separate setup and teardown, and show zero dependencies on undeclared ignored local manifests or stale generated files. External backups and keys remain outside the selected deletion scope.
- **SC-015-05**: A resumed partial bootstrap reuses completed state without duplication, and recovery verification establishes compatible versions, restored data, legitimate readiness, and working API/worker processing before completion is claimed. Exact restore/migration/reconciliation gate assertions remain incomplete pending DC-015-02.

## Assumptions

- Provisional: support the documented developer workstation/ARM64 kind lab rather than a universal platform installer. The operator installs or enables host-level container tooling according to declared prerequisites; host OS provisioning is excluded.
- Provisional: reconstruct dev and staging declarative scopes from feature 010, retaining distinct databases, credentials, PVCs, and Application ownership. Which environment datasets must be restored in the demonstration remains open; no missing dataset is silently recreated by copying the other environment.
- Provisional: demonstrate replacement only on an explicitly selected disposable lab, using verified recovery inputs and externally retained authority before deletion. This invocation does not authorize or perform teardown.
- Provisional: use a recorded compatible recovery revision/image set rather than automatically installing latest versions. Exact pins and commands belong in later planning.
- Provisional: new verification input Hello world produces 11 Unicode scalar values and two whitespace-separated words under feature 008; exact record comparison precedes resumed worker processing.
- Secret reconstruction requires feature 012's accepted actual decryption integration, external key recovery, and consistent database credentials. A key file or backup label alone is not proof of usability.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 010, 012, 013, and 014**, [Dev-to-staging promotion](../010-environment-promotion/spec.md), [Encrypted GitOps secrets](../012-encrypted-secrets/spec.md), [Database backup and verified restore](../013-backup-restore/spec.md), and [Controlled failure and GitOps recovery drills](../014-failure-drills/spec.md), for environment definitions, recovered secret authority, verified retained data, and evidence-based diagnosis/recovery. Their implementation is not required to draft this feature.
- Feature 013 restores first into a clean isolated target and does not authorize routine source overwrite or deletion. Feature 015 adds separately invoked deliberate disposable-cluster replacement; backups/keys must survive outside its scope and post-backup writes remain explicitly unrecovered unless independently addressed.
- Features 005–009 supply local storage behavior, immutable image access, private Argo CD, protected persistence, worker processing, and compatible migration gates. This feature assembles their accepted contracts during later implementation without silently deciding their open mechanisms or destructive boundaries.
- [Feature 001](../001-job-api-health/spec.md) governs original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with established fields/results, unknown valid UUID 404 after successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health behavior, bounded shutdown, and feature 008's report/attempt/lease/fencing semantics. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Open secret integration/rotation, backup custody/cutover, migration, pruning, timing, and shared-workflow/ignored-.github choices remain inherited dependencies. Existing ignore rules and previous managed specifications remain unchanged.

## Out of Scope

- Host OS provisioning, loss of all external backups/keys, a universal cross-platform installer, and production disaster-recovery guarantees.
- Automatic destructive repair during setup, automatic deletion of unrelated clusters/data, or recovery of writes not included in retained backups.
- Remote/cloud hosting, a paid fallback, public endpoints, independent cluster failure domains, and production HA.
- Replacing upstream processing, migration, encrypted-secret, backup, promotion, or pruning policies with unreviewed recovery shortcuts.
- Clarification sessions, plans, tasks, scripts, manifests, software installation, key/credential/backup inspection, tests, teardown, cluster creation/replacement, restores, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-015-01 — Rebuild data coverage**: [NEEDS CLARIFICATION: Must the demonstrated rebuild restore independently verified datasets for both dev and staging, or may one named environment recover data while the other is explicitly initialized empty, and what backup/recovery-point evidence is required for each?] Affects FR-015-04, AC-015-02, User Story 2 scenario 4, and SC-015-02. Both declarative environments and their isolation are preserved; copying one environment's data into the other is not an implicit default.
- **DC-015-02 — Restore and reconciliation gates**: [NEEDS CLARIFICATION: Which shared ordering/ownership contract should coordinate Argo CD reconciliation, secret/account recovery, clean-target restore, schema compatibility/migrations, verification, and enabling API/workers so a rebuild cannot process or overwrite data prematurely?] Affects FR-015-04, User Story 3 scenario 4, and SC-015-05. Align with earlier unresolved migration, decryption, and restore/cutover contracts rather than invent a competing bootstrap mechanism.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
