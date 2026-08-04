---
name: spec-flow
description: Lightweight tiered planning fast-path for everyday work. Use to pick the right planning weight for a task without invoking the full spec-plan/execution-contract/spec-sync pipeline. Covers Tweak, Hotfix, and Spec tiers.
---

# Spec Flow

Spec-flow is the **simplified, everyday** entry point. Most work is not a
large multi-phase effort, and forcing every task through the full
spec-plan -> execution-contract -> spec-sync pipeline is wasteful. Spec-flow
routes work to the right weight of process based on risk and size, and only
escalates to the full pipeline when the task actually warrants it.

Think of it as the fast-lane version of the complete skill set. Use spec-flow
by default; escalate to the individual heavy skills only when the tier calls
for it.

## When to use

- At the start of any non-trivial task, to decide how much planning it needs.
- When you are unsure whether a task is "just do it" or "needs a spec."
- As the default planning reflex, with spec-plan/deepwork as the exception.

## The three tiers

### Tier 1: Tweak (no spec)

**Characteristics:** single file or a few lines, no behavior change or trivial
behavior change, obvious cause and effect, low regression risk.

**Examples:** fix a typo, rename a local variable, update a dependency
version, adjust a constant, fix a lint warning, update docs.

**Process:** do it directly. The main agent performs the edit or dispatches
a single `@fixer` lane with a clear instruction. No artifacts, no contract,
no review gate.

**Verify:** run the relevant lint/typecheck/test for the touched file. Done.

### Tier 2: Hotfix (lightweight contract)

**Characteristics:** a bug fix or small feature touching a few files, behavior
changes that matter, moderate regression risk, may need a regression test.

**Examples:** fix a reported bug with a clear repro, add a small feature
(one function or endpoint), refactor a single module's internals, adjust
error handling for a known case.

**Process:**
1. Write a **mini-contract** - 3-10 lines, not a full execution-contract:
   ```markdown
   # Hotfix: <summary>
   - Files: <paths>
   - Bug/feature: <one sentence>
   - Acceptance: <one testable condition>
   - Regression test: <yes/no - if yes, where>
   ```
   Place it at `.slim/hotfixes/<slug>.md` (same gitignore convention) or keep
   it inline in the task if trivial.
2. Dispatch to a specialist (usually `@fixer`) with the mini-contract.
3. Verify: run the acceptance check + regression test + relevant suite.
4. Optionally, if the fix touched spec'd behavior, note it for the next
   spec-sync.

No proposal, no design doc, no formal review-gate - but the mini-contract
pins the acceptance criteria so the specialist and the verifier agree on
"done."

### Tier 3: Spec (full pipeline)

**Characteristics:** multi-file, cross-cutting, new capability or significant
behavior change, high regression risk, multiple specialists, needs a durable
record.

**Examples:** new feature with multiple components, refactor across
subsystems, migration with data/model changes, anything that changes a
public API or contract.

**Process:** invoke the full pipeline:
1. `spec-plan` - produce proposal/specs/(design)/tasks.
2. User approval gate.
3. `execution-contract` - expand tasks into specialist-executable blocks.
4. Dispatch waves per the contract's interface plan.
5. `review-gate` - code-level review against the contract.
6. `spec-sync` - merge shipped deltas into the baseline, archive.

For Tier 3 work that is also high-risk or multi-phase with dependencies,
wrap the whole pipeline in `deepwork` for main-agent-level phase gating
and Oracle architectural reviews.

## Clarify before you tier (on-demand)

Before routing, check whether the intent is **clear enough to plan against**. Most
work is; some "I want to do something" isn't. This is the lightweight, on-demand
explore step - it is not a document phase, not a heavy brainstorm. It is a short
back-and-forth with the user, run only when the direction is not yet settled.

**Trigger - only when ANY of these hold:**
- The goal is vague ("I want to improve X" with no target or boundary).
- More than one plausible approach exists and the choice materially changes the work.
- The request is an idea, not a requirement ("I've been thinking about...").
- You cannot yet name the user-visible outcome.

**Do NOT trigger** when the intent is clear and a single approach is obvious - that
is the common case, and clarifying then is noise.

**How to run it (the "tennis rally"):**
1. **Think first.** Form your own working read: what you believe the goal is, the
   boundary, and the likely approach. Do not ask blank questions.
2. **Present it.** State your read compactly and ask whether it matches the user's
   intent - "Here's what I think you want: X, bounded by Y, approach Z. Is that right?"
3. **Compare.** If the user confirms, the intent is settled - proceed to tiering.
4. **If the user corrects you**, take their point, fold it into your read, and
   re-confirm once. Loop until aligned, but keep it short - this is 1-2 exchanges,
   not an interview.
5. **When aligned, stop clarifying and tier.**

The goal is to turn "I want to do something" into "here is the thing, roughly
scoped" before any process weight is chosen. It decides **direction**, not **weight**.
The tiering below decides weight.

## How to pick a tier

Ask, in order:

1. **Is it high-risk or multi-phase with real dependencies?**
   - Yes -> Tier 3 (Spec). If also large/cross-cutting, wrap in deepwork.
2. **Does it change behavior that matters, or touch more than one file?**
   - Yes -> Tier 2 (Hotfix).
3. **Otherwise:** Tier 1 (Tweak).

Resist over-tiering. A two-file change with an obvious fix is a Tweak, not a
Hotfix. A single-function bug fix with a clear repro is a Hotfix, not a Spec.
The tiers exist to right-size process, not to inflate it.

## Escalation between tiers

Work can escalate mid-flight:

- **Tweak -> Hotfix:** the "obvious" fix turns out to need a regression test
  or touches a second file. Stop, write the mini-contract, then continue.
- **Hotfix -> Spec:** the fix reveals the bug is a symptom of a missing
  capability or a cross-cutting design issue. Stop, switch to spec-plan,
  produce the artifacts, re-plan.
- **Spec -> deepwork:** the spec reveals multi-phase dependencies and
  meaningful risk. Wrap in deepwork for phase gating.

De-escalation is also valid: a task that looked like a Spec turns out to be a
single-file fix. Collapse to the appropriate tier rather than padding.

## The fast-path principle

The goal is the **minimum process that makes the work safe**. Spec-flow exists
because the default reflex ("plan everything thoroughly") is as much a
failure mode as ("just do everything ad-hoc"). The tier system makes the
tradeoff explicit and the choice defensible.

When in doubt, start one tier lighter than you think. Escalate if the work
pushes back. It is cheaper to add process when the work demands it than to
strip process that was never needed.

## Relationship to the complete skill set

Spec-flow is the router. The individual skills are the destinations:

- Tier 3 Spec = `spec-plan` + `execution-contract` + `review-gate` +
  `spec-sync` (+ `deepwork` if high-risk).
- Tier 2 Hotfix = a trimmed `execution-contract` (mini-contract) + direct
  verification.
- Tier 1 Tweak = direct execution + `verification-planning`'s "small
  mechanical changes can follow ordinary project checks directly" rule.

`debug-methodically` is orthogonal: invoke it for any bug that resists a
Tweak-tier fix, regardless of which tier the work started in.
