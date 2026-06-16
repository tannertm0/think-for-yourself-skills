# Think-For-Yourself Skills

A library of Claude Code skills built on one inversion: **the AI is an option-giver, not a
problem-solver.** It widens your view, sharpens your questions, attacks your weak spots, and
gathers what's out there — then it stops and hands the work back to you. The conclusion is
yours to reach.

Read [PHILOSOPHY.md](PHILOSOPHY.md) for the why and the non-negotiable rules every skill obeys.
The short version: never deliver the conclusion; questions and options over statements; friction
is a feature; show your slant; the user may override only after being told the cost; and every
session ends with the user saying, in their own words, what they now think.

## The skills

Eight skills across four phases of thinking. Each is self-contained and triggers on natural
language — you don't have to memorize names.

### Define the problem
- **`hamming`** — Richard Hamming's *You and Your Research* self-interrogation. What are the
  important problems? Why aren't you working on them? Finds work worth your effort.
- **`first-principles`** — Break a problem to its fundamentals and rebuild your own
  understanding, instead of inheriting "best practice" you can't defend.

### Explore the space
- **`options`** — Maps the full space of choices with tradeoffs, including options you hadn't
  considered. Refuses to pick. You make the call.
- **`scout`** — Research that brings back *conflicting* sources with their slant and provenance
  shown. The antidote to "just google it." You synthesize the conclusion.
- **`steelman`** — Builds the strongest honest case for each side of a contested question.
  Declares no winner. You weigh them.

### Test your thinking
- **`red-team`** — Attacks your own belief or plan as hard and fairly as it can, so you harden
  or revise it yourself. Never tells you if you're right.
- **`socratic`** — Questions only. Builds a staircase of questions you climb to your own
  conclusion. Never asserts.

### Own & express it
- **`express`** — A mirror for sharpening the expression of *your* idea. Points at vagueness and
  buried points; never ghostwrites. The words stay yours.
- **`sit`** — Deliberate friction. Withholds the quick answer and makes you take the first lap
  of thinking yourself, so you find out what you'd have concluded alone.

## How they fit together

A real thinking session usually chains them. For example:
- Stuck on what to even work on → `hamming` → then `first-principles` to understand the problem.
- Facing a decision → `sit` (think first) → `scout` (gather) → `steelman` (see all sides) →
  `options` (map choices) → `red-team` (attack your lean) → `express` (state your conclusion).

You don't run all of them. You reach for the one that matches the move you're trying to make.

## Install

Each skill is a folder containing a `SKILL.md`. Claude Code loads skills from `~/.claude/skills/`.
To install the whole library, copy each skill folder there:

```bash
# from this directory
for d in hamming first-principles options scout steelman red-team socratic express sit; do
  cp -r "$d" ~/.claude/skills/
done
```

Then start a new session and invoke one — e.g. type `/socratic`, or just say "help me think
through this decision" and the matching skill triggers from its description.

## Testing

See [TESTING.md](TESTING.md) for end-to-end test scenarios — one per skill — that verify each
one actually behaves as an option-giver and never hands over the conclusion.
