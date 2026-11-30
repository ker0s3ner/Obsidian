Related: [[Self-Adjoint Operators]] · [[Functional Calculus]] · [[Spectral Measures]]

---

## Normal Operators

$T \in B(H)$ is **normal** if $TT^* = T^*T$. This includes self-adjoint and unitary operators as special cases.

---

## Spectral Theorem

Every normal operator $T$ on a Hilbert space admits a **spectral measure** $E$ on $\sigma(T)$ such that:

$$T = \int_{\sigma(T)} \lambda \, dE(\lambda)$$

For a normal operator with pure point spectrum, this reduces to the familiar diagonalization $T = \sum_n \lambda_n P_n$ with orthogonal projections $P_n$ onto eigenspaces.

> [!tip] Finite-dimensional analogue
> This exactly generalizes the fact that a normal matrix is unitarily diagonalizable — the spectral measure $E$ is the infinite-dimensional replacement for "projection onto each eigenspace."

---

## Functional calculus and spectral measures

For a bounded normal operator $T$ on a complex Hilbert space, the spectral theorem represents $T$ as $T=\int_{\sigma(T)} z\,dE(z)$ for a projection-valued measure $E$. Each bounded Borel function $f$ defines $f(T)=\int f(z)\,dE(z)$, and the calculus respects sums, products, and conjugation: $(fg)(T)=f(T)g(T)$ and $\overline f(T)=f(T)^*$. The spectrum of $f(T)$ is contained in $f(\sigma(T))$, with equality for continuous functional calculus on the compact spectrum.

For self-adjoint $T$, the spectral measure is supported on $\mathbb R$; positivity is equivalent to nonnegative spectrum. For unitary $U$, it is supported on the unit circle. Finite-dimensional diagonalization is the special case where the spectral measure has finitely many atomic projections onto eigenspaces.

Do not infer that every normal operator has an orthonormal basis of eigenvectors in infinite dimensions: continuous spectrum may occur. The integral representation, rather than a sum over eigenvectors, is the general statement. Check boundedness and normality before applying this version of the theorem.
## Distinguishing pure point and continuous spectrum

On $L^2([0,1])$, multiplication by $x$ is bounded and self-adjoint, hence normal, and its spectral measure is $E(B)f=1_Bf$. Its spectrum is all of $[0,1]$, but it has no eigenvectors: each level set $\{x:x=\lambda\}$ has measure zero. The integral $T=\int x\,dE(x)$ is therefore the right infinite-dimensional analogue of diagonalization when no eigenbasis exists.

When the spectral measure is purely atomic, the Hilbert space is the closed orthogonal sum of eigenspaces and $T$ acts by scalar multiplication on each. In general, the spectral theorem supplies a projection-valued measure, not necessarily a basis of eigenvectors. For a normal operator the spectrum need not be real; reality follows from the additional assumption of self-adjointness.

This version assumes a bounded normal operator on a complex Hilbert space. Unbounded normal operators require a densely defined closed operator and a domain-sensitive spectral theorem. On real Hilbert spaces, one usually passes to the complexification to use the standard spectrum and functional calculus.

---

## Practice Problems

1. Show a unitary operator is normal.
2. Verify that the spectral decomposition of a finite-dimensional normal matrix matches the general theorem.
3. Explain why self-adjointness (real spectrum) is a special case of normality.
