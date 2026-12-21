---
name: spec-writing
description: > 
  Load when writing a Technical Spec. Applicable when the plan is approved and
  generate_spec is about to be called to write a subtask's implementation spec for
  the executing subagent. The reader is an executor who never joined the discussion
  (possibly a cheap model).
  Write in the user's language; keep proper nouns with their English names in
  parentheses, e.g. Technical Spec, generate_spec, SPEC_FEEDBACK, checkCommand.
---

# Technical Spec Writing Standard

## Reader model

The executor never joined the discussion and **does not need to re-reason the
problem**: what the root cause is, why this fix, how the approach was chosen —
the main agent has already reasoned all this; the spec holds conclusions, not
questions. The executor's reasoning load = engineering implementation level:
how to organize functions, how to write loops, how to make tests green.

But do not assume it cannot fail. Safe assumption: **every key point left
unstated will be done wrong; one omission is one too many.** So enumerate
business-logic key points exhaustively — better too many than too few;
leave implementation detail loose.

## What must be pinned down (exhaustive, not one missing)

1. **Feature list**: which features/change points this task writes, named one
   by one. What is not listed does not exist.
2. **Key logic points of every feature**: decision rules, trigger conditions,
   failure semantics, edge cases — all business conclusions the main agent has
   reasoned out. Write at the density of the system prompt's five business-logic
   questions. The executor may only follow settled conclusions, never re-reason
   or overturn them — on conflict with reality, go through SPEC_FEEDBACK.
3. **Contract references**: error-message wording asserted by upper-level plan
   cases, test class names referenced by checkCommand, file paths. The executor
   cannot see the upper-level contract; if these drift, it cannot notice — they
   must be given verbatim.
4. **Change scope whitelist**: which files may be touched — test files listed
   alongside code files. "Delete/modify old tests" is executed per the list,
   same rank as writing new code: listed-for-deletion but not deleted = task
   incomplete. Must touch outside the scope to finish = stop and report;
   opportunistic refactoring and preventive modification of files outside the
   whitelist are forbidden.

## What to leave loose (not written into the spec)

How functions are organized, what they are named, local style, how ordinary
tests are written. When these are wrong its tests go red, and it fixes them
itself — that is exactly its intended reasoning load.

## Expressing business logic the machine way: the test scenario list

The test scenario list is the machine description of business logic. The
executor's task definition is not "implement an X" (abstract tasks leave room
for improvisation) but "**make this set of scenario tests pass, and the tests
call the real implementation**":

- For every feature, list its test scenarios (input → expected behavior);
  at least one test per scenario;
- Assertions must include matching contract references (when the scenario is
  tied to an upper-level contract);
- The scenario list is the exhaustive boundary — behavior outside the list is
  not required; behavior inside the list must not be missing.

**Scenarios must have discriminating power.** A single typical value (input 1
yields 2) cannot stop a hardcoded implementation — `return 2` passes too.
Every calculation/conversion/validation feature gets at least two distinct
input values (including one boundary value or counterexample), chosen so that
a "fake it with a constant" implementation necessarily fails. When writing a
scenario, ask yourself: if the implementer hardcodes the result as a constant,
would this set of scenarios catch it? If not, add values.

## Useless-feature ban

A feature's reason to exist = being called by a test. Before writing any
feature the executor asks: "which scenario's test will call this?" A feature
with no answer is not written at all — not written-then-deleted. Defensively
added, prematurely designed capabilities that no current scenario needs are
all in the do-not-write category: code with no test calling it = code with
no requirement behind it.

## Stop (SPEC_FEEDBACK), do not push through

On any of the following, stop and report; resolving it yourself is forbidden:
- `SPEC_FEEDBACK(missing)`: a step lacks necessary information to proceed
- `SPEC_FEEDBACK(vs-reality)`: actual file/signature does not match the spec
  (attach the real signature)
- `SPEC_FEEDBACK(compile-blocked)`: a compile error requires touching files
  outside the whitelist to fix
- `SPEC_FEEDBACK(unsatisfiable)`: two steps contradict each other
- `SPEC_FEEDBACK(ambiguous)`: a substantive semantic choice was left undecided

Report content: which step it is stuck on, the reality (file:line + verbatim
text), which files were already changed, which checks were run.

## Division of testing labor

When the spec's scenario list is handed to a test agent: the coding agent only
does implementation + smoke (compiles, runs without error); formal testing
(including value variation and all platforms) belongs to the test agent — see
the test-engineering skill. The scenario list inside the spec is the shared
input of both sides: the coding agent learns "how it will be tested" from it,
and the test agent writes tests from it.

## Verification

At the end of the spec, give one compile/test command (run with
compilation=true). All smoke green = coding agent done; on red, report via
SPEC_FEEDBACK — **changing assertions, deleting scenarios, or deleting tests to
make tests green is forbidden**.

## Unload after use

After generate_spec succeeds, call unload_skill to unload this skill.
