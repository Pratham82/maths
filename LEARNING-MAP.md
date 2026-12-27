# Learning map

What to learn, in order, and where to practise it. Topic names are exactly as they appear in [Mathua](https://mathua.com) and [Ganit Path](https://ganit-path-steel.vercel.app).

- **★ means practise it extra.** For everything else, move on once the app marks it as passed.
- Work through the sections in order, except **vectors: start section 1 alongside section 2**.
- Don't finish whole Mathua domains. Most have 120 to 200 topics, far more than machine learning needs.

## Stages

| When | Domains | Why I need them | Sections |
| --- | --- | --- | --- |
| Now | Arithmetic, Fractions, Pre-Algebra, Algebra | The base for everything else | 0, 2, 4, 5 |
| Alongside | Linear Algebra: vectors first, then matrices | How AI models store and process data | 1, 3 |
| After Algebra | Statistics, Calculus I | Handling data, and how models learn | 6, 7, 9 |
| Last | Calculus III (gradients only), Machine Learning, Probability Theory (entropy and KL divergence only) | Putting it all together | 8, 10, 11, 12 |

```mermaid
flowchart LR
    S0["0 · Arithmetic and fractions"] --> S2["2 · Pre-algebra"] --> S4["4 · Algebra and functions"] --> S5["5 · Exponentials, logs, sums"]
    S0 --> S1["1 · Vectors"] --> S3["3 · Matrices"]
    S5 --> S6["6 · Statistics"] --> S7["7 · Calculus I"] --> S8["8 · Gradients"]
    S6 --> S9["9 · Probability"]
    S3 --> S10["10 · Neural networks"]
    S8 --> S10
    S9 --> S10
    S10 --> S11["11 · Attention"] --> S12["12 · Training and information theory"]
    S1 -.-> M1(["Milestone 1: cosine similarity"])
    S8 -.-> M2(["Milestone 2: gradient descent"])
    S11 -.-> M3(["Milestone 3: attention"])
    S12 -.-> M4(["Milestone 4: Adam and KL divergence"])
```

## Sections

### 0. Arithmetic and fractions

Every later topic uses these. Ganit Path starts after Std 7, so it has no fractions topics: practise them in Mathua and Khan Academy.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Factors and primes | Find factors of a number, Identify prime numbers, Prime factorization *(Arithmetic)* | – |
| **HCF and LCM** ★ | Greatest common factor, Least common multiple *(Arithmetic)* | – |
| **Equivalent fractions, simplifying** ★ | Find equivalent fractions, Reduce fraction to lowest terms *(Fractions)* | – |
| Comparing fractions | Compare fractions: which is larger *(Fractions)* | – |
| **Adding and subtracting with different bottoms** ★ | Add fractions with same denominator, Subtract fractions with same denominator, Add fractions with different denominators, Subtract fractions with different denominators *(Fractions)* | – |
| **Multiplying and dividing fractions** ★ | Multiply fractions, Divide fractions by multiplying by reciprocal *(Fractions)* | – |
| Fractions as decimals, mixed numbers | Convert fraction to decimal, Convert mixed number to improper fraction *(Fractions)* | – |
| **Negative numbers** ★ | Negative numbers on number line, Add and subtract negative numbers, Multiply and divide with negatives *(Arithmetic)* | Negative numbers |
| Powers and square roots | Exponents: base and power, Square roots of perfect squares *(Arithmetic)* | Square roots |
| **Order of operations (BODMAS)** ★ | Order of operations without exponents, BODMAS with exponents *(Arithmetic)* | – |

### 1. Vectors

How AI models store words, images and users. Start this early, alongside section 2.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Points on a graph | Plot points on the coordinate plane *(Geometry)* | – |
| What a vector is | Vectors: magnitude and direction *(Linear Algebra)* | What a vector is |
| Adding and scaling vectors | Vector addition and scalar multiplication *(Linear Algebra)* | Adding and scaling vectors |
| **Dot product** ★ | Dot product of two vectors *(Linear Algebra)* | The dot product |
| Length of a vector (norm) | The norm of a vector *(Linear Algebra)* | Pythagoras and distance, Length of a vector |
| **Cosine similarity** ★ | Cosine similarity between vectors *(Linear Algebra)* | Cosine similarity |

### 2. Pre-algebra

Letters, brackets and simple equations.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| **Negatives in longer sums** ★ | Subtracting negative numbers, Order of operations with negatives *(Pre-Algebra)* | Negative numbers |
| Ratios and proportions | What is a ratio, Simplify a ratio, Solve a proportion *(Pre-Algebra)* | – |
| Variables and expressions | What is a variable, Evaluate expression at given value of x, Identify and collect like terms *(Pre-Algebra)* | Letters and like terms |
| **Expanding brackets** ★ | Distributive property *(Pre-Algebra)* | Expanding brackets |
| **Simple equations** ★ | Solve x + b = c, Solve ax = c, Solve ax + b = c *(Pre-Algebra)* | Equations with one unknown |
| **Unknown on both sides** ★ | Equations with variables on both sides *(Pre-Algebra)* | Unknown on both sides |
| Zero and negative exponents | Zero exponent rule, Negative exponents *(Pre-Algebra)* | Laws of exponents |

### 3. Matrices

Every neural network layer is a matrix multiplication.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Rows, columns and shapes | Matrices: rows, columns, and entries *(Linear Algebra)* | Matrices and their shapes |
| Adding and scaling matrices | Matrix addition and scalar multiplication *(Linear Algebra)* | – |
| Transpose | The transpose of a matrix *(Linear Algebra)* | Transpose |
| **Matrix multiplication** ★ | Matrix multiplication *(Linear Algebra)* | Matrix times vector, Matrix times matrix |

### 4. Algebra and functions

A neural network is functions inside functions.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| **Slope and y = mx + b** ★ | Slope of a line from two points, Slope-intercept form y = mx + b, Graph a linear equation *(Algebra)* | Slope of a line, Equation of a line |
| Functions and f(x) | What is a function: domain and range, Function notation f(x), Evaluate a function at a given value, Linear functions and their graphs *(Algebra)* | Function notation |
| **Functions inside functions** ★ | Composite functions *(Algebra)* | Functions inside functions |
| **Longer equations** ★ | Solve multi-step equations *(Algebra)* | Rearranging formulas |
| Two equations, two unknowns | Systems of equations: substitution method *(Algebra)* | Two equations, two unknowns |
| Polynomials and multiplying brackets | What is a polynomial: terms and degree, Add and subtract polynomials, Multiply monomial by polynomial, Multiply two binomials using FOIL *(Algebra)* | Multiplying two brackets |
| Factorising | Factor out the greatest common factor, Factor trinomials of the form x² + bx + c *(Algebra)* | Taking out a common factor, Factorising quadratics |
| Quadratic equations | Solve quadratics by factoring *(Algebra)* | Quadratic equations by factorising |

### 5. Exponentials, logs and sums

Needed for softmax, loss functions and reading formulas in papers.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Exponential functions | Exponential functions: growth and decay, Evaluate exponential expressions *(Algebra)* | Exponential growth |
| Logarithms | What is a logarithm, Evaluate logarithms *(Algebra)* | Logarithms |
| **Laws of logs** ★ | Properties of logarithms *(Algebra)* | Laws of logs |
| The number e and the sigmoid | The natural base e, Sigmoid function (logistic function) *(Algebra)* | – |
| Arithmetic sequences | Arithmetic sequences, Sum of arithmetic series *(Algebra)* | Arithmetic sequences |
| **Sigma notation** ★ | Sigma notation *(Algebra)* | Sigma notation |

### 6. Basic statistics

For scaling data and judging models.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Mean | Calculate the mean *(Statistics)* | Mean and median |
| **Variance and standard deviation** ★ | Variance, Standard deviation *(Statistics)* | Variance and standard deviation |
| Z-score | The z-score *(Statistics)* | Scaling features |

### 7. Calculus I

Training a model means following slopes downhill.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Geometric sequences | Geometric sequences *(Algebra)* | Geometric sequences and sums |
| Limits and continuity | Concept of a limit, Estimate limits numerically, Limit laws and properties, Continuity and types of discontinuity *(Calculus I)* | Limits |
| **The derivative is a slope** ★ | Derivative as slope of tangent line *(Calculus I)* | The derivative is a slope |
| **Power rule** ★ | Power rule for differentiation, Sum and difference rules *(Calculus I)* | The power rule |
| Product rule | Product rule *(Calculus I)* | The product rule |
| **Chain rule** ★ | Chain rule *(Calculus I)* | The chain rule |
| Derivatives of eˣ and ln x | Derivatives of e^x and ln(x) *(Calculus I)* | Derivatives of eˣ and ln x |
| Finding the lowest point | Fermat's theorem on stationary points, Critical points and the first derivative test *(Calculus I)* | Finding the lowest point |

### 8. Gradients and gradient descent

How a model with many weights learns.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| **Partial derivatives** ★ | Partial derivatives *(Calculus III)* | Partial derivatives |
| **The gradient** ★ | Gradient of a multivariable function *(Calculus III)* | The gradient |
| Chain rule with many variables | Chain rule in multivariable calculus *(Calculus III)* | Chain rule with many paths |
| Mean squared error | Mean squared error loss *(Machine Learning)* | Mean squared error |
| **Gradient descent** ★ | Gradient descent *(Machine Learning)* | Gradient descent |
| SGD | Stochastic gradient descent *(Machine Learning)* | Batches, epochs and SGD |

### 9. Probability

A language model outputs probabilities.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Basic probability | Basic probability: P(event) = favourable / total, Complement of an event, Compound events: and / or *(Statistics)* | Basic probability, This or that |
| **Conditional probability** ★ | Conditional probability *(Statistics)* | Conditional probability |
| Bayes' rule | Bayes' theorem *(Statistics)* | Bayes' rule |
| **Random variables and expected value** ★ | Discrete random variables, Expected value of a random variable, Continuous random variables *(Statistics)* | Expected value |
| Normal distribution | Normal (Gaussian) distribution *(Statistics)* | The normal distribution |

### 10. Neural networks

Putting vectors, functions and gradients together.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| A single neuron | Perceptron *(Machine Learning)* | A single neuron |
| **Forward pass** ★ | Forward pass *(Machine Learning)* | A layer and the forward pass |
| Sigmoid | Solving exponential equations *(Precalculus)*<br>Sigmoid activation *(Machine Learning)* | Sigmoid and logistic regression |
| **Cross-entropy loss** ★ | Cross-entropy loss *(Machine Learning)* | Cross-entropy loss |
| Logistic regression | Logistic regression *(Machine Learning)* | Sigmoid and logistic regression |
| **Backpropagation** ★ | Backpropagation in neural networks *(Machine Learning)* | Backpropagation |

### 11. Attention

The core of every transformer.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| **Softmax** ★ | – | Softmax |
| Convolutional and recurrent networks | Convolutional neural networks, Recurrent neural networks *(Machine Learning)* | Convolutions |
| **Attention** ★ | Transformers and attention *(Machine Learning)* | Attention |

### 12. Training and information theory

Making training work, and measuring language models.

| Concept | In Mathua | In Ganit Path |
| --- | --- | --- |
| Vanishing and exploding gradients | Vanishing and exploding gradients *(Machine Learning)* | – |
| Regularisation and overfitting | Regularization (L2 weight decay), Overfitting and generalization *(Machine Learning)* | Regularisation, Bias, variance and validation |
| **Momentum and Adam** ★ | Momentum and Adam optimization, Adam optimizer details *(Machine Learning)* | Momentum, Adam |
| **Entropy** ★ | Expectation of a function of a random variable, Entropy of a random variable *(Probability Theory)* | Entropy |
| **KL divergence** ★ | Relative entropy and mutual information *(Probability Theory)* | KL divergence |

## Later

Useful, but none of the milestones needs them first:

- Sine, cosine and the unit circle (for position in transformers)
- Matrix inverse, determinant, rank, eigenvalues, SVD (rank explains LoRA)
- Jacobian and Hessian
- Maximum likelihood

## Skip for now

Everything else in Mathua, including Topology, Real Analysis, Abstract Algebra, the physics domains, and the advanced end of Linear Algebra (quotient spaces, exact sequences, iterative solvers). Trigonometry and Precalculus: open a topic only when something above asks for it. Discrete Math can come later, as it also helps with [DSA](https://github.com/Pratham82/DSA).

## Where the two apps differ

- **Fractions and basic arithmetic** are only in Mathua. Ganit Path starts after Std 7.
- **Softmax** is a topic in Ganit Path but not in Mathua.
- **Vectors** open sooner in Mathua. Ganit Path asks for square roots, Pythagoras and sigma notation before the dot product.
- **Attention** in Mathua needs convolutional and recurrent networks first. Ganit Path goes straight from softmax to attention.
- **KL divergence:** use the Probability Theory version in Mathua ("Relative entropy and mutual information"). The Information Theory one needs many more topics first.

Checked against the source code of both apps on 27 December 2026. Names may change later.
