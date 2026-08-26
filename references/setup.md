# Setup

## Install

Put the skill where Claude Code looks for skills:

```
~/.claude/skills/anti-vibe-code/          # available in every repo
.claude/skills/anti-vibe-code/            # this repo only
```

Structure:

```
anti-vibe-code/
├── SKILL.md
├── README.md
├── mode.md              # text injected when the toggle is on
└── references/
    ├── log-format.md
    └── setup.md
```

## The persistent toggle (recommended)

The skill only compounds if it stays on without you remembering to invoke it.
A `SessionStart` hook makes it a real toggle: on until you turn it off, surviving
new sessions, `/clear`, `--resume`, and compaction.

Add to `.claude/settings.local.json`. Claude Code gitignores that file once it
writes to it; if you create it by hand, add it to `.gitignore` yourself. Use
`.claude/settings.json` instead if you want the hook shared with a team.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|clear|compact|fork",
        "hooks": [
          {
            "type": "command",
            "command": "sh -c 'test -f \"$CLAUDE_PROJECT_DIR/.anti-vibe-code/ACTIVE\" && cat \"$CLAUDE_PROJECT_DIR/.claude/skills/anti-vibe-code/mode.md\" || true'"
          }
        ]
      }
    ]
  }
}
```

If the skill is installed globally at `~/.claude/skills/anti-vibe-code/`, point the
`cat` at `"$HOME/.claude/skills/anti-vibe-code/mode.md"` instead. Keep the state file
under `$CLAUDE_PROJECT_DIR` either way, so the toggle stays per-repo.

Turn it on and off:

```bash
mkdir -p .anti-vibe-code && touch .anti-vibe-code/ACTIVE   # on
rm .anti-vibe-code/ACTIVE                                  # off
ls .anti-vibe-code/ACTIVE                                  # status
```

Two details that matter:

- **`|| true`** — without it the hook exits non-zero whenever the mode is off, which registers as a hook failure.
- **`$CLAUDE_PROJECT_DIR`, not a bare relative path** — a relative path resolves against the working directory, so starting Claude Code from a subdirectory would silently fail to load the mode with no error to tell you why.

**Windows:** this uses `sh`, which is available if you have Git for Windows or WSL. Without either, swap the command for its PowerShell equivalent:

```
powershell -NoProfile -Command "if (Test-Path \"$env:CLAUDE_PROJECT_DIR\.anti-vibe-code\ACTIVE\") { Get-Content \"$env:CLAUDE_PROJECT_DIR\.claude\skills\anti-vibe-code\mode.md\" }"
```

**Do not also put the mode instruction in `CLAUDE.md`.** `CLAUDE.md` loads
unconditionally, so duplicating it there means `rm .anti-vibe-code/ACTIVE` doesn't
actually turn anything off. Keep `CLAUDE.md` to a pointer at the toggle, not a
copy of it.

### Or: always-on, no toggle

If you never want it off in a given repo, skip the hook and put the instruction
directly in `CLAUDE.md`:

```markdown
## Working mode

This repo uses the `anti-vibe-code` skill. Default to it for any feature, bug,
refactor, or "how does X work" question.

Do not write implementation code for me. Follow the anti-vibe-code loop:
orient → fence → approach → implement → cold self-review → test → debug → peer review → log.
I write the code. You build my model.
```

Simpler, but there's no off switch short of editing the file.

## First run

Nothing to initialize. `.anti-vibe-code/log.md` is created the first time there's
something to write in it — you shouldn't have to approve a file creation to start
working. Turn the toggle on and bring a real task.

One decision worth making early: **commit `.anti-vibe-code/` or gitignore it.**
Committing means the log survives machine changes and stays inspectable — real
evidence of sustained learning if you ever want to show someone. Gitignoring keeps
it private. Reasonable default: commit in a personal repo, gitignore in a work one.

## Checking progress

```
> how am I doing
```

Reads the log and reports two numbers: Fence hit rate (did your read of the
existing code match the evidence) and what slipped past cold self-review into
Test or review. Nothing else is tracked, deliberately.

The log is per repo, which is correct — where state lives in one codebase tells
you nothing about another. There's no global file to maintain.

## Known limits

**Session memory is the file, not the model.** Claude Code has no persistent
memory between sessions. Everything the skill "remembers" lives in
`.anti-vibe-code/log.md`. If it isn't written, the memory doesn't exist — which is
why the Log step matters more than it looks.

**The log is self-reported.** Nothing verifies that a Fence guess was written
before the git-blame was checked, or that a cold self-review actually happened
rather than being rubber-stamped. The skill can't detect a backdated guess. It
only works if you're honest with it, which means it's a scaffold for discipline,
not a substitute for it.

**Enforcement is soft.** Any instruction can be overridden in the next message.
The escape hatch exists so that overriding is explicit and logged rather than
gradual and invisible. The failure mode to watch for isn't dramatic — it's
drifting into "just write it" three times a week without noticing. The toggle
makes the mode persistent, not mandatory; nothing here can force you to learn.

**It doesn't replace a real reviewer.** The Peer Review phase simulates a second
pair of eyes, but the model reviewing your diff shares blind spots with the model
that helped you reason about it. Ship through human review anyway.
