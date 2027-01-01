# Spec: spec-to-tests, an agent that maps a spec's user stories to an exhaustive set of browser tests

Status: draft, being revised in a design interview that began on 2027-01-01. The body below is the first draft and is out of date where it differs from this list. Settled so far:

- The agent is responsible only for its own tests. It ignores Playwright tests that already exist.
- Exhaustive means every outcome of every decision at least once, not every combination.
- Behaviour the spec never mentions is left out. Challenging the spec is a separate process.
- The agent reads the whole spec and attaches each path to a user story.
- The agent identifies and describes the expected tests. Writing them is a separate process, done test-first as the app is built.
- In the evals, a model compares the agent's list with the right answers. There are no broken copies of an app.
- This spec covers the agent, its evals, and a script that reports spec coverage. Writing the tests stays outside it.
- The agent's output is a decision tree in JSON.
- An expected test gives a starting state, an action and a result with concrete values, and names no buttons or fields.
- Where the spec raises a case but not its result, the expected test is listed with its result marked as not stated.
- The tests are functional tests: browser tests where the user interface is involved, other kinds where it is not.
- The evals start with short invented sample specs, plus one real spec. Claude drafts each answer key and Ollie approves it.
- Each decision has one usual outcome that carries on to the next decision; every other outcome is taken once. Independent decisions therefore add tests and do not multiply them.
- A path whose results show both in the browser and elsewhere has two expected tests. Each expected test is marked browser or non-browser.
- The coverage script reads JUnit XML and reports two figures: expected tests written, and expected tests passing. Each test's title carries its expected test's id, written like `US1_T2`, because a pytest function name cannot hold a hyphen. Checked on 2027-01-01: Playwright, pytest, Pest and Vitest all write the title, id included, to JUnit XML. A skipped test also appears there, and does not count as written.
- When the spec changes, the agent updates the existing tree, keeps the ids of anything unchanged, and lists what it added and removed.
- An expected test matches the answer key when the case and the result are the same, whatever the wording. The right story and the right kind of test are scored separately. Each answer matches once.
- Ollie labels about 40 of the model grader's matches once. No score is relied on until the grader agrees with those labels at least 90% of the time.
- The real sample spec comes from the public repo `EarthlingOllie/rag-agent-studio`.

Terms are in `CONTEXT.md` beside this file.

## Problem Statement

A spec says what to build as user stories, but nothing says how many distinct behaviours those stories contain, or which of them a browser test checks. So I cannot answer "how well is this spec tested?". Code coverage does not answer it: it measures the code that was written, and a behaviour nobody built has no lines to miss.

Code has a measure for this. Cyclomatic complexity counts the independent pathways through a function, and so says how many tests are needed to take them all. A user story has pathways too, one for each way it can turn out, but nobody counts them.

An agent could find them, but an agent that misses a pathway also leaves it out of the total, so its own coverage figure would still read 100%. Its figure is worth nothing until its ability to find pathways is measured against a known answer.

## Solution

An agent, shipped as a skill, that takes a spec and works in two stages:

1. **Map.** It reads the spec and writes a path map: every user story, the decisions in it, and one path for each distinct way the story can turn out.
2. **Write.** It turns each path into one Playwright test, tagged with the path's id, and runs them against the app.

The result is a coverage report for the spec: how many paths it has, how many have an executable test, and how many of those pass.

The agent is measured with Inspect AI. Each sample is a test spec with a set of user stories, a small app that implements it, and a hidden answer key listing its paths. For each path in the key there is a copy of the app with only that path broken. If the agent's tests pass on the working app and fail on the broken copy, the agent found that path. Code decides this, with no model grader.

## Vocabulary

- **Decision**: a point in a user story where the spec allows more than one outcome. "The code is expired, or it is not" is one decision with two outcomes.
- **Path**: one route through a story, from its starting state to a result a user can see in the browser.
- **Path map**: the agent's list of stories, decisions, paths and gaps for one spec.
- **Spec complexity**: the number of paths in a spec, summed over its stories.
- **Spec coverage**: paths with an executable test, divided by all paths in the map.
- **Gap**: a decision the spec raises without saying what happens for one of its outcomes.
- **Answer key**: the paths and gaps of a test spec, written by hand and never shown to the agent.
- **Broken copy**: the sample's app with exactly one path in the answer key made to behave wrongly.

