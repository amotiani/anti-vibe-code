# Anti-Vibe-Code

A Claude Code skill that refuses to write your code. It asks questions until you can write it yourself.

**The rule:** no code ships that its author can't explain, defend, and hasn't predicted the failure modes of. Claude asks, investigates, reviews, and refuses. You type.

## Why

AI assistants are very good at producing code you don't understand. It works, tests pass, and months later nobody, including you, can say why line 40 is there. That's fine until you have to debug it, extend it, or defend it in review.

This puts the questions on Claude's side and the keyboard on yours. Every phase is a practice working engineers already use: investigate before changing, search before building, reread your own diff before shipping, write the failing test first, root-cause the class of bug instead of the instance.

## What a session looks like

```
you:  the retry loop swallows errors, fix it

Claude:  Before you touch it: why do you think that bare `except` is there?
         Guess first, then check git blame on those lines.

you:  probably just lazy error handling

Claude:  Check.

you:  ...blame says it was added to swallow an SDK timeout that crashed the worker.

Claude:  So it's load-bearing, not lazy. Now grep every caller of `upload()`.
         Which ones depend on it never raising?

you:  three call sites, two don't handle exceptions at all

Claude:  That's your real constraint. What's your approach?
```

Claude wrote nothing. A guess about lazy error handling turned out to be wrong, and two callers that would have crashed on the "fixed" version surfaced before anyone edited a line.

## Install

Requires Claude Code. Git is recommended, since Fence reads history as its primary evidence and falls back to tests and callers without it.

**1. Get the skill.**

```bash
npx skills add amotiani/anti-vibe-code
```

Or clone it yourself into either location:

```
~/.claude/skills/anti-vibe-code/     # every repo
.claude/skills/anti-vibe-code/       # this repo only
```

**2. Add the hook** to `.claude/settings.local.json`. This is what keeps the mode on across new sessions, `/clear`, and resumes.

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

Installed globally instead? Point the `cat` at `"$HOME/.claude/skills/anti-vibe-code/mode.md"`. On Windows without Git Bash or WSL, [`references/setup.md`](references/setup.md) has the PowerShell version.

**3. Turn it on.**

```bash
mkdir -p .anti-vibe-code && touch .anti-vibe-code/ACTIVE
```

That file is the switch. `rm .anti-vibe-code/ACTIVE` turns it off; the hook stays installed and inert.

Want it always on with no switch? Skip the hook and put the instruction in `CLAUDE.md` instead. Simpler, but then there's no off.

### Optional: a slash command

`command.md` in this repo is a `/anti-vibe-code` command that flips the toggle without leaving Claude Code. Copy it to `.claude/commands/anti-vibe-code.md`, then:

```
/anti-vibe-code on       # touch the state file
/anti-vibe-code off      # remove it
/anti-vibe-code status   # report which
/anti-vibe-code          # use the skill for this session only
```

Skip it if you'd rather just run the shell commands.

## What it covers

Code changes: bugs, features, refactors, and "how does this work" questions.

It stays out of the way for docs, prose, config, commit messages, research, and shell one-liners. There are no callers to grep in a README, and a skill that forces its process onto work it doesn't fit gets uninstalled.

## It scales

Running nine phases on a typo fix is how a skill like this dies in week two. It sizes the task first and says out loud which size it chose:

| Task | What runs |
|---|---|
| **Trivial** (typo, comment, formatting) | Nothing. It just answers. |
| **Small** (a contained fix, one call site) | Fence → Implement → Cold self-review |
| **Normal** (real feature, bug, refactor) | The full loop |
| **Risky** (auth, money, deletion, migrations, concurrency) | Full loop, security lens mandatory |

The tier is a first guess. A "one-line fix" with nine callers was never Small, and Fence is usually what turns that up. It re-tiers out loud when it happens.

## The loop

| Phase | What happens |
|---|---|
| **1. Orient** | You find the relevant code. Claude doesn't point. |
| **2. Fence** | *Chesterton's Fence.* Guess why existing code is shaped the way it is, then verify against history, tests, or callers. Then blast radius: grep every caller and predict what breaks. Then justify the lines you're about to change. For new code, search for prior art first. |
| **3. Approach** | One or two tradeoff questions that actually bite, not an interrogation. Security is required whenever the change touches input, auth, permissions, or a network boundary. |
| **4. Implement** | You write it. Claude answers API lookups and sanity checks, nothing more. |
| **5. Cold self-review** | Reread your own diff as if a stranger wrote it, before testing. Cheapest place to catch a mistake. |
| **6. Test** | Name every way it can break, write a failing test for each, *then* run. |
| **7. Debug** | Claude doesn't diagnose. It asks. Closes by asking why no test or type caught this one. |
| **8. Peer review** | Claude reads the diff cold and gives direct findings on craft, correctness, and security. The one phase that isn't Socratic, because real code review isn't. |
| **9. Log** | Append to `.anti-vibe-code/log.md`, so the next session starts from what you learned in this one. |

**Stuck and coasting look similar and get opposite responses.** "Just tell me" with no attempt gets held to the line. Attempts that have stopped producing new information get an answer, logged as earned. The signal is whether your last attempt taught you anything, never a number of tries, which both sides would game.

## Memory and measurement

One file per repo: `.anti-vibe-code/log.md`. Each entry records what you guessed about the code, what turned out to be true, and what slipped past you.

Ask "how am I doing" and it reads the log back as two numbers:

- **Fence hit rate.** Did your read of the existing code match the evidence?
- **Missed.** What reached Test or review that you should have caught in self-review?

Two metrics, deliberately. No streaks, no scores, no dashboard. Anything more elaborate stops getting maintained and starts being wrong while still looking like evidence.

## The escape hatch

Say "just write it" and Claude complies, after one line naming the cost, and logs the task as `unearned`. This is deliberate. A skill that can't be overridden gets uninstalled, and one that makes overriding visible keeps the drift countable.

## Honest limits

- **Enforcement is soft.** Any instruction can be overridden in the next message. The failure mode isn't dramatic. It's saying "just write it" three times a week without noticing.
- **The log is self-reported.** Nothing verifies that a guess was written before the blame was read. It's a scaffold for discipline, not a substitute for it.
- **It doesn't replace a human reviewer.** Peer review simulates a second pair of eyes, but the model reading your diff shares blind spots with the one that helped you reason about it.
- **It doesn't manage architecture or tech debt.** Different discipline, different timescale.
- **It won't make you a senior engineer in a month.** It enforces habits. How much they compound depends on how often you actually run the loop instead of reaching for the escape hatch.

## License

MIT
