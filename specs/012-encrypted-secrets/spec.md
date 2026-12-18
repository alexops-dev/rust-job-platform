# Feature Specification: Encrypted GitOps Secrets

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: version encrypted environment secrets while keeping decryption authority outside the repository; rebuild secret resources from an external key, integrate actual decryption with Argo CD, prevent plaintext leakage, and rotate a real database credential safely.

**Roadmap ID**: 012 — Encrypted GitOps secrets

**Feature Directory**: `specs/012-encrypted-secrets`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of encrypted delivery. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including inspected Git scope, approved visible metadata, decryption/sync outcomes, fresh authentication checks, rotation/recovery stages, and preserved job behavior. Evidence must not contain actual secret values or private keys.

### User Story 1 - Rebuild secret resources using an external key (Priority: P1)

An operator obtains the encrypted environment manifests from Git and separately supplies the authorized private decryption key to reconstruct required secret resources through the documented Argo CD integration.

**Why this priority**: Versioned ciphertext is useful only if the intended reconciliation path can decrypt it and the operator can recover the authority to do so independently of Git.

**Independent Test**: In a disposable lab, reconstruct the required secret resources from the reviewed encrypted content and an externally recovered key, reconcile, and verify application/database access without a plaintext manifest in Git.

**Acceptance Scenarios**:

1. **AC-012-01 — Given** an approved encrypted test-secret change, **When** tracked content and reachable repository history are inspected for the synthetic credential and private key, **Then** no plaintext or merely reversibly encoded credential/private-key value is found, and only approved ciphertext and documented non-secret metadata are tracked. Report inspection scope and limitations without claiming that every possible copy of history was checked.
2. **AC-012-02 — Given** encrypted manifests and the externally supplied authorized key, **When** the actual selected Argo CD integration performs a fresh render/sync, **Then** it creates the intended environment secret resources and API/worker workloads authenticate to the correct database and complete a text-report job.
3. **Given** a lost working key copy but an intact operator-held backup, **When** the documented recovery procedure is followed in the disposable lab, **Then** the recovered key decrypts the current encrypted manifests and restores reconciliation without requiring a private key from Git or republishing plaintext.
4. **Given** the repository alone without the key or its external backup, **When** reconstruction is attempted, **Then** documentation makes the missing prerequisite explicit and does not claim that Git ciphertext alone can restore decryption authority.

---

### User Story 2 - Fail visibly when decryption authority is unavailable (Priority: P1)

An operator sees an actionable decryption failure instead of assuming that encrypted files work with ordinary Kustomize, or mistaking cached output for successful fresh decryption.

**Why this priority**: Missing authority and plaintext leakage must not be hidden by apparently successful delivery.

**Independent Test**: Remove the authorized key in a disposable environment, force fresh rendering through the selected integration, inspect sanitized failure output, restore the key, and reconcile again.

**Acceptance Scenarios**:

1. **AC-012-03 — Given** a disposable lab requiring decryption, **When** the key is removed and a fresh uncached render is required, **Then** rendering fails visibly without publishing plaintext to logs, artifacts, diffs, or committed temporary files; the attempt is not reported as successfully reconciled new desired secret content. **When** the key is restored, **Then** fresh rendering and reconciliation recover.
2. **Given** a wrong key, malformed encrypted content, or unavailable decryption integration, **When** rendering is attempted, **Then** an actionable sanitized error identifies the class of failure without applying ciphertext as if it were usable plaintext or exposing secret values.
3. **Given** existing live secret resources or cached manifests after key removal, **When** the operator evaluates the test, **Then** continued existing workload operation is not counted as proof of successful decryption; evidence distinguishes previous live state from the failed fresh desired-state operation.
4. **Given** diagnostic modes, rendering, local editing, or a controlled rendering failure, **When** outputs and tracked changes are inspected, **Then** decrypted values and private keys remain absent from CI artifacts, logs, review diffs, and committed temporary files.

---

### User Story 3 - Rotate the actual database credential (Priority: P2)

An operator changes a database account's real authentication credential, updates its encrypted desired secret and consumers, and verifies that the new credential works and the old one no longer authenticates.

**Why this priority**: Re-encrypting a file or changing a Kubernetes Secret alone does not establish that the database credential has been rotated.

**Independent Test**: In a disposable environment with stored jobs, perform the documented rotation, open fresh database sessions with the new and old credentials, and verify API/worker recovery and retained records.

**Acceptance Scenarios**:

1. **AC-012-04 — Given** a working database credential and stored jobs, **When** the operator follows the rotation procedure for encrypted desired content, the actual database account, and all consumers, **Then** a fresh connection using the new credential succeeds, a fresh connection using the old credential fails authentication, and API/worker workloads complete a new job while existing records and terminal reports remain intact.
2. **Given** independently configured dev and staging environments, **When** one environment's credential rotates, **Then** the other's credential, database access, desired secret content, and job behavior remain unchanged.
3. **Given** an interrupted rotation or a database/workload credential mismatch, **When** the operator follows recovery instructions, **Then** they identify the completed stages, restore a consistent database/secret/consumer state without data deletion, and do not claim a Git revert alone restores the previous database password.
4. **Given** long-lived connections opened before rotation, **When** revocation is verified, **Then** old-session survival is not counted as evidence that old credentials still permit new authentication; handling of active sessions follows the documented cutover policy.

