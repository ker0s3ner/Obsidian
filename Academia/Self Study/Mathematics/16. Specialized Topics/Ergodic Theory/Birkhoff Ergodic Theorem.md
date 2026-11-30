Related: [[Ergodic Theory]] · [[Poincare Recurrence]] · [[Ergodicity and Mixing]]

---

## Statement

Let $(X, \mathcal{B}, \mu, T)$ be a measure-preserving system and $f \in L^1(\mu)$. Then the time average converges almost everywhere:

$$\lim_{n\to\infty} \frac{1}{n}\sum_{k=0}^{n-1} f(T^k x) = f^*(x) \quad \text{for a.e. } x$$

where $f^*$ is $T$-invariant, and $\int f^* \, d\mu = \int f \, d\mu$.

---

## Ergodic Case

If $T$ is **ergodic**, every invariant function is constant a.e., so:

$$\lim_{n\to\infty} \frac{1}{n}\sum_{k=0}^{n-1} f(T^k x) = \int_X f \, d\mu \quad \text{for a.e. } x$$

Time averages equal space averages — the theorem's central slogan.

> [!tip] Why this matters
> This is the rigorous justification for treating long-run time averages (e.g. in statistical mechanics) as equal to ensemble/phase-space averages.

---

## Invariant limit of averages

For a measure-preserving transformation $T$ and $f\in L^1$, Birkhoff’s theorem says $A_Nf(x)=N^{-1}\sum_{k=0}^{N-1}f(T^kx)$ converges almost everywhere to a $T$-invariant function. Its integral equals $\int f\,d\mu$. If $T$ is ergodic, the limit is the constant integral almost everywhere. The conclusion is pointwise almost everywhere, not uniform; the maximal ergodic theorem is a key tool in the proof.

## Example: irrational rotation

For an irrational rotation $T(x)=x+\alpha\pmod1$ of the circle with Lebesgue measure, ergodicity implies $N^{-1}\sum_{k<N}f(T^kx)\to\int_0^1f(x)dx$ for almost every starting point and every fixed $f\in L^1$. If $f$ is continuous, unique ergodicity strengthens the convergence to uniform in the starting point. The almost-everywhere and uniform conclusions use different hypotheses.

---

---

## What the Limit Represents

Let $(X,\mathcal B,\mu,T)$ be a probability-preserving system and $f\in L^1(\mu)$. Birkhoff's theorem says the time averages $N^{-1}\sum_{k=0}^{N-1}f(T^kx)$ converge for almost every $x$ to a $T$-invariant function. This limit is the conditional expectation of $f$ onto the invariant sigma-algebra. If the system is ergodic, every invariant integrable function is almost everywhere constant, so the limit equals $\int f\,d\mu$.

For irrational rotation $T(x)=x+\alpha\pmod1$ of the circle with Lebesgue measure, ergodicity implies that for almost every starting point (in fact every point for continuous $f$ by unique ergodicity), averages of a continuous observable converge to its space average. The distinction between almost-everywhere and uniform convergence depends on the hypotheses and theorem used.

The theorem applies to integrable observables, but the limit need not equal the global mean without ergodicity. Always identify the invariant sigma-algebra before interpreting the limiting value.

---

## Practice Problems

1. State the ergodic hypothesis precisely and explain why it's needed for the space-average conclusion.
2. Apply Birkhoff's theorem to an irrational rotation of the circle.
3. Explain the difference between Birkhoff's a.e. convergence and von Neumann's $L^2$ convergence.

---
