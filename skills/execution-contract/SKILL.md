---
name: execution-contract
description: Bridge a written plan into a precise, specialist-executable contract. Use after spec-plan (or any planning step) when implementation will be delegated to specialists, to prevent ambiguity and rework at the handoff boundary.
---

# Execution Contract

The execution-contract is the bridge between a plan and implementation. It
turns the high-level tasks from `spec-plan`'s `tasks.md` (or any planning
artifact) into per-task blocks precise enough that a specialist can execute
without guessing files, interfaces, tests, or acceptance criteria.

This is the single biggest gap in the default opencode workflow. Without it,
specialists receive prose intent and must reverse-engineer concrete steps,
which produces inconsistent results and rework. The contract makes the
handoff lossless.

## When to use

- After planning is approved and before dispatching implementation specialists.
- When two or more specialists will implement interdependent pieces and need
  precise interface agreements.
- When a task's acceptance criteria are non-obvious and should be pinned
  before code is written.

Do not use for: a single trivial edit the main agent performs directly, or
when a specialist is already executing and the work is mechanical.

## Relationship to other skills

- **spec-plan**: produces `tasks.md`; execution-contract expands each task into
  a contract block. They chain directly.
- **deepwork**: deepwork's "draft a plan before implementation" step is
  satisfied by producing an execution-contract.
- **verification-planning**: the contract's verification step should reflect
  the evidence path verification-planning designed.

## Contract location

Append the contract to the change folder from spec-plan, or create standalone:

```text
.slim/spec/<change-slug>/contract.md
```

If no spec-plan folder exists, place it at `.slim/contracts/<slug>.md` and
apply the same gitignore/ignore rules (`.slim/contracts/` ignored,
`.ignore` allowlist).

## Contract structure

```markdown
# Execution Contract: <change name>

> Source: spec-plan/<change-slug>/tasks.md  (or: <where the plan came from>)
> Status: ready-for-execution

## Global Constraints
<constraints copied from the spec/design that every task inherits:
version floors, dependency limits, naming rules, platform requirements,
forbidden patterns. Keep these to genuine cross-cutting constraints.>

---

## Task 1: <component or deliverable name>

**Files:**
- Create: `exact/path/to/new-file.ts`
- Modify: `exact/path/to/existing-file.ts` (lines ~120-145, the auth check)
- Test: `tests/exact/path/to/test-file.ts`

**Interfaces:**
- Consumes: <precise signatures this task depends on, from earlier tasks>
- Produces: <exact function names, parameters, and return types that later
  tasks depend on>

**Acceptance:**
- <observable, testable condition 1>
- <observable, testable condition 2>

**Steps:**
- [ ] <step 1 - concrete action, not "implement feature">
- [ ] <step 2>

---

## Task 2: ...
```

## The four required fields

Every task block MUST have all four. A block missing any field is a contract
violation and must be completed before dispatch.

### Files
Exact paths. For modifications, include a line range or anchor so the
specialist finds the right spot without searching. No "various files" or
"where appropriate" - if you cannot name the file, the plan is not ready.

### Interfaces
The dependency contract between tasks. `Consumes` declares what this task
needs from earlier tasks (precise signatures). `Produces` declares what later
tasks will depend on. This is how the main agent decides parallel vs
serial: tasks whose Produces/Consumes don't overlap can run in parallel.

### Acceptance
Observable, testable conditions - not "works correctly". Prefer a concrete
command and its expected output, or a behavior with a clear pass/fail. If a
task has no testable acceptance, either it is not a real task or the
verification path was not designed (use `verification-planning`).

### Steps
Concrete actions. Each step should be small (minutes, not hours). No
placeholders ("TBD", "implement the rest", "handle edge cases"). If a step
is genuinely undecided, the task is not contract-ready.

## Interface-based wave planning

The main agent uses the `Interfaces` blocks to build an execution wave plan:

- **Wave 1 (parallel-safe):** tasks whose `Consumes` is empty or satisfied by
  existing code. Dispatch these concurrently to different specialists when
  their `Files` don't overlap.
- **Wave 2+ (serial):** tasks that `Consume` a `Produces` from wave 1. These
  must wait for the producing task to complete and reconcile.

Record the wave plan in the contract's header:

```markdown
> Wave plan: W1[T1,T3] -> W2[T2(needs T1),T4(needs T3)] -> W3[T5(needs T2,T4)]
```

File-overlap rule: two tasks may run in the same wave only if their `Files`
lists are disjoint. Overlapping file ownership forces serialization regardless
of interface independence.

## Dispatching from the contract

When dispatching a task to a specialist:

1. Quote the task block (Files, Interfaces, Acceptance, Steps) into the
   specialist's prompt. Do not paraphrase - the contract is the source of
   truth.
2. For `@fixer` lanes: the contract block plus file references is sufficient
   context. Fixer executes, does not redesign.
3. For `@designer` lanes: if the task is UI/UX, the contract's Acceptance
   describes behavior; the designer owns the visual/interaction realization.
4. Do not give a specialist the entire contract - give it its task block and
   the Global Constraints.

## Verify before you call it done

A task is not "done" when the code is written - it is done when the **Acceptance
criteria have actually been run and passed**. Do not let the review-gate be the
first time anyone checks whether the work works. This is the on-the-way
verification step, owned by the main agent (the agent that dispatched the
task), that closes the gap between "implemented" and "verified" before review.

**Rule:** every dispatched task returns with a **verification report**, not just
code. The specialist must run the acceptance checks and report the result.

**The dispatch prompt must require this.** When quoting a task block, add an
explicit expectation:

> After completing the steps, run each Acceptance criterion and report the
> actual result (command + output / pass-fail). Do not claim done without
> evidence.

**Verification report - what the specialist returns:**
- Each Acceptance criterion: **PASS / FAIL / NOT RUN** with the command/evidence.
- Tests run and their result.
- Any acceptance that could not be verified, and why.

**The coordinator's gate:** whoever dispatched the task checks the report. If it
shows any FAIL or NOT RUN, do **not** accept the task as complete. Either the task
is not done (route back to the specialist), or the acceptance criterion cannot be
verified (then the contract block is wrong - amend the contract, don't fake a
pass). A task with no verification report is treated as NOT RUN.

This is verification *before* completion, distinct from review-gate's review
*after* completion. Review-gate checks quality; this checks that "it works" is
actually established. It reuses the contract's Acceptance fields - no new artifact.

## Keeping the contract honest

- If execution reveals a contract block is wrong (wrong file, missing
  interface, untestable acceptance), **stop and amend the contract** before
  continuing. Do not silently work around a broken contract - the drift will
  compound across tasks.
- If a task grows during execution, split it in the contract and re-plan the
  affected waves.
- After all tasks complete, the contract becomes the implementation record.
  Its checked steps and acceptance results are the receipt that the plan was
  fulfilled.

## Anti-patterns

- **Vague steps:** "Implement the auth module" is not a step. "Add
  `verifyToken(token): Promise<Claims>` to `src/auth/verify.ts` returning
  decoded claims or throwing `InvalidTokenError`" is a step.
- **Missing interfaces:** If task 2 calls a function task 1 produces, but
  task 1's `Produces` doesn't list it, the contract is broken.
- **Untestable acceptance:** "Handles errors gracefully" cannot be verified.
  "Returns 401 with `{error: 'invalid_token'}` when token is expired" can.
- **Contract-as-afterthought:** Writing the contract after implementation
  defeats its purpose. It must precede dispatch.
