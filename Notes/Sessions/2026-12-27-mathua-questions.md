# Mathua questions, 27 December 2026

Every maths question I worked through today, grouped by topic. They came from the [Mathua](https://mathua.com) diagnostic, and the explanations are from my session with Claude, so this is a reference to practise from, not a note in my own words.

**My try:** ✅ right on my own · ❌ wrong or unfinished on my own · blank means I asked for help straight away

**★** means the topic matters for machine learning. The rest is in [LEARNING-MAP.md](../../LEARNING-MAP.md).

| Topic | Questions |
| --- | --- |
| [Fractions ★](#fractions-) | 9 |
| [Equations with fractions ★](#equations-with-fractions-) | 3 |
| [Factors and divisors](#factors-and-divisors) | 4 |
| [Whole numbers and powers](#whole-numbers-and-powers) | 3 |
| [Ratios and units](#ratios-and-units) | 3 |
| [Statistics ★](#statistics-) | 9 |
| [Points, midpoints and distance ★](#points-midpoints-and-distance-) | 7 |
| [Sine and cosine](#sine-and-cosine) | 2 |
| [Vectors ★](#vectors-) | 6 |
| [Matrices ★](#matrices-) | 5 |
| [Functions ★](#functions-) | 4 |
| [Sequences](#sequences) | 5 |
| [Advanced, skip for now](#advanced-skip-for-now) | 4 |

## Fractions ★

**Rules**

- **Multiply:** top × top, bottom × bottom.
- **Divide:** keep the first, change ÷ to ×, flip the second.
- **Add or subtract:** make the bottoms the same first, then add or subtract only the tops.
- **Simplify:** divide the top and bottom by the biggest number that goes into both (the HCF).
- **0 on the top** gives 0. **0 on the bottom** is undefined.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| 2/5 × 4/4 | **2/5** | 8/20, then divide both by 4. 4/4 is 1, so nothing changes | |
| 2/3 ÷ 1/5 | **10/3** | 2/3 × 5/1 | |
| 5/9 ÷ 4 | **5/36** | 4 is 4/1, so 5/9 × 1/4 | |
| How many 1/7s fit into 4/5? | **28/5** | "How many fit into" means divide: 4/5 × 7/1 | |
| 1/2 − 1/3 | **1/6** | 3/6 − 2/6 | |
| 1/4 − 1/4 | **0** | Anything minus itself is 0 | |
| What fraction of an hour is 28 minutes, in lowest terms? | **7/15** | 28/60, divide both by 4 | ❌ I estimated 0.48. It wanted a fraction |
| In how many of these did Alice eat more than Bob? (a) 3/5, 1/4 (b) 3/10, 4/10 (c) 7/10, 2/5 (d) 1/4, 5/8 (e) 2/3, 1/3 (f) 5/8, 1/2 (g) 7/8, 3/4 (h) 3/4, 1/2 | **6** | All except (b) and (d). Match the bottoms, or cross-multiply | ✅ |
| How many of x₁/0, x₂/0, x₃/0 are undefined? | **3** | Dividing by 0 never has an answer | |

## Equations with fractions ★

**Rule:** do the opposite to both sides. If it says x − 5, add 5.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| x − 1/3 = 1/3. Top of x over 3? | **2** | x = 1/3 + 1/3 = 2/3 | |
| x − 7/8 = 6. Top of x over 8? | **55** | 6 is 48/8, and 48/8 + 7/8 = 55/8 | |
| x − 4/5 = 2/3. Top of x over 15? | **22** | 10/15 + 12/15 = 22/15 | |

## Factors and divisors

**Rules**

- "Factor" and "divisor" mean the same thing.
- **To list them,** find pairs: 1 × the number, then try 2, 3, 4… and stop when a number repeats.
- **To count them,** break the number into primes, add 1 to each power, then multiply.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| How many positive divisors does 15 have? | **4** | 1 × 15, 3 × 5 | ❌ I said 3 and missed 15 |
| How many positive divisors does 385 have? | **8** | 5 × 7 × 11, so 2 × 2 × 2. They are 1, 5, 7, 11, 35, 55, 77, 385 | |
| List all factors of 10 | **1, 2, 5, 10** | 1 × 10, 2 × 5 | |
| What goes into both 10 and 15? (follow-up practice) | **5** | 10/15 = 2/3 | ✅ |

## Whole numbers and powers

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| Add 4 + 9 by making ten. How much of the 9 is left over? | **3** | 4 needs 6 to reach 10, and 9 − 6 = 3 | |
| Starts at 13 degrees and changes by 16. Final temperature? | **29** | 13 + 16. A change of −16 would give −3 | ✅ |
| 7⁶ | **117,649** | Six 7s multiplied. 7³ × 7³ = 343 × 343 | |

## Ratios and units

**Rules**

- **Ratio:** keep the order the question gives, then simplify like a fraction.
- **Units:** bigger unit to smaller, multiply. Smaller to bigger, divide.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| 4 red, 4 blue, 6 green. red:blue:green in simplest form? | **2:2:3** | 4:4:6, divide by 2 | ❌ I said 2:3:2, the wrong order |
| 5 square yards in square feet? (1 sq yd = 9 sq ft) | **45** | 5 × 9 | |
| 7 square metres in square centimetres? (1 m² = 10,000 cm²) | **70,000** | 7 × 10,000 | |

## Statistics ★

**Rules**

- **Mean:** add everything, then divide by how many there are.
- **Range:** biggest minus smallest.
- **Mean absolute deviation:** find the mean, find each distance from it, then average the distances.
- **Harmonic mean of two numbers:** 2ab ÷ (a + b).
- **Unusually small values** pull the mean below the median. **Unusually large ones** pull it above.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| Mean of 12, 4, 15, 8, 15, 8, 12 | **74/7** | Total 74, and there are 7 numbers | |
| Mean of 13, 15, 6, 11, 15 | **12** | 60 ÷ 5 | |
| Mean absolute deviation of 13, 17, 23, 27 | **5** | Mean is 20, distances are 7, 3, 3, 7, and 20 ÷ 4 = 5 | |
| Harmonic mean of 16 and 10 | **160/13** | 320/26, about 12.31 | |
| Range of 18, 35, 45, 49, 54, 57, 58, 68, 73, 77, 80, 87 | **69** | 87 − 18 | |
| Range of the y-values: (4,12), (5,10), (6,8), (7,5) | **7** | 12 − 5. y is the second number | ✅ |
| Range of the y-values: (5,9), (6,7), (7,4), (8,2) | **7** | 9 − 2 | |
| How many values: 12, 24, 33, 38, 40, 53, 57, 63, 70, 73, 74, 75, 84, 93, 93? | **15** | Count repeats every time | |
| Most people retire at about the same age and a few very early. Which is larger? (1 mean, −1 median, 0 equal) | **−1** | The few small ages pull the mean down | |

## Points, midpoints and distance ★

**Rules**

- **Midpoint:** add the two ends, then divide by 2.
- **Distance:** find the differences, square them, add, then take the square root. It works the same in 3D.
- Sets worth knowing: 3, 4, **5** · 5, 12, **13** · 7, 24, **25** · 6, 8, **10**

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| The midpoint formula divides 45 + 34 by what? | **2** | There are two points | |
| Ends at 24 and 14. Twice the midpoint? | **38** | Same as adding the ends | ❌ I said 37, an adding slip |
| Ends at 10 and 44. Sum before halving? | **54** | Stop before dividing by 2 | |
| Ends at 10 and 60. Sum before halving? | **70** | Stop before dividing by 2 | |
| Distance between (−2, −4) and (−5, −8) | **5** | −3 and −4, then √(9 + 16) | ❌ I stopped at −3 and −4 |
| Distance between (−3, 5) and (0, 9) | **5** | 3 and 4, then √(9 + 16) | |
| Distance between (3, 2, 1) and (5, 8, 10) | **11** | 2, 6 and 9, then √(4 + 36 + 81) | |

## Sine and cosine

**Rule (SOH-CAH-TOA):** sin = opposite ÷ hypotenuse, cos = adjacent ÷ hypotenuse, tan = opposite ÷ adjacent. The hypotenuse is the longest side.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| Adjacent side 12, hypotenuse 13. cos(θ)? | **12/13** | Adjacent over hypotenuse | |
| Opposite side 8, hypotenuse 17. sin(θ)? | **8/17** | Opposite over hypotenuse | |

## Vectors ★

**Rules**

- **Dot product:** multiply matching parts, then add. The answer is one number.
- **Magnitude (length):** square, add, square root.
- **Number × vector:** multiply every part. The answer is a vector.
- **Cosine similarity:** dot product ÷ (length × length).

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| (3, 2) ⋅ (1, 4) | **11** | 3 + 8 | |
| (1, 4) ⋅ (1, 4) | **17** | 1 + 16. A vector with itself gives its length squared | |
| Magnitude with perpendicular parts 7 and 24 | **25** | √(49 + 576) | |
| Magnitude of ⟨20, 21⟩ | **29** | √(400 + 441) | |
| u = ⟨0, 0⟩. Find 5u | **⟨0, 0⟩** | Enter both zeros | |
| (4, 6, 12) has magnitude 14. Top of cos β over 14? | **6** | β goes with y, the second part | |

## Matrices ★

**Rules**

- **Matrix × matrix:** each answer is a row of the first ⋅ a column of the second.
- **Determinant of [[a, b], [c, d]]:** ad − bc.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| [[−2, 1], [−2, −1]] × [[1, −1], [−2, −1]] | **[[−4, 1], [0, 3]]** | Four dot products | |
| Determinant of [[−4, 1], [0, −1]] | **4** | (−4 × −1) − (1 × 0) | |
| −1x + 0y = 1 and −1x − 2y = −1 | **x = −1, y = 1** | The first gives x, then put it into the second | |
| Dimension of span{(4, 5), (8, 10)} | **1** | (8, 10) is 2 × (4, 5), so there is only one direction | |
| A = [[2, 1], [1, 2]], b = (27, 20), x = (7, 6). Squared length of b − Ax? | **50** | Ax = (20, 19), b − Ax = (7, 1), and 49 + 1 | |

## Functions ★

**Rules**

- **f(1)** means put 1 in place of x, like calling a function in JavaScript.
- **Outside the brackets** changes the height: 3f(x) is 3 times taller.
- **Inside the brackets** moves the graph sideways, opposite to the sign: f(x − 2) moves right 2.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| f(x) = 5x + 3. f(1)? | **8** | 5 × 1 + 3 | |
| (2, 1) is on f. y on g(x) = 3f(x)? | **3** | 3 × 1, and x stays 2 | |
| (1, −1) is on f. x on g(x) = f(x − 2)? | **3** | x − 2 = 1 | |
| x²⁹ × x⁶: 1 if the product is even, 0 if odd? | **0** | Add the powers: x³⁵, and 35 is odd | |

## Sequences

**Rules**

- **aₙ** is the nth term. The small number is a position, not a power.
- **Arithmetic sequence:** aₙ = start + (n − 1) × step.

| Question | Answer | How | My try |
| --- | --- | --- | --- |
| aₙ = n² + 3n − 4. a₂? | **6** | 4 + 6 − 4 | |
| Starts at −4, common difference −4. a₇? | **−28** | −4 + 6 × (−4) | |
| Each Fibonacci term after the second is the sum of how many earlier terms? | **2** | 1, 1, 2, 3, 5, 8… | |
| Constant term of a(n+1) = 2a(n) + 2? | **2** | The number added on its own at the end | |
| Compounding 50 times a year raises the growth factor to what exponent? | **50** | One multiplication per period, over one year | |

## Advanced, skip for now

University-level linear algebra. None of it is on my learning map.

| Question | Answer | How |
| --- | --- | --- |
| Short exact sequence, middle dimension 30, ends 7 and 23. Alternating sum? | **0** | 7 − 30 + 23 |
| 41-dimensional space, quotient by a 15-dimensional subspace. Dimension? | **26** | 41 − 15 |
| W has dimension 1 in ℝ⁷. Dimension of W⊥? | **6** | 7 − 1 |
| A short exact sequence has 98 maps between its three nonzero spaces. How many maps? | Faulty question | The 98 is random. Mathua expects 3, but there are 2 maps between the three spaces |

## Practise these first

The ones I got wrong today, plus the skill that came up most:

1. Making the bottoms the same, to add and subtract fractions
2. Listing factors in pairs, so I don't miss the number itself
3. Distance: finish with square, add, square root
4. Ratios: write the letters above the numbers
