# Feature Specification: Local Kubernetes Application Deployment

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: deploy the service to a local cluster and observe scheduling, readiness, persistence, and replacement, using a locally built image and private workstation access.

**Roadmap ID**: 005 — Local Kubernetes application deployment

**Feature Directory**: `specs/005-local-kubernetes`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of deployed capabilities. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including relevant resource status, events, and sanitized logs.

### User Story 1 - Deploy and access the local service (Priority: P1)

An operator follows documented prerequisites and setup to run the API and database in a local cluster, then accesses the API privately from the workstation.

**Why this priority**: A working local deployment is the entry point for learning scheduling, service access, and readiness.

**Independent Test**: Create the disposable lab, make a locally built application image available to the cluster, bootstrap local configuration and secrets, initialize storage, and submit and retrieve a job through port-forwarding.

**Acceptance Scenarios**:

1. **AC-005-01 — Given** a workstation with documented prerequisites and a compatible locally built image, **When** the operator creates the lab, deploys the application and database, completes baseline initialization, and starts the documented port-forward, **Then** a valid submission receives HTTP 202 and its UUID retrieves the unchanged job with HTTP 200 and queued state.
2. **Given** a deployed lab, **When** the operator inspects resources, **Then** the application namespace, API Deployment and Service, non-secret configuration, secret references, probes, resource requests/limits, single database instance, and persistent storage are identifiable.
3. **Given** private workstation access, **When** access paths and listeners are inspected, **Then** the API is accessible through a loopback-bound port-forward, no public ingress is required, and database and cluster administration are not exposed publicly.
4. **Given** missing secrets, unusable storage, or failed baseline initialization, **When** deployment is attempted, **Then** the API is not reported ready and events or sanitized logs explain the blocking condition without silently accepting jobs into temporary storage.

---

### User Story 2 - Replace workloads without losing accepted jobs (Priority: P1)

An operator observes Kubernetes replace API pods and restarts the database pod while preserving stored jobs in the same persistent storage.

**Why this priority**: Replacement must preserve the durable-storage contract instead of confusing pod lifetime with data lifetime.

**Independent Test**: Accept a job, delete an API pod, retrieve it after replacement, then restart the database pod without deleting its PVC and retrieve it again after recovery. Re-establish the port-forward if needed.

**Acceptance Scenarios**:

1. **AC-005-02 — Given** an accepted job and a ready API, **When** an API pod is deleted and its replacement becomes ready, **Then** the same job remains retrievable with identical UUID, type, text, UTC creation timestamp, and queued state.
2. **AC-005-03 — Given** an accepted job in persistent storage, **When** the PostgreSQL pod is restarted without deleting its PVC, **Then** the replacement uses the same stored data and the unchanged job is retrievable after recovery; probes, resources, events, and logs can be inspected.
3. **Given** the database is temporarily unavailable while an API process remains live, **When** health and job operations are observed, **Then** readiness fails, liveness stays independent of database availability, and job operations follow feature 002's bounded sanitized-failure contract without false acceptance or false missing-job responses.
4. **Given** stored jobs, **When** documented stateless cleanup and redeployment are performed, **Then** database resources and persistent data are preserved and the jobs remain retrievable. Instructions separately identify destructive data-removal operations and their consequences.

---

### User Story 3 - Understand readiness and initialization (Priority: P2)

An operator can explain why a workload is pending or unready and verify that baseline migration completes safely before job traffic is admitted.

**Why this priority**: Observing resource and initialization behavior is a core learning outcome and makes failures diagnosable.

**Independent Test**: Inspect a normal deployment and controlled missing-prerequisite conditions, then repeat setup and observe migration ownership and readiness ordering.

**Acceptance Scenarios**:

1. **Given** an empty database, **When** documented migration setup and application startup occur, **Then** required baseline changes complete before API readiness succeeds and simultaneous API starts do not race to apply conflicting migrations.
2. **Given** an initialized database with accepted jobs, **When** deployment/setup is repeated, **Then** baseline changes are not duplicated, existing jobs remain unchanged, and migration outcome is inspectable.
3. **Given** a missing local image, absent secret, unbound storage claim, or insufficient scheduling capacity, **When** the operator follows the diagnostic instructions, **Then** resource status, events, or sanitized logs identify the relevant condition and explain a recovery action.
4. **Given** an available database and initialized API, **When** probe and resource settings are inspected, **Then** liveness and readiness use their distinct contracts and CPU/memory requests and limits are explicitly declared for application and database workloads.

### Edge Cases

