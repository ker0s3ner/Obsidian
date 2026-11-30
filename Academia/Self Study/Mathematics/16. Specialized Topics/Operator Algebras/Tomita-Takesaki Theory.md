Related: [[Type Classification]] · [[Von Neumann Algebras]] · [[States and Representations]]

---

## Setup

Given a von Neumann algebra $M$ acting on $H$ with a **cyclic and separating** vector $\Omega$ (cyclic for both $M$ and its commutant $M'$), define the closable operator:

$$S(a\Omega) = a^*\Omega, \qquad a \in M$$

Its polar decomposition $S = J\Delta^{1/2}$ produces two canonical objects: an antiunitary $J$ (**modular conjugation**) and a positive operator $\Delta$ (**modular operator**).

---

## Main Theorem

$$J M J = M', \qquad \Delta^{it} M \Delta^{-it} = M \quad \text{for all } t \in \mathbb{R}$$

The one-parameter group $\sigma_t(a) = \Delta^{it} a \Delta^{-it}$ is the **modular automorphism group** of $M$ with respect to the state induced by $\Omega$.

> [!note] Physical meaning
> In algebraic quantum field theory, $\Delta^{it}$ recovers physical time evolution (the KMS condition) directly from the algebraic and vector-state data — modular theory encodes thermodynamic time.

---

## Modular operator and flow

For a von Neumann algebra with a cyclic separating vector $\Omega$, the closure of $S_0(x\Omega)=x^*\Omega$ has polar decomposition $S=J\Delta^{1/2}$. The modular operator $\Delta$ generates the modular automorphism group $\sigma_t(x)=\Delta^{it}x\Delta^{-it}$. This theory links states to intrinsic dynamics and classifies type III factors. Cyclic and separating assumptions are essential for this construction.

## Finite-dimensional intuition

For the algebra of all matrices with a faithful density matrix $\rho$, the modular automorphism group associated to the state $\varphi(x)=\operatorname{Tr}(\rho x)$ is $\sigma_t(x)=\rho^{it}x\rho^{-it}$. The general Tomita–Takesaki theorem extends this inner evolution to arbitrary von Neumann algebras with a cyclic separating vector, where the modular flow need not be inner within the algebra.

---

## Practice Problems

1. Explain why $\Omega$ must be both cyclic and separating for the construction to work.
2. Show $J^2 = 1$ (an antiunitary involution) follows from the definition of $S$.
3. Look up the KMS condition and its relation to $\sigma_t$.

---