## What "exhaustive" means

Taken literally, the tests for a story never end: every input value and every combination is another one. Cyclomatic complexity avoids this by counting *independent* pathways, and this spec does the same.

**A story's tests are exhaustive when every outcome of every decision is taken by at least one path. Each path after the first branches off an earlier one at a single decision, and takes an outcome there that no earlier path took.**

Branching at one decision at a time matters: it stops two refusals being folded into one test, where the first would hide the second.

For a story whose decisions have k₁, k₂, … outcomes, the number of paths is:

> 1 + (k₁ − 1) + (k₂ − 1) + …

With yes/no decisions only, that is the number of decisions plus one, which is cyclomatic complexity.

**Worked example.** *As a customer, I want to apply a promo code to my basket, so that I pay less. Unknown codes and expired codes are each refused with a message. A code needs a basket of at least £20.*

| Path | Code known? | Expired? | Basket ≥ £20? | What the user sees |
|---|---|---|---|---|
| P1 | yes | no | yes | the discount is applied |
| P2 | **no** | | | "unknown code" message |
| P3 | yes | **yes** | | "expired code" message |
| P4 | yes | no | **no** | not stated by the spec |

Three yes/no decisions give four paths. P4's result is a gap: the spec sets the minimum but never says what the user sees below it.

Rules for counting:

- **Combinations** count only when the spec gives the combination its own result. That rule is then a decision in its own right.
- **Limits** add no extra paths, but the tests on either side use the value at the limit and the value just past it (£20.00 and £19.99 above).
- **Shared rules**, such as "every page needs sign-in", are counted once, under the story that states them.
- **Results with no sign in the browser**, such as a log entry, stay in the map marked `not_browser_testable` and get no test.
- **Gaps** stay in the map with the missing result named. The agent never invents one.

## User Stories

### Mapping a spec

1. As a spec author, I want to give the agent a spec and get back every path through each user story, so that I can see all the behaviour I have asked for.
2. As a spec author, I want each path to name its story, the outcomes it takes and the result a user sees, so that I can check it against the spec without reading test code.
3. As a spec author, I want each decision to quote the words of the spec it comes from, so that I can tell a real requirement from the agent's assumption.
4. As a spec author, I want a path count per story, so that I can spot a story that is too big and split it.
5. As a spec author, I want decisions with no stated result reported as gaps, so that I fix the spec before anyone builds the wrong thing.
6. As a spec author, I want paths that a browser cannot show marked as such, so that coverage is not blamed for tests that cannot exist.
7. As a spec author, I want the map written before the agent sees the app, so that it describes what I asked for and not what was built.

### Writing and running the tests

8. As a developer, I want one Playwright test per path, so that a failing test names one broken behaviour.
9. As a developer, I want each test tagged with its path id, so that I can go from a failure to the story and run one story's tests alone.
10. As a developer, I want each test to assert the result the path names, so that a test cannot pass by only clicking through.
11. As a developer, I want each test to set up its own state, so that the tests run in any order.
12. As a developer, I want a test that fails because the app disagrees with the spec left failing and reported, so that the agent never bends a test to match a bug.
13. As a developer, I want a path the agent could not turn into a test listed with the reason, so that nothing is dropped silently.

### Measuring coverage

14. As a spec author, I want the number of paths, paths with a test and passing tests, for the spec and per story, so that I can say how well the spec is tested.
15. As a spec author, I want coverage and pass rate reported as separate numbers, so that "no test exists" is never confused with "the test fails".
16. As a spec author, I want untested paths listed by name, so that the report tells me what to do next.

### Evaluating the agent

