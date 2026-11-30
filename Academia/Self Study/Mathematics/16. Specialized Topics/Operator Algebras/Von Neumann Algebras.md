Related: [[C-star Algebras]] · [[Operator Algebras]] · [[Type Classification]]

---

## Definition

A **von Neumann algebra** is a unital $*$-subalgebra $M \subset B(H)$ that is closed in the **weak operator topology**, equivalently (by the **double commutant theorem**):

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

---

## Projections and Increasing Limits

If $M$ is a von Neumann algebra, its projections form a complete lattice: for any family of projections, the projection onto the closed span of their ranges is their supremum. This completeness is one reason von Neumann algebras are suited to measure-theoretic and spectral questions. In $L^\infty(X,\mu)$ acting on $L^2(X,\mu)$, projections are multiplication by indicator functions of measurable sets (modulo null sets).

The bicommutant theorem applies to a unital *-subalgebra $A\subseteq B(H)$: its strong and weak operator closures both equal $A''$. A general nonunital *-subalgebra may need to be replaced by the unital algebra it generates before using this formulation. The commutant is weak-operator closed because each equation $Tx=xT$ is preserved under weak limits when $x$ is fixed and bounded.

A commutative von Neumann algebra in a multiplicity-one representation is isomorphic to $L^\infty(X,\mu)$; the measure space is determined only up to the appropriate measure-class equivalence.

---

## Practice Problems

1. Show that $B(H)$ itself is a von Neumann algebra.
2. Verify $M' $ is always weakly closed, for any subalgebra $M$.
3. Explain why $L^\infty(X,\mu)$ acting by multiplication on $L^2(X,\mu)$ is a von Neumann algebra.

---
