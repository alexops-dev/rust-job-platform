# Feature Specification: Argo CD Deployment Reconciliation

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: use a reviewed Git change to deploy the desired application version locally, with private Argo CD access, automated reconciliation and self-healing, protected persistent resources, and observable recovery from failed changes.

**Roadmap ID**: 007 — Argo CD deployment reconciliation

**Feature Directory**: `specs/007-argocd-gitops`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of installed capabilities. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including reviewed Git revisions, requested image digests, sync/health observations, running image identities, events, and sanitized logs.

### User Story 1 - Deploy a reviewed desired version (Priority: P1)

An operator manually proposes a deployment PR selecting a published image by digest. After review and merge, Argo CD observes Git and reconciles the local application to that desired version.

**Why this priority**: Reviewed deployment intent and observable reconciliation are the feature's primary value.

**Independent Test**: Bootstrap the documented lab controller, merge a dev-overlay digest update, observe reconciliation, and compare the selected Git revision and image with the running service.

**Acceptance Scenarios**:

1. **AC-007-01 — Given** an available local cluster, bootstrapped Argo CD, valid published image, and initialized storage, **When** a reviewed deployment PR changing the dev overlay's image digest is merged, **Then** automated reconciliation reports the intended Git revision, the running application corresponds to the requested image digest, and the service accepts and retrieves a queued job through private workstation access.
2. **Given** the documented bootstrap procedure, **When** the installation and Application are inspected, **Then** Argo CD uses an explicitly pinned non-HA release and the Application identifies this repository, the tracked revision, the dev overlay path, and the intended local destination.
3. **Given** a newly published image without a reviewed desired-state change, **When** Argo CD polls the repository, **Then** the deployed image remains the digest recorded in Git; publication alone does not select a new version.
4. **Given** private Argo CD administration and outbound repository access, **When** access and delivery paths are inspected, **Then** no public Argo CD endpoint, inbound webhook, or CI-to-cluster credentials are required.

---

### User Story 2 - Correct stateless drift while preserving data (Priority: P1)

An operator sees an unintended live change restored from Git and understands which resources may be pruned and which remain protected from destructive removal.

**Why this priority**: Self-healing must restore application intent without putting durable jobs at risk.

**Independent Test**: Change a harmless managed stateless field in the cluster and observe restoration. Separately inspect and exercise the documented pruning boundary in a disposable lab using accepted jobs as preservation evidence.

**Acceptance Scenarios**:

1. **AC-007-02 — Given** a healthy application at a known Git revision, **When** a managed stateless field is changed directly in the cluster, **Then** self-healing restores the Git value and the observed live state matches that revision again.
2. **Given** an explicitly prune-eligible stateless resource, **When** its removal is reviewed and merged into Git, **Then** automatic reconciliation removes that resource according to the documented pruning policy, without removing protected database resources or stored jobs.
3. **Given** an accepted job and a controlled desired-state change omitting protected database/PVC resources, **When** automatic reconciliation evaluates removal, **Then** it does not destructively prune those resources, directly or through a parent resource, and the job remains retrievable. The exact ownership and deletion procedure remains deferred in DC-007-01.
4. **Given** the Application and cleanup documentation, **When** an operator reviews deletion behavior, **Then** stateless cleanup, Application removal, namespace removal, and deliberate database/PVC deletion have explicit boundaries and data implications; ordinary reconciliation does not authorize destructive data removal.

---

### User Story 3 - Diagnose and recover from failed intent (Priority: P2)

An operator distinguishes an applied desired state from a healthy service, diagnoses a controlled rollout failure, and restores service by reverting the Git change.

**Why this priority**: A reported sync result alone must not conceal an unhealthy rollout or make recovery depend on an undocumented live edit.

**Independent Test**: In a disposable lab, merge an invalid image reference, record sync/health and workload evidence, revert the Git change, and verify recovery to the previously working digest and job behavior.

**Acceptance Scenarios**:

1. **AC-007-03 — Given** a working desired version and an accepted job, **When** a controlled invalid image reference is merged, **Then** the rollout does not count as a successful healthy deployment; sync/health status and workload events/logs explain the failure. **When** the Git change is reverted, **Then** reconciliation restores the working desired version and the existing job is retrievable unchanged.
2. **Given** invalid desired-state content that cannot be rendered or applied, **When** reconciliation is attempted, **Then** the error is visible and the operator can identify the responsible Git change without claiming healthy convergence.
3. **Given** the laptop or local controller is stopped, or the Git repository is unreachable, **When** desired state changes remotely, **Then** documentation explains that reconciliation is delayed; no unavailable revision is reported as successfully observed and deployed. After access and the controller recover, the current desired revision is reconciled and verified.
4. **Given** a running service and unavailable storage, **When** application health is inspected, **Then** established storage-aware readiness and independent liveness behavior are preserved, with no silent database recreation or credential exposure.

