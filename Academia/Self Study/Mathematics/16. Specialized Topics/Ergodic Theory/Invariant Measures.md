Related: [[Ergodic Theory]] · [[Poincare Recurrence]] · [[Unique Ergodicity]]

---

## Definition

A measure $\mu$ on $X$ is **invariant** under $T : X \to X$ if $\mu(T^{-1}A) = \mu(A)$ for all measurable $A$ — the measure of a set equals the measure of its preimage.

---

## Krylov–Bogolyubov Theorem

If $X$ is a compact metric space and $T : X \to X$ is continuous, then there exists **at least one** $T$-invariant Borel probability measure.

**Idea of proof**: take Cesàro averages of the pushforwards of any starting measure, $\frac{1}{n}\sum_{k=0}^{n-1} T^k_* \mu_0$, and extract a weak-* convergent subsequence using compactness of the space of probability measures.

> [!tip] Why existence isn't automatic
> On non-compact spaces, mass can escape to infinity and no invariant probability measure need exist — compactness (or finiteness of an underlying measure) is what prevents this.

---

## Existence and invariance

A probability measure $\mu$ is invariant under $T$ when $\mu(T^{-1}A)=\mu(A)$ for every measurable set. For continuous maps on compact metric spaces, invariant probability measures exist by taking weak-star limits of empirical orbit measures. This compactness argument proves existence but not uniqueness or ergodicity. Invariance of a density can often be checked through the change-of-variables formula.

## Empirical measures

For $x\in X$, define the empirical measure $\mu_N=N^{-1}\sum_{k=0}^{N-1}\delta_{T^kx}$. On compact metric spaces, weak-star limit points of these measures are invariant because shifting the sum changes only two endpoint terms divided by $N$. This is the Krylov–Bogolyubov existence argument. Limit points can depend on $x$ and on the subsequence.

---

---

## Existence and Invariance Check

For a continuous map $T$ on a compact metric space, invariant probability measures exist. Starting from a point $x$, form empirical measures $\mu_N=N^{-1}\sum_{k=0}^{N-1}\delta_{T^kx}$. Compactness gives a weak-* convergent subsequence; any limit is invariant because averaging shifts the sum by only the first and last terms, whose contribution vanishes as $N\to\infty$. This is the Krylov–Bogolyubov argument.

An invariant measure satisfies $\mu(T^{-1}A)=\mu(A)$ for every measurable $A$. For an invertible measure-preserving transformation this is equivalent to preserving measure under $T$ itself. Existence does not imply uniqueness, ergodicity, or full support; these are separate properties.

For the doubling map on the circle, Lebesgue measure is invariant because the two inverse branches each contract lengths by one half. Checking invariance on intervals and then extending to the generated sigma-algebra is a standard method.

---

## Practice Problems

1. Verify Lebesgue measure is invariant under an irrational rotation of the circle.
2. Explain why weak-* compactness of probability measures on a compact space is needed in the Krylov–Bogolyubov argument.
3. Give an example of a continuous map on a non-compact space with no invariant probability measure.

---
