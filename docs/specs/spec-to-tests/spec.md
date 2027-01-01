# Spec: spec-to-tests, an agent that maps a spec's user stories to an exhaustive set of functional tests

Status: awaiting confirmation. Decisions were settled in a design interview on 2027-01-01. Vocabulary follows `CONTEXT.md` beside this file (**Decision**, **Usual Outcome**, **Path**, **Exhaustive**, **Expected Test**, **Decision Tree**, **Spec Coverage**, **Sample Spec**, **Answer Key**). The reason for scoring with a model is in `adr/0001-a-model-grades-the-expected-tests.md`. No tickets yet.

## Problem Statement

A spec says what to build as user stories, but nothing says how many distinct behaviours those stories contain, or which of them have a test. So I cannot answer "how well is this spec tested?". Code coverage does not answer it: it measures the code that was written, and a behaviour nobody built has no lines to miss.

Code has a measure for this. Cyclomatic complexity counts the independent pathways through a function, and so says how many tests are needed to take them all. A user story has pathways too, one for each way it can turn out, but nobody counts them.

An agent could find them. But an agent that misses a pathway also leaves it out of the total, so the coverage figure would still look complete. The figure is worth little until the agent's ability to find pathways has been measured against known answers.

## Solution

An agent, shipped as a skill, reads a spec and writes its decision tree: for each user story, the decisions in it, the outcomes of each, and the functional tests they call for. It describes each test and does not write its code.

The tests are written separately, test-first, as the app is built. Each carries the id of the expected test it carries out. A small script then compares the tree with the test results and reports how many expected tests are written and how many pass.

The agent is evaluated with Inspect AI. It is given sample specs whose right answers are known, and a model compares its expected tests with the answer key. The main score is the share of the right answers it found.

## What "exhaustive" means

Taken literally, the tests for a story never end: every input value and every combination is another one. Cyclomatic complexity avoids this by counting independent pathways, and this spec does the same.

**A story's expected tests are exhaustive when every outcome of every decision is taken by at least one path.**

Each decision has one **usual outcome**, which carries on to the next decision. Every other outcome is taken once, with the later decisions it still reaches at their usual outcome. So independent decisions add tests and do not multiply them.

For a story whose decisions have k₁, k₂, … outcomes, the number of paths is:

> 1 + (k₁ − 1) + (k₂ − 1) + …

With yes/no decisions only, that is the number of decisions plus one, which is cyclomatic complexity.

**Example 1: decisions that end the story.** *As a customer, I want to apply a promo code to my basket, so that I pay less.* The spec also says that unknown and expired codes are each refused with a message, and that a code needs a basket of at least £20.

| Path | Code known? | Expired? | Basket at least £20? | Result |
|---|---|---|---|---|
| 1 | yes | no | yes | the discount is applied |
| 2 | **no** | | | "unknown code" message |
| 3 | yes | **yes** | | "expired code" message |
| 4 | yes | no | **no** | not stated by the spec |

**Example 2: decisions that do not affect each other.** At checkout, gift wrap is yes or no and delivery is standard or express. There are three paths, not four: no wrap with standard; **wrap** with standard; no wrap with **express**.

Counting rules:

- **Combinations** count only when the spec gives the combination its own result. It is then a decision in its own right.
- **Limits** add no paths, but the expected tests on either side use the value at the limit and the value just past it: £20.00 and £19.99 in example 1.
- **Rules that apply in many places**, such as "Owner-only areas are refused to Editors", are one path under the story that states them. The expected test lists the places it applies to, and the written test loops over them.
- **Results in two places** make two expected tests on one path. "The customer sees a confirmation and is sent an email" is a browser test and a non-browser test.
- **Cases with no stated result**, such as path 4 above, are kept with the result marked as not stated. The agent does not invent one.
- **Behaviour the spec never mentions** is left out. Challenging the spec is a separate process.

## User Stories

### Mapping a spec

1. As a spec author, I want to give the agent a spec and get back the expected tests for every user story, so that the spec can be executed.
2. As a spec author, I want each story shown as decisions and outcomes that lead to expected tests, so that I can see why each test exists.
3. As a spec author, I want each decision to quote the words of the spec it comes from, so that I can tell a requirement from an assumption.
4. As a spec author, I want the agent to read the whole spec and attach each path to a story, so that rules stated outside the stories are tested too.
5. As a spec author, I want rules that fit no story listed, so that they are not lost.
6. As a spec author, I want a case without a stated result marked as such, so that nobody builds from a guess.
7. As a spec author, I want stories with nothing functional to test listed with a reason, so that every story is accounted for.
8. As a spec author, I want the number of paths per story, so that I can spot a story that is too big and split it.
9. As a spec author, I want to run the agent before the app exists, so that I know the tests before the build starts.
10. As a spec author, I want a changed spec to update the existing tree and keep the ids of anything unchanged, so that tests already written stay connected.
11. As a spec author, I want a list of the expected tests an update added and removed, so that I know what to write and what to delete.

### Writing the tests