- The image exists on the host but is unavailable inside the cluster, or has an incompatible architecture: diagnose image availability/compatibility rather than implying registry publication is required.
- A pod remains pending due to resource constraints or an unbound PVC: document how to identify the scheduling or storage cause; do not treat deployment submission as proof of readiness.
- Database initialization fails or several API pods start together: no successful readiness before required migrations finish, no conflicting migration application, and no loss of existing jobs.
- Database startup is delayed or storage is unreachable: readiness and job operations retain feature 002 behavior; probe settings must not turn a database outage alone into a failed API liveness check.
- Pod replacement interrupts port-forwarding: document re-establishing local access before assessing retrieval; no uninterrupted service guarantee is introduced.
- Existing PVC on repeated deployment: reuse data without destructive reinitialization. Pod deletion must not be conflated with PVC deletion.
- Namespace or cluster deletion can remove more than stateless resources: label their data consequences explicitly and keep them outside routine stateless cleanup.
- Secret bootstrap is missing or repeated: fail actionably if required input is absent; do not log secret values or silently change credentials against existing stored data.
- Node loss or cluster recreation can destroy local storage even when pod restart preserves it; neither is covered by the persistence acceptance claim.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-005-01**: Provide documented local kind cluster setup, prerequisites, compatible local-image availability, application deployment, inspection, and recovery operations. The eventual application manifests MUST include a namespace, API Deployment, Service, configuration, local secret bootstrap, distinct liveness/readiness probes, and explicit CPU/memory requests and limits for API and database workloads. Probe behavior MUST preserve the established health and graceful-shutdown contracts. Acceptance: User Story 1 scenarios 1–2 and 4, User Story 3 scenarios 3–4, and scheduling/probe edge cases.
- **FR-005-02**: Deploy one PostgreSQL instance with persistent storage backed by a PVC. Document the selected local StorageClass, provisioning prerequisites, reclaim behavior, and the consequences of pod, PVC, namespace, and cluster deletion. Database pod restart without PVC deletion MUST preserve accepted jobs. Storage lifecycle choices remain deferred in DC-005-02. Acceptance: AC-005-03, User Story 2 scenario 4, and storage lifecycle edge cases.
- **FR-005-03**: Initial workstation API access MUST use a documented loopback-bound local port-forward and MUST NOT require public ingress. Keep database and cluster administration private. Explain re-establishing a port-forward after pod replacement where necessary. Acceptance: User Story 1 scenario 3 and the interrupted-forward edge case.
- **FR-005-04**: Define a documented migration execution responsibility and ordering so the required versioned baseline completes before API readiness succeeds. Concurrent API starts MUST NOT race conflicting migrations. Initialization failure MUST remain observable and prevent successful readiness; repeating setup MUST NOT duplicate applied changes or lose stored jobs. Resolve the ownership boundary consistently with features 002–004 rather than choosing an independent conflicting contract; see DC-005-01. Acceptance: User Story 3 scenarios 1–2 and User Story 1 scenario 4.
- **FR-005-05**: Credentials MUST stay out of tracked manifests and use documented untracked local input to bootstrap Kubernetes secrets, with tracked examples containing placeholders only. Logs and diagnostic evidence MUST exclude secret values. Document stateless cleanup separately from explicitly destructive data removal, stating affected resources and data implications before use. Routine stateless cleanup MUST preserve database resources and data. Acceptance: User Story 1 scenarios 2 and 4, User Story 2 scenario 4, and later review of secret examples, tracking status, diagnostics, and cleanup instructions.

### Key Entities

- **Local Lab**: A private workstation kind cluster and the application namespace it hosts.
- **API Workload and Service**: Replaceable application pods managed by a Deployment and reached through a Service and workstation port-forward.
- **Database Instance and Persistent Claim**: One PostgreSQL instance and its PVC, whose stored records outlive individual pod replacement within the intact lab.
- **Storage Lifecycle Policy**: The selected StorageClass, provisioning assumptions, reclaim behavior, and documented deletion consequences.
- **Local Secret Input**: Untracked credentials used to bootstrap required Kubernetes secrets without placing real values in tracked manifests or evidence.
- **Initialization Outcome**: The recorded baseline migration result that must precede application readiness and remain safe under concurrent starts.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not deployment claims. No speed, availability, or concurrency target is invented.

