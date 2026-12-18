# Feature Specification: Dev-to-Staging Promotion

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: promote a verified artifact between isolated dev and staging environments without rebuilding it, using reviewed Git changes, independent configuration and secrets, and separately scoped Argo CD Applications.

**Roadmap ID**: 010 — Dev-to-staging promotion

**Feature Directory**: `specs/010-environment-promotion`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of deployed environments. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including validation evidence, promotion/revert Git revisions, environment-specific desired configuration, image identities, migration outcomes, and job/report observations. Credentials must remain redacted.

### User Story 1 - Promote the artifact verified in dev (Priority: P1)

A maintainer validates a published image in dev and manually proposes a reviewed Git change selecting that exact digest for staging, without building or repackaging the application.

**Why this priority**: Promotion should preserve the identity of the artifact that was tested.

**Independent Test**: Validate the dev image with a completed text-report job, record its immutable reference, promote that reference through Git, and compare staging's running image and smoke result.

**Acceptance Scenarios**:

1. **AC-010-02 — Given** an immutable image that passed required checks and dev validation, **When** a reviewed staging promotion selecting that exact digest is merged, **Then** staging reconciles the identical release digest with no environment-specific rebuild, and a staging smoke check verifies readiness, accepted submission, terminal success, and the expected character/word count report.
2. **Given** dev validation evidence for a specific digest, **When** the promotion is reviewed, **Then** its selected digest and evidence agree; a different digest or missing required validation is not represented as a verified promotion.
3. **Given** one environment needs a different non-secret setting, **When** its overlay is reviewed and reconciled, **Then** the setting can differ without changing the promoted image bytes or the other environment's desired settings.
4. **Given** a promotion record, **When** the operator inspects it, **Then** the source validation, immutable image reference, staging Git change, Application sync/health outcome, and running image identity are traceable separately.

---

### User Story 2 - Keep environment data and credentials separate (Priority: P1)

An operator runs dev and staging with independently configured API/worker workloads and distinct database instances, credentials, and persistent claims. A job in one environment is not accessible through the other.

**Why this priority**: Artifact promotion must not promote development data or accidentally point staging at the development database.

**Independent Test**: Inspect both environment scopes, submit a unique job in each, check cross-environment lookups, and inspect configuration and credential separation without displaying secret values.

**Acceptance Scenarios**:

1. **AC-010-01 — Given** healthy dev and staging environments with separate databases, **When** a job is submitted to dev and its UUID is retrieved through staging, **Then** staging returns the established unknown-job response, HTTP 404 after a successful lookup, while dev can retrieve and process its job. A staging storage failure does not count as evidence that the job is absent.
2. **Given** a job submitted to staging, **When** its UUID is retrieved through dev, **Then** dev likewise reports unknown and staging retains its own record. Neither environment's workers claim or change the other's jobs.
3. **Given** deployed environment resources, **When** scope is inspected, **Then** dev and staging have distinct namespaces, Kustomize overlays, database instances, database credentials, and PVCs, and each API/worker connects only to its intended database.
4. **Given** environment-specific configuration and secret bootstrap instructions, **When** examples, tracked content, references, and database access are inspected, **Then** non-secret differences belong in the corresponding overlay, secrets are supplied independently outside tracked plaintext, and one environment's database credentials do not authenticate to the other's database.
5. **Given** missing staging credentials or an unavailable staging database, **When** staging is started or reconciled, **Then** it fails visibly rather than falling back to dev credentials, dev storage, or temporary job storage.

---

### User Story 3 - Roll back staging without changing dev intent (Priority: P2)

An operator reverts a staging promotion through Git while retaining dev's existing desired image and configuration, and understands the resource and failure boundaries of a shared cluster.

**Why this priority**: Independent environment decisions must remain possible when a candidate fails staging verification.

**Independent Test**: Record both overlays and image identities, revert only staging's promotion to its previous compatible digest, and verify staging recovery and unchanged dev intent and job behavior.

**Acceptance Scenarios**:

1. **AC-010-03 — Given** a completed staging promotion and recorded dev desired state, **When** a reviewed Git change reverts only the staging promotion, **Then** staging returns to the previous compatible image while dev's desired image and effective configuration remain unchanged and dev jobs remain accessible.
2. **Given** separate Argo CD Applications, **When** source paths, destination namespaces, and managed resources are inspected, **Then** each Application is scoped to its own overlay and environment and does not manage or prune the other's resources.
3. **Given** a staging migration failure or incompatible rollback target, **When** deployment or rollback is evaluated, **Then** feature 009's compatibility gate and recovery decisions apply to staging's database; dev's database is not migrated or restored by the staging operation.
4. **Given** the lab setup and rollback documentation, **When** an operator reviews prerequisites and capacity, **Then** it explains the combined API/worker/database resource demand, separate persistent storage needs, and how both namespaces still share workstation, cluster, and node failure risks.

