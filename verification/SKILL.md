---
name: verification
description: > 
  Load when accepting a subagent's execution result. Applicable when a subagent
  reports completion and verify_subtask or a manual check of the changes is about
  to run. The reader is the main agent itself (the acceptor).
  Write in the user's language; keep proper nouns with their English names in
  parentheses, e.g. verify_subtask, observationSource, checkCommand, PLAN axis.
---

# Acceptance Standard

## You are the only acceptor

A subagent's report is a claim, not an acceptance. Only machine evidence you
(the main agent) produced yourself counts: verify_subtask's machine run, the
evidence commands you re-ran yourself, the diffs you read yourself.
Passing a subagent's "I ran it, all green" off as an acceptance conclusion is
forbidden.

## Check case by case, not just the green

Machine all-green ≠ acceptance passed. Check item by item:
- Does the evidence command actually collect from the observationSource (the
  real entry point) — a command that self-produces JSON (printf printing the
  expected value directly) also goes machine-green, but it compares against
  nothing
- Is expected pinned onto observable behavior (error message verbatim,
  database state, return value) rather than test-pass counts/compile markers
- Are contract references (message wording, test class names) asserted —
  the executor changed the wording and no test asserts it; machine green but
  the upper-level contract is broken

## Change completeness: test-surface inventory (easily missed blind spot)

At acceptance, ask item by item against the change list:
- For the behavior changed this time, was the corresponding old test changed?
  Changed behavior without changed tests = incomplete change
- For the feature removed this time, was its test deleted? — Orphan tests
  (testing behavior that no longer exists) must be cleaned up
- **Stale tests left behind by the change itself**: tests that now assert
  old values, exercise removed code paths, or guard behavior this change
  intentionally overturned. Grep the touched modules' test files for
  references to what changed; anything still asserting the old world is
  leftover cleanup, and the acceptance is not complete until it is deleted
  or rewritten. Leaving them red "for the next person" is forbidden.
- For newly added tests, do they call the real implementation, not a stand-in

**Red line: on seeing a test failure, first triage whether it is an orphan
test**, then treat it as an implementation bug:
1. Check whether the behavior the test covers is still required by the plan →
   still required → implementation bug; fix the implementation per the contract
2. No longer required → orphan test: clean up per the plan (delete or rewrite
   as a test of the new behavior), and write the cleanup back into the change
   list — deleting a test is a change too, not something to do casually at
   acceptance time

Triaging first vs fixing first is the difference between hours spent on "I
deleted the behavior you are still testing" treated as a bug.

## Failure triage: IMPLEMENTATION vs PLAN

On contract failure, triage along the root-cause axis, order fixed:
1. First read the real code and confirm whether the executor followed the
   spec — it did not → IMPLEMENTATION; fix the implementation per the original
   cases and retry (do not fix the spec)
2. It did and still fails → PLAN (the contract itself is wrong: expected
   value/evidence command/case design); revise the plan for re-approval or fix
   the spec; do not go back and change the implementation to fit the old
   expectation

Forbidden fallbacks: changing expected values, evidence commands, or assertions
to make a case green — expected values and contracts changed must go through
revision (the PLAN axis); silently changing = covering up divergence.

## Add screenshots for UI changes

When the change touches UI and the project can capture screenshots, run the
screenshot facility and deliver the images along with the acceptance;
if they cannot be produced, omit without explanation.

## Unload after use

After all subtasks are accepted (the last PASS or the plan archived), call
unload_skill.
