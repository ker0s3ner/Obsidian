Related: [[Spectral Theorem for Normal Operators]] · [[Resolvent and Spectral Radius]] · [[Spectral Theory]]

---

## Continuous Functional Calculus

For a normal (or self-adjoint) operator $T$, there is a unique isometric $*$-homomorphism sending continuous functions on $\sigma(T)$ to operators:

$$f \mapsto f(T), \qquad f \in C(\sigma(T))$$

extending the obvious rule $\lambda^n \mapsto T^n$ for polynomials, and compatible with the spectral measure: $f(T) = \int f(\lambda)\, dE(\lambda)$.

---

## Why This Matters

This lets you make rigorous sense of expressions like $\sqrt{T}$, $e^{iT}$, or $\log T$ for an operator — not just polynomials — as long as $f$ is defined and continuous on the spectrum.

> [!example] Quantum mechanics
> $e^{-itH}$ (time evolution under a self-adjoint Hamiltonian $H$) is defined precisely via the functional calculus, and is automatically unitary since $|e^{-it\lambda}| = 1$ on the real spectrum of $H$.

---

## Polynomial and holomorphic calculus

For a polynomial $p$, define $p(T)$ by substitution; spectral mapping gives $\sigma(p(T))=p(\sigma(T))$. For a holomorphic function near the spectrum, the contour integral $f(T)=\frac1{2\pi i}\int_\Gamma f(z)(zI-T)^{-1}dz$ extends this calculus. Functional calculi require hypotheses on the operator and domain of $f$; the bounded Borel calculus is available for normal operators on Hilbert space.

## Example for self-adjoint operators

If $T$ is bounded self-adjoint and $f$ is continuous on its spectrum, then $f(T)$ is defined by the continuous functional calculus and satisfies $\|f(T)\|=\sup_{\lambda\in\sigma(T)}|f(\lambda)|$. In particular, if $T\ge0$, its square root is $f(T)$ for $f(\lambda)=\sqrt\lambda$. Positivity and order can therefore be studied through scalar functions.

---

## Choosing the right calculus

For bounded self-adjoint $T$, the continuous calculus uses $f\in C(\sigma(T))$; the Borel calculus uses bounded Borel functions and is defined through the projection-valued spectral measure. These are distinct levels of generality. For example, the indicator $1_{\{0\}}$ is not continuous on a spectrum containing nearby points, but the Borel calculus gives $1_{\{0\}}(T)=E(\{0\})$, the projection onto $\ker T$.

For a positive bounded operator, the unique positive square root is $T^{1/2}=f(T)$ with $f(t)=\sqrt t$ on $\sigma(T)\subset[0,\|T\|]$. If $T$ is bounded below by $cI$ for $c>0$, then $\log T$ is also defined continuously on its spectrum. In contrast, the logarithm is not a continuous function at zero, so it cannot be applied this way when $0\in\sigma(T)$.

For unbounded self-adjoint operators, functions may be unbounded and $f(T)$ then has a domain: vectors $x$ for which $\int |f(\lambda)|^2\,d\mu_x(\lambda)<\infty$. Omitting this domain can turn a valid formal expression into an undefined operator.

---

## Practice Problems

1. Show $f(T)$ is self-adjoint whenever $f$ is real-valued.
2. Explain why $\sqrt{T}$ is only defined this way when $\sigma(T) \subset [0,\infty)$.
3. Verify $\|f(T)\| = \sup_{\lambda \in \sigma(T)} |f(\lambda)|$.

---
