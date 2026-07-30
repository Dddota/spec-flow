---
name: spec-plan
description: Structured planning for non-trivial features that need a durable, reviewable record. Use before implementation when a change is large enough to warrant a written proposal, design, and scenario-based requirements. Do not use for routine edits or quick fixes.
---

# Spec Plan

Spec-plan produces a small set of structured markdown artifacts that make a
planning decision durable, reviewable, and ready to hand off to implementation.
It adapts OpenSpec's proposal/design/specs/tasks taxonomy to opencode's
orchestrator + specialist model: the orchestrator owns planning and artifact
creation; specialists consume the artifacts during execution.

This is a **planning** skill. It stops when the artifacts exist and the user has
approved them. It does not implement code. Pair it with `execution-contract`
to bridge into implementation, and `spec-sync` to keep specs current after
shipping.

## When to use

- A feature or change is large or consequential enough that "just do it" risks
  rework, scope creep, or silent drift from intent.
- Multiple specialists will be involved and need a shared, written contract.
- Requirements have acceptance conditions that should be explicit before code is
  written.
- The change touches behavior that must remain stable (regression risk).

Do not use for: single-file tweaks, doc edits, mechanical refactors with no
behavior change, or anything the orchestrator can dispatch to one specialist in
one pass.

## Relationship to other skills

- **deepwork**: deepwork is the heavy orchestration workflow; spec-plan is a
  planning discipline that deepwork can invoke for its planning phase. If
  deepwork is already active, use spec-plan to produce its plan artifacts.
- **verification-planning**: verification-planning designs the *evidence path*;
  spec-plan captures the *intent and requirements*. Use both: spec-plan for
  what/why, verification-planning for how we will prove it.
- **execution-contract**: spec-plan's `tasks.md` feeds the execution-contract.
  They are designed to chain.

## Artifacts

Create artifacts under a change folder. Default location:

```text
.slim/spec/<change-slug>/
├── proposal.md
├── design.md        (only when the change is cross-cutting or non-obvious)
├── specs/           (one spec file per capability)
└── tasks.md
```

This mirrors deepwork's `.slim/deepwork/` git-local convention. Inspect
`.gitignore`/`.ignore` first and add only missing entries:

```gitignore
# .gitignore
.slim/spec/
```

```ignore
# .ignore
!.slim/spec/
!.slim/spec/**
```

Before creating this folder, ensure the ignore blocks are present (same rule as
deepwork/worktrees: add only missing lines, no duplicates).

### Dependency order

Artifacts form a directed acyclic graph, not a rigid sequence:

```text
proposal.md  (root)
   ├── specs/**        (depends on proposal)
   ├── design.md       (depends on proposal)
   └── tasks.md        (depends on specs + design)
```

Dependencies are **enablers, not gates**: you may draft any artifact early, but
`tasks.md` is only complete once specs (and design, if present) are stable.

## proposal.md

```markdown
# Proposal: <change name>

## Why
<1-2 sentences: the problem or opportunity. What goes wrong without this?>

## What Changes
- <bullet list of new, modified, or removed behavior. Mark BREAKING changes explicitly.>

## Capabilities
- **New**: <kebab-case name, one per spec file under specs/>
- **Modified**: <existing capability name, only when spec-level behavior changes>
- **Removed**: <capability being deleted>

## Impact
<affected code areas, APIs, dependencies, data, or systems>
```

Every change must declare at least one capability. If a change genuinely has no
spec-worthy behavior (pure refactor, config tweak), set `skip-specs: true` in
the change folder's metadata note inside `proposal.md` and skip the `specs/`
folder.

## specs/<capability>.md

Scenario-based requirements. Each requirement uses RFC 2119 keywords
(SHALL / MUST / SHOULD / MAY) and carries at least one scenario.

```markdown
## Purpose
<1-2 sentences for new capabilities only. 50+ characters. Omit for modified
existing capabilities - the baseline already has it.>

## Requirements

### Requirement: <name>
<description using SHALL/MUST/SHOULD/MAY>

#### Scenario: <name>
- **WHEN** <action or condition>
- **THEN** <observable result>
```

Formatting rules that matter:

- Requirement headings are exactly `### Requirement: <name>` (three `#`).
- Scenario headings are exactly `#### Scenario: <name>` (four `#`). Three `#`
  or a bullet silently breaks later sync/merge.
- Every requirement MUST have at least one scenario.
- For modifications to existing behavior, copy the **entire** requirement block
  (heading through all scenarios). Partial copies lose information at sync time.

## design.md (conditional)

Required only when the change is cross-cutting, introduces a new dependency,
changes a data model, or has security/performance complexity. Skip for simple,
well-understood changes.

```markdown
# Design: <change name>

## Context
<current state and constraints the reader needs to understand the approach>

## Goals / Non-Goals
<what this design achieves, and explicitly what it does not try to do>

## Decisions
<key technical choices and their rationale>

## Risks / Trade-offs
<known limitations and mitigations>

## Migration Plan
<deployment steps, rollback strategy - only if applicable>

## Open Questions
<unknowns that can safely be deferred, with who resolves them>
```

## tasks.md

The implementation checklist. This is the handoff surface to
`execution-contract`.

```markdown
# Tasks

## 1. <phase title>

- [ ] 1.1 <task - one independently testable deliverable>
- [ ] 1.2 <task>

## 2. <phase title>

- [ ] 2.1 <task>
```

Task-grain rule: each task must end in a deliverable that can be tested or
verified on its own. Avoid placeholder tasks ("TBD", "implement the rest").
If a task is too vague to test, split it or define its acceptance condition.

## Approval gate

Before moving to implementation:

1. The orchestrator confirms the artifact set is internally consistent
   (capabilities in proposal match spec files; tasks reference real
   requirements).
2. Present a compact summary to the user: the change name, capability list,
   and task count.
3. Do not begin implementation until the user approves. If the user requests
   changes, revise the artifacts and re-confirm.

## Scope discipline

- Write the minimum artifacts the change needs. A one-capability change with
  obvious design does not need `design.md`.
- Do not over-specify. Requirements describe behavior, not implementation.
  Implementation detail belongs in `execution-contract` and the code.
- If the change shrinks during planning (turns out simpler than expected),
  collapse artifacts rather than padding them.
