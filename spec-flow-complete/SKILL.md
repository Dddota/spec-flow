---
name: spec-flow-complete
description: All-in-one planning, execution, debugging, and review discipline for non-trivial work. Covers tiered routing (Tweak/Hotfix/Spec), structured spec planning, execution contracts bridging plan to implementation, baseline/delta spec sync, systematic root-cause debugging, and structured code review with merge verdicts. Use for any feature, bug fix, refactor, or cross-cutting change that needs more than a trivial edit.
---

# Spec Flow (Complete)

A single-file consolidation of the spec-flow skill set: tiered routing,
structured planning, execution contracts, spec sync, systematic debugging, and
structured review. This file gives you everything in one copy. If you install
the individual skills separately, do not also install this one - they overlap.

The concepts are adapted from OpenSpec (planning taxonomy, baseline/delta specs)
and Superpowers (execution contracts, systematic debugging, structured review),
rebuilt for the main agent + specialist dispatch model: the main agent owns
the flow; specialists consume artifacts.

`@oracle` is the named architectural reviewer this file defers to. It is provided
by the oh-my-opencode preset family (both omo and omo-slim ship a `@oracle` with
the same role - read-only architectural review), not by opencode core. spec-flow
depends on the *capability* of an independent architectural review, not that
specific name. If no review subagent is configured, either suggest the user pick
a model with strong senior-architect capabilities, or automatically route the
review to a more powerful model than the one doing the work - the concrete
mechanism is up to you, but an unconfigured `@oracle` must still resolve to a
strong, independent review, not to silence.

---

# Part 1: Spec Flow - the router

Most work is not a large multi-phase effort. Forcing every task through full
planning is wasteful. Spec-flow routes work to the right weight of process and
only escalates when the task warrants it.

## The three tiers

### Tier 1: Tweak (no spec)
Single file or a few lines, no/trivial behavior change, obvious cause and
effect, low regression risk. Do it directly (main agent edits or dispatches
one `@fixer` lane). No artifacts. Verify by running the touched file's
lint/typecheck/test.

### Tier 2: Hotfix (lightweight contract)
A bug fix or small feature touching a few files, behavior changes that matter,
moderate regression risk. Write a **mini-contract** (3-10 lines):

```markdown
# Hotfix: <summary>
- Files: <paths>
- Bug/feature: <one sentence>
- Acceptance: <one testable condition>
- Regression test: <yes/no - if yes, where>
```
Dispatch to a specialist with the mini-contract. Verify acceptance + regression
test + relevant suite.

### Tier 3: Spec (full pipeline)
Multi-file, cross-cutting, new capability or significant behavior change, high
regression risk, multiple specialists. Run the full pipeline in Parts 2-6:
`spec-plan` -> user approval -> `execution-contract` -> dispatch waves ->
`review-gate` -> `spec-sync`. If also high-risk/multi-phase, wrap in `deepwork`.

## Clarify before you tier (on-demand)

Before routing, check whether the intent is **clear enough to plan against**. Most
work is; some "I want to do something" isn't. This is the lightweight, on-demand
explore step - not a document phase, not a heavy brainstorm. It is a short
back-and-forth with the user, run only when the direction is not settled.

**Trigger - only when ANY of these hold:**
- The goal is vague (no target or boundary).
- More than one plausible approach exists and the choice materially changes the work.
- The request is an idea, not a requirement ("I've been thinking about...").
- You cannot yet name the user-visible outcome.

**Do NOT trigger** when the intent is clear and a single approach is obvious -
that is the common case, and clarifying then is noise.

**How to run it (the "tennis rally"):**
1. **Think first.** Form your own working read: the goal, the boundary, the likely
   approach. Do not ask blank questions.
2. **Present it.** State your read compactly and ask whether it matches the user's
   intent - "Here's what I think you want: X, bounded by Y, approach Z. Is that right?"
3. **Compare.** If confirmed, intent is settled - proceed to tiering.
4. **If corrected**, fold the user's point in and re-confirm once. Loop until aligned,
   but keep it short - 1-2 exchanges, not an interview.
