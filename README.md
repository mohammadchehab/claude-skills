# claude-skills

Claude Code skills I use every day. I post one a day on LinkedIn as "Skill of the day".

A skill is a Markdown file of instructions that Claude Code loads when the task calls for it.

## Install one

```bash
mkdir -p ~/.claude/skills/handoff
curl -fsSL https://raw.githubusercontent.com/mohammadchehab/claude-skills/main/handoff/SKILL.md \
  -o ~/.claude/skills/handoff/SKILL.md
```

Then type `/handoff` in Claude Code.

## Skills

| # | Skill | What it does |
|---|---|---|
| 1 | [handoff](handoff/SKILL.md) | One command, two directions. With no handoff waiting it writes one (goal, done, in flight, next, decisions, open questions). With one waiting, the new session picks it up, renames it to `.picked-up.md` and checks every claim against the real branch, PR and files before carrying on. |

MIT licensed.
