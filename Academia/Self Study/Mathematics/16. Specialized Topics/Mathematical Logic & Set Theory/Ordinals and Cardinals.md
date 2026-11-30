Related: [[ZFC Axioms]] · [[Mathematical Logic & Set Theory]] · [[Cardinal Arithmetic]]

---

## Ordinals

An **ordinal** is a transitive set well-ordered by $\in$. Ordinals extend the natural numbers into the transfinite:

$$0, 1, 2, \ldots, \omega, \omega+1, \ldots, \omega \cdot 2, \ldots, \omega^2, \ldots$$

Every well-ordered set is order-isomorphic to a unique ordinal.

---

## Cardinals

A **cardinal** is an ordinal not in bijection with any smaller ordinal — it measures "size" rather than "order":

$$\aleph_0 < \aleph_1 < \aleph_2 < \cdots$$

$\aleph_0 = |\mathbb{N}|$; $2^{\aleph_0} = |\mathbb{R}|$ (the continuum).

> [!note] Ordinals vs. cardinals
> $\omega$ and $\omega+1$ are different ordinals but the same cardinal ($\aleph_0$) — cardinality forgets order, ordinals remember it.

---

## Order types and cardinalities

An ordinal represents the order type of a well-ordered set; each ordinal is the set of its predecessors. Ordinal addition and multiplication are order-sensitive and generally noncommutative. A cardinal measures size up to bijection, often identified with the least ordinal of that size. The successor cardinal $\kappa^+$ is the least cardinal larger than $\kappa$, while cofinality records the least order type of an unbounded subset. Do not confuse ordinal and cardinal arithmetic.

## Cofinality examples

The cofinality of $\omega$ is $\omega$, while the cofinality of a successor ordinal is one. An infinite cardinal is regular when its cofinality equals itself; $\aleph_0$ is regular, whereas $\aleph_\omega$ is singular with cofinality $\omega$. Cofinality measures how many smaller ordinals are needed to approach a limit and constrains unions and cardinal arithmetic.

---

## Practice Problems

1. Show that $\omega + 1 \neq \omega$ as ordinals but $|\omega+1| = |\omega|$ as cardinals.
2. Explain why every finite ordinal equals its own cardinality.
3. Order the ordinals $\omega \cdot 2$, $\omega + 3$, $2 \cdot \omega$ from smallest to largest.

---
