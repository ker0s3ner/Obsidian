Related: [[Von Neumann Algebras]] · [[Operator Algebras]] · [[Tomita-Takesaki Theory]]

---

## Factors

A **factor** is a von Neumann algebra $M$ with trivial center: $M \cap M' = \mathbb{C}\cdot 1$. Every von Neumann algebra decomposes (via direct integral) into factors, so classifying factors is the central problem.

---

## Murray–von Neumann Types

| Type | Description | Example |
|------|-------------|---------|
| $\text{I}_n$ / $\text{I}_\infty$ | Isomorphic to $B(H)$, $\dim H = n$ or $\infty$ | $M_n(\mathbb{C})$, $B(\ell^2)$ |
| $\text{II}_1$ | Finite, but not type I | Group von Neumann algebra of a free group |
| $\text{II}_\infty$ | $\text{II}_1 \otimes \text{I}_\infty$ | — |
| $\text{III}$ | No faithful trace at all | Most physically relevant factors (quantum field theory) |

Classification uses the behavior of **projections** and whether a trace exists.

> [!note] Why type III matters
> Type III factors, once thought pathological, turn out to be exactly what appears in relativistic quantum field theory — a case where "exotic" mathematics is physically necessary.

---

## Factors and Murray–von Neumann types

A factor has center consisting only of scalar multiples of the identity. Type I factors resemble $B(H)$; type II factors have a trace with continuous dimension theory; type III factors have no nonzero finite projections and are organized by modular theory. The classification depends on the chosen representation and factor properties. Distinguish finite and semifinite traces, and avoid identifying a type solely from one example’s Hilbert-space dimension.

---

## Projections and Dimension

For projections $p,q$ in a von Neumann algebra, Murray–von Neumann equivalence means there is a partial isometry $v$ with $v^*v=p$ and $vv^*=q$. In a type I factor, minimal projections exist and behave like rank-one projections. A type II$_1$ factor has a faithful normalized trace and projections can have any trace value in $[0,1]$, but there are no nonzero minimal projections. This continuous dimension scale distinguishes type II from type I.

A type II$_\infty$ factor is semifinite with an infinite trace; type III factors have no nonzero finite projections and no faithful normal semifinite trace. The type decomposition is a theorem for factors, while a general von Neumann algebra can have a nontrivial center and is decomposed over its center into factors.

The classification of type III factors is finer than the single label III; modular theory supplies invariants such as the Connes spectrum. State whether a claim is about the broad Murray–von Neumann type or a finer subclass.

---

## Practice Problems

1. Show $B(H)$ for finite-dimensional $H$ is type I.
2. Explain why a type II$_1$ factor has a trace but no minimal projections.
3. Look up why type III factors lack a well-behaved dimension function.