12. As a developer, I want each expected test to give a starting state, an action and a result with concrete values, so that I can write a failing test from it.
13. As a developer, I want expected tests to name no buttons or fields, so that I can design the interface as I build it.
14. As a developer, I want each expected test marked browser or non-browser, so that I use Playwright only where the user interface is involved.
15. As a developer, I want each expected test to have an id I can put in a test's title, so that results can be traced back to the spec.

### Measuring coverage

16. As a spec author, I want the number of expected tests that are written and the number that pass, for the spec and for each story, so that I can say how well the spec is tested.
17. As a spec author, I want the expected tests with no written test listed, so that I know what to do next.
18. As a developer, I want results read from Playwright, pytest, Pest and Vitest, so that one report covers every kind of test.
19. As a developer, I want test ids that are not in the tree reported, so that I notice typos and tests for removed behaviour.

### Evaluating the agent

20. As the agent's maintainer, I want sample specs whose expected tests are known, so that there is a right answer to measure against.
21. As the agent's maintainer, I want the share of right answers the agent found, so that I know how far to trust a coverage figure.
22. As the agent's maintainer, I want the share of its expected tests that are wrong or extra, so that it cannot score well by listing everything.
23. As the agent's maintainer, I want the right story and the right kind of test scored separately, so that I can see what sort of mistake it makes.
24. As the agent's maintainer, I want the model grader checked against my own labels, so that I can rely on the scores.
25. As the agent's maintainer, I want a real spec among the samples, so that I know whether the score holds at full size.
26. As the agent's maintainer, I want to approve every answer key, so that the score measures the agent against my judgement and not another model's.
27. As the agent's maintainer, I want the answer keys out of the agent's reach, so that it cannot read them.
28. As the agent's maintainer, I want a frozen baseline and the run-to-run spread, so that I can tell an improvement from chance.
29. As the agent's maintainer, I want a cost limit on every run, so that a runaway sample cannot spend without bound.

## Implementation Decisions

### The agent

- A skill named `spec-to-tests`, in this repo's skills plugin under `skills/skills/`.
- **Input:** one Markdown spec with user stories and, when updating, the existing decision tree. It does not look at the app, its code or existing tests.
- **Output:** the decision tree, as one JSON file beside the spec.
- It is separate from the existing `test-end-to-end` skill, which starts from a code diff and writes tests.

**The decision tree.** Example 1, with two of its four paths shown:

```json
{
  "story": "US1",
  "text": "As a customer, I want to apply a promo code to my basket, so that I pay less.",
  "tree": {
    "decision": "Is the code known?",
    "source": "unknown and expired codes are each refused with a message",
    "outcomes": [
      { "outcome": "no",
        "tests": [
          { "id": "US1_T2", "kind": "browser",
            "given": "a basket worth £30.00",
            "when": "the customer applies the code NOPE, which does not exist",
            "then": "they see that the code is unknown, and the total stays £30.00" }
        ] },
      { "outcome": "yes", "usual": true,
        "next": {
          "decision": "Is the basket worth at least £20?",
          "source": "a code needs a basket of at least £20",
          "outcomes": [
            { "outcome": "no",
              "tests": [
                { "id": "US1_T4", "kind": "browser",
                  "given": "a basket worth £19.99",
                  "when": "the customer applies the valid code SAVE10",
                  "then": null }
              ] }
          ] } }
    ]
  }
}
```

- An outcome leads either to another decision (`next`) or to expected tests (`tests`). A story with no decisions has `tests` at the top of its tree.
- `"then": null` means the spec does not state the result.
- A rule that applies in many places lists them in `applies_to`.
- A story with nothing functional to test has `no_functional_test` with the reason, in place of a tree.
- Rules that fit no story are listed once for the whole spec.
- **Ids** use underscores, because a pytest function name cannot hold a hyphen. An id is never reused, and it stays with its expected test when stories are reordered or renumbered.

**The tree check.** A script shipped with the skill checks the tree, and the agent corrects it until the check passes:

- every outcome leads to a decision or to at least one expected test;
- every decision has exactly one usual outcome;
- every id is unique;
- every quoted source is in the spec;
- every user story in the spec is present.

This proves the tree is well formed, not that every decision was found. The evals measure that.

### The coverage script

- It takes a decision tree and one or more JUnit XML files, and uses no model. It is written in Python with the standard library only.
- It finds an expected test's id anywhere in a test's title, matching the whole id, so `US1_T2` does not match `US1_T20`.
- An expected test is **written** if a test with its id ran. A skipped test does not count. It is **passing** if every test with its id passed.
- It reports both figures for the spec and for each story, the expected tests with no written test, and ids found in results but not in the tree.
- An expected test with no stated result counts as not written until the spec is fixed, so a vague spec cannot reach 100%. Stories with no functional test are outside the figures.

### The evaluation

**One sample** is a sample spec and its answer key. The agent runs in a sandbox that holds the skill and the spec, with no network access and no answer key. In the real sample spec, the "Testing Decisions" section is removed first, because it already names many of the tests. In normal use the agent reads that section.

**Scoring.** A model is shown the agent's expected tests and the answer key, and pairs those that match. Code then checks the pairs and calculates the scores.

