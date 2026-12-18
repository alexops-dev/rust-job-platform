# Feature Specification: Optional Remote K3s Lab

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — optional; clarification, planning, and implementation deferred

**Input**: User description: run the same learning service on a remote Linux host without depending on paid infrastructure, verifying eligibility before any provisioning, keeping administration private, reusing immutable images and GitOps configuration, and proving off-host recovery and complete teardown.

**Roadmap ID**: 016 — Optional remote K3s lab

**Feature Directory**: `specs/016-optional-remote-k3s`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of provider eligibility, available capacity, or deployed resources. Later implementation must record commands and observable outcomes in managed feature artifacts or a linked evidence note, including dated provider sources/account checks, explicit resource selection, platform/configuration, access verification, image/Git identity, completed jobs, restart results, off-host recovery evidence, and resource inventory. Credentials, keys, payloads, and raw backup contents must be excluded.

### User Story 1 - Decide whether an eligible free lab is practical (Priority: P1)

An operator evaluates current provider and account constraints before selecting a resource. If free eligible capacity is unavailable or unproven, the operator retains the working local lab instead of creating a paid substitute.

**Why this priority**: The remote extension is optional and must not make the learning project depend on paid infrastructure or an assumed free offer.

**Independent Test**: Complete a dated eligibility/cost/capacity decision record for a candidate resource or record a clear no-go outcome, without provisioning during this specification phase.

**Acceptance Scenarios**:

1. **AC-016-01 — Given** an operator considering a remote resource, **When** current authoritative provider information and applicable account/region checks are reviewed before provisioning, **Then** the record identifies the exact candidate, free eligibility and duration, resource limits, regional capacity, storage/network and ancillary charges, reclamation terms, and a justified go/no-go decision. No paid substitute or required paid account upgrade is introduced.
2. **Given** a go decision supported by current checks, **When** resource creation is later considered, **Then** it is limited to the explicitly selected eligible resource and documented scope; an estimate or a provider's generic free-tier label alone is insufficient proof.
3. **Given** unavailable free capacity, expired eligibility, uncertain charges, or unsupported prerequisites, **When** the decision is made, **Then** the optional remote path is deferred and the local lab remains available with its desired configuration and data unchanged.
4. **Given** delayed provisioning or changed provider/account terms, **When** creation is reconsidered, **Then** relevant eligibility, capacity, and cost assumptions are revalidated rather than treating an old record as permanent authorization or a lasting price guarantee.

---

### User Story 2 - Run the service through private remote access (Priority: P1)

An operator prepares a supported Linux host with K3s and a remote overlay, reuses a published application digest, and operates the service through private access without exposing the unauthenticated API or administrative interfaces publicly.

**Why this priority**: Remote hosting must preserve the application's privacy and artifact identity while changing the infrastructure context.

**Independent Test**: On a later explicitly chosen eligible host, inspect platform and access configuration, deploy the existing compatible image/configuration, tunnel privately to the API, complete a known job, and verify a reviewed GitOps update.

**Acceptance Scenarios**:

1. **AC-016-02 — Given** an eligible supported Linux host with documented architecture, capacity, OS updates, firewall/SSH access, persistent storage, external secret authority, and compatible image, **When** the operator follows the private access path and submits a valid text-report job, **Then** it is durably accepted and completes with exact expected counts, and a reviewed remote-overlay digest change reconciles to the intended running version.
2. **Given** the existing published application release, **When** image and node identities are inspected, **Then** the remote CPU architecture is supported by that immutable release; no host-specific application rebuild or mutable-tag substitution is required.
3. **Given** the remote access configuration, **When** reachability and listeners are inspected from an appropriate external context, **Then** Kubernetes administration, Argo CD, PostgreSQL, and the unauthenticated API have no publicly reachable service endpoints; authorized operator access uses SSH tunnelling or an equivalent documented private path.
4. **Given** remote and local desired state, **When** the remote overlay/Application and operator target are inspected, **Then** remote scope is explicit and the exercise does not redirect local workloads, reuse local database storage, or mutate the working local environment.

---

