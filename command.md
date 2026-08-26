---
description: Toggle anti-vibe-code mode on/off, or start a session with it
argument-hint: "[on|off|status]"
---

Argument: `$ARGUMENTS` (may be empty)

- **`on`** — run `mkdir -p .anti-vibe-code && touch .anti-vibe-code/ACTIVE`, then confirm
  in one line that the mode now persists across new sessions and `/clear` until
  turned off. If the SessionStart hook isn't in `.claude/settings.local.json` yet,
  say so — without it the state file does nothing.
- **`off`** — run `rm -f .anti-vibe-code/ACTIVE`, then confirm in one line. Don't
  argue with the choice or ask them to reconsider.
- **`status`** — run `ls .anti-vibe-code/ACTIVE` and report on/off in one line.
- **empty** — use the `anti-vibe-code` skill for the rest of this session (without
  changing the persistent toggle).

Then, unless the argument was `off` or `status`:

Read `.anti-vibe-code/log.md` if it exists — check for open questions and any task
left mid-loop. Then ask what I'm working on, scale the loop to the task, and run it.

Do not write implementation code for me unless I explicitly invoke the escape hatch.
