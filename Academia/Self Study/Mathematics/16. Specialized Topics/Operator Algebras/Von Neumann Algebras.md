Related: [[C-star Algebras]] · [[Operator Algebras]] · [[Type Classification]]

---

## Definition

A **von Neumann algebra** is a $*$-subalgebra $M \subset B(H)$ that is closed in the **weak operator topology**, equivalently (by the **double commutant theorem**):

$$M = M''$$

where $M' = \{T \in B(H) : Tm = mT \ \forall m \in M\}$ is the commutant.

---

## Comparison with C\*-Algebras

| Property | C\*-algebra | Von Neumann algebra |
|----------|-------------|----------------------|
| Closure | Norm topology | Weak operator topology |
| Model | $C_0(X)$ (commutative case) | $L^\infty(X,\mu)$ (commutative case) |

Von Neumann algebras are "measure-theoretic" while C\*-algebras are "topological."

> [!note] Double commutant theorem
> $M = M''$ is a purely algebraic-looking condition that turns out equivalent to a topological closure condition — a striking rigidity phenomenon specific to operator algebras.

---

## Bicommutant characterization

For a unital *-subalgebra $M\subseteq B(H)$, the bicommutant theorem identifies its weak and strong operator closures with $M''$. The commutant $M'$ consists of operators commuting with every element of $M$. A von Neumann algebra therefore has both an analytic closure property and an algebraic characterization. Its projections form a complete lattice, unlike projections in a general norm-closed $C^*$-algebra.

## Example: multiplication and commutants

On $L^2(X,\mu)$, bounded multiplication operators by $L^\infty$ functions form a commutative von Neumann algebra under standard hypotheses. Its commutant is itself when the representation has the usual multiplicity-one form. The bicommutant theorem turns this commutation property into a characterization of the weak closure.

---

## Practice Problems

1. Show that $B(H)$ itself is a von Neumann algebra.
2. Verify $M' $ is always weakly closed, for any subalgebra $M$.
3. Explain why $L^\infty(X,\mu)$ acting by multiplication on $L^2(X,\mu)$ is a von Neumann algebra.

---