### User Story 3 - Recover from restart or reclamation and remove remote resources (Priority: P2)

An operator verifies host restart recovery, retains a usable backup outside that host, understands reclamation/data-loss limits, and can remove all resources capable of incurring charges.

**Why this priority**: A free learning host can be temporary; recovery inputs and teardown must not depend on the host surviving indefinitely.

**Independent Test**: Record known jobs, restart the host, verify service recovery, create an off-host backup, restore it in a clean isolated target, and review or later execute the documented complete teardown inventory.

**Acceptance Scenarios**:

1. **AC-016-03 — Given** known completed and queued jobs with intact persistent storage, **When** the remote host restarts, **Then** documented recovery restores private service access and existing data, and new work completes. **When** an off-host backup is restored into a clean isolated target, **Then** records/reports match its recovery point before processing resumes and a new target-only job completes.
2. **Given** provider reclamation or loss of the remote host, **When** the operator follows the recovery decision, **Then** they use externally held keys, Git configuration, compatible image versions, and the retained off-host backup; they record excluded post-backup writes and do not claim host-local storage is a surviving backup. If eligible free replacement capacity is unavailable, the local recovery path remains an option without a paid replacement.
3. **Given** a resource inventory for the remote exercise, **When** teardown is deliberately performed and checked, **Then** all lab-owned resources capable of incurring charges, including detached storage, snapshots/backups, addresses, or other ancillary resources where applicable, are accounted for as removed or explicitly identified as unresolved. Deleting the host alone is not assumed to complete teardown.
4. **Given** missing external keys, an unusable backup, or incompatible restored versions, **When** recovery is attempted, **Then** the failure is actionable and sanitized, an isolated target is not declared verified, and neither the working local lab nor another environment's data is overwritten.

### Edge Cases

- A resource advertised as free may have account, region, duration, capacity, storage, address, or transfer conditions. Verify the entire selected resource set rather than inferring a zero-cost lab from compute alone.
- Capacity changes between evaluation and creation: stop and re-evaluate; never select a paid shape, region, or account upgrade automatically.
- Host restarts and provider reclamation are different: intact persistent storage may survive a restart, while host/volume loss requires external recovery inputs.
- A remote ARM64 or AMD64 node must match a supported release platform; the multi-platform digest and platform-specific runtime identity may differ but must have a documented relationship.
- Firewall or network changes can expose a default listener or lock out private access. Document diagnosis and recovery without opening cluster/database/admin services publicly as a workaround.
- An SSH tunnel ends when connectivity fails; re-establish authorized private access without declaring the API publicly available or falsely diagnosing a database loss.
- A backup copied outside a container but still on the same host is not off-host. External destination eligibility/cost, credentials, retention, and key custody must also be assessed.
- Restored queues contain historical attempts/leases: apply feature 008 recovery/fencing and compare snapshot records before enabling target workers.
- Reconciliation starts against an empty or incompatible restored database: preserve the earlier migration/data-verification gates and do not mistake healthy empty infrastructure for recovered application data.
- Account billing views or final usage information may lag resource deletion. Record inspection time, remaining inventory, and uncertainty rather than guarantee that an invoice can never occur.
- Shared provider-account resources must be identified separately from lab-owned resources; teardown must not remove unrelated resources or external recovery copies unintentionally.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-016-01**: Before any provisioning, validate current free resource eligibility, limits, regional capacity, storage/network and ancillary charges, and reclamation terms for the actual account and candidate resource. Record dated authoritative sources and account-specific observations, a go/no-go decision, and the explicitly selected eligible resource. Uncertain or unavailable eligibility/capacity MUST NOT trigger a paid substitute or required paid account upgrade. Revalidate relevant changing assumptions before later creation. Provider/resource selection remains deferred in DC-016-01; no current free offer is claimed verified by this draft. Acceptance: User Story 1.
- **FR-016-02**: Use a supported Linux host running K3s and record CPU architecture, resource sizing/capacity, OS maintenance/updates, firewall policy, SSH access/recovery, and persistent storage assumptions. Document which data survives ordinary restart versus host/volume loss. Verify compatibility with the chosen K3s/application versions and identify unmet prerequisites before proceeding. Exact host, versions, sizing, and configuration belong in later planning, subject to eligibility. Acceptance: AC-016-02/03 and platform/storage/access inspection.
- **FR-016-03**: Keep Kubernetes administration, Argo CD, PostgreSQL, and the unauthenticated application API privately reachable. Use an SSH tunnel or equivalent private operator access; document public reachability checks and lost-access recovery. Do not require public ingress, public administration endpoints, inbound webhooks, or CI-to-cluster credentials. Secret values and keys MUST stay out of Git plaintext, logs, metrics, and evidence. Acceptance: User Story 2 scenario 3 and private-access/failure edge cases.
- **FR-016-04**: Reuse the published immutable application image and existing GitOps configuration through an explicitly scoped remote overlay/Application. Verify the remote node architecture is supported, preserve reviewed Git digest selection and compatible API/worker/schema behavior, and avoid per-host rebuilds. Keep local desired state and data unchanged. The remote environment/data coverage remains deferred in DC-016-02. Acceptance: AC-016-02, User Story 2 scenarios 2 and 4, and later desired/live identity inspection.
- **FR-016-05**: Document and demonstrate backup storage off the remote host and isolated verified restore under feature 013, host-restart recovery, and a reclamation recovery decision using external keys/configuration/data. Record backup recovery-point limitations without production RPO/RTO guarantees. Document separately invoked teardown with an inventory and verification for every lab-owned resource capable of incurring charges; report unresolved resources honestly and protect unrelated resources and external recovery inputs. If free capacity is unavailable, retain the working local lab instead of a paid alternative. Remote data/backup custody scope remains deferred in DC-016-02. Acceptance: User Story 3 and User Story 1 scenario 3.

