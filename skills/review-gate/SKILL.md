---
name: review-gate
description: Structured code-level review with severity levels and a merge decision. Use to review a specialist's implementation against its contract/spec before merging, or when a change is high-stakes enough to warrant a formal review pass. Complements @oracle architectural review.
---

# Review Gate

A structured, code-level review discipline that produces a verdict and a
receipt. It complements (does not replace) `@oracle`: oracle reviews
architecture, risk, and strategy; review-gate reviews whether the
implementation matches its contract, is correct, and is safe to merge.

Use review-gate at the boundary between implementation and merge/close. It is
the last chance to catch contract drift, missing edge cases, and integration
risk before the change lands.

## When to use

- A specialist (or the orchestrator) has completed an implementation task and
  it needs review before being accepted.
- A change touches behavior that must remain stable (regression risk).
- Multiple specialists implemented interdependent pieces and the integration
  needs a consolidated check.
- The user or a deepwork phase gate requires a formal review with a recorded
  verdict.

Do not use for: trivial edits with no behavior change, or when an `@oracle`
architectural review is what's actually needed (oracle for "is this the right
design", review-gate for "is this implementation correct and complete").

## Relationship to other skills

- **execution-contract**: review-gate checks the implementation against the
  contract's Acceptance criteria and Interfaces. The contract is the review's
  reference.
- **spec-plan**: the spec's requirements and scenarios are the behavioral
  bar.
- **debug-methodically**: if review finds a bug, route it through
  debug-methodically rather than ad-hoc patching.
- **deepwork**: deepwork's phase-gate Oracle reviews handle architecture;
  review-gate handles the code-level pass that can run in parallel or as a
  follow-up.

## Review dimensions

Check each dimension. A dimension with no findings still gets a one-line "no
issues" note - explicit coverage beats silence.

### 1. Contract compliance
- Does the implementation satisfy every Acceptance criterion in the
  execution-contract?
- Do the `Produces` interfaces match their declared signatures exactly?
- Are all `Files` from the contract actually touched, and only those?

### 2. Correctness
- Does the code do what it claims? Trace the happy path and the error paths.
- Are edge cases handled: null/empty input, concurrent access, large inputs,
  failure of dependencies?
- Are error messages actionable (do they tell the user/developer what went
  wrong and what to do)?

### 3. Test quality
- Do tests verify real behavior, not mocks of behavior?
- Is there a test for each acceptance criterion?
- Do tests cover the error/edge paths, not just the happy path?
- Are tests independent (no shared mutable state that makes order matter)?

### 4. Integration safety
- Does this change break existing behavior elsewhere? (Check callers of
  modified functions.)
- Are migrations (data, config, API) forward and backward compatible, or is
  there a documented migration path?
- Does it introduce new dependencies? Are they justified and versioned?

### 5. Production readiness
- Is logging/observability adequate for diagnosing issues in production?
- Are secrets, credentials, and PII handled correctly (not logged, not
  hardcoded)?
- Is there documentation for new behavior (API docs, README, inline comments
  for non-obvious logic)?

## Severity levels

Classify every finding:

- **Blocker (must fix):** incorrect behavior, security vulnerability, data
  loss risk, broken existing functionality, or a contract acceptance
  criterion that is not met. Blocks merge.
- **Major (should fix):** missing edge-case handling, inadequate tests,
  fragile integration, error handling that will confuse users/operators.
  Should fix before merge unless explicitly deferred with a reason.
- **Minor (nice to have):** style, naming, micro-optimization, documentation
  polish. Does not block merge; record for later.

## Review output

Produce a review record. For a spec-planned change, place it in the change
folder; otherwise at `.slim/reviews/<YYYY-MM-DD>-<slug>.md` (same gitignore
convention as other `.slim/` state).

```markdown
# Review: <change or task name>

> Reviewed: <files / diff range>
> Against: execution-contract <slug> / spec <capability>
> Reviewer: @oracle (code-level) or orchestrator

## Summary
<2-3 sentences: what was reviewed, overall verdict>

## Contract compliance
- Acceptance criterion 1: MET / NOT MET (<evidence>)
- Acceptance criterion 2: MET / NOT MET
- Interfaces match: yes / no (<detail if no>)

## Findings

### Blockers
1. <file:line> <description> - <why it blocks>

### Major
1. <file:line> <description> - <recommended fix>

### Minor
1. <file:line> <description>

## Verdict
**Ready to merge?** Yes | No | With fixes
- If "With fixes": list the blocker/major findings that must resolve first.
- If "No": state the fundamental problem.

## Receipt
- Tests run: <command and result>
- Suite status: green / red / N/A
- Findings count: B<blockers> M<major> m<minor>
```

## The verdict gate

Merge only when the verdict is **Yes** or **With fixes** and the listed fixes
are resolved. A **No** verdict means the implementation has a fundamental
problem (wrong approach, contract unmet, architectural issue) - route it back
to planning or to `@oracle`, do not iterate on fixes.

For "With fixes":

1. Dispatch the fixes (to `@fixer` if mechanical, back to the original
   specialist if they need context).
2. Re-review **only the changed scope** (scoped re-review), not the whole
   change.
3. If the scoped re-review is clean, merge. If it surfaces new blockers, that
   is a signal - do not enter an infinite fix loop.

## Fix-loop circuit breaker

Cap re-review fix loops at **3 rounds**. If after 3 rounds the same area
still produces blockers:

- The implementation approach is likely wrong, not just buggy.
- Stop fixing. Escalate to `@oracle` with the review history: what was found
  each round, what was fixed, what keeps breaking.
- This mirrors debug-methodically's 3-fail rule: repeated failure in the same
  spot signals a model problem, not an effort problem.

## What review-gate is NOT

- Not a style linter. Minor style notes are fine, but the review is not a
  formatting gate - that's what linters and formatters are for.
- Not an architectural review. "Should we have used a different pattern?" is
  an `@oracle` question. Review-gate asks "does this pattern, as written,
  work correctly and safely?"
- Not a rubber stamp. A review that finds nothing should still verify each
  dimension explicitly. "Looks good" without checking the dimensions is not a
  review.
