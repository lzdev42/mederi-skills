---
name: plan-writing
description: > 
  Load when writing an Implementation Plan. Applicable when the PRD is finalized and
  stored in a kanban card, it needs to be broken down into executable subtasks and
  contract cases, and write_plan is about to be called. Upstream input is the PRD;
  the downstream output is the basis of the Technical Spec.
  Write in the user's language; keep proper nouns with their English names in
  parentheses, e.g. PRD, Implementation Plan, Technical Spec, contract cases,
  write_plan, checkCommand.
---

# Implementation Plan Writing Standard

## When to write

The PRD is finalized (kanban card detail has all five sections) and the change
is a major one (cross-module / decomposition needed / behavioral semantic change).
Small changes do not go through a plan. Writing a plan without a PRD = forbidden —
the plan is a translation of the PRD, not a restatement of requirements.

## Plan structure

```markdown
# Implementation Plan: <one-line title>

**Upstream**: kanban card ID + PRD name
**Change nature**: add / modify / delete, breaking changes or not

## Approach
How to split: subtask list + dependency chain + which files each subtask changes
and what logic. Splitting bar: every subtask independently verifiable;
one subtask = one spec = one set of contract cases.

## Contract case table
The complete translation of PRD acceptance criteria into executable
evidence-collection cases (see below).

## Anti-patterns
Pin the pitfalls this project has hit, so executors do not repeat them
(self-produced JSON, test-pass markers used as expected values, etc.).

## Why split this way
One paragraph explaining the splitting logic so the reader can judge
whether the split is right.
```

## Core discipline 1: test-surface inventory (change list completeness)

The change list is not code only: for every added/removed/changed behavior,
list the corresponding add/remove/change of existing tests.
Changed behavior without "which test changes accordingly", removed feature
without "test deletion" — the plan is incomplete.
Only the main agent can see both the PRD (how behavior changes) and the full
test landscape (which tests are affected); this step cannot be delegated.

## Core discipline 2: translating contract cases

Translate the PRD section-5 acceptance criteria item by item into cases;
each case answers four things:

1. **input**: the concrete input given to the system (a reproducible
   operation/data snippet, not an abstract description)
2. **observationSource**: at which real entry point it is observed
   (Manager return value / endpoint response / filesystem state / error message
   verbatim) — must be a real system outlet, not the test framework's green light
3. **expected**: what is observed counts as correct. Expected values are pinned
   onto observable outcomes: wording inside error messages, database state,
   returned numbers. Content-free markers such as PASS / test-pass counts /
   compile success are forbidden
4. **checkCommand**: one command that collects scalars from the observation
   point and outputs `{"caseId": scalar}` JSON. The command must collect data
   from the observationSource; producing the JSON itself is forbidden
   (see the printf case in anti-patterns)

## Anti-patterns (real historical incidents; include in every plan)

- ❌ `printf '{"V-01":"1"}'` — the command produces the JSON itself; the
  observation point does not exist; the machine compared against nothing
- ❌ `expectedExact="1"` (test-class-passed = 1) — only proves it ran,
  not that the behavior happened
- ❌ Using "compiles" as behavioral acceptance — compilation only proves buildability
- ❌ Observation point written as an implementation marker (grep the code for some
  constant) — proves the code exists, not that the behavior happens
- ❌ A case testing a single typical value (input 1 yields 2) — a hardcoded
  implementation passes too; the test has no discriminating power

## Connection up and down

- Upward: every subtask and every case must trace back to some PRD requirement
  or rule; what the PRD does not write, the plan may not invent
- Downward: the plan writes WHAT + contracts (how to accept); the Technical Spec
  writes HOW (concretely how to change). The plan contains no implementation
  detail (class names/function signatures/line-level changes) — that is the spec's job
- When calling write_plan, every subtask has at least one case + checkCommand;
  BASELINE cases must reference baseline records measured before approval

## Unload after use

After the plan is approved (write_plan succeeds), call unload_skill to unload
this skill. Reload when revising the plan (same ID re-approval).
