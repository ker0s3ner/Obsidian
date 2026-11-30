Related: [[Spectrum of a Bounded Operator]] · [[Self-Adjoint Operators]] · [[Spectral Theory]]

---

## Definition

$T \in B(X,Y)$ is **compact** if it maps bounded sets to sets with compact closure — equivalently, $T$ is a limit (in operator norm) of finite-rank operators when $Y$ is a Hilbert space.

---

## Spectral Theory of Compact Operators

Compact operators behave like finite matrices:

- $\sigma(T) \setminus \{0\}$ consists **only of eigenvalues**, each with finite multiplicity.
- Eigenvalues can only accumulate at $0$ (if $X$ is infinite-dimensional, $0 \in \sigma(T)$ always).
- This is the **Fredholm alternative** picture: $T - \lambda I$ is either invertible or has a nontrivial finite-dimensional kernel, for $\lambda \neq 0$.

> [!example] Integral operators
> Operators like $(Tf)(x) = \int_0^1 K(x,y) f(y)\, dy$ with continuous kernel $K$ are compact on $L^2[0,1]$ — this is the typical source of compact operators in analysis.

---

## Riesz–Schauder picture

For a compact operator on an infinite-dimensional Banach space, every nonzero spectral value is an eigenvalue of finite algebraic multiplicity, and the only possible accumulation point of eigenvalues is zero. The spectrum may still include zero even when zero is not an eigenvalue. This sharpens the finite-dimensional picture while compactness controls accumulation; self-adjointness is needed for an orthonormal eigenbasis.

## Example: integral operators

An integral operator $(Tf)(x)=\int_a^b k(x,y)f(y)dy$ with a square-integrable kernel is Hilbert–Schmidt and therefore compact on $L^2$. Approximating the kernel by finite sums of separated functions approximates $T$ by finite-rank operators. Compactness then forces the nonzero spectrum to consist of isolated eigenvalues with finite multiplicity.

---

## A diagonal model and the role of zero

On $\ell^2$, let $Te_n=\lambda_ne_n$ with $\lambda_n	o0$. Truncating to the first $N$ coordinates gives finite-rank operators $T_N$, and $\|T-T_N\|=\sup_{n>N}|\lambda_n|	o0$, so $T$ is compact. Its nonzero eigenvalues are the nonzero diagonal entries (with their multiplicities); zero is in the spectrum because $T_N$ cannot be bounded below on the tail. It may or may not be an eigenvalue: if every $\lambda_n
e0$, then $\ker T=\{0\}$, even though $0\in\sigma(T)$.

For a compact self-adjoint operator, the nonzero eigenspaces are mutually orthogonal and span $\overline{\operatorname{ran}T}=(\ker T)^\perp$. An orthonormal basis of the whole space consists of these eigenvectors together with a basis of $\ker T$; compactness alone does not imply a basis of eigenvectors, and on a general Banach space there need not be an orthonormal basis at all.

The Fredholm alternative says that for compact $K$ on a Banach space and $\lambda
e0$, injectivity of $I-\lambda K$ is equivalent to surjectivity (and hence bounded invertibility). This is the useful solvability test for equations such as $x-\lambda Kx=y$; the excluded value $\lambda=0$ corresponds to the identity and is trivial.

---

## Practice Problems

1. Show every finite-rank operator is compact.
2. Explain why $0$ must be in the spectrum of a compact operator on an infinite-dimensional space.
3. Verify a diagonal operator with eigenvalues $\lambda_n \to 0$ is compact.

---
