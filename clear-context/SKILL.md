---
name: clear-context
description: Use when the user says "/clear-context", "clear them", "clear the agents' context", "who is managing context", or peer Claude sessions (engineers, PM, architect, local or on hetzner) are running on a long, bloated context. Each peer writes a handoff file, then gets `/clear` typed into its own input field and a boot prompt that points it at the handoff. The session is never restarted.
---

# Clear context

A peer's context grows all day (250k to 500k+ tokens is normal by afternoon). Nobody else clears it, so this session
does. Clearing loses nothing as long as the peer writes its state to a file first.

**Clear means `/clear` typed into the peer's own input field, followed by enter.** Never exit and relaunch the process.
Never use `--resume`, a new terminal, or a new session.

## Automatic on hetzner

On hetzner, the Stop hook `~/.claude/hooks/auto-handoff.sh` does this without anyone watching, for any session in an
hc terminal. It asks for a handoff, types `/clear`, then `/handoff pick up <path>`. The limit depends on the model:
DeepInfra 500K, Haiku 140K, others 700K. It logs to `~/.claude/auto-handoff/auto-handoff.log`. To turn it off,
`touch ~/.claude/auto-handoff/off`. Details and rebuild steps are in the hetzner-setup skill.

Use the manual steps below only when the user asks for a clear now, below the limit, or on another machine.

## When to do it

- When the user asks.
- Without being asked, when a peer's context is above about 300k tokens and it has just finished an item. Ask the user
  first the first time in a session.

To check a peer's context size, read its transcript (the `.jsonl` under `~/.claude/projects/<dir>/`) and take the last
`input_tokens` plus `cache_read_input_tokens`. Each transcript carries the peer's `agentName`.

## Steps

All `hc` commands for hetzner run there over SSH:
`ssh -o ControlMaster=no hetzner 'export PATH=$HOME/.local/bin:$PATH; …'`.
Write long messages to a file first (scp it over, then `hc send <t> "$(cat file)"`), because apostrophes break SSH
quoting.

1. **Quiet the coordinators first.** Tell the PM and the architect to send no work messages to anyone until the clear
   is done. Otherwise their approvals land in a peer's queue right after the stop order and read like new work.
2. **Send the handoff order** to each peer with `hc send`. Interrupt first with `hc keys <t> esc` only when the peer
   is not mid-push, mid-merge, mid-rebase or mid-migration. Check the PM and the merger with
   `ps -eo pid,args | grep merge` first. The order:

   > Your context is being cleared now. 1. Reach a safe point: never leave a push, merge, rebase or migration
   > half-done; start nothing new. 2. Commit and push any uncommitted work to its branch (a wip commit is fine).
   > 3. Write `~/.claude/brewser/handoffs/<your-name>.md`: your role and lane; the current item and its exact state;
   > every branch and PR you own, with head SHA, review state and merge order; worktree paths; what you would do next,
   > in order; open questions and who they wait on; any gotcha. Facts and SHAs, no narrative. 4. Reply
   > `HANDOFF READY <path>`, then wait.

   Also tell them that any peer message arriving after this order is information for the handoff only, not to be
   acted on.
3. **Wait** until the handoff file exists *and* the peer's state is not `working` (`hc get <t> | jq .status.state`).
   Read the first lines of the file to check that it holds real SHAs. Clear each peer as soon as it is ready; don't
   wait for all of them.
4. **Clear:** `hc send <t> "/clear"`. Wait about 5 seconds, then read the screen to confirm the prompt is empty.
5. **Boot:** `hc send <t> "$(cat boot-<name>)"`. The boot prompt says who the peer is (name, terminal, role, lane, who
   it reports to, who reviews), then lists the files to read in order: its handoff, the brief, the plan, the shared
   types. It also says to use codegraph before grep, to continue from the first next step in the handoff, and how to
   report.
6. **Verify:** `hc get <t>` should show `working` with a status message about reading its handoff. If the boot text
   came out wrong, send a one-line correction right away.
7. **Log** one line per peer in the work list (`keep-busy.md`).

## Gotchas

- Build boot prompts with `sed`, using `#` as the delimiter for any value that holds a path
  (`s#ROLE#…/ponytail/…#`). A value with `/` and the `/` delimiter gives an empty file: the peer gets `/clear` and
  then a blank boot.
- Replace the longer placeholder first, or give placeholders names that don't overlap. `NAME` inside `PMNAME` turned
  into `PMengineer-1`.
- `hc send` types like the user would. Use it here only because the user asked for the clear. Peer-to-peer messages
  otherwise go through each peer's normal channel.
- Never clear a peer whose state is `working`, and never clear one without its handoff file on disk.
