Related: [[Ergodic Theory]] · [[Birkhoff Ergodic Theorem]] · [[Invariant Measures]]

---

## Statement

Let $(X, \mathcal{B}, \mu, T)$ be a measure-preserving system with $\mu(X) < \infty$, and let $A \in \mathcal{B}$ with $\mu(A) > 0$. Then almost every point of $A$ returns to $A$ infinitely often:

$$\mu\left(\{x \in A : T^n x \in A \text{ for only finitely many } n\}\right) = 0$$

---

## Proof Sketch

Let $B = \{x \in A : T^n x \notin A \ \forall n \geq 1\}$ (points that never return). The sets $T^{-n}B$ are pairwise disjoint (else a point would return), so by finite total measure:

$$\sum_{n \geq 0} \mu(T^{-n}B) = \sum_{n\geq 0} \mu(B) < \infty \implies \mu(B) = 0$$

Applying this to $T^k$-iterates handles "infinitely often" rather than just "at least once."

> [!note] No ergodicity required
> Poincaré recurrence needs only finite measure and measure preservation — unlike Birkhoff's theorem, it says nothing about ergodicity.

---

## Finite-measure recurrence

If $T$ preserves a finite measure, almost every point of a measurable set $A$ returns to $A$ infinitely often. The theorem does not say every point returns, nor does it provide a uniform bound on return time. The finite-measure hypothesis is essential; dissipative systems on infinite-measure spaces can have wandering sets of positive measure. Recurrence underlies the qualitative existence of recurrent trajectories in measure-preserving dynamics.

## Return-time interpretation

For almost every $x\in A$, there are arbitrarily large $n$ such that $T^nx\in A$. The first return time is finite almost everywhere on $A$, and Kac’s lemma relates its conditional mean to $1/\mu(A)$ in an ergodic probability-preserving system. Recurrence gives no universal bound for each individual point or a prescribed return interval.

---

---

## Measure-Theoretic Meaning

If $T$ preserves a finite measure and $A$ is measurable, almost every point of $A$ returns to $A$ infinitely often. “Almost every” is essential: exceptional points may exist, and the theorem gives no uniform return-time bound. Applying the result to a countable basis of a compact metric space yields recurrence to every neighborhood for almost every point, under the corresponding full-measure conclusion.

For an irrational rotation of the circle, every orbit is dense, so every point returns arbitrarily close to its starting point. Poincaré recurrence is weaker: it needs only finite invariant measure and does not imply dense orbits, minimality, or periodicity.

The finite-measure assumption cannot simply be dropped. Translation by one on the real line with Lebesgue measure preserves an infinite measure but points do not return to bounded intervals. Recurrence follows from measure preservation plus the impossibility of infinitely many disjoint equal-measure iterates inside a finite-measure set.

---

## Practice Problems

1. Explain why finiteness of $\mu(X)$ is essential to the proof.
2. Give a measure-preserving system on infinite measure space where recurrence fails.
3. Show that recurrence applies to any measurable set, not just "nice" ones.

---
