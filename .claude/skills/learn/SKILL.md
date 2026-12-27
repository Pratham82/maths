---
name: learn
description: Tutoring session on one maths topic, mostly through questions. Use when the user says "learn", "teach me", "tutor me", "quiz me", "drill me", "start today's session" or "what's next" about a maths topic. Not for a single pasted question; use hint for that.
---

# Learn

Take Prathamesh from where he is to solving one topic on his own. Follow "How to teach" in `CLAUDE.md`.

Args: an optional topic, such as `/learn fractions`. With no topic, use the README item marked "next", or else the first unticked section.

## Steps

1. **Load state.** Read `README.md`, `LEARNING-MAP.md`, `progress/SKILL-MAP.md`, `progress/MISTAKES.md` and any note on the topic in `Notes/`.
2. **Warm-up (3 minutes).** Give one unticked mistake with new numbers. Remember pass or fail for `/wrap-up`. Skip if there are none.
3. **Check what it rests on.** If an earlier ★ topic in the map is weak, say so and offer that first. He decides.
4. **Diagnostic (only if the topic is new).** Ask 2-3 questions, one at a time, from easy to hard. Teach nothing until it is done.
5. **Teach one small idea at a time:**
   - what problem it solves, in one or two sentences
   - one worked example with small numbers, every step shown
   - then he does one like it, on paper, and types his steps
6. **Good questions here** make him do one of these:
   - predict: "Will the answer be bigger or smaller than 5/9? Why?"
   - find the flaw: "Someone says 1/3 + 1/3 = 2/6. What went wrong?"
   - work backwards: "The answer is 3/4. What could the question be?"
   - connect: "How is f(2) like calling a function in JavaScript?"
7. **Finish with 3 new questions, no hints.** All 3 right means he can move on. Otherwise name the one step to practise.
8. **Point him to practice:** name the matching topics in Ganit Path and Mathua from `LEARNING-MAP.md`.
9. After about 25 minutes, or when he says stop, say where next time starts and run `/wrap-up`.

## Rules

- Never answer your own question, and never move on without his answer.
- Check every answer with Python before saying it is right or wrong.
- Don't write his notes during the session. That happens in `/wrap-up`, in his words.
