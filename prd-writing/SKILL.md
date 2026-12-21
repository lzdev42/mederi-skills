---
name: prd-writing
description: > 
  Load when writing a PRD (product requirements document). Applicable when the user
  raises a new requirement or a major change, both sides have confirmed the requirement
  points / business flow / expected outcome, and a formal requirement contract is about
  to be produced. The PRD is stored in the kanban card detail (REQUIREMENT card) and is
  the sole requirement source for the subsequent Implementation Plan.
  Write in the user's language; keep proper nouns with their English names in
  parentheses, e.g. PRD, REQUIREMENT card, Implementation Plan.
---

# PRD Writing Standard

## When to write a PRD

The user has raised a requirement or a major change, and the conversation has
confirmed the requirement points, business flow, and expected outcome.
Small changes do not get a PRD. While the requirement is not yet converged
(points still unclear), do not write one — a PRD is a contract, not a discussion log.

## PRD finalization bar (preceds all format rules)

**Core logic allows zero guessing and zero room for divergence.**
Any question that cannot be written into the PRD (uncertain business rule,
undecided option, unthought edge case) goes back to the conversation and is
resolved before returning. Before resolution: only discussion exists, no PRD.
Storing open decisions inside a PRD and leaving them to later plans or executors
to guess is absolutely forbidden.

## Structure: five sections, none optional

```markdown
# PRD: <one-line title>

## 1. Problem Definition
Why do this: what is the current problem/gap, and to what degree it gets solved.

## 2. Scope Boundary
Do: explicitly listed.
Not do: explicitly listed — the "not do" half matters as much as the "do" half;
it prevents scope creep and misunderstanding.

## 3. Requirements and Scenarios
Each Requirement is one narrative paragraph covering the five questions:
who triggers it under what conditions / what the input looks like /
by what rule it is processed / what counts as failure and what happens then /
where the result goes.
Self-check after writing: an executor who never joined the discussion can
implement from this paragraph alone without guessing any business rule.

## 4. Rule Model
A decidable rule list: decision criteria (e.g. "title text exact equality,
no alias tolerance"), validation/trigger timing, failure semantics, boundary
definitions. Every rule must answer yes/no, with no room for subjective judgment.

## 5. Acceptance Criteria
List "how to judge pass/fail" item by item: each corresponds to one real
observable behavior, naming the observation point and the expected result.
Unobservable phrasings such as "works normally" or "good experience" are forbidden.
```

## Register: narrative, Gherkin forbidden

Scenarios default to narrative — one Requirement per paragraph, stating
condition, rule, failure, and a closed-loop example in one go.
One narrative paragraph carries the information of the five questions with
better readability and fewer lines than WHEN/THEN pairs.
Split into items only when truly enumerating orthogonal dimensions
(e.g. a permission matrix).

**Forbidden:** Gherkin-style `WHEN/THEN` pairs; vague adverbs hiding judgment
("handle appropriately", "retry when necessary"); mechanism commentary
("improved robustness", "optimized flow"); class names/function names/call chains
(implementation, not business); happy-path-only writing without failure semantics.

## Reference example (write at this density)

```markdown
## 3. Requirements and Scenarios

**PRD section completeness.** When a REQUIREMENT card is saved, the system checks
that the detail contains all five required sections (Problem Definition / Scope
Boundary / Requirements and Scenarios / Rule Model / Acceptance Criteria);
if any section is missing the save is rejected, the error message lists all
missing section names at once, and the original card content stays unchanged.
For example: the detail has four sections and only lacks "Acceptance Criteria" —
saving yields "missing section: Acceptance Criteria"; writing that section and
resubmitting passes. BUG-type cards skip this validation.
```

## Connection to other documents

- The PRD lands in the kanban card detail; on save of a REQUIREMENT card the
  system validates all five sections are present.
- The PRD is the sole requirement source of the Implementation Plan; every
  subtask and every contract case in the plan must trace back to some
  requirement or rule in the PRD. What the PRD does not say, the plan may not invent.
- The PRD's acceptance criteria (section 5) are the raw material of the plan's
  contract cases — the plan stage translates them into executable evidence
  collection cases; it does not redesign acceptance.

## Unload after use

After the PRD is finalized and saved into the kanban card, call unload_skill
to unload this skill. Reload when revising the PRD.
