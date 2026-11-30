Related: [[16. Specialized Topics]]

---

## Overview

Operator algebras study algebras of bounded linear operators using both algebraic operations and topology.

## Key Concepts

A $C^*$-algebra is a Banach *-algebra satisfying $\|a^*a\|=\|a\|^2$. A von Neumann algebra is a *-subalgebra of $B(H)$ closed in the weak operator topology. States are positive norm-one linear functionals and projections satisfy $p^2=p=p^*$.

## Major Results

The Gelfand representation identifies commutative unital $C^*$-algebras with continuous functions on compact Hausdorff spaces. The spectral theorem describes normal operators through projection-valued measures. Positivity and states connect operator algebras to quantum probability.

## Norm and weak closures

A norm-closed *-subalgebra of $B(H)$ is a $C^*$-algebra; a unital *-subalgebra closed in the weak operator topology is a von Neumann algebra. The weak closure is also the strong operator closure for a unital *-algebra by the bicommutant theorem. These closures capture different notions of convergence, so specify whether an algebra is closed in norm, strong, or weak topology.

## Related Topics

[[9. Linear Algebra]] · [[12. Analysis]] · [[16. Specialized Topics/Spectral Theory]]

## Resources

- Gert K. Pedersen, *Analysis Now*
- Gerald J. Murphy, *C*-Algebras and Operator Theory*

---

## A route through operator algebras

Review bounded operators, adjoints, and the spectral theorem first. Then compare $C^*$-algebras, where norm closure controls the algebra, with von Neumann algebras, where weak operator closure is central. States and GNS representations turn positive functionals into Hilbert-space models; projections encode decompositions and measurements. Distinguish norm, strong, and weak operator topologies whenever taking limits, since they yield different closures.

---

## A study path

Learn $C^*$-algebra axioms and the continuous functional calculus before states and GNS representations. Von Neumann algebras add weak closure and projection lattices; type classification uses traces and modular theory. Group von Neumann algebras connect discrete group structure with operator algebra. Whenever taking limits, specify norm, strong, or weak topology; they generally produce different closures.

---

---

## A Finite-Dimensional Model

For a finite-dimensional Hilbert space $H=\mathbb C^n$, the full operator algebra is $B(H)=M_n(\mathbb C)$. Its adjoint is conjugate transpose, its projections are orthogonal projections, and its states have the form $\varphi(A)=\operatorname{Tr}(\rho A)$ for a positive matrix $\rho$ of trace one. Pure states correspond to rank-one density matrices; mixed states are convex combinations.

The infinite-dimensional theory keeps these ideas while separating closure notions. A C*-algebra is norm closed; a von Neumann algebra is weak-operator closed in a representation. The same abstract algebra may have different representations, so distinguish intrinsic algebraic properties from properties of a chosen Hilbert-space realization.

When studying a claim, check whether it concerns norm convergence, strong operator convergence, or weak operator convergence. Strong convergence implies weak convergence, but weak convergence need not imply strong convergence, and neither generally implies norm convergence.

---

## Practice Problems

1. Verify the $C^*$ identity for a matrix with the operator norm.
2. Find the spectrum of a diagonal matrix.
3. Explain why projections represent yes/no measurements.
4. Compare norm, strong-operator, and weak-operator convergence.
