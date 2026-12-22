# Agent Instructions: quest-ai-speckit

This repository holds the Spec Kit setup and the feature specifications for all Quest projects. It contains no application code and no agent or project configuration.

## What lives here

| Path | Purpose |
| --- | --- |
| `.specify/` | Spec Kit constitution, templates, scripts and workflows |
| `specs/<feature>/` | One folder per feature: `spec.md`, `plan.md`, `tasks.md`, checklists and `scope.yaml` |
| `.github/skills/speckit-*` | Spec Kit skills (specify, clarify, plan, tasks, analyze, checklist, converge, implement, constitution) |

## Rules

- Follow `.specify/memory/constitution.md` for every spec, plan and task list.
- Run Spec Kit scripts from this repository's root, for example `.specify/scripts/bash/create-new-feature.sh`.
- `specs/<feature>/scope.yaml` lists the services a feature touches. Code changes happen in those service repositories, never here.
- Service locations, the service catalog and agents live in `quest-ai-orchestrator`. Start OpenCode there for cross-repository work; it uses this repository as a reference.

## Completion

At the end of a task, state what changed, what was verified, and any open questions.
