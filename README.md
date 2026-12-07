# claude-skills

Claude Code skills I use every day. I post one a day on LinkedIn as "Skill of the day".

A skill is a Markdown file of instructions that Claude Code loads when the task calls for it.

## Install one

```bash
S=handoff   # or herdr, hire-a-team, keep-busy, clear-context
mkdir -p ~/.claude/skills/$S
curl -fsSL https://raw.githubusercontent.com/mohammadchehab/claude-skills/main/$S/SKILL.md \
  -o ~/.claude/skills/$S/SKILL.md
```

Then type `/handoff` in Claude Code.

## Skills

| # | Skill | What it does |
|---|---|---|
| 1 | [handoff](handoff/SKILL.md) | One command, two directions. With no handoff waiting it writes one (goal, done, in flight, next, decisions, open questions). With one waiting, the new session picks it up, renames it to `.picked-up.md` and checks every claim against the real branch, PR and files before carrying on. |
| 2 | [herdr](herdr/SKILL.md) | See and drive every Claude Code session from one screen with [herdr](https://github.com/herdrdev/herdr): which terminal holds which agent, what it is doing, and whether it is working, idle or blocked. Never types into a peer's prompt on your behalf. |
| 3 | [hire-a-team](hire-a-team/SKILL.md) | Say "hire a team": one shared BRIEF.md, 3-5 non-overlapping slices, one herdr tab per member, each a separate Claude Code session you can watch and redirect. Needs herdr. |
| 4 | [keep-busy](keep-busy/SKILL.md) | A 5-minute timer that gives every idle peer its next item from a work list and answers its questions from decisions you already made. Never invents work. |
| 5 | [clear-context](clear-context/SKILL.md) | Reset a long-running peer session without losing its work: it writes a handoff with real branches and SHAs, gets `/clear` in its own prompt, then a boot prompt that points it back at the handoff. |

MIT licensed.
