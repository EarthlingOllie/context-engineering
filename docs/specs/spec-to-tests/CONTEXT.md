# Spec to Tests

An agent that reads a spec and lists the browser tests its user stories call for, so that the spec can be executed and its coverage measured.

## Language

**Decision**:
A point in a user story where the spec allows more than one outcome.
_Avoid_: Branch, condition, decision point

**Path**:
One route through a user story, from its starting state to its result, that differs from the story's other paths in the outcome of a decision.
_Avoid_: Scenario, case, flow, pathway

**Exhaustive**:
Every outcome of every decision in the spec is taken by at least one path. It does not mean every combination of outcomes, nor behaviour the spec never mentions.
_Avoid_: Complete, full

**Expected Test**:
The description of the one browser test that a path calls for. It exists before, and separately from, the Playwright code that carries it out.
_Avoid_: Test case, test stub, test (on its own)
