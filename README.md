# spec-flow

[English](README.md) | [简体中文](README.zh-CN.md)

A planning, execution, and review skill set for [opencode](https://opencode.ai),
synthesized from the best ideas of [OpenSpec](https://github.com/Fission-AI/OpenSpec)
and [Superpowers](https://github.com/obra/superpowers), rebuilt to fit
opencode's main agent + specialist dispatch model.

No CLI. No plugins. No external runtime. Pure markdown skills that load at
opencode startup and steer the main agent's planning, handoff, debugging,
and review discipline.

## Why this exists

OpenSpec brings a strong **planning engine**: a proposal/design/specs/tasks
taxonomy, scenario-based requirements, and a baseline-vs-delta spec model that
keeps written specs from rotting. Superpowers brings strong **execution
discipline**: execution contracts that bridge plan to implementation,
systematic root-cause debugging, and structured review with fix-loop circuit
breakers.

spec-flow brings these two bodies of ideas into the **main agent +
specialist** model that opencode provides: one agent plans and dispatches,
other agents execute bounded work. The question it answers is *how each
concept is expressed* in that model — as a discipline the main agent follows
and an artifact the specialists consume — rather than as a self-contained
framework that owns the whole flow.

The result is a set of plain markdown skills: no CLI, no plugin, no hooks.
State lives in plain markdown under `.slim/`.

## How OpenSpec + Superpowers map onto the main agent model

Each concept is adapted, not copied. The table shows where an idea comes from
and how spec-flow expresses it in main agent + specialist terms:

| Concept | Source | In spec-flow |
|---|---|---|
| Proposal / design / specs / tasks artifact taxonomy | OpenSpec | `spec-plan` — a DAG of artifacts the main agent authors; specialists never plan |
| Scenario-based requirements (`#### Scenario:`, RFC 2119) | OpenSpec | `spec-plan` — same format, reused as the behavioral bar for `review-gate` |
| Baseline vs delta spec model | OpenSpec | `spec-sync` — `baseline/` is the living truth; per-change deltas merge back in |
| ADDED / MODIFIED / REMOVED / RENAMED operations | OpenSpec | `spec-sync` — same operations; MODIFIED must copy the whole requirement block |
| Execution contract bridging plan → implementation | Superpowers | `execution-contract` — expanded with `Interfaces: Consumes/Produces` to drive wave planning |
| Systematic four-phase debugging | Superpowers | `debug-methodically` — root cause → pattern → hypothesis → fix |
| Stop after repeated failures, question the model | Superpowers | `debug-methodically` — escalates to `@oracle` for an architectural review |
| Structured review with severity levels + verdict | Superpowers | `review-gate` — Blocker/Major/Minor, Yes/No/With-fixes verdict, recorded receipt |
| Fix-loop circuit breaker | Superpowers | `review-gate` — 3 rounds, then escalate to `@oracle` |
| Tiered fast-paths (don't force everything through the full process) | synthesis | `spec-flow` — Tweak / Hotfix / Spec routing |

The unifying move: **OpenSpec and Superpowers each own their own workflow
end-to-end. spec-flow hands that ownership to the main agent and keeps only
the artifacts and disciplines.** A planning artifact becomes something the
main agent writes and a specialist reads. A review becomes a receipt the
main agent gates on. An escalation becomes a delegation to `@oracle`. The
concepts survive intact; the control flow follows the main agent.

## What's in the box

```
skills/
├── spec-flow/             # the router (simplified, everyday entry point)
├── spec-plan/             # structured planning: proposal/design/specs/tasks
├── execution-contract/    # plan -> implementation bridge (the big gap filler)
├── spec-sync/             # baseline/delta merge, spec anti-corruption
├── debug-methodically/    # systematic root-cause debugging + 3-fail escalation
└── review-gate/           # structured code-level review + merge verdict
```

Plus `spec-flow-complete/SKILL.md` - all six skills merged into a single
self-contained file for one-copy installs.

## The two layers

### Simplified layer (everyday work)

**`spec-flow`** is the default entry point. It first settles direction (on
demand), then routes any task to the right weight of process:

1. **Clarify (on-demand, direction layer):** before routing, judge whether the
   intent is clear. Most work is; only when the goal is vague / multiple
   approaches exist / it's just an idea do you run a short back-and-forth with
   the user - main agent forms its own read first, then aligns with the user
   (1-2 exchanges, not an interview). This decides **direction**, not weight.
2. **Route (weight layer):** use the table below to pick the process weight.

| Tier | When | Process |
|------|------|---------|
| **Tweak** | single file, trivial change | do it directly + run the file's lint/test |
| **Hotfix** | multi-file, behavior change | 3-10 line mini-contract + dispatch + verify |
| **Spec** | cross-cutting, high-risk | full pipeline below (+ `deepwork` if large) |

Most work is a Tweak or Hotfix. The full pipeline is reserved for work that
actually warrants it. Start one tier lighter than you think; escalate if the
work pushes back.

### Complete layer (Tier 3 pipeline)

```
spec-plan ──▶ execution-contract ──▶ [implement] ──▶ review-gate ──▶ spec-sync
   │                  │                      │             │             │
   │                  │                      │             │             └─ merge deltas to baseline, archive
   │                  │                      │             └─ code-level review, severity + verdict
   │                  │                      └─ specialists execute task blocks
   │                  └─ expand tasks into Files/Interfaces/Acceptance/Steps
   └─ proposal/design/specs/tasks DAG
```

For large, high-risk, multi-phase work, wrap the whole pipeline in the
`deepwork` skill (an opencode main agent workflow) for phase gating and
`@oracle` architectural reviews. `deepwork` ships with configs like OMO and
omo-slim; if your config doesn't have it, use sequential phases with a review
between each.

## Skill overview

### spec-plan
Structured planning that produces a reviewable artifact set: `proposal.md`
(why/what/capabilities/impact), `specs/<capability>.md` (scenario-based
requirements using RFC 2119 + `#### Scenario:` blocks), optional `design.md`
(only for cross-cutting complexity), and `tasks.md` (the handoff surface).
DAG dependencies are enablers, not rigid gates. Ends at a user approval gate.

### execution-contract
**The biggest gap this set fills.** Turns `tasks.md` into per-task blocks with
four required fields: **Files** (exact paths + line anchors), **Interfaces**
(Consumes/Produces signatures - this drives parallel vs serial wave planning),
**Acceptance** (testable conditions), **Steps** (concrete, no placeholders).
A block missing any field is a contract violation. Specialists receive only
their task block, never the whole contract.

**Verify before completion (closes the "did you actually run it" gap):** a task
is not done when the code is written - it is done when the **Acceptance criteria
have actually been run and passed**. Dispatch requires the specialist to return a
**verification report** (each Acceptance rated PASS/FAIL/NOT RUN + command/evidence),
not just code. The main agent's gate (the agent that dispatched the task): any
FAIL or NOT RUN means the task is not accepted - route back, or amend the
contract if the criterion is unverifiable (never fake a pass). This is distinct
from review-gate (review *after* completion); this is verification *before*
completion. It reuses the contract's Acceptance fields - no new artifact.

### spec-sync
Anti-corruption layer for specs. Separates a living `baseline/` from per-change
deltas (ADDED/MODIFIED/REMOVED/RENAMED operations). Merges verified, shipped
deltas back into the baseline and archives the change. Supports sync-without-
archive for long-running or parallel changes. Catches name mismatches and
partial MODIFIED blocks instead of silently losing information.

### debug-methodically
Root-cause debugging discipline. Four phases in order: root cause -> pattern
analysis -> hypothesis test -> implement fix. Iron rule: **no fix without a
confirmed root cause.** Circuit breaker: after **3 failed fix attempts**, stop
and escalate to `@oracle` for an architectural review - repeated failure in the
same spot signals a model problem, not an effort problem.

### review-gate
Structured code-level review with five dimensions (contract compliance,
correctness, test quality, integration safety, production readiness), three
severity levels (Blocker/Major/Minor), and an explicit verdict (Yes / No /
With fixes). Produces a receipt. Complements - does not replace - `@oracle`
architectural review. Its own 3-round fix-loop circuit breaker escalates to
`@oracle` when the same area keeps producing blockers.

### spec-flow
The router. First clarifies direction on demand (goal vague / multiple
approaches / just an idea - a 1-2 exchange back-and-forth, main agent forms
its own read before asking), then uses the tiered fast-path (Tweak/Hotfix/Spec)
to right-size process. Escalates and de-escalates mid-flight. Clarify decides
direction, routing decides weight - the two are separate. Principle: minimum
process that makes the work safe.

## Works on any opencode install

spec-flow is written against opencode's **main agent + specialist** dispatch
model. That model is native to opencode itself - one agent plans and
dispatches, others execute bounded work. The `@oracle` named reviewer is
provided by the oh-my-opencode preset family (both omo and omo-slim ship a
`@oracle` with the same role - read-only architectural review), not by opencode
core. spec-flow depends on the *capability* of an independent architectural
review, not on that specific name. On a bare opencode install with no preset,
any configured read-only review subagent or a manual review fills the same role.

Some skill references name specific companion skills (`deepwork`, `worktrees`,
`verification-planning`, `simplify`) and the `@oracle` architectural reviewer.
These are **not hard requirements**. They describe capabilities the skills
hook into when present, and degrade gracefully when absent:

- `deepwork` references -> "use the main agent's heavy-workflow phase gating"
  if you have it, otherwise plain sequential phases with a review between each.
- `@oracle` references -> "request an architectural review from your
  senior/architecture subagent" - or any review subagent you've configured,
  or a manual user review. If no review subagent is configured, either
  **suggest the user pick a model with strong senior-architect capabilities**,
  or **automatically route the review to a more powerful model** than the one
  doing the work. The concrete mechanism is up to you - the point is that an
  unconfiged `@oracle` still resolves to a strong, independent review, not to
  silence.
- `worktrees` references -> "isolate the work however you prefer
  (branch, worktree, etc.)".
- The `.slim/` state directory is the only path convention - any path works;
  just keep it git-ignored and readable to opencode.

The skills' value is the **discipline** (write a contract before dispatching;
root-cause before fixing; review before merging; sync specs after shipping).
That discipline holds on any opencode install, whether you run OMO, omo-slim,
or a plain opencode config. OMO and omo-slim simply provide the companion
skills and routing presets out of the box; spec-flow works the same with or
without them.

## How the skills relate to existing opencode skills

spec-flow is designed to slot alongside existing skills, not replace them:

| spec-flow skill | Pairs with |
|-----------------|------------|
| spec-plan | `deepwork` (deepwork's planning phase), `verification-planning` (evidence path) |
| execution-contract | `deepwork` (satisfies its "draft a plan" step), `verification-planning` |
| spec-sync | `deepwork` (close a deepwork phase with sync) |
| debug-methodically | `verification-planning`, `@oracle` (escalation target) |
| review-gate | `@oracle` (architecture), `debug-methodically` (bugs found in review) |
| spec-flow | all of the above (it's the router) |

The existing `worktrees` skill provides isolated lanes; `simplify` handles
post-implementation cleanup. None of these overlap with spec-flow's scope.

## Install

### Option A: copy the skills you want (recommended)

Copy any subset of `skills/<name>/SKILL.md` into your opencode skills
directory:

```bash
# global skills (all projects)
cp -r skills/spec-flow          ~/.config/opencode/skills/
cp -r skills/spec-plan          ~/.config/opencode/skills/
cp -r skills/execution-contract ~/.config/opencode/skills/
cp -r skills/spec-sync          ~/.config/opencode/skills/
cp -r skills/debug-methodically ~/.config/opencode/skills/
cp -r skills/review-gate        ~/.config/opencode/skills/

# or project-local
cp -r skills/spec-flow .opencode/skills/
```

At minimum, install `spec-flow` (the router). Add the complete-layer skills as
your work demands them.

### Option B: single-file complete version

If you prefer one self-contained file (loses per-skill trigger precision, but
one copy installs everything):

```bash
mkdir -p ~/.config/opencode/skills/spec-flow-complete
cp spec-flow-complete/SKILL.md ~/.config/opencode/skills/spec-flow-complete/
```

### Then restart opencode

Skills load at startup and are **not hot-reloaded**. After copying, quit and
restart opencode for the skills to appear in the available skill list. In a
two-container (OpenChamber + opencode) deployment, restart the **opencode
container**.

## Design principles

1. **The main agent owns the flow.** Every skill is a discipline the main agent
   follows. Specialists consume artifacts; they don't seize flow control. This
   lets OpenSpec's planning taxonomy and Superpowers' execution discipline
   coexist with the main agent's dispatch without a competing control flow.

2. **No binary dependencies.** Pure markdown. No CLI, no npm package, no JS
   plugin, no hooks. Zero additional failure surface.

3. **State in `.slim/`, git-local.** All working artifacts (specs, contracts,
   debug notes, reviews) live under `.slim/` with the same gitignore + `.ignore`
   allowlist convention used by companion skills like `deepwork` and
   `worktrees`. Local to your machine, readable by opencode, never committed
   by accident.

4. **Right-sized, not maximalist.** spec-flow routes most work to a Tweak or
   Hotfix. The full pipeline is opt-in per task, not a mandatory ceremony.
   Start light; escalate only when the work demands it.

5. **Circuit breakers, not grind-it-out.** Both `debug-methodically` (3 failed
   fixes) and `review-gate` (3 fix rounds) escalate to `@oracle` instead of
   looping. Repeated failure signals a wrong model, not insufficient effort.

6. **Artifacts are the contract.** Files, interfaces, acceptance criteria, and
   review verdicts are written down. The handoff from planning to
   implementation, and from implementation to merge, is lossless because the
   artifact carries the full intent.

## Origins & attribution

The core concepts are adapted from two excellent open-source projects:

- **OpenSpec** (Fission-AI/OpenSpec, MIT): the proposal/design/specs/tasks
  artifact taxonomy, scenario-based requirements with `#### Scenario:`, the
  baseline-vs-delta spec model, and ADDED/MODIFIED/REMOVED/RENAMED operations.
- **Superpowers** (obra/superpowers, MIT): the execution-contract bridge,
  systematic four-phase debugging, the 3-fail escalation rule, structured
  review with severity levels, and fix-loop circuit breakers.

spec-flow is not a fork or a wrapper. It is a ground-up rebuild of those ideas
to fit opencode's main agent + specialist model. See each skill's `## When to
use` and `## Relationship to other skills` sections for the precise
integration points.

## License

MIT
