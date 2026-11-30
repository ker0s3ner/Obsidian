Related: [[Ordinals and Cardinals]] · [[The Continuum Hypothesis]] · [[Mathematical Logic & Set Theory]]

---

## Basic Operations

For infinite cardinals $\kappa, \lambda$:

$$\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$$

Addition and multiplication of infinite cardinals **collapse** — this is very different from ordinal arithmetic.

---

## Exponentiation

Cardinal exponentiation does not collapse the same way. Cantor's theorem:

$$2^\kappa > \kappa \quad \text{for every cardinal } \kappa$$

proved via a diagonal argument showing no surjection $\kappa \to \mathcal{P}(\kappa)$ exists.

> [!example] Diagonal argument sketch
> Suppose $f: \kappa \to \mathcal{P}(\kappa)$ is surjective. Let $D = \{x \in \kappa : x \notin f(x)\}$. Then $D \neq f(x)$ for any $x$, contradicting surjectivity.

---

## Arithmetic and comparison

Cardinals compare sizes up to bijection. For finite cardinals, addition and multiplication agree with ordinary arithmetic; for infinite cardinals, assuming the axiom of choice, $\kappa+\lambda=\kappa\lambda=\max(\kappa,\lambda)$ whenever at least one of $\kappa,\lambda$ is infinite and both are nonzero. In particular, $\kappa\cdot\kappa=\kappa$. These identities rely on choice in their general form.

Exponentiation behaves differently: $2^\kappa$ is strictly larger than $\kappa$ by Cantor's theorem, and $\kappa^\lambda$ need not be determined by the basic arithmetic laws. The continuum hypothesis asks whether $2^{\aleph_0}=\aleph_1$; it is independent of ZFC if ZFC is consistent. Keep cardinal exponentiation distinct from ordinal exponentiation, which is not commutative and tracks order type.

A useful proof technique is to build explicit injections in both directions and apply Cantor–Bernstein to obtain a bijection. For sums and products of infinite cardinals, choice permits well-ordering and transfinite arguments; state the choice assumptions when they matter.
## Practice Problems

1. Show $\aleph_0 + \aleph_0 = \aleph_0$ by an explicit bijection.
2. Prove $2^{\aleph_0} \cdot 2^{\aleph_0} = 2^{\aleph_0}$.
3. Explain why Cantor's theorem implies there is no largest cardinal.
