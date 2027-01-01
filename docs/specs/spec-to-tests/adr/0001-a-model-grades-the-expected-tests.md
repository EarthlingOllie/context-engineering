---
status: proposed
---
# A model grades the agent's expected tests against the answer key

The dispatch evals in this repo score with code and use no model grader. These evals use one: a model decides which of the agent's expected tests match the answer key, and code calculates the scores from its pairs. The agent describes tests and does not write them, so there is nothing to run, and two descriptions of the same test rarely share their wording.

The alternative was to have the agent write the tests and run them against copies of a sample app, each with one path broken. Code could then score it. It was rejected because writing tests is a separate process, it needs an app for every sample spec, and a path the agent found but tested badly would look the same as one it missed.

## Consequences

- The scores are only as good as the grader, so no score is relied on until the grader agrees with at least 90% of about 40 decisions labelled by Ollie. Changing the grader means checking it again.
- The evals do not show that an expected test can be carried out.
