# Think-For-Yourself Skills

A set of 9 Claude Code skills that help you think instead of thinking for you.

Most AI gives you answers. Ask it "should I quit my job to start a company?" and it tells you
what to do. These skills do not. Ask the same question and `socratic` only asks you questions,
one at a time, until you reach your own answer. `options` lays out every choice and its
tradeoffs, then refuses to pick. `red-team` attacks your plan so you find the holes yourself.

The idea is simple. AI gives you questions, options, and information. You do the thinking and
reach the conclusion. The full set of rules is in [PHILOSOPHY.md](PHILOSOPHY.md).

## Quick install

In Claude Code, run these two commands, then start a new session:

```
/plugin marketplace add tannertm0/think-for-yourself-skills
/plugin install think-for-yourself@think-for-yourself-skills
```

That installs all 9 skills at once. See [Install](#install) below for the manual method.

## How it was made

This whole library, and the post that launched it, were built by using these skills. The author
used them to work out why we lean on AI so easily and what to do about it, and the skills made
him answer his own question instead of answering it for him. That was the test. It passed.

## The skills

9 skills across four stages of thinking. Each works on its own and triggers from plain language,
so you do not have to memorize names.

### Define the problem
- **`hamming`**: Richard Hamming's *You and Your Research* questions, turned on you. What are the
  important problems? Why aren't you working on them? Helps you find work worth your effort.
- **`first-principles`**: Break a problem down to its basics and rebuild your own understanding,
  instead of repeating "best practice" you cannot explain.

### Explore the space
- **`options`**: Maps every choice and its tradeoffs, including ones you had not considered.
  Refuses to pick. You make the call.
- **`scout`**: Research that brings back conflicting sources and shows who said what and why.
  The opposite of googling it and trusting the top result. You synthesize the answer.
- **`steelman`**: Builds the strongest honest case for each side of a question. Picks no winner.
  You weigh them.

### Test your thinking
- **`red-team`**: Attacks your own belief or plan as hard as it can, so you can fix it or drop it
  yourself. Never tells you whether you are right.
- **`socratic`**: Asks questions only, one at a time, until you reach your own conclusion. Never
  asserts anything.

### Own and express it
- **`express`**: A mirror for sharpening how you say your own idea. Points at vague spots and
  buried points. Never writes it for you. The words stay yours.
- **`sit`**: Makes you do the first round of thinking yourself before any answer shows up, so you
  find out what you would have concluded alone.

## How they fit together

A real session usually chains a few of them. For example:
- Stuck on what to even work on: run `hamming`, then `first-principles` to understand the problem.
- Facing a decision: `sit` to think first, `scout` to gather, `steelman` to see all sides,
  `options` to map the choices, `red-team` to attack your lean, `express` to state your conclusion.

You do not run all of them. You reach for the one that matches the move you are trying to make.

## Install

The easiest way is the plugin marketplace. Two commands, and you get all 9 skills plus updates
whenever this repo changes. In Claude Code, run:

```
/plugin marketplace add tannertm0/think-for-yourself-skills
/plugin install think-for-yourself@think-for-yourself-skills
```

Then start a new session. Say "help me think through this decision" and the matching skill loads
from its description, or invoke one directly.

### Manual install (no marketplace)

If you would rather copy the files yourself, clone the repo and copy the skill folders into
`~/.claude/skills/`:

```bash
git clone https://github.com/tannertm0/think-for-yourself-skills.git
cd think-for-yourself-skills/think-for-yourself/skills
for d in hamming first-principles options scout steelman red-team socratic express sit; do
  cp -r "$d" ~/.claude/skills/
done
```

On Windows, use PowerShell:

```powershell
git clone https://github.com/tannertm0/think-for-yourself-skills.git
cd think-for-yourself-skills\think-for-yourself\skills
foreach ($d in 'hamming','first-principles','options','scout','steelman','red-team','socratic','express','sit') {
  Copy-Item -Recurse -Force $d "$HOME\.claude\skills\"
}
```

## Testing

See [TESTING.md](TESTING.md) for end-to-end scenarios, one per skill, that check each one behaves
as an option-giver and never hands over the conclusion.
