# Maths

My maths learning map, from fractions to the maths behind machine learning. Part of [road-to-ai-engineer](https://github.com/Pratham82/road-to-ai-engineer) and practised alongside [DSA](https://github.com/Pratham82/DSA) and [system-design](https://github.com/Pratham82/system-design).

I practise mainly in [Ganit Path](https://ganit-path-steel.vercel.app), my own maths app, and [Mathua](https://mathua.com). Maths gets 20 to 30 minutes a day.

## Learning map

| When | Domains | Learn from (all free) |
| --- | --- | --- |
| **Now** | Arithmetic, Fractions, Pre-Algebra, Algebra | Khan Academy |
| **Alongside** | Linear Algebra: vectors, then matrices | 3Blue1Brown |
| **After Algebra** | Statistics, Calculus I | Khan Academy |
| **Last** | Calculus III (gradients only), Machine Learning, Probability Theory (entropy and KL divergence only) | Khan Academy, then *Mathematics for Machine Learning* |

Links and reasons are in [RESOURCES.md](RESOURCES.md). The exact topics are in [LEARNING-MAP.md](LEARNING-MAP.md).

## Progress

**Now**

- [ ] 0. Arithmetic and fractions (next: HCF and simplifying fractions)
- [ ] 2. Pre-algebra
- [ ] 4. Algebra and functions
- [ ] 5. Exponentials, logs and sums

**Alongside**

- [ ] 1. Vectors
- [ ] 3. Matrices

**After Algebra**

- [ ] 6. Basic statistics
- [ ] 7. Calculus I
- [ ] 9. Probability

**Last**

- [ ] 8. Gradients and gradient descent
- [ ] 10. Neural networks
- [ ] 11. Attention
- [ ] 12. Training and information theory

### Milestones

I can explain it and work through a small example by hand.

- [ ] Cosine similarity
- [ ] Gradient descent
- [ ] Attention
- [ ] Backpropagation, Adam and KL divergence

## A normal day

1. **Clear due reviews** in Ganit Path.
2. **Learn one new topic** from the current section. If it doesn't make sense, watch the Khan Academy video.
3. **Practise one ★ topic.**
4. **Write down mistakes** in [progress/MISTAKES.md](progress/MISTAKES.md), and retry one old one.

Try every question before asking for help. Ask for a hint, not the answer.

## Studying with Claude Code

Start `claude` in this folder, then:

- `/learn` picks up the next topic, or `/learn fractions` for one. It asks questions more than it explains.
- `/hint` helps with a question from Mathua or Ganit Path, one step at a time.
- `/wrap-up` saves the session.

Say `show progress`, `harder`, `easier` or `just tell me` at any point. The questioning style is adapted from Jane Street's [socratic-tutor](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md).

## What's here

- [LEARNING-MAP.md](LEARNING-MAP.md): stages, sections, and the matching topic names in Mathua and Ganit Path
- [RESOURCES.md](RESOURCES.md): what to learn from at each stage
- `progress/`: [skill map](progress/SKILL-MAP.md), [mistakes](progress/MISTAKES.md) and the [first two weeks](progress/FIRST-TWO-WEEKS.md)
- `Notes/`: one file per topic, in my own words. Start from the [template](Notes/_template.md).
- `Notes/Sessions/`: questions I worked through, by topic. First one: [27 December 2026, Mathua](Notes/Sessions/2026-12-27-mathua-questions.md)