### Edge Cases

- Sync is complete but the rollout is unhealthy, or old healthy pods remain during a failed update: assess both sync and health and inspect actual image identity; do not infer success from one status alone.
- Git revision changes without changing the image digest: record Git revision and image identity separately rather than treating them as interchangeable.
- A multi-platform release digest differs from the runtime's platform-specific digest: verify their relationship using feature 006's release record.
- A manual edit affects an unmanaged field or a protected data resource: do not claim the stateless self-healing acceptance scenario covers it; document managed scope explicitly.
- Removing an Application or namespace could remove protected descendants: protection must address indirect destructive deletion, not merely direct PVC pruning. Deliberate teardown remains separate.
- Missing repository access, local secrets, storage, or baseline migrations blocks progress: expose the blocking condition without storing credentials in Git, reporting false readiness, or reinitializing data.
- Laptop suspension, controller restart, or repository outage delays convergence: resume from current Git intent after recovery; no continuous availability or fixed reconciliation-time promise is added.
- Several reviewed changes arrive while the lab is offline: verify the current desired revision after recovery; do not promise every intermediate version was deployed.
- Reverting application intent does not reverse database migrations. AC-007-03 changes only the image reference and assumes baseline-compatible versions; rollout-compatible schema evolution belongs to feature 009.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-007-01**: Document bootstrap of an explicitly pinned non-HA Argo CD installation in the local kind lab, including private administration prerequisites and inspection. Define an Application that tracks this repository's dev overlay and records the intended revision and local destination. The deployment source MUST be limited to the selected environment path rather than unrelated repository content. Exact version and bootstrap design belong in later planning. Acceptance: User Story 1 scenarios 1–2 and 4.
- **FR-007-02**: Keep application deployment intent in Git and select images by immutable digest using feature 006's traceable published releases. Begin with a manually created, reviewed deployment PR; merge establishes the desired state. Record both desired Git revision and digest and verify the corresponding running image and basic job flow. Publication alone MUST NOT change deployment intent. Acceptance: User Story 1 scenarios 1 and 3, AC-007-03, and the digest distinction edge case.
- **FR-007-03**: Enable automated sync and self-healing for managed application resources. Document resource ownership and pruning eligibility; provisionally enable pruning for explicitly scoped stateless resources only. Database workloads, PVCs, and any parent deletion path that would destroy them MUST be protected from automatic destructive pruning. Ordinary reconciliation MUST NOT recreate storage destructively or remove accepted jobs. Document Application/namespace deletion and deliberate teardown separately from stateless cleanup; exact ownership/deletion policy remains deferred in DC-007-01. Acceptance: User Story 2 and later inspection of ownership/pruning policy.
- **FR-007-04**: Keep Argo CD and cluster administration private to the workstation. Use outbound repository polling, requiring neither public inbound webhooks nor CI-to-cluster credentials. Repository access, if authenticated, MUST use privately supplied read-only access appropriate to reconciliation, with secret values excluded from tracked configuration, logs, and evidence. Acceptance: User Story 1 scenario 4 and later access/credential inspection.
- **FR-007-05**: Document and record checks for observed Git revision, desired and running image identity, sync outcome, application/workload health, and representative submission/retrieval. Provide diagnosis and Git-revert recovery instructions for invalid image references and failed sync/rollout. Explain delayed reconciliation when the laptop/controller is stopped or the repository is unreachable and verify current desired state after recovery. Preserve feature 005's initialization-before-readiness and race-free migration requirements; cluster initialization ownership remains deferred in DC-007-02. Acceptance: User Story 3 and the missing-prerequisite/offline edge cases.

### Key Entities

- **Desired Deployment**: Reviewed Git revision and dev-overlay content selecting an immutable application image digest.
- **Argo CD Application**: The repository, environment path, tracked revision, and local destination whose live resources are reconciled.
- **Reconciliation Observation**: The revision observed, sync outcome, health outcome, and running image identity; none alone proves the full delivery outcome.
- **Managed Resource Boundary**: Resources eligible for stateless self-healing/pruning and protected database/PVC resources, including relevant parent deletion relationships.
- **Recovery Change**: A reviewed Git correction or revert restoring a known compatible desired version, without claiming database rollback.
- **Private Access Input**: Local administration and optional repository read credentials, supplied outside tracked secret values.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable targets, not claims of installed or tested behavior. No speed, availability, or concurrency target is invented.

