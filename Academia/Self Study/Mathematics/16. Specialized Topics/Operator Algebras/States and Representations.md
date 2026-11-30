Related: [[GNS Construction]] · [[C-star Algebras]] · [[Operator Algebras]]

---

## States

A **state** on a C\*-algebra $A$ is a positive linear functional $\varphi: A \to \mathbb{C}$ (i.e. $\varphi(a^*a) \geq 0$) with $\|\varphi\| = 1$. States generalize probability distributions / quantum expectation values.

- **Pure states**: extreme points of the state space — cannot be written as a nontrivial convex combination of other states.
- **Mixed states**: convex combinations of pure states.

---

## Representations

A **representation** of $A$ is a $*$-homomorphism $\pi : A \to B(H)$. It is:

| Property | Meaning |
|----------|---------|
| Irreducible | No proper closed invariant subspace |
| Faithful | Injective |
| Cyclic | Some vector $\Omega$ has $\overline{\pi(A)\Omega} = H$ |

> [!example] States from representations
> Every representation with a unit vector $\xi$ gives a state $\varphi(a) = \langle \pi(a)\xi,\xi\rangle$ — and GNS shows every state arises this way (see [[GNS Construction]]).

---

## Convex structure of states

A state is a positive linear functional of norm one. The state space is convex, and its extreme points are pure states. For commutative unital $C^*$-algebras $C(X)$, states correspond to probability measures on $X$, and pure states correspond to point evaluations. In a representation, states arise as vector or density-matrix expectations; GNS gives a representation for every state.

---

## Finite-Dimensional Example

For $A=M_n(\mathbb C)$, every state has the form $\varphi(a)=\operatorname{Tr}(\rho a)$ for a positive matrix $\rho$ with trace one. If $\rho$ has rank one, the state is pure and can be written $\langle a\xi,\xi\rangle$ for a unit vector $\xi$. A convex combination of two distinct rank-one states gives a mixed state. In the commutative algebra $\mathbb C^n$, states are probability vectors and pure states are the coordinate evaluations.

A representation is faithful when its kernel is zero; only then does it preserve the full algebraic information. It is irreducible when the commutant consists of scalars (for nondegenerate *-representations), equivalently when there is no nontrivial closed invariant subspace. The GNS representation of a pure state is irreducible, while a general state can produce a reducible representation.

The state space is weak-* compact for a unital C*-algebra, and pure states are its extreme points. This convex geometry underlies decomposition into mixtures and the density-matrix description used in quantum mechanics.

---

## Practice Problems

1. Show pure states correspond to irreducible GNS representations.
2. Give an example of a mixed state as a convex combination of two pure states.
3. Explain why faithfulness of a representation matters for recovering the algebra's structure.