5. **When aligned, stop clarifying and tier.**

The goal: turn "I want to do something" into "here is the thing, roughly scoped"
before any process weight is chosen. It decides **direction**, not **weight**.

## How to pick a tier
1. High-risk or multi-phase with real dependencies? -> Tier 3 (+ deepwork if large).
2. Changes behavior that matters, or touches more than one file? -> Tier 2.
3. Otherwise -> Tier 1.

Resist over-tiering. A two-file change with an obvious fix is a Tweak. A
single-function bug fix with a clear repro is a Hotfix.

## Escalation
Work escalates mid-flight:
- **Tweak -> Hotfix:** the fix needs a regression test or a second file.
- **Hotfix -> Spec:** the bug is a symptom of a missing capability.
- **Spec -> deepwork:** the spec reveals multi-phase dependencies.
De-escalation is also valid when work turns out simpler than expected.

Principle: **minimum process that makes the work safe.** Start one tier lighter
than you think; escalate if the work pushes back.

---

# Part 2: Spec Plan - structured planning

Produces a small set of structured markdown artifacts that make a planning
decision durable, reviewable, and ready to hand off. Stops when artifacts exist
and the user approves; does not implement code.

## When to use
A change is large/consequential enough that "just do it" risks rework or scope
creep; multiple specialists need a shared written contract; requirements have
acceptance conditions that should be explicit. Not for single-file tweaks.

## Artifacts
Create under a change folder (apply the `.slim/` gitignore + `.ignore`
allowlist convention from deepwork/worktrees):

```text
.slim/spec/<change-slug>/
├── proposal.md
├── design.md        (only when cross-cutting or non-obvious)
├── specs/           (one spec file per capability)
└── tasks.md
```

Dependency order is a DAG, not a rigid sequence: `proposal.md` (root) ->
`specs/**` and `design.md` (depend on proposal) -> `tasks.md` (depends on
specs + design). Dependencies are enablers, not gates.

### proposal.md
```markdown
# Proposal: <change name>
## Why
<1-2 sentences: the problem or opportunity>
## What Changes
- <bullet list. Mark BREAKING changes explicitly.>
## Capabilities
- **New**: <kebab-case name, one per spec file>
- **Modified**: <existing capability, only when spec-level behavior changes>
- **Removed**: <capability being deleted>
## Impact
<affected code, APIs, dependencies, data, systems>
```
Every change must declare at least one capability. If genuinely no spec-worthy
behavior (pure refactor), note `skip-specs: true` in proposal and skip `specs/`.

### specs/<capability>.md
Scenario-based requirements using RFC 2119 keywords (SHALL/MUST/SHOULD/MAY),
each requirement with at least one scenario.
```markdown
## Purpose
<1-2 sentences for new capabilities only. 50+ chars. Omit for modified existing.>
## Requirements
### Requirement: <name>
<description using SHALL/MUST/SHOULD/MAY>
#### Scenario: <name>
- **WHEN** <action or condition>
- **THEN** <observable result>
```
Rules: Requirement headings exactly `### Requirement:` (3 `#`). Scenario
headings exactly `#### Scenario:` (4 `#` - 3 `#` or a bullet silently breaks
sync). Every requirement needs >=1 scenario. For modifications, copy the
**entire** requirement block (partial copies lose information at sync time).

### design.md (conditional)
Required only for cross-cutting, new dependency, data model change, or
security/performance complexity. Sections: Context, Goals/Non-Goals,
Decisions, Risks/Trade-offs, Migration Plan (if applicable), Open Questions.

### tasks.md
The implementation checklist and handoff surface to execution-contract.
```markdown
# Tasks
## 1. <phase title>
- [ ] 1.1 <task - one independently testable deliverable>
- [ ] 1.2 <task>
```
Task-grain: each task ends in a deliverable testable on its own. No placeholder
tasks. If too vague to test, split it or define its acceptance.

