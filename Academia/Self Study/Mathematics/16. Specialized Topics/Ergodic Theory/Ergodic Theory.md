Related: [[16. Specialized Topics]]

---

## Overview

Ergodic theory studies long-term behavior of measure-preserving dynamical systems and explains when time averages agree with space averages.

## Key Concepts

A measure-preserving system is $(X,\mathcal{B},\mu,T)$ with $\mu(T^{-1}A)=\mu(A)$. It is ergodic when every invariant measurable set has measure $0$ or $1. Mixing is stronger: $\mu(T^{-n}A\cap B)\to\mu(A)\mu(B)$.

## Major Results

Birkhoff's ergodic theorem gives almost-everywhere convergence of time averages. The von Neumann mean ergodic theorem gives convergence in $L^2$. Poincare recurrence guarantees recurrent points in finite-measure systems.

## Invariant measures and time averages

A measure-preserving system consists of a probability space $(X,\mathcal B,\mu)$ and a measurable map $T$ satisfying $\mu(T^{-1}A)=\mu(A)$. The Koopman operator $Uf=f\circ T$ is an isometry on $L^2(\mu)$ (unitary when $T$ is invertible modulo null sets). Invariant functions satisfy $Uf=f$; ergodicity is equivalent to every invariant measurable set having measure $0$ or $1$, and also to invariant $L^2$ functions being almost everywhere constant.

The pointwise ergodic theorem states that for $f\in L^1$, the averages $N^{-1}\sum_{k=0}^{N-1}f(T^kx)$ converge almost everywhere to a $T$-invariant function. In an ergodic system the limit is the constant $\int f\,d\mu$. The theorem concerns almost-everywhere convergence, not necessarily convergence at every point or uniform convergence; unique ergodicity plus continuity on a compact space yields a stronger uniform statement.

In examples, first verify measure preservation, then identify invariant sets or functions. For an irrational rotation of the circle, Lebesgue measure is invariant and the system is ergodic; Fourier modes provide a direct check that no nonconstant invariant $L^2$ function exists.
## Related Topics

[[12. Analysis]] · [[10. Probability]] · [[20. Combinatorics]]

## Resources

- Peter Walters, *An Introduction to Ergodic Theory*
- Manfred Einsiedler and Thomas Ward, *Ergodic Theory with a View Towards Number Theory*

---

## Practice Problems

1. Verify that a rotation of the circle preserves Lebesgue measure.
2. Distinguish recurrence, ergodicity, and mixing.
3. Compute time averages for a periodic orbit.
4. State Birkhoff's theorem and identify its hypotheses.
