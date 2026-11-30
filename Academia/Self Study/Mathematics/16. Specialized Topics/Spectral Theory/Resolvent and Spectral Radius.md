Related: [[Spectrum of a Bounded Operator]] · [[Spectral Theory]] · [[Functional Calculus]]

---

## Resolvent

For $\lambda \in \rho(T)$, the **resolvent** is $R(\lambda) = (T - \lambda I)^{-1}$. As a function of $\lambda$, $R$ is analytic on $\rho(T)$, satisfying the **resolvent identity**:

$$R(\lambda) - R(\mu) = (\lambda - \mu) R(\lambda) R(\mu)$$

---

## Spectral Radius Formula

$$r(T) = \sup_{\lambda \in \sigma(T)} |\lambda| = \lim_{n\to\infty} \|T^n\|^{1/n}$$

This limit always exists (by submultiplicativity of the norm) and gives a computable bound on the spectrum without finding it explicitly.

> [!tip] Why analyticity matters
> Since $R(\lambda)$ is analytic on $\rho(T)$ and blows up as $\lambda$ approaches $\sigma(T)$, Liouville's theorem forces $\sigma(T) \neq \emptyset$ — otherwise $R$ would be entire and bounded, hence constant, which is impossible for nonzero $T$.

---

## Resolvent identity

The resolvent $R(\lambda,T)=(\lambda I-T)^{-1}$ is analytic on the resolvent set and satisfies $R(\lambda,T)-R(\mu,T)=(\mu-\lambda)R(\lambda,T)R(\mu,T)$. For bounded operators, the spectral radius obeys $r(T)=\lim_n\|T^n\|^{1/n}$. The Neumann series gives $(\lambda I-T)^{-1}=\sum_{n\ge0}T^n/\lambda^{n+1}$ when $|\lambda|>\|T\|$, proving the spectrum lies in the norm disk.

## Example: powers of a diagonal operator

For a diagonal operator on $\ell^2$ with diagonal entries $\lambda_n$, $\|T^k\|=\sup_n|\lambda_n|^k$ and the spectrum is the closure of the entries. Hence the spectral radius equals $\sup_n|\lambda_n|=\|T\|$. For nonnormal operators, the spectral radius can be strictly smaller than the norm, even though the spectral-radius formula still holds.

---

## Practice Problems

1. Verify the resolvent identity from the definition of $R(\lambda)$.
2. Compute $r(T)$ for a diagonal operator with eigenvalues $\lambda_n \to 0$.
3. Explain why $r(T) \leq \|T\|$ always holds.

---
