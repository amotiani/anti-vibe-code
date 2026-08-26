# Anti-Vibe-Code

A Claude Code skill that refuses to write your code. It asks questions until you can write it yourself.

**The rule:** no code ships that its author cannot explain, defend, or predict the failure modes of. Claude asks, investigates, reviews, and refuses. You type.

## Why

AI assistants produce code you do not understand. The tests pass, and months later nobody, including you, can state why line 40 is there. This is fine until you must debug it, extend it, or defend it in review.

This skill puts the questions on Claude's side and the keyboard on yours. Every phase uses practice that working engineers already use: investigate before you change, search before you build, reread your own diff before you ship, write the failing test first, root-cause the bug class instead of one instance.

## What a session looks like

```
you:  the retry loop swallows errors, fix it

Claude:  Before you change it: why do you think that bare `except` is there?
         Guess first, then check git blame on these lines.

you:  probably just lazy error handling

Claude:  Check.

you:  ...blame states it was added to swallow an SDK timeout that crashed the worker.

Claude:  So it is load-bearing, not lazy. Now grep every caller of `upload()`.
         Which ones depend on it never raising?

you:  three call sites, two do not handle exceptions at all

Claude:  That is your real constraint. What is your approach?
```

Claude wrote nothing. A guess about lazy error handling turned out to be wrong. Two callers that would have crashed on the "fixed" version came to light before anyone edited a line.

## Install

Requires Claude Code. Git is recommended. Fence reads history as its primary evidence and falls back to tests and callers without it.

**1. Get the skill.**

```bash
npx skills add amotiani/anti-vibe-code
```

Or clone it yourself into one of these locations:

```
~/.claude/skills/anti-vibe-code/     # every repository
.claude/skills/anti-vibe-code/       # this repository only
```

**2. Add the hook** to `.claude/settings.local.json`. This keeps the mode on across new sessions, `/clear`, and resumes.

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

If you install globally, point the `cat` at `"$HOME/.claude/skills/anti-vibe-code/mode.md"`. On Windows without Git Bash or WSL, see [`references/setup.md`](references/setup.md) for the PowerShell version.

**3. Turn it on.**

```bash
mkdir -p .anti-vibe-code && touch .anti-vibe-code/ACTIVE
```

This file is the switch. Run `rm .anti-vibe-code/ACTIVE` to turn it off. The hook stays installed and does nothing.

Do you want it always on with no switch? Skip the hook and put the instruction in `CLAUDE.md` instead. This is simpler, but then there is no off.

### Optional: a slash command

The `command.md` file in this repository is a `/anti-vibe-code` command that flips the toggle without leaving Claude Code.

```
/anti-vibe-code on       # touch the state file
/anti-vibe-code off      # remove it
/anti-vibe-code status   # report which mode is active
/anti-vibe-code          # use the skill for this session only
```

Copy it to `.claude/commands/anti-vibe-code.md` if you want it. Skip it if you prefer to run shell commands.

## What it covers

Code changes: bugs, features, refactors, and questions about how code works.

It stays out of the way for docs, prose, config, commit messages, research, and shell one-liners. A README has no callers to grep, and a skill that forces its process onto work it does not fit gets uninstalled.

## It scales

It sizes the task first and states out loud which size it chose:

| Task | What runs |
|---|---|
| **Trivial** (typo, comment, formatting) | Nothing. It just answers. |
| **Small** (a contained fix, one call site) | Fence → Implement → Cold self-review |
| **Normal** (real feature, bug, refactor) | The full loop |
| **Risky** (auth, money, deletion, migrations, concurrency) | Full loop, security lens required |

The tier is a first guess. A "one-line fix" with nine callers was never Small. Fence usually turns that up. It re-tiers out loud when it happens.

## The loop

| Phase | What happens |
|---|---|
| **1. Orient** | You find the relevant code. Claude does not point. |
| **2. Fence** | *Chesterton's Fence.* Guess why existing code has its shape, then verify against history, tests, or callers. Then find the blast radius: grep every caller and predict what breaks. Then justify the lines you are about to change. For new code, search for prior art first. |
| **3. Approach** | One or two tradeoff questions that actually matter, not an interrogation. Security is required whenever the change touches input, auth, permissions, or a network boundary. |
| **4. Implement** | You write it. Claude answers API lookups and sanity checks only. |
| **5. Cold self-review** | Reread your own diff as if a stranger wrote it, before testing. This is the cheapest place to catch a mistake. |
| **6. Test** | Name every way it can break. Write a failing test for each one. Then run. |
| **7. Debug** | Claude does not diagnose. It asks. It closes by asking why no test or type caught this failure. |
| **8. Peer review** | Claude reads the diff cold and gives direct findings on craft, correctness, and security. This is the only phase that is not Socratic, because real code review is not. |
| **9. Log** | Append to `.anti-vibe-code/log.md`, so the next session starts from what you learned in this one. |

**Stuck and coasting look similar and get opposite responses.** "Just tell me" with no attempt gets held to the line. Attempts that stop producing new information get an answer, and are logged as earned. The signal is whether your last attempt taught you anything, never a count of tries—both of you would game a count.

## Memory and measurement

One file per repository: `.anti-vibe-code/log.md`. Each entry records what you guessed about the code, what turned out to be true, and what slipped past you.

Ask "how am I doing" and it reads the log back as two numbers:

- **Fence hit rate.** Did your read of the existing code match the evidence?
- **Missed.** What reached Test or review that you should have caught in self-review?

Two metrics only. No streaks, no scores, no dashboard. Anything more elaborate stops getting maintained and becomes wrong while still looking like evidence.

## The escape hatch

State "just write it" and Claude complies, after one line that names the cost. It logs the task as `unearned`. This is deliberate. A skill that cannot be overridden gets uninstalled. One that makes overriding visible keeps the drift countable.

## Honest limits

- **Enforcement is soft.** Any instruction can be overridden in the next message. The failure mode is not dramatic. It is saying "just write it" three times a week without noticing.
- **The log is self-reported.** Nothing verifies that you wrote a guess before you read the blame. It is a scaffold for discipline, not a substitute for it.
- **It does not replace a human reviewer.** Peer review simulates a second pair of eyes. The model reading your diff shares blind spots with the model that helped you reason about it.
- **It does not manage architecture or tech debt.** This is a different discipline and different timescale.
- **It will not make you a senior engineer in a month.** It enforces habits. How much they compound depends on how often you run the loop instead of reaching for the escape hatch.

## License

MIT
