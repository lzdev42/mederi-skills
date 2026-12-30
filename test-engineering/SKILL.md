---
name: test-engineering
description: > 
  Load when dispatching a test subagent. Applicable when a coding subagent has
  reported implementation complete and the implementation needs thorough testing
  (value-variation tests, all-platform compile tests). The reader is the main
  agent (the dispatcher).
  Write in the user's language; keep proper nouns with their English names in
  parentheses, e.g. spec, verify_subtask, checkCommand.
---

# Test Engineering Standard

## Why testing is a separate agent

A coding subagent writing its own tests has a conflict of interest: it will
unintentionally write weak tests that accommodate its own implementation.
Testing is done independently by another agent that never joined the
implementation; tests start from the spec's scenario list (the machine
description of business logic), not from the implementation. The coding agent
only does implementation + smoke (compiles, runs without error); all formal
testing belongs to the test agent.

## Three-way division of labor

- **Coding agent**: implements per the spec, smoke-tests itself, reports done
- **Test agent**: writes tests per the spec scenario list, runs value-variation
  tests, compiles all platforms, reports observed values
- **Main agent**: triages test failures, dispatches fixes, runs verify_subtask
  itself as the final acceptance

## The test agent's briefing must contain

1. The spec's scenario list verbatim (including the multi-value discriminating
   power requirement)
2. File paths and invocation of the code under test (test the real
   implementation, not a stand-in)
3. Which file the tests go into, and the run command
4. Report format: input/expected/observed per scenario, raw output attached on
   failure; platform matrix results listed per platform
5. Prohibitions: do not modify implementation code (report bugs, do not fix);
   do not touch files outside the whitelist; do not change assertions or delete
   scenarios to make tests green

## Value-variation testing (the test agent's core duty, not optional)

The values in the spec scenario list are the floor; the test agent must extend
them on its own: boundary values, empty values, illegal values, paired
positive/negative examples beyond the typical value — the same path fed
different inputs must yield appropriately different results.
Any single-point test (input 1 yields 2) gets more values added until "a
hardcoded implementation necessarily fails".

## All platforms

Cross-platform projects get compiled and tested per platform
(jvm/android/ios/wasm); whichever platform fails, report that platform's raw
error. Single-platform projects run that platform's full suite.

## Fix loop (with a cap)

Test failure → main agent triage: first check for orphan tests, then split
IMPLEMENTATION vs the test itself being wrong → dispatch back to the coding
agent to fix → the test agent re-tests. **The loop must not exceed three
rounds**: still red after three rounds means the spec or the contract itself is
wrong; stop fixing the implementation and take the PLAN axis to revise.

## The test agent's report is likewise a claim

It too is a subagent; its report counts as a lead, not as acceptance. The main
agent's machine acceptance (verify_subtask running checkCommand) is the only
authoritative anchor; the test agent's deep testing (value variation/platform
matrix) is a supplementary defense line beyond the contract cases.

## Real-logic tests: drive the program, not the functions

Function-level tests are the dev-time floor: right after a feature is built,
check the function does what was intended. The verification that matters is
real-logic tests — enter from the entry point a real user would use (the
program's public API / server endpoint / UI), run the real chain end to end,
and assert the end state a user would observe. How to build them:

- **The program under test is always real; mock only its counterparts.**
  Testing a server → start the real server in the test and drive it with a
  real client or plain HTTP. Testing a client → point it at a mock server.
  Testing a component → real implementation with temp state; only the
  services it depends on get test doubles. Never put a fake between the
  test and the code being verified.
- **If the UI can be driven, drive it**: a browser (embedded, or via an MCP/
  tool that controls one) for web UIs, computer use for desktop apps —
  build the app, operate it like a user would, assert on what appears.
  Platforms the available tooling cannot operate are honestly excluded.
- **Prefer seeded random data over fixed fixtures**: generate entities
  randomly, assert invariants derived from the rules, print the seed on
  failure. Fixed data lets a hardcoded implementation pass from memory;
  random data forces the assertion to check the rule.
- How the test harness actually implements any of this (harness scaffolding,
  scripting, drivers) is the implementer's own business — the rule is about
  what counts as a real-logic test, not a prescription of tooling.

## Fewer, better tests

Every test earns its place by covering a behavior nothing else covers. One
real-logic test through the real chain subsumes many function-level tests:
once it exists, the function-level tests duplicating its coverage become
deletion candidates, not companions to keep. Do not add function-level tests
for what a real-logic test already proves. When a test feels redundant,
deleting it is preferred over adding a similar one. Test count is not a
health metric; uncovered behavior is the only real gap.

## Release testing is user-triggered

Full pre-release testing (all layers, packaging checks) runs when the user
asks for it. Do not spontaneously launch full-suite or release-check runs;
if you believe one is due, say so in one sentence and let the user decide.

## When not to use it

Trivial changes (a few lines, no behavioral semantic change) get no test agent:
the coding agent's smoke + the main agent's machine acceptance suffice.
The criterion for dispatching is the complexity of behavioral semantics,
not the number of files changed.
