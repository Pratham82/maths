---
name: wrap-up
description: Record a finished maths session, including his note, mistakes, skill levels and progress. Use when the user says "wrap up", "log this", "save this session", or at the end of /learn.
---

# Wrap up

Write down only what really happened. Dates use Asia/Kolkata.

1. **His note.** For a new topic, ask him to explain it in his own words using the headings in `Notes/_template.md`, one at a time. Fix facts by asking about them, then write what he said, lightly tidied, to `Notes/<topic>.md`. Leave a heading empty if he didn't cover it. Set `status: draft`, or `done` once every heading is filled.
2. **`progress/MISTAKES.md`:** add a row for each new mistake: the question, the step that broke, and what to remember. Tick an old one only if he got it right today without help.
3. **`progress/SKILL-MAP.md`:** add one evidence line per topic touched, update "Last checked", and change levels only as `CLAUDE.md` allows.
4. **`progress/FIRST-TWO-WEEKS.md`:** tick a row only if he says it's done.
5. **`README.md`:** tick a section or milestone only if he says he has finished it. Then move the "next" marker, in the form `(next: adding fractions)`, to where he will continue.
6. Show what changed in a few lines, and what to start with next time.
7. **Commit and push only if he asks,** with `maths: <topic>`.

Never invent an answer, raise a level or tick a box he didn't earn.
