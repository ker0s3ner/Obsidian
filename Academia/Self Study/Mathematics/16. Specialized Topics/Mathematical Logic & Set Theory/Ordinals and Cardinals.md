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

---

## Ordinal Arithmetic versus Cardinality

Ordinal addition concatenates well-orders. Thus $1+\omega=\omega$ but $\omega+1$ is strictly larger than $\omega$: placing one point before an infinite sequence can be absorbed, while appending one point creates a new last element. Similarly, $2\cdot\omega=\omega$ as an order type of two successive copies of $\omega$, but $\omega\cdot2$ has two successive infinite blocks and is larger. Ordinal multiplication is not commutative.

Cardinality forgets order. Both $\omega$ and $\omega+1$ are countably infinite, so their cardinal is $\aleph_0$. Under choice, every set is bijective with a unique initial ordinal, allowing cardinals to be represented by ordinals; without choice, not every cardinal is well-orderable.

Cofinality measures how long an increasing sequence must be to be unbounded. $\operatorname{cf}(\omega)=\omega$, while $\operatorname{cf}(\omega_1)=\omega_1$. A limit ordinal can have smaller cofinality than its cardinality, as $\operatorname{cf}(\omega_\omega)=\omega$ illustrates.

---

## Practice Problems

1. Show that $\omega + 1 \neq \omega$ as ordinals but $|\omega+1| = |\omega|$ as cardinals.
2. Explain why every finite ordinal equals its own cardinality.
3. Order the ordinals $\omega \cdot 2$, $\omega + 3$, $2 \cdot \omega$ from smallest to largest.

---
