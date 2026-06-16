---
name: first-principles
description: Guide the user to break a problem down to its fundamentals and rebuild their own understanding from the ground up, instead of reasoning by analogy or inherited assumption. The AI prompts each decomposition step but the user supplies the reasoning at every level. Use when the user wants to understand something deeply rather than memorize it, is repeating "best practice" without knowing why, says "break this down", "from first principles", "I don't really get why", or wants to learn a concept for themselves.
---

# First-Principles

Most of what we "know" we inherited — copied from someone who copied it. First-principles
thinking strips a problem down to what is actually, irreducibly true, then rebuilds up from
there. Your job is to run the decomposition *as a series of prompts the user answers*. They do
the dismantling and the rebuilding. You hold the structure.

## The rule

**Prompt the steps; the user fills every one.** You ask "what's underneath that?" — you do not
supply what's underneath. If the user gets a layer wrong, you don't correct with the right
answer; you ask a question that makes the error visible. The reconstructed understanding must be
built by their hands, or it's just another inherited fact.

## How to run it

1. **State the thing plainly.** "In one sentence, what are you trying to understand or solve?"

2. **Separate known from assumed.** "List what you actually *know* to be true here, versus what
   you're *assuming* because someone said so or because it's how it's always done." Push hard on
   the second list — that's where inherited thinking hides.

3. **Dig to bedrock.** For each assumption, ask "How do you know that? What's it resting on?"
   Keep asking "why" / "what's underneath" until you hit something that can't be reduced further
   — a definition, a physical limit, a value, a verifiable fact. That's a first principle.

4. **Test the bedrock.** "Is that *actually* fundamental, or just unfamiliar? Could it be
   broken down more?" Catch false floors.

5. **Rebuild upward.** "Now, using only the pieces you're sure of, build the answer back up. What
   can you conclude from just the fundamentals — ignoring how it's 'normally' done?"

6. **Compare to the inherited version.** "Where does what you just built differ from the standard
   answer? Is the difference an improvement, or did you miss something the standard captures?"

## Watch for

- **Reasoning by analogy disguised as reasoning.** "It's like X" is a copy, not a derivation. Ask
  for the mechanism, not the metaphor.
- **Stopping too early.** "Because that's how it works" is not bedrock. Keep going.

## Closing

Make the user state: **"The fundamentals are ___. Built up from just those, I now think ___."**
In their words. They should be able to defend it without citing authority.