### Edge Cases

- Both Applications track the same Git branch: a staging-only commit can advance the observed repository revision for both. AC-010-03 requires unchanged dev effective desired content and image, not a frozen repository commit identifier.
- A dev digest changes after staging approval: the promotion remains tied to the exact digest already validated, not whichever tag or dev image happens to be current later.
- A multi-platform index digest differs from the node's platform-specific digest: compare the immutable release reference and its platform mapping rather than demanding unlike identifiers be equal.
- Accidentally shared database addresses, credentials, PVCs, or worker configuration invalidate isolation even if namespaces have different names.
- Matching secret object names in different namespaces do not establish credential separation; credential values and database access must actually be distinct without exposing them in evidence.
- A staging failure or resource exhaustion can affect dev through shared cluster capacity. Namespace/data separation is not a promise of independent availability or a hostile-tenant security boundary.
- Shared base changes can affect both overlays. A staging-only promotion/revert must change only staging's effective intent; a shared change cannot be labelled staging-only merely because its PR title says so.
- Staging has an older schema than dev: promotion uses the same artifact but must satisfy staging's own migration prerequisites before readiness/processing; database contents are not copied as part of promotion.
- Image rollback leaves expanded schema and data intact, does not reset attempts or reports, and does not make an arbitrary old image compatible.
- Missing secrets, inaccessible registry/repository, or offline local reconciliation: expose the blocking condition and do not claim a successfully verified staging release.
- Cleanup and pruning retain the existing protection for database/PVC resources independently in both namespaces. Namespace deletion is not routine stateless rollback.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-010-01**: Provide distinct dev and staging namespaces and Kustomize overlays with separate database instances, credentials, and PVCs. API and worker configuration MUST select only the intended environment's database, and no job data or processing ownership may leak between environments through shared configuration. Namespace separation MUST NOT be presented as an independent cluster failure domain or full tenant-security boundary. Acceptance: User Story 2 scenarios 1–3 and 5, plus credential/worker isolation checks.
- **FR-010-02**: Promote the exact image digest tested in dev through a manually prepared, reviewed Git change targeting staging. No per-environment rebuild, repackaging, or mutable-tag substitution is permitted. Preserve links between required-check/dev validation evidence, promoted digest, reviewed Git change, and staging outcome; missing or mismatched evidence MUST NOT count as verified promotion. Acceptance: User Story 1 scenarios 1–2 and 4.
- **FR-010-03**: Represent environment-specific non-secret settings in their corresponding overlays and supply secret values independently using the established local secret-handling boundary. Tracked examples MUST contain placeholders only, and diagnostics/evidence MUST exclude credentials. Staging MUST NOT silently reuse dev credentials or database endpoints. Acceptance: User Story 1 scenario 3 and User Story 2 scenarios 3–5.
- **FR-010-04**: Use separate Argo CD Applications, each tracking only its environment overlay, destination namespace, and owned resources. A staging-only promotion/revert MUST leave dev's effective desired image and configuration unchanged. Retain private access, polling, self-healing, and database/PVC pruning protections from feature 007. Apply feature 009's migration gate independently to each environment's database; exact shared migration execution responsibility remains deferred in DC-010-01. Acceptance: User Story 3 scenarios 1–3 and relevant shared-base/pruning edge cases.
- **FR-010-05**: Document staging-only compatible rollback through Git, verification of dev intent remaining unchanged, and the fact that image rollback neither undoes schema nor restores data. Explain the combined workload/resource and persistent-storage cost of running both environments on one local cluster, how to inspect capacity/resource requirements, and common workstation/node/cluster failures. Do not invent sizing or availability guarantees. Acceptance: User Story 3 and later inspection of capacity and recovery guidance.

### Key Entities

- **Environment**: Dev or staging, identified by its namespace, overlay, Application, workload configuration, database, credentials, and PVCs.
- **Verified Artifact**: A published immutable release digest with passing required-check and dev-validation evidence; environment settings do not change its bytes.
- **Promotion Record**: The reviewed Git change mapping the verified digest to staging, linked to validation and observed deployment results.
- **Environment Configuration**: Non-secret overlay settings plus independently supplied secret inputs and database connection references.
- **Rollback Record**: A staging-only reviewed change selecting a previous compatible digest while retaining schema/data and unchanged dev effective intent.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that environments exist. No deployment speed, availability, or capacity target is invented.

