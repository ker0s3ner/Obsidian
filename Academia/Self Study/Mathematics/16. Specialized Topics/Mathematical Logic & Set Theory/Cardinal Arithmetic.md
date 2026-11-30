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

---

## Countable Examples and Cantor–Bernstein

An explicit bijection $\mathbb N\sqcup\mathbb N\to\mathbb N$ can send $(0,n)$ to $2n$ and $(1,n)$ to $2n+1$, proving $\aleph_0+\aleph_0=\aleph_0$. Pairing natural numbers by a diagonal enumeration gives $\aleph_0\cdot\aleph_0=\aleph_0$. Under the axiom of choice, the general theorem extends this collapse to infinite cardinals; without choice, infinite sets need not be well-orderable and the usual proof may fail.

Cantor–Bernstein says injections $A\hookrightarrow B$ and $B\hookrightarrow A$ imply a bijection. It is often the cleanest way to compare cardinalities without constructing a bijection directly. Cantor's diagonal argument, by contrast, proves strict inequality between a set and its power set.

Ordinal arithmetic records order type and does not obey these cardinal identities: $\omega+1>\omega$, while their cardinalities are equal. Keep the two operations separate in calculations.

---

## Practice Problems

1. Show $\aleph_0 + \aleph_0 = \aleph_0$ by an explicit bijection.
2. Prove $2^{\aleph_0} \cdot 2^{\aleph_0} = 2^{\aleph_0}$.
3. Explain why Cantor's theorem implies there is no largest cardinal.
