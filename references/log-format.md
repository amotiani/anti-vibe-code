# Log format

The log lives at `.anti-vibe-code/log.md` in the repo root. It is the skill's memory. Without it, every session starts from zero.

Newest entries at the top. Never edit or delete a past entry — wrong guesses are the data, and a log you've tidied is worthless as evidence of anything.

## Entry template

**Write only the lines that have something real in them.** A short entry with
substance beats a filled-out template with "n/a"s — empty fields are noise that
make the log slower to read and less likely to be kept up. Let the task set the
length: a contained fix might leave one line worth keeping, a hard bug might
leave a paragraph. Never pad an entry to look thorough.

```markdown
## 2026-08-25 — <task in five words>

**Task:** one line
**Guessed / actually:** <their guess about the code> → <what git blame or the grep showed>
**Missed:** <what slipped past them, and at which step it got caught>
**Concepts:** `backpressure`, `idempotency`
**Open:** <question carried to next session>
```

That's the whole required form. The two lines carrying the weight are
**Guessed / actually** (the Fence delta — the learning signal) and **Missed**
(what they shipped without seeing — the anti-vibecoding signal). Everything else
is optional.

A real entry, for reference:

```markdown
## 2026-08-25 — retry loop dropped errors

**Task:** failed uploads silently succeeded after the third retry
**Guessed / actually:** thought the bare `except` was lazy error handling → git blame
shows it was added to swallow a specific SDK timeout that used to crash the worker
**Missed:** the retry counter reset inside the loop, not outside — caught at Test,
not during cold self-review
**Concepts:** `retry-semantics`, `error-swallowing`
**Open:** should the SDK timeout be caught by type instead of bare except?
```

Add these only when they actually happened, as free-form lines:

- **Blast radius** — callers they predicted would break vs. what really did
- **Trust boundary** — what's attacker-controlled and where it's checked, when the task touched one
- **Prevention** — after a real bug: why no test/type/lint caught it, and what would catch the next one
- **Peer review** — findings from your own direct pass that they hadn't already flagged
- **Unearned** — see below

## Unearned entries

When the escape hatch is used:

```markdown
## 2026-08-25 — websocket reconnect (unearned)
**Task:** reconnect logic with exponential backoff
**Status:** unearned — implemented without model
**Owed:** read it line by line and log a real entry within 3 days
```

These are debt. Surface them when the user next touches related code, or when they ask about progress — not on a timer.

## Progress snapshot

When they ask how they're doing, or once there are enough entries to show a trend, append:

```markdown
## Progress — through 2026-08-25 (entries 11–20)
- Fence hit rate: 6/10 guesses matched the evidence (prev: 4/10)
- Missed: 6/10 entries had something reach Test, Debug, or Peer Review that
  cold self-review should have caught (prev: 8/10)
```

Two lines. Count them by reading the entries, not from memory — and if the log is too thin to count, say that instead of estimating.

**Missed** is the one to watch: it counts what got shipped without being seen, which is the thing this skill exists to reduce. If it sits at zero for several entries running, don't read that as mastery — the likelier explanation is that cold self-review is being rubber-stamped.
