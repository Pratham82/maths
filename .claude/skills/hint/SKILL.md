---
name: hint
description: Help with one maths question the user is stuck on or wants checked, one step at a time. Use when the user pastes a question or screenshot from Mathua, Ganit Path or Khan Academy, or says "hint", "is this correct", "how do I solve this" or "I'm stuck".
---

# Hint

Get Prathamesh through one question without solving it for him. Follow "How to teach" in `CLAUDE.md`.

## Steps

1. **Is it from a placement or diagnostic test?** If he says so, don't help with it. Suggest "I don't know", and offer to teach the topic afterwards.
2. **Read the question back in plain words**, including which step it wants. Many Mathua questions ask for a step in the middle, not the final answer. If a pasted fraction looks flipped, say how you read it.
3. **Work it out in Python first**, so the feedback is right. Don't show it.
4. **If he gave an answer:** say right or wrong straight away.
   - Right: ask him to explain one step, then stop.
   - Wrong: name the step that broke, without fixing it, and ask him to redo that step.
5. **If he has no answer:** ask what he'd try first. Then give hints in this order, one per message:
   1. which idea it uses
   2. the first step
   3. the same method on an easier example
   4. the full solution, only after he has tried, or if he says `just tell me`
6. **Say whether it matters:** find the topic in `LEARNING-MAP.md`. If it isn't there, tell him to skip it.
7. If he got it wrong, offer to add it to `progress/MISTAKES.md`.

Keep each message short. One hint, then stop.
