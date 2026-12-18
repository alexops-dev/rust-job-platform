# Feature map

These are independent draft feature specifications, not a single project-wide spec. Current phase: draft all feature specifications through separate Specify invocations, with clarification and implementation deferred. Use [the complete Specify prompt pack](specify-prompts.md), starting with feature 002. Roadmap IDs are stable references.

| ID | Feature | Stage | Dependencies |
| --- | --- | --- | --- |
| 001 | [Job API and process health](feature-specs/001-job-api.md) | Deployment PoC | None |
| 002 | [Durable job storage](feature-specs/002-postgres-persistence.md) | Deployment PoC | 001 |
| 003 | [Container packaging and local development](feature-specs/003-docker-workflow.md) | Deployment PoC | 002 |
| 004 | [Pull-request quality checks](feature-specs/004-ci-quality.md) | Deployment PoC | 003 |
| 005 | [Local Kubernetes application deployment](feature-specs/005-local-kubernetes.md) | Deployment PoC | 003, 004 |
| 006 | [Immutable container image delivery](feature-specs/006-image-publishing.md) | Deployment PoC | 004, 005 |
| 007 | [Argo CD deployment reconciliation](feature-specs/007-argocd-gitops.md) | Deployment PoC | 005, 006 |
| 008 | [Durable background job processing](feature-specs/008-background-worker.md) | Working service | 007 |
| 009 | [Compatible database changes during deployment](feature-specs/009-safe-migrations.md) | Operations | 008 |
| 010 | [Dev-to-staging promotion](feature-specs/010-environment-promotion.md) | Operations | 009 |
| 011 | [Metrics and operational dashboards](feature-specs/011-observability.md) | Operations | 010 |
| 012 | [Encrypted GitOps secrets](feature-specs/012-encrypted-secrets.md) | Operations | 007; apply to 010–011 if implemented |
| 013 | [Database backup and verified restore](feature-specs/013-backup-restore.md) | Operations | 008, 012 |
| 014 | [Controlled failure and GitOps recovery drills](feature-specs/014-failure-drills.md) | Operations | 009, 011, 013 |
| 015 | [Rebuild the lab from versioned configuration](feature-specs/015-repeatable-rebuild.md) | Operations | 010, 012, 013, 014 |
| 016 | [Optional remote K3s lab](feature-specs/016-optional-remote-k3s.md) | Optional extension | 015 |

## Suggested sequence

Create draft specifications in the listed order now, then stop. Later, use dependencies to clarify and implement one feature at a time. Encrypted secrets can be brought forward after GitOps if useful. Features 001–007 define the deployment PoC; add 008 for working asynchronous processing. Drafting a specification does not implement its prerequisites.

## Specification ownership

`feature-specs/` is the draft requirements backlog at the repository root. In this phase Spec Kit creates only each managed `specs/<feature>/spec.md` and built-in requirements checklist. Plans and tasks are deferred. Accepted clarifications in that managed spec govern implementation. Keep the roadmap mapping in the managed spec even if Spec Kit assigns a different number. Do not create fake generated artifacts or pre-check completion boxes.

## Existing managed specification

Feature 001 is already at [specs/001-job-api-health/spec.md](specs/001-job-api-health/spec.md). Keep it unchanged during this draft-specification pass. Start the next Specify invocation with feature 002.
