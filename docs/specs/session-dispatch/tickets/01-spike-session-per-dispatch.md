# 01: Spike: one cloud session per dispatch

**What to build:** Recorded answers, from a real cloud session, to the questions a session-placed dispatch rests on: a dispatch run as its own cloud session (own container, own context) on a ticket branch, reporting back to the orchestrator session, which merges it into its integration branch. Ships nothing; the findings go in this ticket under a Findings heading.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

**Probe.** The orchestrator session pushes its integration branch, then creates two child sessions in one message with `create_session` (`source_revision` the integration branch, an `outcome_branch` each, `tags`, a `title` in the workflow-name form, the probe as `prompt`). Each child reports what it can see, commits one file, pushes its branch and sends its result to the parent with `send_message`. Child B also creates one trivial grandchild. The parent then lists its children, fetches and merges both branches, and sends one follow-up to child A.

- [x] Grouping: do `tags` and `title` passed at creation show on `get_session`; does `list_sessions(children: true)` return exactly the children; is the tag filter refused in-session (error text recorded)
- [x] Base hand-off: does the child's checkout hold a file committed on the integration branch minutes before
- [x] Plugin: does the child list the `graph-orchestrator:graph-orchestrator` skill and have the `Workflow` tool; does a trivial inline Workflow (no agents) return there
- [x] Hardware: hostname, `nproc`, memory and free disk of each child and the parent, and a fixed CPU benchmark timed in each while both children run; own container each, or shared
- [x] Result callback: does the child's `send_message` arrive in the parent as a turn; seconds from `create_session` to the callback; what the parent sees if it only reads `get_session`
- [x] Branch hand-off: does the child's push land on its `outcome_branch`; do both branches merge into the integration branch
- [x] Follow-up: does a `send_message` to a finished child get an answer that shows its context intact (the session analogue of `resumeFromRunId`)
- [x] Nesting: can a child create a session; the `lineage` depth and limit each level reports
- [x] Concurrent-session cap: recorded if met; else "not met at N"
- [ ] How tags display in the app (human step)
- [x] A one-line recommendation: build a session placement for code dispatches, or stop and record why on the roadmap

## Findings (2026-11-28)

Run from cloud session `session_016jSC3gSK4fcu2MQpPYoqXX` (the parent; lineage depth 0) at integration commit 2eb593c. Children: A `session_016jSC3fYWbEjaVCyRbDHLGX`, B `session_016jSC3hMS9rYZc8zF6Ex5EJ`, grandchild (created by B) `session_016jSC3h6R1XvwTUbgMz9aLH`. Each child's own record is in `docs/specs/session-dispatch/spike/child-a.txt` and `child-b.txt`, merged from their branches. Children's figures are their own reports unless a parent-side source is named.

