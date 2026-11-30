Related: [[Spectral Theory]] · [[Resolvent and Spectral Radius]] · [[12. Analysis/12.4 Functional Analysis/12.4.4 Bounded linear operators]]

---

## Definition

For $T \in B(X)$ on a complex Banach space, the **spectrum** is:

$$\sigma(T) = \{\lambda \in \mathbb{C} : T - \lambda I \text{ is not invertible}\}$$

Its complement is the **resolvent set** $\rho(T)$.

---

## Decomposition of the Spectrum

| Part | Condition |
|------|-----------|
| Point spectrum $\sigma_p(T)$ | $T - \lambda I$ not injective (eigenvalues) |
| Continuous spectrum $\sigma_c(T)$ | $T-\lambda I$ injective, dense but not closed range |
| Residual spectrum $\sigma_r(T)$ | $T-\lambda I$ injective, non-dense range |

> [!example] Compactness of the spectrum
> $\sigma(T)$ is always a nonempty, compact subset of $\mathbb{C}$ for $T \in B(X)$, $X \neq \{0\}$ — nonemptiness uses complex analysis (Liouville's theorem applied to the resolvent).

---

## Resolvent set and spectral parts

The resolvent set is open, and the resolvent map is analytic there. For complex Banach spaces the spectrum is nonempty compact and lies in $|\lambda|\le\|T\|$. Continuous spectrum means injective with dense non-surjective range; residual spectrum means range is not dense, with definitions sometimes varying in non-Banach settings. State the convention and check injectivity and range density separately.

## Example: diagonal operators

For $T(x_n)=(\lambda_nx_n)$ on $\ell^2$, the spectrum is the closure of the set of diagonal entries. A value $\lambda_n$ is an eigenvalue when it occurs as a coordinate, while a limit point of the entries may belong to the spectrum without being an eigenvalue. This distinguishes point spectrum from continuous spectrum in an explicit setting.

---

## A complete diagonal example

For $T(x_n)=(\lambda_nx_n)$ on $\ell^2$, $T-\mu I$ is invertible exactly when $\inf_n|\lambda_n-\mu|>0$. Consequently $\sigma(T)=\overline{\{\lambda_n:n\ge1\}}$. If the entries are distinct and converge to $0$, then $0$ is in the spectrum but is not an eigenvalue. The range of $T$ is not closed when the entries approach zero, while its range is dense if every entry is nonzero; under the stated convention, zero is then continuous spectrum.

The common partition is: point spectrum means failure of injectivity; continuous spectrum means injectivity with dense but non-surjective range; residual spectrum means injectivity with non-dense range. For a bounded operator on a Banach space, a non-surjective operator with dense range has nonclosed range by the bounded inverse theorem. Some texts package the definitions differently, so state the chosen convention.

Nonemptiness of the spectrum requires a complex Banach space. Over a real Banach space the spectrum is normally defined after complexification. Compactness of $\sigma(T)$ follows from closedness and the Neumann-series bound; it is not a claim that every spectral value has an eigenvector.

---

## Practice Problems

1. Show every eigenvalue lies in the spectrum.
2. Find $\sigma(T)$ for the shift operator $T(x_1,x_2,\ldots) = (0,x_1,x_2,\ldots)$ on $\ell^2$.
3. Explain why $\sigma(T)$ is always closed and bounded.

---