17. As the agent's maintainer, I want test specs whose paths are known in advance, so that there is a right answer to measure against.
18. As the agent's maintainer, I want to know what share of the known paths the agent found, so that I know how far to trust its coverage figure.
19. As the agent's maintainer, I want to know whether each found path was mapped to the right story, so that traceability is measured and not assumed.
20. As the agent's maintainer, I want tests that fail on the working app counted against the agent, so that it cannot score well by writing many bad tests.
21. As the agent's maintainer, I want tests that detect nothing counted, so that padding is visible.
22. As the agent's maintainer, I want test specs with planted gaps, so that I can measure whether the agent reports a gap or invents a result.
23. As the agent's maintainer, I want scoring done by code, so that two runs of the same output score the same.
24. As the agent's maintainer, I want the answer key and broken copies kept away from the agent, so that it cannot read the answer.
25. As the agent's maintainer, I want each sample run several times with its spread reported, so that I do not act on chance.
26. As the agent's maintainer, I want a frozen baseline and a comparison against it, so that I can tell whether a change to the skill helped.
27. As the agent's maintainer, I want a cost and time limit on every sample, so that a runaway sample cannot spend without bound.

## Implementation Decisions

### The agent

- A skill named `spec-to-tests` in this repo's skills plugin, under `skills/skills/`. It runs in Claude Code.
- It complements the existing `test-end-to-end` skill, which starts from a code diff. This one starts from a spec and never reads the app's source.
- **Input**: a path to a Markdown spec with user stories, and a base URL for the write stage. Without a URL it stops after the map, so a spec can be mapped before anything is built.
- **Stories without numbers** are numbered in the order they appear.
- **Output**, in a directory the caller names:
  - `path-map.json`, the map;
  - one Playwright test file per story;
  - `coverage.md`, the report.

**Path map.** One entry per story, for example:

```json
{
  "story": "US1",
  "decisions": [
    { "id": "D1", "question": "Is the code known?", "outcomes": ["yes", "no"],
      "source": "Unknown codes and expired codes are each refused with a message" }
  ],
  "paths": [
    { "id": "US1-P2", "takes": { "D1": "no" },
      "start": "a basket of £30", "action": "apply the code NOPE",
      "result": "an unknown-code message is shown", "status": "testable" }
  ]
}
```

- `status` is `testable`, `not_browser_testable` or `gap`.
- A script shipped with the skill checks the map before the write stage: every outcome is taken by some path, the path count matches the formula, and every quoted source is in the spec. The agent corrects the map until the check passes. This proves that the map is consistent, not that every decision was found. The evals measure that.
- The map is fixed once the write stage starts. If the app shows behaviour the spec does not mention, the agent reports it and adds no path for it.

**Tests.**

- One test per `testable` path, carrying the path id as a Playwright tag, such as `@US1-P2`.
- Elements are found by role, label or visible text, not by CSS selector.
- If a test fails, the agent may fix how the test reaches the result, never the result it expects.

**Coverage report.** Coverage counts every path in the map in its denominator, with gaps and `not_browser_testable` paths also shown as their own counts. That way a vague spec cannot score 100%.

### The evaluation

**One sample** holds:

- a test spec in Markdown, in the same shape as this repo's specs, which also states the labels and messages the app uses;
- a small web app that implements it;
- an answer key: each path with its story, and each planted gap with its story;
- one broken copy per browser-testable path in the key, built as a switch in the app.

**One run**:

1. The agent gets the spec alone and writes the map. The harness saves it.
2. The agent gets the app's URL and writes the tests. The app runs in a separate container, so its source, its switches and the answer key are out of reach.
3. After the agent finishes, the harness runs its tests twice on the working app. A test is *valid* if it passes both times.
4. The harness runs every valid test on every broken copy and records which tests fail on which copy.

**Scores**, per sample and run:

| Score | Meaning |
|---|---|
| **Paths found** (main score) | key paths whose broken copy fails at least one valid test, out of all browser-testable key paths |
| **Mapped correctly** | found paths where a test that detected it is tagged to the right story, out of paths found |
| **Valid tests** | valid tests, out of tests written |
| **Tests that detect nothing** | valid tests that fail on no broken copy |
| **Merged tests** | valid tests that fail on more than one broken copy, so one test is covering several paths |
| **Gaps found** | planted gaps reported under the right story, and the number of gaps reported where none was planted |
| **Count error** | paths in the agent's map minus paths in the key, per story |
| **Cost and time** | dollars, tokens and wall clock |

There is no combined score. A change to the skill is an improvement when paths found goes up and valid tests does not fall, both by more than the run-to-run spread.

**First test specs**

