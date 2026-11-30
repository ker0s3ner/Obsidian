Related: [[Spectral Theorem for Normal Operators]] · [[Functional Calculus]] · [[12. Analysis/12.3 Measure Theory/12.3.1 Sigma-algebras]]

---

## Definition

A **projection-valued measure** (spectral measure) on $\sigma(T) \subset \mathbb{C}$ assigns to each Borel set $A$ an orthogonal projection $E(A)$, satisfying:

$$E(\sigma(T)) = I, \qquad E\left(\bigcup_n A_n\right) = \sum_n E(A_n) \text{ (for disjoint } A_n\text{, strongly convergent)}, \qquad E(A)E(B) = E(A\cap B)$$

---

## Connection to Ordinary Measures

For a fixed vector $x \in H$, $\mu_x(A) = \langle E(A)x, x\rangle$ is an ordinary (finite, non-negative) Borel measure — this is how the abstract spectral measure reduces to classical measure theory once you fix a vector, linking directly to [[12. Analysis/12.3 Measure Theory]].

> [!tip] Reading the spectral theorem
> $T = \int \lambda \, dE(\lambda)$ literally means: for every $x,y$, $\langle Tx,y\rangle = \int \lambda \, d\langle E(\lambda)x,y\rangle$ — an ordinary Lebesgue-Stieltjes integral against the measure built from $E$.

---

## Projection-valued measures

A spectral measure assigns orthogonal projections $E(B)$ to Borel subsets of the spectrum, with countable additivity in the strong operator topology. A normal operator can be represented as $T=\int z\,dE(z)$. Scalar measures $\langle E(\cdot)x,x\rangle$ encode the behavior seen by each vector. This integral generalizes diagonalization to continuous spectrum.

## Scalar spectral measures

For a vector $x$, define $\mu_x(B)=\langle E(B)x,x\rangle$. Then $\|f(T)x\|^2=\int |f(\lambda)|^2d\mu_x(\lambda)$ for a normal operator and bounded Borel $f$. This reduces operator estimates on one vector to scalar integration. Atomic mass at $\lambda$ corresponds to the projection of $x$ onto the eigenspace at that value.

---

## Practice Problems

1. Verify $E(A)$ being a projection means $E(A)^2 = E(A) = E(A)^*$.
2. Show $\mu_x(\sigma(T)) = \|x\|^2$.
3. Explain how point masses of $\mu_x$ correspond to eigenvalues of $T$.

---
