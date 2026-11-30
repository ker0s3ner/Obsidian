Related: [[Ergodic Theory]] · [[Birkhoff Ergodic Theorem]] · [[Unique Ergodicity]]

---

## Ergodicity

A measure-preserving system $(X,\mathcal{B},\mu,T)$ is **ergodic** if every $T$-invariant set has measure $0$ or $1$:

$$T^{-1}A = A \implies \mu(A) \in \{0,1\}$$

Equivalently, the system cannot be split into two invariant pieces of positive measure — it is "indecomposable."

---

## Mixing

$T$ is (strongly) **mixing** if:

$$\mu(T^{-n}A \cap B) \to \mu(A)\mu(B) \quad \text{as } n \to \infty$$

**Weak mixing** is a Cesàro-averaged version of this condition.

| Property | Strength |
|----------|----------|
| Ergodic | weakest |
| Weakly mixing | stronger |
| Mixing | strongest |

Mixing $\implies$ weakly mixing $\implies$ ergodic, but none of the implications reverse.

> [!example] Irrational rotation
> Rotation of the circle by an irrational angle is ergodic but **not** mixing — points stay correlated with their rotated images forever.

---

## Correlation decay

A measure-preserving system is ergodic when invariant sets have measure zero or one. It is mixing when $\mu(T^{-n}A\cap B)\to\mu(A)\mu(B)$ for measurable $A,B$, a strictly stronger property. Mixing implies ergodicity, while ergodicity does not imply mixing. Weak mixing is an intermediate notion characterized by ergodicity of the product system or vanishing of correlations on average.

## An ergodic system that is not mixing

An irrational rotation of the circle is ergodic with respect to Lebesgue measure but not mixing. The character $f(x)=e^{2\pi ix}$ evolves as $f(T^nx)=e^{2\pi in\alpha}f(x)$, so correlations retain modulus one instead of tending to zero. This explicit example shows that ergodicity rules out invariant sets, while mixing requires decay of correlations.

---

---

## Relations Between the Properties

Mixing implies weak mixing, and weak mixing implies ergodicity; converses fail in general. Ergodicity says invariant sets have measure zero or one. Mixing is stronger: for measurable $A,B$, $\mu(T^{-n}A\cap B)\to\mu(A)\mu(B)$. It describes asymptotic decorrelation, not just absence of invariant subsets.

An irrational circle rotation is ergodic with respect to Lebesgue measure but not mixing: correlations of suitable Fourier characters keep oscillating rather than converging to the product. A Bernoulli shift is mixing. These examples show that an orbit can distribute evenly without losing all memory of its initial phase.

For a measure-preserving map, ergodicity is equivalent to invariant $L^2$ functions being constant almost everywhere. Mixing can be tested through correlations of observables; for $f,g\in L^2$, $\int f\circ T^n\,g\,d\mu\to\int f\,d\mu\int g\,d\mu$.

---

## Practice Problems

1. Show that mixing implies ergodic.
2. Give an example of a system that is ergodic but not mixing.
3. Prove that the doubling map $x \mapsto 2x \mod 1$ is mixing.

---
