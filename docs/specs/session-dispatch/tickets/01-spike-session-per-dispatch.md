# 01: Spike: one cloud session per dispatch

**What to build:** Recorded answers, from a real cloud session, to the questions a session-placed dispatch rests on: a dispatch run as its own cloud session (own container, own context) on a ticket branch, reporting back to the orchestrator session, which merges it into its integration branch. Ships nothing; the findings go in this ticket under a Findings heading.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

**Probe.** The orchestrator session pushes its integration branch, then creates two child sessions in one message with `create_session` (`source_revision` the integration branch, an `outcome_branch` each, `tags`, a `title` in the workflow-name form, the probe as `prompt`). Each child reports what it can see, commits one file, pushes its branch and sends its result to the parent with `send_message`. Child B also creates one trivial grandchild. The parent then lists its children, fetches and merges both branches, and sends one follow-up to child A.

- [ ] Grouping: do `tags` and `title` passed at creation show on `get_session`; does `list_sessions(children: true)` return exactly the children; is the tag filter refused in-session (error text recorded)
- [ ] Base hand-off: does the child's checkout hold a file committed on the integration branch minutes before
- [ ] Plugin: does the child list the `graph-orchestrator:graph-orchestrator` skill and have the `Workflow` tool; does a trivial inline Workflow (no agents) return there
- [ ] Hardware: hostname, `nproc`, memory and free disk of each child and the parent, and a fixed CPU benchmark timed in each while both children run; own container each, or shared
- [ ] Result callback: does the child's `send_message` arrive in the parent as a turn; seconds from `create_session` to the callback; what the parent sees if it only reads `get_session`
- [ ] Branch hand-off: does the child's push land on its `outcome_branch`; do both branches merge into the integration branch
- [ ] Follow-up: does a `send_message` to a finished child get an answer that shows its context intact (the session analogue of `resumeFromRunId`)
- [ ] Nesting: can a child create a session; the `lineage` depth and limit each level reports
- [ ] Concurrent-session cap: recorded if met; else "not met at N"
- [ ] How tags display in the app (human step)
- [ ] A one-line recommendation: build a session placement for code dispatches, or stop and record why on the roadmap

## Findings

Not yet run.