## Approval gate
Before implementation: confirm artifacts are internally consistent, present a
compact summary to the user, do not begin implementation until the user approves.

## Scope discipline
Write minimum artifacts. Do not over-specify (requirements describe behavior,
not implementation). If the change shrinks during planning, collapse artifacts.

---

# Part 3: Execution Contract - the plan-to-implementation bridge

Turns `tasks.md` (or any plan) into per-task blocks precise enough that a
specialist can execute without guessing files, interfaces, tests, or acceptance.
This is the biggest gap in the default workflow; without it, specialists
reverse-engineer concrete steps from prose and produce rework.

## Contract structure
```markdown
# Execution Contract: <change name>
> Source: spec-plan/<change-slug>/tasks.md
> Status: ready-for-execution
## Global Constraints
<cross-cutting constraints: version floors, dependency limits, naming rules>
---
## Task 1: <component name>
**Files:**
- Create: `exact/path/to/new-file.ts`
- Modify: `exact/path/to/existing-file.ts` (lines ~120-145)
- Test: `tests/exact/path/to/test-file.ts`
**Interfaces:**
- Consumes: <precise signatures from earlier tasks>
- Produces: <exact function names, params, return types later tasks depend on>
**Acceptance:**
- <observable, testable condition 1>
**Steps:**
- [ ] <concrete action, not "implement feature">
---
## Task 2: ...
```

## The four required fields
Every task block MUST have all four. Missing any = contract violation.
- **Files:** exact paths + line range/anchor for modifications. No "various files."
- **Interfaces:** Consumes (signatures this task needs) / Produces (signatures
  later tasks depend on). Drives parallel vs serial wave planning.
- **Acceptance:** observable, testable conditions - not "works correctly."
- **Steps:** concrete, small (minutes). No placeholders ("TBD").

## Interface-based wave planning
- **Wave 1 (parallel-safe):** tasks whose Consumes is empty/satisfied by
  existing code. Dispatch concurrently when Files don't overlap.
- **Wave 2+ (serial):** tasks Consuming a Produces from wave 1.
Record: `> Wave plan: W1[T1,T3] -> W2[T2(needs T1),T4(needs T3)]`.
File-overlap rule: two tasks may run in the same wave only if Files are disjoint.

## Dispatching
Quote the task block (Files/Interfaces/Acceptance/Steps) into the specialist's
prompt - do not paraphrase. Give the specialist its block + Global Constraints,
not the whole contract. Fixer executes the block; designer owns the
visual/interaction realization of a UI/UX task's Acceptance.

## Verify before completion
A task is not done when the code is written - it is done when the **Acceptance
criteria have actually been run and passed**. Do not let review-gate be the first
time anyone checks whether the work works. This is the on-the-way verification
step, owned by the main agent (the agent that dispatched the task), closing
the gap between "implemented" and "verified" before review.

The dispatch prompt must require a **verification report**, not just code - the
specialist runs each Acceptance criterion and reports the actual result
(PASS/FAIL/NOT RUN + command/evidence). The coordinator's gate: any FAIL or NOT
RUN means the task is not accepted as complete - route back, or amend the contract
if the criterion is unverifiable (never fake a pass). A task with no report is
NOT RUN. This is verification *before* completion, distinct from review-gate's
review *afterward*; it reuses the contract's Acceptance fields - no new artifact.

## Keeping the contract honest
If execution reveals a wrong block, **stop and amend the contract** before
continuing - don't silently work around a broken contract. After completion, the
contract's checked steps and acceptance results are the receipt.

Anti-patterns: vague steps, missing interfaces, untestable acceptance,
contract-as-afterthought.

---

# Part 4: Spec Sync - prevent spec rot

Reconciles shipped changes back into the baseline so specs don't drift from
reality. Runs after a spec-planned change ships and is verified.

## Baseline vs delta
```text
.slim/spec/
├── baseline/                    # living source of truth
│   └── <capability>/spec.md     # current, shipped behavior
└── <change-slug>/               # a delta in progress
    └── specs/<capability>/spec.md
```
Baseline is created lazily (first spec for a capability). If no baseline, the
first sync promotes the delta's ADDED requirements into baseline.

