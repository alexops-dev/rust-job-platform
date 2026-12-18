# Feature-by-feature Spec Kit with GitHub Copilot

## The important distinction

The **Specify CLI** initializes tooling. **Spec Kit skills in Copilot chat** create a constitution, a feature specification, a plan, tasks, and implementation.

Use one project constitution and repeat the feature workflow. The project overview supplies context; it is not a single specification to implement. This documentation pack already provides 16 bounded draft specifications under `docs/feature-specs/`. Generate managed artifacts only for the feature you are about to work on.

Current Copilot defaults use hyphenated skills such as `/speckit-specify`. Some installations expose dotted commands such as `/speckit.specify`. Use the names offered by your installed Copilot command/skill picker. These are agent-chat operations, not shell commands. [Official invocation reference](https://github.github.com/spec-kit/integrations/cli.html)

## 1. Initialize tooling once

Prerequisites: Python 3.11+, uv, Git for the recommended review workflow, and an available GitHub Copilot integration. Copilot may have account-specific charges or usage limits; it is not required for the runtime to be free.

Run from this existing project directory, not a new nested project:

```bash
uv tool install specify-cli
specify version
```

Record the reported version in your setup notes. If a CLI is already installed, follow its official upgrade guidance rather than mixing installation methods. [Installation guide](https://github.github.com/spec-kit/installation.html)

Save these documents as a reviewable baseline before initialization. If this directory is not already a Git repository:

```bash
git init -b main
git add README.md docs .github/copilot-instructions.md .gitignore
git commit -m "docs: define Rust Job Platform roadmap and feature specifications"
```

If it is already a repository, inspect `git status` and commit only the intended documentation. Then create a tooling branch and initialize in place:

```bash
git switch -c chore/spec-kit-bootstrap
specify init --here --force --integration copilot
specify check
git diff
```

The directory is non-empty, so `--force` permits merging generated files and may overwrite conflicting managed paths. Review the diff, especially `.github/copilot-instructions.md`, and preserve the project rules if initialization changes them. This is why the baseline commit comes first. Do not run `specify init rust-job-platform` inside this directory. [Existing project adoption](https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md)

For an IDE-only Copilot setup, if initialization specifically fails because it cannot find an agent CLI, inspect the installed help and use its documented `--ignore-agent-tools` option when appropriate. Reload the Copilot session so generated skills are available.

## 2. Establish the constitution once

In Copilot chat:

```text
/speckit-constitution Read docs/constitution-input.md and docs/project-overview.md. Establish the project constitution from those agreed principles using the installed template. This is a local-first learning lab with honest evidence, bounded features, meaningful verification, safe data handling, and GitOps deployment. Do not generate feature specifications or application code. Report the generated constitution path and any conflicting rules.
```

Review `.specify/memory/constitution.md`, commit the tooling and constitution, and merge the bootstrap branch before starting feature 001. No GitHub remote or branch protection is created by these instructions. Create a public GitHub repository named `rust-job-platform` when ready, connect the actual remote URL, and push the reviewed commits.

## 3. Begin feature 001 only

Start from the reviewed main branch:

```bash
git switch main
git switch -c feat/001-job-api
```

The current Spec Kit core does not require automatic Git branch management. Use manual branches as shown; do not also enable an automatic Git extension unless you deliberately choose that workflow.

Paste the exact specification prompt from [001-job-api.md](feature-specs/001-job-api.md) into Copilot. Review the generated `specs/<feature>/spec.md`: it should cover HTTP submission/retrieval, validation, temporary storage, health, and shutdown. It must not include PostgreSQL, containers, Kubernetes, or workers.

Then use these steps separately, reviewing each output:

```text
/speckit-clarify Focus on ambiguous acceptance criteria and failure cases in the active feature. Respect its exclusions and dependencies.
```

Use the feature's `/speckit-plan` prompt. Next:

```text
/speckit-tasks Generate dependency-ordered tasks only for the active feature. Include meaningful acceptance verification and documentation updates. Do not implement yet.
```

```text
/speckit-analyze Check the active spec, plan, constitution, and tasks for contradictions, missing acceptance coverage, and work belonging to later features. Report issues before implementation.
```

Resolve material gaps by revising the relevant artifacts. Optionally run `/speckit-checklist` for a complex feature's requirements; reviewer checklist completion is different from implementation task completion. [Workflow and command reference](https://github.github.com/spec-kit/reference/agentic-sdd.html)

When the artifacts are ready:

```text
/speckit-implement Implement the active feature only. Follow its reviewed plan and tasks, run relevant checks, and report actual results. Do not advance to the next roadmap feature.
```

```text
/speckit-converge Compare the active feature's implementation with its spec, plan, tasks, and observed verification. Report missing work and update remaining tasks. Do not invent evidence or include future roadmap features.
```

Repeat implementation and convergence if required. Personally exercise the feature's acceptance scenarios. Review code and generated commands: an agent reporting completion is not a substitute for observed behavior. [Official minimal feature cycle](https://github.com/github/spec-kit)

## 4. Finish before starting the next feature

Record which scenarios passed, any limitations, and commands needed to reproduce results. Update the README to distinguish verified functionality from future goals. Commit the feature and merge through a PR when the GitHub remote exists. Until then, a reviewed local merge is enough to continue learning.

Start the next feature from updated main, using a fresh branch and its own draft specification. Feature 002 should preserve feature 001's API while adding persistence; it should not recreate the whole application.

For example:

```text
/speckit-specify Read docs/project-overview.md and docs/feature-specs/002-postgres-persistence.md. Create the managed specification for roadmap feature 002 only. Preserve the existing feature 001 API and introduce durable storage, initial migrations, and database-aware readiness. Exclude worker execution, Docker, Kubernetes, and release automation. Report the active feature and output directory, then stop.
```

## 5. Keep feature selection explicit

Before plan, tasks, implementation, or convergence, tell Copilot:

```text
Show the currently active Spec Kit feature identifier and managed spec directory. Confirm it corresponds to roadmap feature <ID>. If it does not, inspect the installed feature-selection help and select that existing feature before continuing. Do not create a replacement feature or edit another feature's artifacts.
```

Current documentation describes `.specify/feature.json` as active feature state; changing Git branches alone does not necessarily change it. Use the selection mechanism supported by your installed version rather than manually guessing its JSON schema. The generated directory number may differ from the roadmap ID; record the mapping in the managed specification. [Artifact and active-feature reference](https://github.com/github/spec-kit/blob/main/docs/cheat-sheet.md)

Do not rerun `/speckit-specify` just to select an already generated feature unless your installed workflow explicitly supports that action. It could create another spec. The safest learning path is to complete one feature before opening the next.

## 6. Keep these boundaries

- **Overview:** overall purpose, architecture, constraints, and release boundaries.
- **Constitution:** rules that apply across features.
- **Feature spec:** observable behavior, boundaries, and acceptance criteria.
- **Plan:** technical design, versions, deployment approach, and tradeoffs.
- **Tasks:** small implementation steps and verification work.
- **Evidence:** observed results and reproduction commands.

For platform features, the operator is a user. An image publishing or GitOps feature can have a valid operator story even without a new HTTP endpoint. Keep infrastructure requirements measurable rather than forcing everything into application functionality.

## First session checklist

- Save and review the documentation baseline.
- Initialize Spec Kit in this directory and review generated files.
- Generate and review the project constitution.
- Select feature 001 and generate only its managed specification.
- Clarify, plan, create tasks, and check consistency.
- Implement, verify, review, and merge feature 001.

Do not ask Copilot to "implement the README" or "build the entire roadmap." Tell it the exact feature ID and acceptance boundary each time.
