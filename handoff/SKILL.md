---
name: handoff
description: Use when the user says "/handoff", "hand off", "write your handoff" or "pick up the handoff". Picks up the open handoff for this project if one exists; otherwise writes this session's handoff to ~/.claude/<project>/<date>/<topic>-<peer>-handoff.md.
---

# Handoff

One command, two directions: if an open handoff is waiting for this project, pick it up; if not, write yours.

## 1. Work out the names

- **project**: basename of `git rev-parse --show-toplevel`; outside a repo, basename of the working directory.
- **peer**: from the tmux session name `fleet-<profile>-<peer>` (`tmux display-message -p '#S'`), else `main`.
- **date**: today, `YYYY-MM-DD`.
- **topic**: 2–4 word kebab-case slug of what this session is working on (e.g. `waitlist-spec`).

Handoffs live in `~/.claude/<project>/<date>/<topic>-<peer>-handoff.md`.

## 2. Look for an open handoff

```bash
ls -t ~/.claude/<project>/*/*-handoff.md 2>/dev/null
```

Open = ends in `-handoff.md` (picked-up ones end in `-handoff.picked-up.md`). If the user named a topic or peer, match on it; otherwise take the newest.

## 3a. Found one → pick it up

1. Read the whole file.
2. Rename it to `…-handoff.picked-up.md` so the next session doesn't pick it up again.
3. Verify what it claims before acting on it: branch, PR status, files it names. Say what has drifted.
4. Reply in a few lines: what you picked up (path), the state, and the next step you're taking. Then carry on with that next step.

## 3b. None → write yours

Write the file with these sections, short and factual — a fresh session must be able to continue from it alone:

```markdown
# <topic> — handoff from <peer>
Written: <YYYY-MM-DD HH:MM>  ·  Repo: <path>  ·  Branch: <branch>

## Goal
What we're doing and why, in 2–3 lines.

## Done
- What's finished, with PR numbers / commits / file paths.

## In flight
- Half-done work and exactly where it stopped.

## Next
1. The very next action, concrete enough to start without asking.

## Decisions & constraints
- What the user decided or ruled out (quote them when it matters).

## Open questions
- Anything waiting on the user.
```

Reply with the path and a one-line summary. Don't clear the session unless the user asks.