- **SC-010-01**: In all bidirectional isolation cases, each accepted job remains retrievable/processable only in its owning environment; cross-environment valid UUID lookups return HTTP 404 after successful storage access, with zero cross-environment worker claims or database writes.
- **SC-010-02**: AC-010-02 shows identical verified and promoted release digests, zero per-environment image builds, and a successful staging job report with exact expected counts, with all validation/promotion/deployment references recorded.
- **SC-010-03**: Inspection identifies two namespaces, two environment overlays, two separately scoped Applications, two database instances, distinct credential sets, and separate PVCs, with zero tracked plaintext credentials or fallback connections between environments.
- **SC-010-04**: In AC-010-03, staging returns to its previous compatible desired image while dev's effective desired image/configuration remain identical to their pre-revert values; 100% of sampled existing records remain accessible in their respective environments and immutable terminal reports are preserved.
- **SC-010-05**: An operator following the eventual instructions can identify environment-specific configuration/secrets, migration readiness, rollback eligibility, resource requirements, and shared failure risks. Exact per-environment migration execution assertions remain incomplete pending DC-010-01.

## Assumptions

- Provisional: both environments use the same local kind cluster and architecture, with one PostgreSQL instance per environment and API/worker process modes supplied by feature 008. Exact resource quantities and storage implementation belong in planning.
- Provisional: dev validation includes passing feature 004 checks for the exact release plus observed dev readiness and one submitted job reaching succeeded with the exact report counts. This is a minimum draft validation scope, not an automatic release approval policy.
- Provisional: the smoke input is Hello world, whose expected character count is 11 and word count is 2 under feature 008. No timing target is added.
- Provisional: each Application tracks its environment path under deploy/overlays/dev or deploy/overlays/staging on the reviewed branch in the same repository. Branch revision observations may advance without a change to an environment's effective configuration.
- Provisional: local secret bootstrap follows the existing untracked-input approach, with independently supplied credentials per environment. Encrypted Git secret delivery belongs to feature 012 and is not assumed implemented.
- Provisional: promotion changes application identity, not database contents. Staging starts with its own data and independently satisfies required schema prerequisites; the previous staging digest is retained for compatible rollback.
- The lab offers logical resource/configuration/data separation, not independent cluster failure domains, hostile-tenant isolation, or production availability guarantees.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 009**, [Compatible database changes during deployment](../009-safe-migrations/spec.md), for compatible expansion, one coordinated migration contract, failure gating, and image rollback without schema/data reversal. Dependency code need not exist to draft this feature.
- [Feature 007](../007-argocd-gitops/spec.md) supplies reviewed desired state, private access, reconciliation, and protected persistence; this feature extends the environment scope with a separate staging Application. It does not silently transfer dev resource ownership or relax pruning protections.
- [Feature 006](../006-image-publishing/spec.md) supplies the immutable multi-platform release reference and traceability. Publication remains trusted and separate from promotion; registry visibility and shared-workflow/ignored-.github choices remain inherited dependencies.
- [Feature 008](../008-background-worker/spec.md) supplies processing, exact report counts, bounded attempts, leases, fencing, and immutable terminal outcomes. Its timing/response-format questions remain open and are not replaced with queued-only expectations.
- [Feature 001](../001-job-api-health/spec.md) supplies original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with existing fields/results, unknown valid UUID 404 after a successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health semantics, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Later metrics, encrypted secrets, and backup/rebuild capabilities are not imported as already implemented prerequisites.

## Out of Scope

- A second cluster, independent cluster failure domains, cross-region deployment, production HA, and hostile-tenant security guarantees.
- Automatic release approvals, automatic deployment PR creation, automatic image discovery, duplicated builds, and image repackaging per environment.
- Copying or synchronizing dev data into staging, destructive schema changes, automatic down migrations, backup/restore, and credential-rotation workflows.
- New public exposure, authentication, user interfaces, job types, or processing semantics.
- Clarification sessions, plans, tasks, overlays, Applications, manifests, code, tests, builds, promotions, rollbacks, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-010-01 — Per-environment migration gate**: [NEEDS CLARIFICATION: Which shared migration execution contract from feature 009 will be accepted, and how must promotion and rollback establish staging's own schema prerequisites and failure state independently of dev's database and rollout?] Affects FR-010-04, User Story 3 scenario 3, initial environment setup, and SC-010-05. Independent databases and failure visibility are mandatory; execution responsibility, numeric bounds, and exact inspection procedure remain inherited unresolved decisions rather than a new CI-to-cluster path.

This question is recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
