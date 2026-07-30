---
name: debug-methodically
description: Systematic root-cause debugging discipline for persistent or non-obvious bugs. Use when a bug resists a quick fix, when symptoms are misleading, or after 2+ failed fix attempts. Do not use for trivial one-shot fixes with an obvious cause.
---

# Debug Methodically

A debugging discipline that enforces root-cause investigation before any fix.
It prevents the most expensive debugging failure mode: patching symptoms
while the real cause compounds underneath. Adapted from Superpowers'
systematic-debugging, tuned for opencode's orchestrator + specialist model.

## When to use

- A bug's cause is not immediately obvious from the error.
- Symptoms are misleading (fixing the reported error reveals a different one).
- 2 or more fix attempts have failed.
- The bug crosses system boundaries (frontend/backend, service/DB, async
  timing).

Do not use for: a typo, a missing import, a config value that's obviously
wrong, or any fix where the cause is visible in the error message and the fix
is a one-line change.

## The iron rule

**No fix without a root-cause investigation.** Do not propose, write, or
dispatch a fix until phase 1 (root cause) is complete and the cause is
understood. A guess is not a root cause. "It probably is X" is not a root
cause. A root cause is a confirmed explanation of why the symptom occurs,
backed by evidence.

If you feel the urge to "just try" a fix, that is the signal to slow down and
run the phases.

## Relationship to other skills

- **verification-planning**: the evidence-path mindset applies here.
  Debugging is evidence-path construction in reverse: from symptom to cause.
- **review-gate**: a bug that escapes review may indicate a review-gate gap.
- **deepwork**: a persistent bug inside a deepwork phase should trigger this
  skill rather than ad-hoc fix attempts.

## The four phases

Complete them in order. Do not skip ahead.

### Phase 1: Root cause

**Goal:** understand the "what" and "why" of the symptom.

- Read the error message in full, including stack traces and surrounding
  context. Do not skim.
- Reproduce the bug reliably. If you cannot reproduce it, that is the first
  thing to solve - an unreproducible bug cannot be root-caused.
- Examine recent changes to the affected code (`git log`, `git diff`). Bugs
  are overwhelmingly caused by recent changes.
- Gather evidence: logs, state snapshots, input that triggers the symptom.

**Complete when:** you can explain, in writing, the mechanism that produces
the symptom - not just "X is broken" but "X breaks because A passes B to C,
which assumes non-null, but B is null when condition Y holds."

### Phase 2: Pattern analysis

**Goal:** identify the divergence between working and failing paths.

- Find a working example: a code path or input that does NOT trigger the bug.
- Compare it to the failing path. What differs? Input shape, state, timing,
  branch taken?
- Identify the minimal difference that flips the outcome.

**Complete when:** you can name the specific divergence that separates the
working case from the failing case.

### Phase 3: Hypothesis and test

**Goal:** confirm the root cause with a minimal, controlled test.

- State a single, falsifiable hypothesis: "If <condition>, then <symptom>
  occurs because <mechanism>."
- Design the minimal test that isolates that condition. Prefer a unit test or
  a reproducible script over a full integration run.
- Run it. If the hypothesis is confirmed, proceed. If not, return to phase 1
  with the new evidence - do not stack a second guess on a refuted first one.

**Complete when:** the hypothesis is confirmed by evidence, or refuted with
enough new understanding to form a better one.

### Phase 4: Implement the fix

**Goal:** resolve the root cause, not the symptom.

- Write or modify a test that captures the root-cause condition (a regression
  test). It should fail before the fix and pass after.
- Implement the minimal change that addresses the root cause.
- Run the regression test. Confirm it passes.
- Run the broader test suite to confirm no new breakage.

**Complete when:** the regression test passes, the original symptom is gone,
and the suite is green.

## Escalation: the 3-fail rule

If **3 or more** fix attempts fail (each revealing a new symptom, a new
location, or requiring larger restructuring), **stop**. Do not attempt a 4th
fix.

This pattern - each fix exposing a deeper problem - signals that the
architecture or the mental model of the system is wrong. Continuing to patch
will compound the damage.

Instead:

1. Surface the failure pattern to the orchestrator and the user. Describe
   what each attempt fixed and what new symptom it exposed.
2. Request an `@oracle` architectural review of the subsystem. The question
   is not "how do we fix this bug" but "is our model of this subsystem
   correct, and is the bug a symptom of a structural problem?"
3. Do not resume fixing until the architectural question is resolved.

The 3-fail rule is a circuit breaker, not a limit to power through. Its
purpose is to force a model-level rethink before sunk-cost drives worse
decisions.

## Recording the investigation

For any non-trivial bug (one that took multiple phases or an escalation),
record a brief investigation note:

```text
.slim/debug/<YYYY-MM-DD>-<bug-slug>.md
```

```markdown
# Debug: <bug summary>

## Symptom
<what was observed>

## Root cause
<confirmed mechanism, phase 1+2+3 result>

## Fix
<what changed, regression test added>

## Escalation (if any)
<if 3-fail rule triggered: attempts, what oracle found>
```

Apply the same gitignore/ignore pattern as deepwork (`.slim/debug/` ignored,
`.ignore` allowlist). This note is the receipt that the bug was root-caused,
not symptom-patched - and it is the first place to look when a similar bug
appears later.

## Anti-patterns

- **Shotgun debugging:** changing multiple things at once to "see if it
  helps." This violates phase 3 (one hypothesis, minimal test) and makes it
  impossible to know what actually fixed it.
- **Fixing the symptom:** wrapping a null check around a crash without
  understanding why the value is null. The crash moves; the cause remains.
- **Skipping reproduction:** "I know what it is, let me just fix it." Without
  reproduction you cannot confirm the fix works or write a regression test.
- **Stacking hypotheses:** when hypothesis 1 is refuted, forming hypothesis 2
  that assumes hypothesis 1 was partially right. Refute cleanly; start the
  next hypothesis from evidence, not from the wreckage of the last one.
