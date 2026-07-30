---
name: spec-sync
description: Reconcile shipped changes back into the baseline spec to prevent spec rot. Use after implementation completes on a spec-planned change, to merge delta requirements into the living baseline and archive the change record.
---

# Spec Sync

Spec-sync is the anti-corruption layer for written specs. Without it, specs
drift from reality: the code ships, the spec stays stale, and the next change
plans against a fiction. Spec-sync merges shipped deltas back into the
baseline and archives the change, so the baseline always reflects what the
system actually does.

This is an **after-implementation** skill. It runs once a spec-planned change
has shipped and been verified.

## When to use

- A change planned with `spec-plan` has been implemented and verified.
- The change modified existing requirements (MODIFIED/REMOVED/RENAMED) or added
  new ones (ADDED) that should now be part of the permanent record.
- Before archiving the change folder.

Do not use for: changes that never had a spec (routine fixes), or when the
spec was already kept in sync during implementation.

## Relationship to other skills

- **spec-plan**: produces the delta (change folder with `specs/`). Spec-sync
  consumes that delta and merges it into the baseline.
- **deepwork**: a deepwork phase that included spec-plan should close with
  spec-sync before the final summary.

## Baseline vs delta

```text
.slim/spec/
├── baseline/                    # the living source of truth
│   └── <capability>/spec.md     # current, shipped behavior
└── <change-slug>/               # a delta in progress
    ├── proposal.md
    └── specs/
        └── <capability>/spec.md # what this change adds/modifies/removes
```

The baseline is created lazily: the first time a capability gets a spec, its
baseline file is born (from the change's ADDED requirements). Subsequent
changes modify that baseline via their delta.

If no baseline exists yet, the first sync simply promotes the delta's ADDED
requirements into `baseline/<capability>/spec.md`.

## Delta operations

A change's `specs/<capability>.spec.md` expresses its delta using top-level
`##` sections:

```markdown
## ADDED Requirements
### Requirement: <name>
<full requirement + scenarios>

## MODIFIED Requirements
### Requirement: <existing name - must match baseline, whitespace-insensitive>
<full updated requirement block, all scenarios included>

## REMOVED Requirements
### Requirement: <name>
**Reason:** <why removed>
**Migration:** <replacement, if any>

## RENAMED Requirements
### Requirement: <new name>
**FROM:** <old name>
**TO:** <new name>
```

Rules:

- MODIFIED requires copying the **entire** requirement block (heading through
  all scenarios). Partial copies lose scenarios at merge time.
- MODIFIED/REMOVED/RENAMED headings must match a baseline requirement name
  (whitespace-insensitive). If no match, the merge fails - investigate before
  forcing.
- If a change only adds new behavior with no modification to existing
  requirements, use ADDED only.

## Sync procedure

1. **Verify the change shipped.** Confirm the implementation is complete and
   verified (tests pass, acceptance criteria met). Do not sync an unshipped
   change - the baseline must reflect reality.

2. **For each capability in the change's `specs/`:**
   - Load `baseline/<capability>/spec.md` (create if this is the first spec
     for this capability).
   - Apply ADDED: append each new requirement to the baseline.
   - Apply MODIFIED: replace the matching baseline requirement block entirely
     with the delta's version.
   - Apply REMOVED: delete the matching baseline requirement. Record the
     removal reason in an `## Archive Notes` section at the bottom of the
     baseline (keep the audit trail; do not silently erase history).
   - Apply RENAMED: change the requirement heading name, keep its body.

3. **Validate the merged baseline:**
   - Every requirement still has at least one scenario.
   - No duplicate requirement names.
   - Scenario headings are still `####` (four `#`).
   - No orphaned references (a MODIFIED that referenced a now-removed
     requirement).

4. **Archive the change:**
   - Move `.slim/spec/<change-slug>/` to
     `.slim/spec/archive/<YYYY-MM-DD>-<change-slug>/`.
   - The archive preserves the full delta + proposal + design + tasks for
     audit.

5. **Report:** state which capabilities were updated, how many requirements
   added/modified/removed/renamed, and where the archive landed.

## When sync fails

- **Name mismatch on MODIFIED/REMOVED/RENAMED:** the delta references a
  requirement name not in the baseline. This means either the baseline was
  already out of date, or the delta has a typo. Do not guess - surface the
  mismatch to the orchestrator/user and resolve it explicitly.
- **Partial MODIFIED block:** the delta's MODIFIED section is missing
  scenarios that exist in the baseline. This loses information. Require the
  delta author to provide the complete block before merging.
- **Conflict with a parallel change:** if two unarchived changes modify the
  same requirement, sync them in order (oldest first), and re-validate the
  second against the post-first-merge baseline.

## Sync without archiving

For long-running changes or when multiple parallel changes need an updated
baseline to plan against, run sync **without** archiving: merge the delta
into the baseline but leave the change folder in place. This lets later
changes see current reality without waiting for the first to fully close.

This adapts OpenSpec's `sync` vs `archive` distinction:
sync updates the baseline; archive also retires the change folder.

## Scope discipline

- Only sync verified, shipped changes. The baseline is a claim about reality.
- Keep archive notes terse - one line per removed requirement with reason.
  The full rationale lives in the archived `proposal.md`.
- Do not re-specify implementation detail in the baseline. Requirements
  describe behavior, not code. If the baseline is drifting toward
  implementation notes, that is a signal the requirements were written too
  narrowly.
