<!--
Sync Impact Report
Version change: 0.5.0 → 0.6.0
Modified principles: template placeholders → Principles I–IX (explicit repository,
  design, dependency, contract, verification, traceability, write-boundary, delivery,
  and artifact-quality requirements)
Added sections: Workflow and Quality Gates; Completion and Reporting
Removed sections: none
Follow-up TODOs: none
-->

# ai-spec-kit-orchestrator Constitution

## Core Principles

### I. One Feature, Explicit Repository Ownership

Each PBI/feature has one canonical orchestrator spec. Plans list affected and
inspected-but-unaffected repos, changes/contract owners, dependencies, and order. Keep
specs, plans, tasks, decisions, and orchestration artifacts in the orchestrator; code,
config, tests, and assets in owning repos. Never place app code there just because its
spec is there.

### II. Inspect Existing Patterns Before Designing

Before design, inspect relevant code, tests, configuration, documentation, and
dependencies in each affected repo. Follow local structure, naming, error handling,
logging, configuration, dependency injection, testing, and observability unless
requirements or standards conflict. Plans name inspected patterns and record
departures, rationale, scope, and consequences. Do not assume patterns transfer across
repos.

### III. Reuse Existing Packages and Dependencies Where Appropriate

Before implementation or adding dependencies, inspect each repo's package usage,
supported APIs/versions, contracts, maintenance, and applicable organisational
standards. Reuse suitable options; avoid duplication and unnecessary dependencies.
Explain why existing options are unsuitable before choosing another. Evaluate
dependencies independently per repo.

### IV. Preserve Service Contracts and Compatibility

Identify affected API, event, message, schema, file, and shared-data contracts; each
has one authoritative owner and canonical definition. For each change, plans record
repo, producers/consumers, compatibility, versioning, migration/transition,
deployment/adoption order, rollback, and temporary compatibility/removal criteria.
Coordinate producer/consumer changes that cannot deploy independently. Breaking
changes require justification and approval before implementation.

### V. Verify Changes at the Right Boundaries

Plans give applicable build, test, lint, static-analysis, contract, and integration
commands per repo. Repository implementation is complete only after required checks
run and results are recorded. Service interactions require feature-level cross-service
verification; repo tests alone do not prove the feature. If validation cannot run,
record the check, reason, risk/limitation, and responsible person, team, environment,
or later stage.

### VI. Maintain Repository and Change Traceability

Before implementation, plans record each repo's name/source, target/default branch,
baseline commit/revision, intended feature branch, access level, and workspace
path/checkout. Tasks name their owning repo and orchestrator feature ID. Name new
feature branches consistently across affected repos as:

`feature/<feature-number>-<short-name>`

matching the canonical spec folder's number and short name. Record each repository's
actual branch in the plan; do not rename branches for features already in progress.
Trace branches, commits, pull requests, and validation to the canonical feature.
Recheck repository state after interruptions or when its baseline may be stale.

### VII. Respect Explicit Write Boundaries

Modify only approved repos and paths. Add newly discovered affected repos, contracts,
or material scope to the plan before changing them. Read access is not write
permission.

Do not:

- Commit specification artifacts to implementation repos unless the plan explicitly
  requires a repo-owned artifact.
- Modify generated files without identifying their source and regeneration process.
- Make unrelated changes as cleanup.
- Copy sensitive configuration, credentials, tokens, certificates, production data,
  or secrets into orchestration artifacts.

### VIII. Treat Repository Changes as Independently Deliverable Units

Each repo has its own branch, commit, pull request, build, deployment, and rollback;
cross-repo work is not atomic. Plans identify independent changes, dependencies,
merge/deployment order, safe intermediate states, and rollback/forward-fix
expectations. Report repos separately if one is blocked or fails.

### IX. Keep Spec-Kit Artifacts Concise and Complete

Specs, plans, research, models, contracts, tasks, decisions, analysis, and reports
MUST be concise, relevant, and non-repetitive. Keep them actionable; never omit
required scope, rationale, criteria, dependencies, risks, limitations, or governance
for brevity.

## Workflow and Quality Gates

Specs state business scope, required behavior, constraints, exclusions, and acceptance
criteria. Plans also record assumptions, risks, limitations, and unresolved decisions.

Tasks name:

- Owner
- Requirement/acceptance criterion
- Practical paths/components/contracts/commands
- Cross-repo dependencies
- Work type (implementation, verification, rollout)

Tests MUST be written after code implementation and before validation. Review
plans/tasks after material changes to scope, contracts, ownership, or order. Record the
limitation and impact if repo/contract inspection or required validation cannot be
completed; do not assume requirements are met.

## Completion and Reporting

Report each repo as Not Started, In Progress, Implemented, Verified, Blocked, or Not
Applicable. A repo is complete only when its implementation tasks and required checks
are complete. A feature is complete only when required repo/contract changes,
cross-service validation, and rollout are complete, with remaining
limitations/follow-up accepted.

Final reports include:

- Repo status
- Changed files/components
- Commits/PRs if available
- Validation commands/results
- Contract/rollout status
- Known limitations
- Failures
- Follow-up

## Governance

This constitution governs specs, plans, tasks, implementation coordination, and
completion reports here.

Plan exceptions state the principle, reason, affected repos/scope, risk, approver, and
expiry.

Amend this document and metadata:

- MAJOR for incompatible governance/principle changes
- MINOR for new principles or material expansions
- PATCH for non-semantic clarifications

Review boundary, quality-gate, or approval changes before applying them to active
features. Assess work against these principles; stricter applicable organisational
engineering, security, compliance, or repository-specific standards prevail.

**Version**: 0.6.0
**Ratified**: 2026-10-01
**Last Amended**: 2026-11-10
