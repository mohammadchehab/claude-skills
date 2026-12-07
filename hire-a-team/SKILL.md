---
name: hire-a-team
description: Use when the user says "hire a team", "hire a herdr team", "get a team on this" or similar. Staffs the task with independent Claude Code sessions, each in its own named herdr tab in the current space. Not Agent-tool subagents and not `hc run` children.
---

# Hire a team

"Hire a team" means **independent peer sessions the user can see and talk to**: one Claude Code per role, each in its
own herdr tab. Never use the Agent tool, Workflow, or `hc run` (those make children that die with you).

## Steps

1. **Brief first.** Gather what the team needs (the user's files, CV, repo, goal) and write one shared
   `BRIEF.md` in the working folder: goal, context, hard rules (e.g. read-only, no outward actions),
   tools to use, and the exact output file per member (`results/<role>.md`). Members read it; keep the per-tab task short.
2. **Split the work** into 3-5 non-overlapping slices (by region, area, component...). One member per slice.
3. **Find the space:** `herdr-app ls`, use the `id` of the space you're in (the one holding `$HC_TERMINAL_ID`).
4. **Open one tab per member**, without moving the user:

```sh
herdr-app do tab.new --space <space-id> --name "<team>-<role>" --folder "<workdir>" \
  --argv '["claude","--dangerously-skip-permissions"]' \
  --task "You are the <role> on a <team> team. Read <workdir>/BRIEF.md and follow it exactly. Your slice: <slice>. Write results to <workdir>/results/<role>.md. Do not start subagents or other sessions." \
  --focus false
```

   It prints each `terminal` (e.g. `t3q`). Use `--dangerously-skip-permissions` only if this session runs in bypass mode;
   otherwise launch plain `claude`.
5. **Verify delivery** after ~10s: `hc get <t>` shows `state: working`, and `hc read --lines 0 <t>` shows the task
   on the prompt. If a tab sits idle with an empty prompt, send the task once with `hc send <t> "<task>"`.
6. **Report the roster** to the user: tab name → terminal → slice, plus where results land.
7. **Collect:** `hc wait <t>` per member (one wait per tool call, no loops). When the result files exist, read them
   and merge into one deliverable (dedupe, rank). Publish it as an artifact if others will read it.

## Rules
- Members don't spawn more agents. Members never take outward actions (apply, message, push, merge) unless the
  user said so in the brief.
- Don't `hc kill` member tabs; the user closes them.
- Follow the herdr skill's rules for driving terminals.