- **SC-007-01**: In AC-007-01, the merged desired Git revision, recorded release digest, running application identity, sync result, and healthy job submission/retrieval all agree, with zero deployment selections dependent on mutable image tags.
- **SC-007-02**: Every controlled managed-stateless-field drift case is restored to the Git value by self-healing without a corrective live edit; prune-eligible removals affect only the explicitly documented stateless scope.
- **SC-007-03**: Controlled automatic-pruning cases delete zero protected database/PVC resources and lose zero accepted jobs, including through parent deletion paths. Exact ownership and destructive-teardown expectations remain incomplete pending DC-007-01.
- **SC-007-04**: Every controlled invalid-reference rollout is identifiable from recorded status/events, is not counted as a healthy successful deployment, and recovers after a Git revert to the known compatible version; 100% of previously acknowledged jobs remain retrievable unchanged.
- **SC-007-05**: Access review finds zero public Argo CD endpoints, zero required inbound webhooks, zero CI-held cluster credentials, and zero secret values in tracked configuration or evidence. An operator can explain the observed sync and health state and demonstrate current-revision reconciliation after an offline/repository-access interruption.

## Assumptions

- Provisional: one workstation kind lab and a non-HA Argo CD installation are sufficient. This is a learning deployment without production availability guarantees.
- Provisional: the Application tracks the reviewed main-branch dev overlay under deploy/overlays/dev in this repository, consistent with the overview. Exact repository coordinates and manifests belong in planning.
- Provisional: administration uses a private loopback-bound access method such as local port-forwarding; public exposure is not part of bootstrap.
- Provisional: only explicitly scoped stateless resources are prune-eligible; database/PVC resources and destructive parent deletion paths remain protected. Exact ownership and deliberate deletion behavior require clarification.
- Provisional: an invalid-image recovery exercise uses versions compatible with the same baseline schema and intact database; Git reversion does not undo data or migrations.
- Repository access may be public or use privately supplied read-only credentials. No repository visibility change or secret rotation workflow is authorized here.
- Polling and recovery are eventual while prerequisites are available; no fixed reconciliation deadline or guarantee to deploy every intermediate commit is assumed.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified rules and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 005 and 006**, [Local Kubernetes application deployment](../005-local-kubernetes/spec.md) and [Immutable container image delivery](../006-image-publishing/spec.md), for the private cluster, storage, probes, initialization, published digest identity, and supported architecture. Dependency code need not exist to draft this feature.
- Feature 006 adds manual digest deployment verification; feature 007 adds automated reconciliation only after a reviewed Git desired-state change. It does not automate image discovery or deployment PR creation.
- Feature 005's database/PVC lifecycle and migration ownership remain open prerequisites. Feature 006's public package identity and shared-workflow/ignored-.github conflict remain inherited dependencies; ignore rules are unchanged and reconciliation must not be presented as resolving publication availability.
- [Feature 001](../001-job-api-health/spec.md) governs public behavior; feature 002 alone supersedes its temporary-storage/restart-loss behavior. Preserve HTTP 202 plus UUID for accepted text_report jobs, HTTP 200 retrieval with unchanged public fields, documented malformed-input 4xx responses, and unknown valid UUID 404 after a successful lookup. Jobs remain queued, with UTC timestamps and unchanged text. Preserve independent liveness, storage-aware readiness, bounded graceful shutdown, and the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and named project constraints. Later schema evolution, encrypted-secret delivery, failure drills, and rebuild behavior are not imported as already implemented or accepted decisions.

## Out of Scope

- Workers, processing results, and job status transitions beyond queued.
- Production HA, public Argo CD endpoints, inbound public webhooks, and CI-driven direct cluster deployment.
- Automatic image updater, automatic deployment PR creation, registry publishing, and image-signing infrastructure.
- Rollout-compatible schema evolution, automatic database rollback, backup/restore, node disaster recovery, and destructive data pruning.
- Clarification sessions, plans, tasks, manifests, code, installations, cluster operations, acceptance tests, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-007-01 — Protected ownership and deletion boundaries**: [NEEDS CLARIFICATION: Which resource ownership and deliberate-deletion policy should apply to database/PVC resources and their parent Application/namespace so automatic stateless pruning cannot destroy data, including Application removal?] Affects FR-007-03, User Story 2 scenarios 2–4, and SC-007-03. Mandatory protection is fixed; the exact scope and intended explicit teardown behavior remain open and must align with feature 005's storage lifecycle decision.
- **DC-007-02 — Initialization responsibility under reconciliation**: [NEEDS CLARIFICATION: Which shared migration ownership contract from feature 005 will be accepted, and how should reconciliation expose successful or failed baseline initialization before API readiness without concurrent migration races?] Affects FR-007-05, initial deployment verification, and missing-prerequisite diagnosis. Record required ordering and failure visibility now; defer execution design and do not invent a conflicting migration contract.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
