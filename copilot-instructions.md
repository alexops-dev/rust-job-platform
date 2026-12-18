# Rust Job Platform: Copilot instructions

Read `project-overview.md`, `feature-map.md`, and the active feature's specification. Apply `.specify/memory/constitution.md` only once it contains ratified principles rather than placeholders. The overview is context, not an instruction to implement all features.

## Current phase: draft specifications only

Use `specify-prompts.md` for the separate feature descriptions. Defer clarification questions; record provisional assumptions and unresolved choices honestly. Do not generate plans, tasks, code, or deployments. Dependencies do not need to be implemented before drafting a spec. Preserve the existing managed feature 001. The constitution may be an unfilled template: do not treat placeholders as ratified principles.

## Scope

- Work on the single feature explicitly selected by the user. The current phase authorizes drafting all roadmap specifications via separate Specify invocations, starting with 002 because 001 already exists. Do not implement any feature.
- `feature-specs/` contains reviewed draft requirements. `specs/<feature>/` contains the managed artifacts generated when adopting one feature through Spec Kit. Do not generate plans, tasks, or code for future features.
- Before each Spec Kit step, report the active feature identifier, managed directory, and intended files. Verify installed feature selection; a Git branch change may not select the active Spec Kit feature.
- Preserve the source drafts as historical inputs. Record accepted clarifications in the managed spec, and update the roadmap if scope changes.
- Never mark an entire roadmap complete after generating documents.

## Implementation

Use the agreed stack in `project-overview.md`; record precise version and compatibility choices in the feature plan. Keep specifications focused on observable behavior and move implementation detail into plans. Follow existing code and repository conventions once they exist.

Make focused changes, preserve API compatibility, and include relevant acceptance checks. For concurrency and persistence, verify against real PostgreSQL rather than mocks alone. Never claim a command passed unless it ran successfully; distinguish an unrun check from a failure.

Do not add cloud resources, a frontend, authentication, a broker, or new platforms outside the selected feature. Keep service access local until an explicit feature authorizes otherwise.

## Delivery and safety

Keep real secrets, age keys, kubeconfigs, decrypted manifests, and database dumps outside Git. CI must not publish images or receive write credentials for untrusted PR execution. Use trusted events for publishing and the minimum token permissions. Do not enable destructive database pruning or erase persistent volumes as a convenience.

After GitOps adoption, change desired state through Git. During a failure drill, document direct changes and restore the declared state. Roll back application configuration through a Git change; account for database compatibility separately.

## Completion report

State what changed, which acceptance scenarios were checked, command results, remaining limitations, and the next feature. Update README capabilities and evidence links only when verified. Leave custom requirements-quality checklists for explicit reviewer evaluation; a checked requirements item is not proof of working code.