- **SC-005-01**: Following only documented prerequisites and operations, an operator completes AC-005-01 with a locally built image and no public ingress, receiving the expected acknowledgement and matching retrieved job.
- **SC-005-02**: In all API replacement and database-pod restart cases, 100% of acknowledged jobs remain retrievable with identical public fields and queued state, with zero accepted records lost or processed while the same intact persistent storage is retained.
- **SC-005-03**: Every successful-readiness observation occurs after required baseline initialization; repeated setup applies zero duplicate baseline changes, and simultaneous API starts produce zero conflicting migration applications. The exact initialization procedure remains incomplete pending DC-005-01.
- **SC-005-04**: Inspection identifies the namespace, application deployment/access resources, configuration/secret references, probes, CPU/memory requests and limits, exactly one database instance, and its persistent claim. The operator can explain each controlled pending/unready condition using recorded status, events, or sanitized logs.
- **SC-005-05**: Review finds zero real credentials in tracked manifests or diagnostic evidence and zero required public access paths. Stateless cleanup retains all accepted records; destructive instructions explicitly describe data removal and resource scope. Exact storage deletion outcomes remain incomplete pending DC-005-02.

## Assumptions

- Provisional: kind is the local Kubernetes environment per the project overview. Exact versions, resource sizing, object layout, storage implementation, and manifest structure belong in later planning.
- Provisional: one API replica is sufficient for the initial lab; initialization must still be safe if multiple API starts overlap. This is not a scaling or availability guarantee.
- Provisional: the contributor supplies container/Kubernetes tools, workstation capacity, and untracked credentials. Locally built images match the cluster node architecture; no registry is needed for this feature.
- Provisional: API and database pod replacement reuse the same intact cluster and storage. Cluster replacement, node loss, deleted claims, and backup restoration are separate concerns.
- Provisional: local secret bootstrap uses the same database credentials for an existing data volume unless the operator deliberately performs a documented credential change; no rotation workflow is added.
- Earlier timeout/startup bounds remain unresolved dependencies, not newly invented targets. Kubernetes probe timing and resource values must later be chosen consistently with those contracts.
- The constitution is an unfilled template, not ratified governance; its placeholders and commented examples impose no decisions and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 003 and 004**, [Container packaging and local development](../003-docker-workflow/spec.md) and [Pull-request quality checks](../004-ci-quality/spec.md), for the application package, supported architecture, non-root runtime, configuration, and quality expectations. Dependencies are design prerequisites; their code need not exist to draft this specification.
- [Feature 002](../002-postgres-persistence/spec.md) supplies durable storage, baseline migrations, confirmed commitment before acknowledgement, storage-aware readiness, and bounded failure. The cluster database is an additional deployment context, not a rewrite of the standalone database or container workflows.
- [Feature 001](../001-job-api-health/spec.md) supplies public behavior, validation, errors, liveness, concurrency, and graceful shutdown. Feature 002 alone supersedes its temporary-storage/restart-loss behavior; feature 005 changes no other public contract.
- Preserve HTTP 202 with UUID on valid text_report submission, HTTP 200 retrieval with unchanged public fields, documented malformed-input 4xx responses, and unknown valid UUID 404 after a successful lookup. Jobs remain queued, with UTC timestamps and unchanged text. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value text limit, and 64 KiB request-body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and project constraints. Later GitOps, publishing, processing, and recovery choices are not imported as already accepted decisions.

## Out of Scope

- Argo CD/GitOps, registry publishing, public ingress, and public anonymous access.
- Database HA, automatic cloud storage, production database operations, node-level disaster recovery, cluster recreation with data restoration, and backups/restores.
- Rollout-compatible schema evolution beyond baseline initialization, worker execution, processing reports, and state transitions beyond queued.
- Authentication, a frontend, additional public operations, and new job types.
- Clarification sessions, plans, tasks, manifests, application code, cluster creation, image builds, acceptance tests, deployments, provisioning, and changes to prior specifications or the constitution in this invocation.

## Deferred Clarifications

- **DC-005-01 — Migration responsibility and ordering**: [NEEDS CLARIFICATION: Which shared migration ownership contract will be accepted across features 002–004, and who executes or coordinates baseline migration in the cluster before API readiness without races between simultaneous API starts?] Affects FR-005-04, initial deployment/setup scenarios, and SC-005-03. Record the required ordering now; defer the execution design.
- **DC-005-02 — Persistent storage lifecycle**: [NEEDS CLARIFICATION: What data-retention behavior is intended when a PVC is deliberately deleted, and which local StorageClass/reclaim behavior will support and document that choice, distinct from pod restart and complete cluster deletion?] Affects FR-005-02, destructive cleanup instructions, and SC-005-05. Pod replacement must preserve data regardless; no node-disaster or cluster-deletion durability is promised.

These questions are recorded for a later clarification pass, not being asked now. The specification remains draft and is not ready for planning or implementation.
