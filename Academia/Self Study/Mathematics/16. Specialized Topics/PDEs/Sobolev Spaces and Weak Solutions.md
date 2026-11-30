Related: [[Laplace's Equation and Harmonic Functions]] · [[PDEs]] · [[12. Analysis/12.3 Measure Theory/12.3.5 L^p spaces]]

---

## Motivation

Many PDEs have no classical (twice-differentiable) solution, yet still admit a meaningful solution in a weaker sense — this is the point of **Sobolev spaces**.

---

## Definition

$$W^{k,p}(\Omega) = \{u \in L^p(\Omega) : D^\alpha u \in L^p(\Omega) \text{ for all } |\alpha| \leq k\}$$

where $D^\alpha u$ is a **weak derivative**, defined by the integration-by-parts identity:

$$\int_\Omega u \, D^\alpha \varphi \, dx = (-1)^{|\alpha|}\int_\Omega D^\alpha u \, \varphi \, dx \quad \forall \varphi \in C_c^\infty(\Omega)$$

---

## Weak Formulation of a PDE

For $-\Delta u = f$, multiply by a test function $\varphi \in C_c^\infty$ and integrate by parts:

$$\int_\Omega \nabla u \cdot \nabla \varphi \, dx = \int_\Omega f \varphi \, dx \quad \forall \varphi$$

This makes sense for $u \in W^{1,2}(\Omega)$ even when $u$ isn't classically twice differentiable — a **weak solution**.

> [!tip] Why this works
> Sobolev spaces are Hilbert/Banach spaces, so existence of weak solutions often follows from functional analysis (Lax–Milgram, Riesz representation) rather than explicit formulas.

---

## Weak formulation and energy spaces

A weak solution satisfies the PDE after multiplying by test functions and integrating by parts, shifting derivatives from the unknown to the test function. Sobolev spaces encode integrability of weak derivatives and make this formulation precise. For the Poisson equation, the bilinear form $\int\nabla u\cdot\nabla v$ is coercive on $H_0^1$, so Lax–Milgram gives a unique weak solution for suitable forcing. Weak regularity may be lower than classical differentiability.

---

## The Energy Space $H_0^1$

The space $H_0^1(\Omega)$ is the closure of compactly supported smooth functions in the $H^1$ norm; it encodes zero boundary values in the trace sense. On a bounded domain, Poincaré's inequality controls $\|u\|_{L^2}$ by $\|\nabla u\|_{L^2}$. Consequently, $a(u,v)=\int_\Omega\nabla u\cdot\nabla v$ is coercive on $H_0^1$, and the Lax–Milgram theorem yields a unique weak solution to $-\Delta u=f$ for $f$ in the dual space.

**Example — the cusp $u(x)=|x|$**

On $(-1,1)$, $u$ is not classically differentiable at $0$, but its weak derivative is $-1$ on $(-1,0)$ and $1$ on $(0,1)$. Integration by parts on each half shows the boundary terms at zero cancel, so no delta mass appears. Thus $u\in W^{1,p}(-1,1)$ for finite $p$, despite the corner.

Weak solutions need not initially be smooth. Elliptic regularity can improve regularity when the coefficients, forcing, and boundary are sufficiently regular; rough data limit the conclusion.

---

## Practice Problems

1. Show $|x|$ has a weak derivative on $(-1,1)$ despite not being differentiable at 0.
2. Derive the weak formulation of $-u'' = f$ on an interval with Dirichlet boundary conditions.
3. Explain why $C_c^\infty$ test functions are used rather than all continuous functions.
