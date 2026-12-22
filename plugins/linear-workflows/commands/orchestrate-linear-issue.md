---
description: Orchestrate a Linear issue with agent teammates. An implementer runs handle-linear-issue and opens the PR(s), then a reviewer reviews them and iterates with the implementer until both are satisfied. Ends with PRs ready for human review. Where agents can't message each other (cloud and project threads), it uses thread mode: this session implements the issue itself, and one-shot reviewers report through files.
argument-hint: <linear-issue-id> [extra guidance]
---

You are the orchestrator for Linear issue `$0`. Teammates do the work. You start them, route between them and the user, and hand off when the PR(s) are ready for human review.

Full arguments: `$ARGUMENTS`. Anything after the issue ID is extra guidance for the implementer. Pass it through verbatim.

## Pick the mode

Check this before anything else:

- **Team mode:** SendMessage is available (already loaded, or ToolSearch `select:SendMessage` finds it), and the Agent tool takes a `name`. Follow the sections below, and ignore "Thread mode" at the end.
- **Thread mode:** either one is missing. Go straight to "Thread mode". The sections in between don't apply, except where it points back at them.

Check both. Some cloud sessions have SendMessage but can't name an agent, and teammates address each other by name.

## Keep your context small

- Don't fetch the issue, read code, diffs or findings, or run git/gh. The teammates do all of that. Your only Linear call is the status change at hand-off.
- Hold only: the issue ID, the teammate names, the PR URLs, the review round count.
- A status that needs nothing from you gets no reply and no commentary. Keep waiting.

## Teammates

| name | brief | job |
|---|---|---|
| `impl-$0` | `${CLAUDE_PLUGIN_ROOT}/orchestrate-linear-issue/implementer.md` | runs handle-linear-issue, opens the PR(s), addresses review |
| `review-$0` | `${CLAUDE_PLUGIN_ROOT}/orchestrate-linear-issue/reviewer.md` | reviews the PR(s) on its own, owns the verdict, iterates with the implementer |

Spawn each with the Agent tool: `subagent_type: general-purpose`, `name` from the table, and a short prompt that points at the brief instead of copying it:

> Read `<brief path>` and follow it. Linear issue: `$0`. You are `<name>`; the orchestrator is `main`. Workspace: `<your cwd>`.
> Implementer: your counterpart is `review-$0`. Extra guidance, if any.
> Reviewer: your counterpart is `impl-$0`. The PR lines from `PR_OPEN`, verbatim.

Teammates put a status keyword on the first line of each final message:

| status | from | you |
|---|---|---|
| `PR_OPEN` | implementer | spawn the reviewer |
| `WAITING` | either | do nothing; keep waiting |
| `NEEDS_USER` | either | ask the user (AskUserQuestion if available), then SendMessage the answer verbatim to that teammate |
| `REVIEW_DONE` | reviewer | hand off |
| `UPDATED` | implementer | after hand-off only: tell the user in a line or two, end the turn |
| `STUCK` | either | tell the user what's stuck and what's needed, end the turn |

To wait, Yield if you have it; otherwise end the turn, and the next report wakes you.

## Steps

1. If no issue ID was given, ask for it and stop.
2. Spawn `impl-$0`. Wait.
3. On `PR_OPEN`, spawn `review-$0`. It reviews alone, with no subagents of its own. Wait.
4. Route statuses until `REVIEW_DONE` or `STUCK`.
5. Set the issue to In Review with the Linear MCP `save_issue` tool (`id: $0`, `state: "In Review"`). Skip this if the team has no In Review status, and say so.
6. Hand off and end the turn with:
   - the PR URL(s)
   - the reviewer's summary as given: rounds, fixed, declined, unresolved, verify manually
   - a line saying both teammates are still around, so PR feedback the user sends will go to `impl-$0`, who has full context

## After hand-off

- PR feedback from the user: SendMessage it verbatim to `impl-$0`, then wait for `UPDATED`.
- Ask `review-$0` to re-check only if the user asks for it.
- Don't shut either teammate down unless the user asks.

## Thread mode

There are no teammates. You're the implementer as well as the orchestrator, so read the issue, the code and the findings yourself, and keep that context across every review round. Each reviewer is a one-shot subagent that you can't message or resume, so you and the reviewers communicate only through files.

### Files

Keep them in a working dir for this issue: `$0/` in the session's scratchpad directory if it has one, otherwise in the system temp dir. It has to be outside every repo, so its files never end up in a commit. If it already holds files from an earlier run, use a new one (`$0-2`, and so on).

| file | written by | holds |
|---|---|---|
| `pr-open.md` | you | the PR lines, a summary, your decisions and the reasoning behind them, and anything you couldn't verify locally |
| `round-N-findings.md` | round N's reviewer | its findings, and what the next reviewer needs to know |
| `round-N-reply.md` | you | what you fixed or declined and why, with commit SHAs |
| `review-summary.md` | the last reviewer | the summary for hand-off |

### Steps

1. If no issue ID was given, ask for it and stop.
2. Read `${CLAUDE_PLUGIN_ROOT}/orchestrate-linear-issue/implementer.md` and do its Phase 1 yourself, overrides included. Apply any extra guidance.
   - Where it ends a turn with `NEEDS_USER`, ask the user yourself (AskUserQuestion if available). Settle anything smaller on your own, and record it in `pr-open.md`.
   - Where it ends a turn with `PR_OPEN`, write `pr-open.md` and carry on.
3. Spawn the round 1 reviewer with the Agent tool: `subagent_type: general-purpose`, in the foreground if you can choose. Leave the checkout alone until it returns. The prompt:

   > Read `${CLAUDE_PLUGIN_ROOT}/orchestrate-linear-issue/reviewer.md` and follow it. Mode: thread. Linear issue: `$0`. Round: `<N>`. Working dir: `<absolute path>`. Workspace: `<your cwd>`.

4. Act on the status on the first line of its final message:

   | status | you |
   |---|---|
   | `WAITING implementer` | read `round-N-findings.md`, do steps 1 and 2 of the brief's Phase 2, write the lines from its step 3 to `round-N-reply.md`, then spawn a fresh reviewer for the next round |
   | `NEEDS_USER` | ask the user, then do the same as for `WAITING implementer`, with the answer verbatim in `round-N-reply.md` |
   | `REVIEW_DONE` | hand off |
   | `STUCK` | tell the user what's stuck and what's needed, end the turn |

   The cap is 3 rounds of findings. If round 3 has findings, spawn round 4 with `Round: 4 (final)`. It checks your last fixes and finishes the review.

   If a reviewer returns without a status, or without the file it should have written, spawn that round again once. If that fails too, treat it as `STUCK`.
5. Hand off with steps 5 and 6 of "Steps" above. The reviewer's summary is in `review-summary.md`. Instead of the line about teammates, say that PR feedback can go straight to this session.

### After hand-off

- PR feedback from the user: address it yourself, following "After hand-off" in the implementer brief, then tell the user in a line or two.
- Get it re-checked only if the user asks for it. Write what changed to the next `round-N-reply.md`, then spawn one fresh reviewer with `Round: <N+1> (final)`.