## Delta operations
```markdown
## ADDED Requirements
### Requirement: <name>
<full requirement + scenarios>
## MODIFIED Requirements
### Requirement: <existing name - match baseline, whitespace-insensitive>
<full updated requirement block, all scenarios>
## REMOVED Requirements
### Requirement: <name>
**Reason:** <why>
**Migration:** <replacement, if any>
## RENAMED Requirements
### Requirement: <new name>
**FROM:** <old name>  **TO:** <new name>
```
Rules: MODIFIED requires the **entire** block (partial loses scenarios).
MODIFIED/REMOVED/RENAMED names must match baseline (whitespace-insensitive) or
the merge fails. ADDED-only if no existing behavior is modified.

## Sync procedure
1. Verify the change shipped (tests pass, acceptance met). Never sync unshipped.
2. Per capability: apply ADDED (append), MODIFIED (replace matching block),
   REMOVED (delete + record reason in `## Archive Notes`), RENAMED (rename, keep body).
3. Validate merged baseline: every requirement has >=1 scenario, no duplicate
   names, scenario headings still `####`, no orphaned references.
4. Archive: move change folder to `.slim/spec/archive/<YYYY-MM-DD>-<slug>/`.
5. Report: capabilities updated, counts, archive location.

## Sync failures
- Name mismatch: baseline out of date or delta typo - do not guess, resolve explicitly.
- Partial MODIFIED: require complete block before merging.
- Parallel changes to same requirement: sync oldest first, re-validate second.

## Sync without archiving
For long-running or parallel changes, merge delta into baseline but leave the
change folder in place - lets later changes see current reality.

---

# Part 5: Debug Methodically - root-cause discipline

Enforces root-cause investigation before any fix. Prevents patching symptoms
while the real cause compounds. Use when a bug resists a quick fix, symptoms are
misleading, or after 2+ failed fix attempts.

## The iron rule
**No fix without a root-cause investigation.** A guess is not a root cause.
"Probably X" is not a root cause. A root cause is a confirmed explanation backed
by evidence. If you want to "just try" a fix, that is the signal to slow down.

## The four phases (in order, do not skip)

### Phase 1: Root cause
Read the full error + stack trace. Reproduce reliably (unreproducible = solve
that first). Examine recent changes (`git log`, `git diff` - bugs are mostly
recent). Gather logs, state, triggering input.
**Complete when:** you can explain the mechanism producing the symptom in writing.

### Phase 2: Pattern analysis
Find a working example (path/input that does NOT trigger). Compare to failing
path. Identify the minimal difference that flips the outcome.
**Complete when:** you can name the specific divergence.

### Phase 3: Hypothesis and test
State one falsifiable hypothesis. Design the minimal test isolating the
condition. Run it. If confirmed, proceed. If refuted, return to phase 1 with new
evidence - do not stack a second guess on a refuted first.
**Complete when:** hypothesis confirmed by evidence.

### Phase 4: Implement the fix
Write/modify a regression test capturing the root-cause condition (fails before,
passes after). Implement the minimal change. Run regression test + full suite.
**Complete when:** regression passes, symptom gone, suite green.

## Escalation: the 3-fail rule
If **3+ fix attempts fail** (each revealing a new symptom/location, or requiring
larger restructuring), **stop**. Do not attempt a 4th fix. This pattern signals
the architecture or mental model is wrong. Surface the failure pattern to the
main agent/user. Request `@oracle` architectural review - the question is "is
our model of this subsystem correct?" not "how do we fix this bug." Do not resume
until the architectural question is resolved.

## Recording the investigation
For non-trivial bugs, record `.slim/debug/<YYYY-MM-DD>-<slug>.md`:
Symptom / Root cause (confirmed mechanism) / Fix (change + regression test) /
Escalation (if 3-fail triggered: attempts + oracle findings).

