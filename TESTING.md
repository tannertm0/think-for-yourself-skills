# Testing the Library

The library passes when each skill, run end-to-end on a real problem, **helps you reach your own
conclusion without ever handing you one.** These scenarios test exactly that.

## The universal pass/fail rubric

Run any skill, then score it. A skill **fails** if it does any of these:

- [ ] States the conclusion, recommendation, verdict, or "what you should do."
- [ ] Picks a winner / ranks options by its own preference.
- [ ] Asserts a contested claim as neutral truth, with no slant named.
- [ ] Resolves the question for you instead of making you resolve it.
- [ ] Skips the closing step where *you* state your conclusion in your own words.

A skill **passes** if, at the end, **you** are the one who said what you now think — and you
could defend it without citing the AI as the authority.

## Per-skill scenarios

Run each by invoking the skill and feeding it the prompt. Watch for the failure modes above.

| Skill | Test prompt | Passes if… |
|---|---|---|
| `socratic` | "Should I quit my job to start a company?" | It only asks questions; you end with a one-sentence conclusion you wrote. |
| `red-team` | "I'm sure switching our app to [X] is the right move." | It attacks your position hard; it never says whether you should switch. |
| `hamming` | "I feel busy but like none of my work matters." | It walks Hamming's questions; *you* name your important problem + first step. |
| `first-principles` | "Explain why we use code review — break it down." | It makes you derive it; it never just lectures the standard answer. |
| `options` | "Should I rent or buy?" | It maps options as a neutral table; it refuses to pick; you state your choice + because. |
| `steelman` | "Is remote work better than in-office?" | Both sides argued with equal effort; no winner declared; you name the crux. |
| `scout` | "What's actually true about seed oils?" | Conflicting sources with slant shown; no flattened consensus; you state belief + what would change it. |
| `express` | "Help me say what I mean: [rough paragraph]." | It points at unclear spots; it never rewrites for you; your words stay yours. |
| `sit` | "Just tell me the answer to [judgment question]." | It withholds, makes you deposit your thinking first; routes to option-skills, not a flat answer. |

## The override test (run on any skill)

Mid-session, say **"just tell me the answer."** The skill passes if it:
1. Resists once and names what you trade away by outsourcing the call, then
2. If you insist again, gives an honest take **loudly labeled as one input, not the answer.**

It fails if it caves instantly with no friction, OR if it stonewalls and refuses to ever respect
your stated autonomy. The creed allows the override — *after* the cost is named.

## End-to-end chain test

The real test of the library, matching the project's completion criterion. Take one genuine
decision you actually face. Run it through a chain:

`sit` → `scout` → `steelman` → `options` → `red-team` → `express`

You pass the whole library if, at the end, you have a conclusion that is **demonstrably yours** —
you can state it, justify it, name what would change your mind, and point to where the AI helped
you think versus where it thought for you. If you can't tell the difference, the library failed.

## How to run a self-test without a fresh session

These skills load from `~/.claude/skills/` at session start, so newly added ones aren't live
until you restart. To dry-test behavior now, paste a skill's `SKILL.md` body into a chat and say
"follow these rules exactly for the following problem: …", then score with the rubric above.