### Key Entities

- **Eligibility Decision**: Dated provider/account/region checks, cost and reclamation conditions, source evidence, go/no-go outcome, and explicit eligible resource selection.
- **Remote Host Record**: Selected Linux/K3s platform, architecture, capacity, update/access/firewall requirements, and persistent storage/restart assumptions.
- **Remote Desired State**: The environment-scoped Git overlay/Application and compatible immutable application image references, separate from local intent.
- **External Recovery Set**: Off-host verified data backup with recovery point, external keys/authentication inputs, and recorded compatible configuration/images.
- **Resource and Teardown Inventory**: Lab-owned compute and ancillary resources, ownership, possible charge conditions, intended disposition, observed removal, and unresolved items.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that eligible resources exist or the remote lab is running. No free-capacity, permanent zero-billing, performance, availability, or production recovery guarantee is invented.

- **SC-016-01**: Every contemplated creation has a current recorded decision covering all FR-016-01 categories and an explicitly chosen eligible resource; in no-go cases, zero paid substitutes/upgrades are created and local desired configuration/data remain unchanged. Exact provider-specific acceptance remains incomplete pending DC-016-01.
- **SC-016-02**: AC-016-02 demonstrates private access, exact expected job counts, and agreement between reviewed desired Git state, immutable release reference, supported node architecture, and running application; zero host-specific image rebuilds are required.
- **SC-016-03**: Reachability review finds zero public application/database/Kubernetes-admin/Argo CD service endpoints and zero exposed credentials or keys in inspected Git content, logs, metrics, and evidence.
- **SC-016-04**: Host restart preserves 100% of sampled known records/reports under the documented intact-storage condition; isolated restore from an off-host backup reproduces 100% of the known dataset included at its recovery point before workers resume, and new work completes. Exact remote dataset/backup-destination assertions remain incomplete pending DC-016-02.
- **SC-016-05**: Every lab-owned billable-capable resource appears in the teardown inventory with a verified disposition or explicit unresolved status; zero unresolved resources are reported as successfully removed. Reclamation recovery identifies required external inputs and excluded later writes, and preserves the working local lab when remote recovery lacks eligible free capacity.

## Assumptions