| # | Item | Verdict | Evidence |
|---|------|---------|----------|
| 1 | Grouping | pass, with one refusal | `create_session` returned `tags`, `title` and `parent_session_id` on both records; the server added the tag `config:session-created`. `list_sessions(children: true)` returned both children, with `status_bucket`. `list_sessions(tags: [...])` in-session: `tags filter is not currently available`. So the orchestrator finds its dispatches by `children: true`; tags are labels for people |
| 2 | Base hand-off | pass | Both children had the ticket file and `git log -1` = 2eb593c, pushed about 40 s before they were created. The child's checkout is on the source branch, not its `outcome_branch`: B's Stop hook reported unpushed commits on the source branch until B switched to its own |
| 3 | Plugin | **fail** for the skill, pass for the tool | Neither child lists `graph-orchestrator:graph-orchestrator` (A listed only `anthropic-skills:*` and `session-start-hook`); `$CLAUDE_PLUGIN_ROOT` empty; `~/.claude/plugins/synced/` holds one account directory, contents not read. Both have the `Workflow` tool, and A's inline workflow returned `{"ok":true}` (run `wf_2351b17d-c0b`). `graph-orchestrator/.claude-plugin/plugin.json` is in the checkout, but only because this repository is the plugin's own |
| 4 | Hardware | pass | Three distinct boot ids (parent `4da07a06…`, A `7c14e49a…`, B `dfc2c9f8…`): a machine each, every one 4 cores, 15.7 GB, 61 GB free. The 4-process benchmark took 3.6 s in the parent, 4.4 s in A and 3.0 s in B while all three ran; the spread is run-to-run noise on one sample each, not measured contention |
| 5 | Result callback | pass (2 of 2, plus the grandchild's) | Each `send_message` arrived in the parent as a notification turn. Create to callback queued: A 35 s (19:47:55 to 19:48:30), B 41 s (19:47:58 to 19:48:39); first command ran 8 to 10 s after creation (`warm_spare_claimed: true` on B's result event). Without the callback, `get_session` still shows `status_bucket: COMPLETED` and a `post_turn_summary`, and `list_events(kinds: ["result"])` the final text, so a fallback check can read the outcome |
| 6 | Branch hand-off | pass | A pushed 7248957 to `claude/spike-session-dispatch-a`, B pushed 4b21606 to `claude/spike-session-dispatch-b`; the parent fetched both and merged them in one merge (52b9ce0), no conflict (different files) |
| 7 | Follow-up | pass | A follow-up `send_message` to the finished A was answered in about 20 s with the word given only in its first prompt (`MARMALADE-A`): context intact, same container (`worker_epoch: 1`) |
| 8 | Nesting | pass | B has `create_session`; its grandchild reported `lineage {"depth":2,"limit":8}` and replied to B, which forwarded it. Children report depth 1, limit 8. So seven levels below a root, by the reported limit; the limit itself was not met |
| 9 | Concurrent-session cap | not met at 3 | Parent plus two children running at once, then a grandchild; no refusal. The cap is unknown |
| 10 | Tags in the app | open (human step) | Not visible from a session |

**Cost.** From each session's `usage` (`get_session`, `list_events`): A $1.49, B $1.49, grandchild (no repository) $0.38, all on the session model. The work was a handful of commands; almost all of it is the fixed opening context (about 70,000 cache-write tokens with a repository, 20,000 without), paid once per session. So a session dispatch has a floor of about $1.40 on the session model before it does anything; a cheaper `model` on `create_session` lowers it.

**Other observations.**
- Children start with `memory_mode: READ_ONLY` and inherit the parent's permission mode (`auto`).
- The parent's first push after the merge printed `Cannot update this protected ref` yet the branch head on the remote matched (52b9ce0); cause not established.

**What the plugin gap means.** A child cannot be told "run `/graph-orchestrator`": the skill is not there. Two routes, neither tried:
1. The child launches the engine without the skill: it has `Workflow`, and a `scriptPath` inside its checkout is readable. That works where the repository carries `workflows/dispatch.js` (here) or the parent ships the bundle with the dispatch. Enough for a leaf dispatch (one topology, one result); a sub-orchestrator would also need SKILL.md and the catalog as files it is pointed at.
2. The plugin is made available to created sessions by configuration (the environment, or how the plugin is enabled for the account). Not known whether such a setting exists; `create_session` has no plugin parameter.

**Recommendation: build, leaf dispatches first.** Isolation, callback, branch hand-off, follow-up and nesting all work, and a dispatch is back in under a minute of overhead. Build a session placement for code-changing dispatches in which the child runs `dispatch.js` from its checkout by `scriptPath` and returns the dispatch result by `send_message`, with `get_session` as the fallback read. Keep read-only dispatches in-session: the per-session floor costs more than they do. Settle the plugin question (route 2) before any sub-orchestrator work, and state the outcome branch switch in the child's prompt.

## Left behind

Remote branches `claude/spike-session-dispatch-a` and `claude/spike-session-dispatch-b` (merged; safe to delete), and three idle sessions (ids above), not archived.
