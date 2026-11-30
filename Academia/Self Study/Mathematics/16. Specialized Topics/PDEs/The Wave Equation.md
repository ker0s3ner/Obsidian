Related: [[Classification of Second-Order PDEs]] · [[PDEs]] · [[Method of Characteristics]]

---

## The Equation

$$u_{tt} = c^2 \Delta u$$

models vibrating strings/membranes and wave propagation, with finite speed $c$.

---

## d'Alembert's Solution (1D)

For $u_{tt} = c^2 u_{xx}$ with $u(x,0) = f(x)$, $u_t(x,0) = g(x)$:

$$u(x,t) = \frac{f(x-ct) + f(x+ct)}{2} + \frac{1}{2c}\int_{x-ct}^{x+ct} g(s)\,ds$$

— a superposition of a left-moving and right-moving wave.

---

## Finite Propagation Speed

Information travels at speed exactly $c$: the value $u(x,t)$ depends only on data within the **domain of dependence** $[x-ct, x+ct]$.

> [!example] Contrast with the heat equation
> Unlike the heat equation, disturbances here don't reach arbitrarily far instantly — this is the defining feature of hyperbolic PDEs.

---

## Cauchy problem and propagation

The wave equation $u_{tt}=c^2\Delta u$ models propagation at finite speed. On $\mathbb R^n$, initial displacement $u(0,x)=f(x)$ and velocity $u_t(0,x)=g(x)$ determine the solution under suitable regularity and growth assumptions. In one dimension, d’Alembert’s formula is $u(t,x)=\tfrac12[f(x-ct)+f(x+ct)]+\tfrac1{2c}\int_{x-ct}^{x+ct}g(s)\,ds$; the solution at $(t,x)$ depends only on data in its backward light cone.

For a bounded domain, boundary conditions matter: Dirichlet conditions fix displacement at the boundary, while Neumann conditions prescribe normal derivative. Multiplying the PDE by $u_t$ and integrating by parts yields the energy $E(t)=\tfrac12\int(|u_t|^2+c^2|\nabla u|^2)\,dx$, conserved when boundary flux vanishes. Energy estimates provide uniqueness and continuous dependence on initial data.

Separation of variables expands solutions in eigenfunctions of the spatial Laplacian, turning each mode into an oscillator. Check the domain, boundary conditions, regularity assumptions, and normalization of eigenfunctions before using this representation.

---

## Energy Conservation and a Traveling Pulse

For a sufficiently smooth solution with boundary conditions that eliminate energy flux, multiply $u_{tt}=c^2\Delta u$ by $u_t$ and integrate by parts. The result is

$$E(t)=\frac12\int_\Omega(|u_t|^2+c^2|\nabla u|^2)\,dx=\text{constant}.$$

Unlike heat flow, the wave equation does not dissipate this energy; it transfers energy between kinetic and elastic terms. For the one-dimensional initial data $f(x)=e^{-x^2}$ and $g=0$, d'Alembert's formula gives $u(x,t)=\tfrac12(e^{-(x-ct)^2}+e^{-(x+ct)^2})$, two pulses moving in opposite directions at speed $c$.

Finite propagation speed follows directly: $u(t,x)$ depends only on the initial displacement and velocity in $[x-ct,x+ct]$. In higher dimensions, the geometry of the support depends on dimension (Huygens' principle holds in odd spatial dimensions under specific settings, not universally).

---

## Practice Problems

1. Verify d'Alembert's formula solves the wave equation directly by substitution.
2. Sketch the domain of dependence for a point $(x_0, t_0)$.
3. Explain why the wave equation preserves energy $\frac{1}{2}\int (u_t^2 + c^2 u_x^2)\,dx$.