| # | Test spec | What it measures |
|---|---|---|
| 1 | Sign-in: one story, yes/no decisions only | the simplest case, and the cheapest |
| 2 | Promo codes and basket limits | limits, and decisions with more than two outcomes |
| 3 | Team invitations: several stories and two user roles | paths that depend on role or earlier state, and mapping to the right story |
| 4 | Booking form with planted gaps | reporting a gap instead of inventing a result |
| 5 | Settings page: stories with no decisions, and one result the browser cannot show | not padding, and marking what cannot be tested |

**Harness and runs**

- Python with Inspect AI, in Docker, reusing the patterns of the dispatch evals: pinned versions, scorecard file, compare command, epochs and frozen baseline. The code lives in `evals/spec-to-tests/` at the repo root, because it evaluates a skill and not the graph-orchestrator plugin.
- The skill is installed in the sandbox from the commit under test.
- The model is pinned and recorded in every scorecard. The first baseline uses `claude-opus-5-6`.
- 5 runs per sample for the baseline and 3 for routine runs, as in the dispatch evals.
- Cost and time limits are set per sample. Their values come from the spike.

**Order of work**

1. **Spike**: sample 1 end to end. Continue only if all of these hold: the agent runs in the sandbox with Playwright and a browser; its tests run again outside the agent's session; the app's source is out of its reach; a test fails on the right broken copy; and the cost of one run is known.
2. The skill, with its map check.
3. The scorers and sample 1.
4. Samples 2 to 5.
5. The baseline.

## Testing Decisions

- **Each sample is tested without a model.** Every sample ships a hand-written reference test for each browser-testable path in its key. Each must pass on the working app and fail on its own broken copy and no other. This proves that the key, the app and the broken copies agree before any money is spent.
- **Scorers** are pure functions over saved runs: a map, a list of tests and a table of results in, scores out. Saved cases include a perfect run, a missed path, a path mapped to the wrong story, a test that fails on the working app, a merged test and an invented result for a gap.
- **The map check** is tested with small hand-written maps: one that is complete, one with an outcome never taken, one with a wrong count and one with a quote that is not in the spec.
- **Answer keys** are written from the spec by the counting rules above, before the agent is run on that sample. A key is changed only when it breaks a counting rule, never because the agent disagreed with it, and a change makes earlier baselines for that sample void.

## Open decisions

Each has a working answer, used above.

| # | Question | Working answer | Alternative |
|---|---|---|---|
| 1 | What does "exhaustive" mean? | every outcome of every decision at least once | every combination of outcomes: finds faults that need two conditions together, but multiplies the tests per story |
| 2 | How is a found path recognised? | tests run against broken copies of an app | a model compares the agent's path list with the key: no apps to build, but the scoring is itself a judgement, and it never proves that the tests work |
| 3 | Does the agent see the app? | only after the map is fixed | never: the spec must then state every label, and no test is tried before delivery |
| 4 | Is the map reviewed by a person before tests are written? | no, both stages run through | stop for approval: catches mistakes early, but needs someone present |
| 5 | Does coverage include tests that already exist? | no, only tests this agent wrote | match existing tests to paths: more useful on an established project, and a second skill to measure |
| 6 | What score is good enough to rely on? | decided after the baseline | a target fixed now, before there is any evidence of what is reachable |

## Out of Scope

- Matching an existing test suite to a spec's paths.
- Tests below the browser: unit, API and integration tests.
- Visual, accessibility, performance and load testing.
- Rewriting the spec. The agent reports gaps and the author fixes them.
- Updating tests when a spec changes.
- Testing on more than one browser. The first version uses Chromium.

## Further Notes

- **The coverage figure depends on the paths-found score.** If the agent finds 80% of paths on the test specs, a report of 100% coverage on a real spec may hide paths it never saw. The report says so and quotes the latest baseline score.
- **The evals can miss a near hit.** If the agent lists a path but its test is invalid, the path counts as not found. Count error and valid tests, read together, suggest when this has happened; the saved map confirms it.
- **Small test specs are easier than real ones.** A good score here does not show that the agent copes with a spec of 40 stories. A larger sample is the natural next one once the first five are stable.
- This is the first evaluation of a skill in this repo, so it overlaps with "Skill evals" on `docs/roadmap.md` (rank 3). That item stays open for the other skills.