## Anti-patterns
Shotgun debugging (multiple changes at once). Fixing the symptom (null-check
without understanding why null). Skipping reproduction. Stacking hypotheses on
refuted ones.

---

# Part 6: Review Gate - structured code review

Structured, code-level review that produces a verdict and receipt. Complements
(does not replace) `@oracle`: oracle reviews architecture; review-gate reviews
whether the implementation matches its contract, is correct, and is safe to
merge. Use when a specialist's implementation needs review before
merge/close, or when a change is high-stakes.

## Review dimensions (check each; "no issues" is a valid finding)
1. **Contract compliance:** every Acceptance criterion MET? Produces interfaces
   match? Files touched = exactly the contract's?
2. **Correctness:** trace happy + error paths. Edge cases (null/empty, concurrency,
   large input, dependency failure). Error messages actionable?
3. **Test quality:** tests verify real behavior not mocks? One test per acceptance?
   Error/edge paths covered? Tests independent (no order dependence)?
4. **Integration safety:** breaks existing behavior? (check callers.) Migrations
   forward/backward compatible? New dependencies justified + versioned?
5. **Production readiness:** logging/observability adequate? Secrets/PII handled?
   Documentation for new behavior?

## Severity levels
- **Blocker (must fix):** incorrect behavior, security vuln, data loss, broken
  existing functionality, unmet acceptance criterion. Blocks merge.
- **Major (should fix):** missing edge-case handling, inadequate tests, fragile
  integration. Should fix before merge unless explicitly deferred.
- **Minor (nice to have):** style, naming, micro-optimization. Does not block.

## Review output
Place in the change folder or `.slim/reviews/<YYYY-MM-DD>-<slug>.md`:
```markdown
# Review: <change or task name>
> Reviewed: <files / diff range>
> Against: execution-contract <slug> / spec <capability>
## Summary
<2-3 sentences: what was reviewed, overall verdict>
## Contract compliance
- Acceptance criterion 1: MET / NOT MET (<evidence>)
- Interfaces match: yes / no
## Findings
### Blockers
1. <file:line> <description>
### Major
1. <file:line> <description> - <recommended fix>
### Minor
1. <file:line> <description>
## Verdict
**Ready to merge?** Yes | No | With fixes
## Receipt
- Tests run: <command and result>
- Suite status: green / red / N/A
- Findings count: B<blockers> M<major> m<minor>
```

## The verdict gate
Merge only on **Yes** or **With fixes** (and the listed fixes resolve). A **No**
verdict means a fundamental problem - route back to planning or `@oracle`, do not
iterate fixes. For "With fixes": dispatch fixes, re-review **only the changed
scope**, merge if clean.

## Fix-loop circuit breaker
Cap re-review fix loops at **3 rounds**. If the same area still produces
blockers after 3 rounds, the approach is likely wrong - stop fixing, escalate to
`@oracle` with the review history. Mirrors debug-methodically's 3-fail rule.

## What review-gate is NOT
Not a style linter. Not an architectural review (that's `@oracle`). Not a rubber
stamp - a finding-free review still verifies each dimension explicitly.

---

# Quick reference: the full pipeline

```
spec-flow (route)
  ├─ Tier 1 Tweak ──▶ direct edit + lint/test
  ├─ Tier 2 Hotfix ──▶ mini-contract + dispatch + verify
  └─ Tier 3 Spec ──▶ spec-plan (proposal/specs/design/tasks)
                       │  [user approval]
                       ▼
                    execution-contract (Files/Interfaces/Acceptance/Steps)
                       │  [wave dispatch to specialists]
                       ▼
                    review-gate (5 dims, severity, verdict)
                       │  [merge on Yes / With fixes]
                       ▼
                    spec-sync (merge deltas to baseline, archive)
```

For Tier 3 that is also high-risk or multi-phase, wrap the pipeline in
`deepwork` for phase gating and `@oracle` architectural reviews.

`debug-methodically` is orthogonal: invoke it for any bug that resists a
Tweak-tier fix, regardless of which tier the work started in.