### Edge Cases

- Base64 or another reversible text encoding is not the required encryption; inspect known credential representations without printing the secret into evidence.
- Names, namespaces, object kinds, paths, key names, recipient information, or other encryption metadata may remain visible depending on the selected format. Document the actual allowlist rather than promising every byte is secret.
- An ignored key file can still be included in build context, temporary output, an artifact, or a historical commit. Git ignore alone is not proof of containment.
- Ciphertext and an existing runtime Secret may be present while the private key is absent; only a fresh render verifies decryption availability.
- Public review or diagnostic diff output can expose plaintext after decryption. Review must use an approved encrypted/redacted view, not publish rendered secret values.
- Database initialization credentials may not change an already initialized account merely because desired secret content changes. Rotation must update the real account on the existing database.
- API, workers, and any migration consumers must all use the current authorized credential; stale consumers must fail visibly without accessing another environment or resetting storage.
- Self-healing may restore Git's encrypted desired secret during a rotation. The procedure must coordinate database state, current Git intent, and consumers rather than rely on an undocumented live edit.
- Losing every private key copy can make retained ciphertext unrecoverable; backup/recovery instructions must state this limitation and identify external custody prerequisites.
- Reverting ciphertext encrypted for another key or containing an obsolete database credential may not restore access; do not confuse Git history with key recovery or database authentication rollback.
- Encryption in Git does not itself establish encryption of live cluster storage or eliminate plaintext inside authorized runtime/decryption processes. Private access and existing credential containment still apply.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-012-01**: Encrypt secret manifest values before committing them. Document the exact encrypted scope and the non-secret metadata left visible, with an explicit approved metadata list for the selected format. Tracked content/history introduced by this workflow MUST contain neither plaintext/reversibly encoded credentials nor private decryption keys. Record known-value/history inspection scope and findings without exposing the inspected secret. If earlier exposure is found, report it as unresolved rather than claiming new encryption erased history. Acceptance: AC-012-01 and metadata/history edge cases.
- **FR-012-02**: Keep private decryption authority outside Git and separately supply it to authorized rendering. Document operator custody, protected external backup, restoration, and the unrecoverability risk when all copies are lost. Verify recovery from an external backup, not only continued use of the working copy. Public recipient information may be tracked only if approved as visible metadata. Acceptance: User Story 1 scenarios 2–4 and later key-custody/output review.
- **FR-012-03**: Select, document, and verify an actual encrypted-secret format/toolchain and Argo CD decryption integration, including how the external key is supplied and how fresh render failures become visible. Plain Kustomize alone MUST NOT be assumed to decrypt arbitrary encrypted files. Wrong/missing keys or integration failure MUST block successful fresh secret reconciliation without plaintext fallback; existing live/cached state must be distinguishable. This mandatory selection remains deliberately unresolved in DC-012-01; no integration is claimed chosen or working in this draft. Acceptance: AC-012-02, AC-012-03, and User Story 2 scenarios 2–3.
- **FR-012-04**: Prevent decrypted render output, credentials, and private keys from entering CI artifacts, logs, exposed diffs, or committed temporary files. Document safe editing/rendering/review and cleanup of transient plaintext without selecting files or commands now. Rendering authority MUST NOT be supplied to untrusted PR execution. Preserve feature 011's no-payload/no-secret telemetry boundary and existing application-image secret exclusions. Acceptance: User Story 2 scenario 4 and later inspection of normal/failure paths, review surfaces, and test-marker history.
- **FR-012-05**: Define and exercise database credential rotation across encrypted desired content, the real database account, and all dependent API/worker/migration consumers. Verify new and old credentials using fresh authentication: new succeeds and old fails after completed rotation. Preserve jobs, reports, attempt/lease guarantees, environment isolation, and protected persistence. Document ordering, interrupted-rotation recovery, expected workload interruption, and active-session handling; do not claim that a Secret update, re-encryption, or Git revert alone rotates/restores the account credential. The cutover policy remains deferred in DC-012-02. Acceptance: User Story 3.

### Key Entities

- **Encrypted Secret Manifest**: Versioned encrypted environment-secret values plus explicitly approved visible metadata and recipient information.
- **Decryption Authority**: The external private key and its operator-held backup/recovery prerequisites, distinct from public encryption metadata.
- **Rendering Integration**: The actual selected Argo CD decryption path, externally supplied key access, and observable fresh-render outcomes; selection is not complete in this draft.
- **Runtime Secret Consumer**: An environment-scoped API, worker, or migration process that needs current database authentication material.
- **Rotation Record**: A sanitized account of encrypted desired revision, real database-account change, consumer transition, new/old fresh-authentication outcomes, and recovery state without including credential values.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that encryption, key recovery, or rotation has run. No speed, availability, or production rotation guarantee is invented.