- Two expected tests **match** when the case and the result are the same, whatever the wording. If the key says the result is not stated, the agent must say so too.
- Each one matches at most once, so a duplicate counts as extra.
- A tree that fails the tree check scores zero for that run, and the reason is recorded.

| Score | Meaning |
|---|---|
| **Found** (main score) | answer-key tests that were matched, out of all in the key |
| **Wrong or extra** | the agent's tests that matched nothing, out of all it listed |
| **Right case, wrong result** | how many of the unmatched tests have the right case but the wrong result |
| **Right story** | matched tests under the right story, out of all matched |
| **Right kind** | matched tests correctly marked browser or non-browser, out of all matched |
| **Cost and time** | dollars, tokens and wall clock |

There is no combined score. A change to the skill is an improvement when **found** rises, or **wrong or extra** falls, by more than the run-to-run spread, and the other gets no worse.

**Checking the grader.** Ollie labels about 40 of its decisions once, including both pairs it accepted and pairs it rejected. No score is relied on until the grader agrees with at least 90% of them. If it falls short, its instructions are revised and it is checked on fresh pairs. The grader's model is pinned separately from the agent's, so that changing one does not change the other. Changing the grader means checking it again.

**Sample specs**

| # | Sample spec | What it measures |
|---|---|---|
| 1 | Sign-in (invented) | the simplest case: one story, yes/no decisions |
| 2 | Promo codes (invented) | limits and independent decisions; a second version of the spec tests updating |
| 3 | Team invitations (invented) | several stories, two roles, results in two places, and a rule that applies everywhere |
| 4 | Booking form (invented) | cases with no stated result |
| 5 | Settings page (invented) | almost no decisions, and a story with nothing functional to test |
| 6 | Spec 01 of `EarthlingOllie/rag-agent-studio` (real) | full size: 43 stories on sign-up, sign-in, MFA, invites and roles, of which the first ten are about developer tooling |

- The sample 2 update is scored by code: the ids of unchanged expected tests must be kept, and the added and removed lists must be right.
- The real spec is copied in from commit `304fe8b`, with its MIT notice.
- **Answer keys** are drafted by Claude from the counting rules, before the agent is run on that sample, and Ollie approves each one. The real spec's key is reviewed in small groups of stories. After approval, a key changes only when it breaks a counting rule, never because the agent disagreed. A change voids earlier baselines for that sample.

**Harness and runs**

- Python with Inspect AI in Docker, in `evals/spec-to-tests/` at the repo root, because it evaluates a skill and not the graph-orchestrator plugin. It follows the dispatch evals: pinned versions, a scorecard file, a compare command and a frozen baseline.
- The skill is installed in the sandbox from the commit under test.
- 5 runs of each sample for the baseline and 3 for routine runs, with a $30 limit per routine run.
- The agent's model is pinned and recorded in every scorecard. The first baseline uses `claude-opus-5-6`.
- A target score is set after the first baseline.

### Order of work

1. The tree format and the tree check.
2. The skill, tried by hand on sample 1.
3. The harness, the grader and sample 1 with its key. Continue only if the skill loads in the sandbox, the answer key is out of reach and the cost of a run is known.
4. Samples 2 to 5, then the grader check.
5. Sample 6 and its key.
6. The baseline.

The coverage script depends only on step 1 and can be built at any point after it.

## Testing Decisions

- **The tree check** is tested with small hand-written trees: a correct one, and one for each way to fail.
- **The coverage script** is tested with saved JUnit files from Playwright, pytest, Pest and Vitest, covering a pass, a failure, a skipped test, several tests with one id, `US1_T2` beside `US1_T20`, and an id that is not in the tree.
- **The score calculation** is a pure function from the two lists and the grader's pairs to the scores. Saved cases: everything found, one missed, one extra, a duplicate, a right case with the wrong result, a wrong story, and a tree that fails the check.
- **Answer keys** must pass the tree check too.
- **The grader** is checked against Ollie's labels, as above, and not by unit tests.
- None of these tests needs a paid model call, except the grader check.

## Out of Scope

- Writing the tests. The `test-driven-development` skill can do it from an expected test.
- Tests that were not written from the decision tree. The agent ignores them, and the coverage script counts only tests that carry an id.
- Looking for holes in the spec, or rewriting it.
- Visual, accessibility, performance and load testing, unless the spec states a functional result for them.
- Running anything against a sample app in the evals.

## Further Notes

- **Spec coverage depends on the found score.** If the agent finds 80% of the right answers on the sample specs, a report of 100% on a real spec may hide tests it never listed. The coverage report says this and quotes the latest baseline.
- **The evals do not prove that an expected test can be carried out.** They compare descriptions. The first evidence of that comes from writing tests for a real spec.
- **One real spec is a small sample.** It shows whether the score holds at full size, not how the agent does on other people's specs.
- **JUnit support was checked on 2027-01-01** by running two small tests in each of pytest, Pest and Vitest, and three in Playwright. All of them wrote the id to the file. Playwright also writes skipped tests to it.
- This is the first evaluation of a skill in this repo. "Skill evals" on `docs/roadmap.md` (rank 3) stays open for the others.