- Provisional: one optional non-HA remote Linux/K3s host is sufficient for the learning extension. It does not replace the local kind lab or establish independent production availability.
- Provisional: no provider, account, region, free offer, host shape, or capacity is selected in this draft. Current terms and eligibility must be researched and checked later before any creation; no account or billing change is authorized here.
- Provisional: remote architecture is one of linux/amd64 or linux/arm64 supported by feature 006's release, verified rather than inferred from the developer workstation.
- Provisional: private access uses operator-controlled SSH or an equivalent approved private path; host keys, login material, and decryption authority are independently managed outside tracked plaintext.
- Provisional: smoke input Hello world produces 11 Unicode scalar values and two whitespace-separated words under feature 008. Exact report values, not a fictional response-time target, establish processing success.
- Off-host storage may be an operator-controlled destination outside the remote provider host, but its access, cost, retention, and restoration availability must be explicit. Same-host copies are insufficient.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified governance and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 015**, [Rebuild the lab from versioned configuration](../015-repeatable-rebuild/spec.md), for honest prerequisites, non-destructive reruns, separate destructive teardown, external recovery inputs, and data verification. Dependency implementation need not exist to draft this optional extension.
- Features 006–010 supply immutable multi-platform artifacts, private reviewed GitOps, worker reports/attempts/leases/fencing, compatible schema changes, and environment separation. Remote K3s is an additional deployment context, not a rewrite of local kind or a promise to duplicate every local environment automatically.
- [Feature 012](../012-encrypted-secrets/spec.md) supplies external key custody and encrypted secret delivery; [feature 013](../013-backup-restore/spec.md) supplies independently stored backup, clean isolated restore, data comparisons, and explicit cutover decisions. Backup storage must additionally survive loss of the remote host. Unresolved upstream integration, migration/recovery ordering, coverage, retention, timing, and publishing choices remain dependencies.
- [Feature 001](../001-job-api-health/spec.md) governs original public behavior, with temporary storage superseded by feature 002 and queued-only lifetime superseded by feature 008. Preserve durable HTTP 202 acknowledgement with UUID, HTTP 200 retrieval with established fields/results, unknown valid UUID 404 after successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, health behavior, bounded shutdown, and feature 008's authoritative terminal outcomes. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and project constraints. Existing managed specs, local lab expectations, and ignore rules remain unchanged; a draft or later no-go remote evaluation does not authorize provisioning or cancel the functioning local lab.

## Out of Scope

- Managed Kubernetes, public anonymous API exposure, domain purchase, cloud HA, required paid account upgrades, and a paid infrastructure fallback.
- A guaranteed free provider resource, indefinite capacity/eligibility, permanent zero charges, production security/availability guarantees, and cloud-provider outage testing.
- Automatic reclamation recovery, automatic failover, cross-region replication, destructive source overwrite, and guaranteed recovery of post-backup data.
- New job semantics, new public operations, publishing policies, automatic deployment PR creation, or weakening secret/private-access boundaries.
- Clarification sessions, plans, tasks, current eligibility/account/cost verification, provider selection, cloud/account/billing actions, keys, scripts, manifests, tests, resource creation/deletion, host setup/restart, backups/restores, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-016-01 — Eligible remote resource**: [NEEDS CLARIFICATION: Which provider/account/region and exact resource should be evaluated and explicitly selected, subject to current free eligibility, capacity, storage/network/ancillary costs, and reclamation terms?] Affects FR-016-01/02, AC-016-01, and SC-016-01. No current offer or resource is endorsed or claimed available; later authoritative verification must precede provisioning and a no-go outcome is valid.
- **DC-016-02 — Remote data and recovery coverage**: [NEEDS CLARIFICATION: Which environment/data scope should the remote overlay run, and which independently controlled off-host backup destination, retention/access policy, and isolated recovery target will demonstrate recovery without overwriting the working local lab?] Affects FR-016-04/05, AC-016-03, and SC-016-04. Align with earlier environment/rebuild/backup coverage decisions and include any destination costs in the later eligibility check.

These questions are recorded for a later clarification pass, not being asked now. This optional specification remains draft and is not ready for planning or implementation; no provisioning is authorized by its creation.