- **SC-012-01**: Inspection of the declared tracked-content/history scope finds zero plaintext or reversibly encoded synthetic credential values and zero private key material; every visible metadata field is accounted for in the approved list. Unknown/uninspected historical copies are not reported as proven clean.
- **SC-012-02**: With the externally recovered authorized key, the selected fresh render/sync path reconstructs intended secret resources and API/worker workloads complete a job; the same path visibly fails with missing/wrong authority and recovers after restoration. Exact integration assertions remain incomplete pending DC-012-01.
- **SC-012-03**: All inspected successful and failed editing/rendering/review paths expose zero test credential/private-key markers in CI artifacts, logs, published diffs, or committed temporary files; untrusted PR executions receive zero private decryption keys.
- **SC-012-04**: Completed test rotation yields a successful fresh new-credential authentication and rejected fresh old-credential authentication, functioning consumers, and zero lost/corrupted stored jobs or authoritative reports. Cutover/active-session acceptance remains incomplete pending DC-012-02.
- **SC-012-05**: An operator following the eventual instructions recovers decryption from the external backup and explains/reconciles a controlled interrupted rotation without deleting database data or exposing plaintext; rotating one environment changes zero credentials or desired resources in the other.

## Assumptions

- Provisional: encrypted desired secret content is reviewed in Git; authorized render/runtime processes necessarily handle plaintext privately, but must not publish it to the prohibited surfaces. No cluster-storage encryption guarantee is implied.
- Provisional: an operator maintains a protected key backup outside this repository and independently of the disposable cluster, and can retrieve it during recovery. Exact external storage location and access procedure belong in later planning; no real key is created or inspected here.
- Provisional: use synthetic test credentials in a disposable environment for verification; verification records contain outcomes and non-secret identifiers rather than actual test-secret values.
- Provisional: decryption-key replacement and database-password rotation are separate operations. This feature requires database credential rotation and key backup/recovery, not an automated private-key rotation/escrow service.
- Where features 010–011 exist, apply the delivery/rotation behavior to their environment-scoped resources and telemetry. A shared rendering installation must not cause dev/staging credentials to become interchangeable.
- Encrypted Git delivery replaces manual plaintext/untracked manifest delivery for the selected managed secret resources after later implementation, while initial key/bootstrap authority remains external. Existing standalone local-development configuration remains a separate workflow.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 007**, [Argo CD deployment reconciliation](../007-argocd-gitops/spec.md), for private reconciliation and Git intent. Apply to [feature 010](../010-environment-promotion/spec.md) and [feature 011](../011-observability/spec.md) when implemented, preserving independent environment secrets and safe telemetry. These later scopes are conditional per the feature map, not reasons to implement dependencies while drafting.
- Existing local secret bootstrap and database/PVC protection remain prerequisites. This feature adds encrypted desired-secret delivery and verified rotation without relaxing pruning protection, public access boundaries, or separation of CI checks from cluster credentials.
- [Feature 009](../009-safe-migrations/spec.md) supplies migration/rollback decisions when present: password changes are not schema down migrations, and image/Git rollback does not automatically restore real database authentication state. Unresolved upstream migration ownership identifies consumers that must eventually be included in rotation.
- [Feature 008](../008-background-worker/spec.md), when present, retains processing, attempts, leases, fencing, and authoritative results during consumer restarts. Do not silently restore queued-only behavior or reset work budgets.
- [Feature 001](../001-job-api-health/spec.md) governs original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008 at those stages. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with established fields/results, unknown valid UUID 404 after successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health behavior, and bounded shutdown. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value text limit, and 64 KiB request-body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project constraints. Existing ignore rules, upstream shared-workflow choices, and earlier specifications remain unchanged; future database backup/restore is not claimed implemented by key backup.

## Out of Scope

- Organization-wide secrets service, cloud KMS, automatic key escrow, production rotation guarantees, and automatic decryption-key rotation.
- Claims of live cluster-storage encryption, recovery after loss of every private-key copy, or erasure of already exposed historical secrets merely by encrypting new commits.
- Public secret endpoints, publishing decrypted manifests, granting decryption authority to untrusted CI, and loosening existing environment isolation.
- Database backup/restore implementation, data-destructive account recovery, new job semantics, or public API changes.
- Clarification sessions, plans, tasks, encryption/decryption, key generation, key/credential inspection, encrypted manifests, integration configuration, tests, actual rotation, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-012-01 — Actual decryption integration**: [NEEDS CLARIFICATION: Which encrypted-secret toolchain and actual Argo CD decryption integration should be selected, with what approved visible metadata and external-key access boundary?] Affects FR-012-01/03, AC-012-01/02/03, and SC-012-02. Selection is a mandatory unmet requirement; this draft does not assume plain Kustomize decrypts encrypted files or invent an unverified integration design.
- **DC-012-02 — Rotation cutover policy**: [NEEDS CLARIFICATION: What workload interruption and active-session policy is acceptable during database credential rotation, and what ordered cutover/recovery responsibilities keep Git desired secrets, the real database account, and every consumer consistent?] Affects FR-012-05, AC-012-04, interrupted-rotation scenarios, and SC-012-04. Fresh old-credential authentication must fail at completion; uninterrupted service and termination of existing authenticated sessions are not assumed.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
