# Spec to Tests

An agent that reads a spec and lists the functional tests its user stories call for, so that the spec can be executed and its coverage measured.

## Language

**Decision**:
A point in a user story where the spec allows more than one outcome.
_Avoid_: Branch, condition, decision point

**Usual Outcome**:
The one outcome of a decision that carries on to the story's next decision. Every other outcome is taken once, with the later decisions it still reaches at their usual outcome.
_Avoid_: Happy path, default

**Path**:
One route through a user story, from its starting state to its result, that differs from the story's other paths in the outcome of a decision.
_Avoid_: Scenario, case, flow, pathway

**Exhaustive**:
Every outcome of every decision in the spec is taken by at least one path. It does not mean every combination of outcomes, nor behaviour the spec never mentions.
_Avoid_: Complete, full

**Expected Test**:
The description of a functional test that a path calls for: a starting state, an action and a result. It is a browser test where the user interface is involved and another kind of test where it is not. A path with results in both places has one of each. It exists before, and separately from, the code that carries it out.
_Avoid_: Test case, test stub, test (on its own)

**Decision Tree**:
The agent's output for one spec: each user story's decisions, the outcomes of each, and the expected tests they lead to.
_Avoid_: Path map, test list, test plan

**Spec Coverage**:
The share of a spec's expected tests that have been written. How many of those pass is a separate figure.
_Avoid_: Test coverage, code coverage

**Sample Spec**:
A spec used to evaluate the agent, whose right answers are known in advance.
_Avoid_: Test spec (also the usual name for a Playwright file), fixture

**Answer Key**:
The right decision tree for a sample spec, approved by a person and never shown to the agent.
_Avoid_: Ground truth, golden set
