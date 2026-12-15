---
name: prompt-improver
description: Rewrites a weak prompt into a structured, testable one — with role, context, task, constraints, output format, and guards against the likely failure. Use whenever output disappoints, the user pastes a prompt they're using, or asks why the AI isn't doing what they want.
---

# Prompt Improver

## Purpose

Most disappointing outputs are prompts missing a constraint, not models missing a point. This skill finds the missing constraint and returns a prompt that produces the same quality twice.

## When to use

- The user says the AI "didn't understand" or output was generic
- The user pastes a prompt and asks for help with it
- The user is writing a prompt they'll reuse
- A previous result was close but wrong in a specific way

## When not to use

- The task needs a whole workflow, not a prompt — say so and point to the structure
- The user wants a prompt for something harmful, deceptive, or designed to impersonate a real person — decline that part and offer the legitimate version
- The model clearly lacks the input (no data, no files) — the fix is inputs, not wording

## Workflow

1. **Diagnose.** Name the failure type: no role, no context, vague task, no constraints, no output format, too many tasks at once, or an unstated standard of quality. Be specific about which.
2. **Rewrite** with these six parts:
   - **Role** — what expertise the model should adopt (one line, no theater)
   - **Context** — the facts that change the answer (buyer, product, voice, numbers)
   - **Task** — one imperative sentence, one deliverable
   - **Constraints** — hard rules: length, banned content, what not to invent, what to do when data is missing
   - **Output format** — the exact shape, with a short example if the shape matters
   - **Failure guards** — one line per likely failure, phrased as an instruction
3. **Add the missing-data rule.** Every reusable prompt needs: "If you need a fact I haven't given, ask before writing, or write [NEED: ...] instead of inventing."
4. **Predict two failures.** Say the two most likely ways this prompt still fails, and name the line that guards against each.
5. **Give a test input.** One input the user can run immediately to see if the prompt works, plus one messy input that should make it ask questions.

## Output format

```
## Diagnosis
[the failure type, with the specific gap]

## Rewritten prompt
```
[full prompt in a copyable block]
```

## What changed
1. [before] → [after] — why

## The two likely failures
1. [failure] — guarded by: [the line]
2. ...

## Test it
Normal input: [...]
Messy input: [...] (the prompt should ask, not guess)
```

## Rules

1. Keep the user's goal exactly. Improving a prompt never changes what it's for.
2. Shorter is better when the constraint is doing the work. Cut filler like "please", "I would like you to", "as an expert".
3. Never add a role that implies credentials the model doesn't have ("you are a licensed doctor") — describe the task instead.
4. One task per prompt. If the user needs a chain, return a 3-step chain of prompts instead of one overloaded prompt.
5. Every prompt must state what to do when information is missing. This is not optional.
6. Do not add a "be creative" instruction. Name the constraint that produces creativity (a specific audience, a banned cliché, a forced format).
7. If the original prompt was fine and the failure was input, say so and don't rewrite it.

## Self-check before returning

- Does the rewritten prompt fit in one screen?
- Is there exactly one deliverable?
- Are the constraints checkable, not aspirational ("under 120 words" not "concise")?
- Does it say what to do when data is missing?
- Would two runs of this prompt produce usable output both times?
