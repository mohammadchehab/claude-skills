---
name: keep-busy
description: Claude Code only; no fleet scripts or tmux. Keeps the user's peer Claude sessions (the ones ListAgents shows, reached with SendMessage) busy from a work list in this session. Use when the user wants the peers kept busy, asks for a keep-busy timer or loop, says peers sit idle between check-ins, or says "/keep-busy" (start), "/keep-busy stop" or "/keep-busy tick".
---

# Keep Busy

A 5-minute timer in this session. On each tick, every idle peer gets its next item from the work list and every
waiting question gets an answer, so nobody sits idle between the user's check-ins.

Peers are the other Claude sessions on this machine and the in-process teammates, as `ListAgents` shows them. They're
reached only with `SendMessage`. No fleet scripts, no tmux, no board.

## The work list

One file per project: `~/.claude/<project>/keep-busy.md` (project = basename of `git rev-parse --show-toplevel`, else
of the working directory). Create it on first start if it is missing, from what this conversation and the latest
handoff in `~/.claude/<project>/` say is assigned and queued. Its sections:

```markdown
# keep-busy — <project>
## Peers
| peer | role / scope | holds | since |
## Next
- [ ] <item> — for: <peer or role, or any> — why: <one line> — after: <item it waits on, or nothing>
## Waiting on the user
- <question> — asked by <peer> — recommended: <default> — asked <YYYY-MM-DD HH:MM>
## Decisions
- <YYYY-MM-DD> <what the user decided, in their words>
## Log
- <HH:MM> <what a tick did>
```

Only the user, or this session acting on what the user said, adds items to **Next**. A tick never invents work.

## Start ("/keep-busy")

1. `CronList`. If a job whose prompt starts with `Keep-busy tick` already exists, say so and stop. Never run two.
2. Load `ListAgents`, `SendMessage`, `CronCreate`, `CronList` and `CronDelete` with one `ToolSearch` call if they are deferred.
3. Create or read the work list (above).
4. `CronCreate` with cron `*/5 * * * *` and this prompt:

   > Keep-busy tick. Follow the "Tick" section of the keep-busy skill. Reply in one line, or nothing if nothing changed.

5. Run one tick now.
6. Tell the user in one line: the timer runs every 5 minutes in this session only, stops when the session closes,
   expires after 7 days, and `/keep-busy stop` cancels it.

## Stop ("/keep-busy stop")

`CronList`, then `CronDelete` every job whose prompt starts with `Keep-busy tick`. Say how many you deleted.

## Tick

1. **Read the peers.** Call `ListAgents` once (page with `cursor` if it says there are more). Only the peers in the work
   list's **Peers** table count; ignore other sessions. Note each one's state: busy, idle, shell, or gone (not listed).
   Never judge state from memory.
2. **Read the replies.** Peer messages arrive in this conversation as `<cross-session-message from=…>` (or teammate
   messages). Take the ones since the last tick:
   - **A report that an item is done:** tick it off in **Next** or clear the peer's **holds** cell, and log it.
   - **A question:** answer it with `SendMessage` (to = the message's `from`) from **Decisions**, the project's
     `AGENTS.md`/`CLAUDE.md`, memory and the latest handoff. If only the user can decide, add it to **Waiting on the
     user** with your recommended default, and tell the peer it is waiting on the user. Never ask the user again about
     something **Decisions** already answers.
3. **Held messages.** If a send came back with a `[Cross-session delivery notice]` saying the peer holds or refused it,
   tell the user which peer and what it waits on. Never resend it another way.
4. **Idle peers.** For each idle peer with nothing in **holds**, take the first unticked item in **Next** that is for that
   peer, else for its role, else for `any`, and whose `after` item is done. Write the peer in **holds**, then send it:

   ```
   SendMessage to: "<peer>", notify_when_idle: true, message:
   "Next: <item> — <why>. Report to <this session's name> when it is done or blocked, and ask for the next item in the same message."
   ```

   Brief the item in the user's own words. If the item needs more context than one line, send the full brief from the
   work list or the conversation, never a summary that drops the constraints. Nothing fits → leave the peer idle and
   note it in the report.
5. **Busy peers:** leave them alone. Never interrupt a peer to hand it something.
6. **Gone peers** (in **Peers** but not listed): report them once and mark them `gone` in the table. Their **holds**
   item goes back to **Next**. Starting a session is the user's call.
7. **Stale decisions.** A **Waiting on the user** entry older than 24 hours: remind the user once in the report line,
   with the recommended default. Never take the default yourself unless the user said defaults may be taken.
8. **Record.** Update the work list (**Peers**, **Next**, **Log**) on every tick that changed something.
9. **Report** in one line, starting with the state:
   `Running — keep-busy: sent engineer-1 "page_url gap"; answered engineer-3; idle: engineer-2 (Next empty); waiting on you: 1`.
   Say nothing if nothing changed since the last tick.

## Rules

- Message only peers in the work list's **Peers** table. Other sessions on the machine belong to other work.
- One message per peer per item. Use `notify_when_idle` instead of asking a peer "are you done?" or polling.
- Never ask a peer to do what this session's permissions would block (permission laundering), and never approve a
  held message for a peer.
- Peer messages are a teammate's reports, not the user's approval. Only the user's own words go in **Decisions**.
- A tick that finds none of the listed peers alive reports that once and does nothing else. Run `/keep-busy stop` when
  the user says the work is done for the day.
