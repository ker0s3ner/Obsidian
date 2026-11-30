Related: [[Classification of Second-Order PDEs]] · [[Maximum Principles]] · [[PDEs]]

---

## The Equation

$$\Delta u = 0$$

Solutions are **harmonic functions** — steady-state temperature distributions, electrostatic potentials in charge-free regions.

---

## Mean Value Property

If $u$ is harmonic on a domain containing the closed ball $\overline{B_r(x_0)}$:

$$u(x_0) = \frac{1}{|\partial B_r|}\int_{\partial B_r(x_0)} u \, dS$$

— the value at the center equals the average over any surrounding sphere.

> [!tip] Consequence: smoothness
> Harmonic functions are automatically $C^\infty$ (in fact real-analytic) — the mean value property forces enormous regularity from a purely algebraic-looking PDE.

---

## Poisson's Equation

The inhomogeneous version $\Delta u = f$ models potentials with sources; its solution on $\mathbb{R}^n$ is given by convolution with the **Green's function** (fundamental solution) of the Laplacian.

---

## Boundary values determine the interior

A harmonic function satisfies $\Delta u=0$ and has the mean-value property. On a bounded domain, the maximum principle implies uniqueness for the Dirichlet problem under suitable regularity: two solutions with the same boundary values have zero difference. The Poisson formula solves the disk case explicitly. Existence for rough boundaries requires functional-analytic tools and cannot be inferred from uniqueness alone.

## Poisson solution on the disk

For continuous boundary data $f$ on the unit circle, the disk solution is $u(re^{i\theta})=\frac1{2\pi}\int_0^{2\pi}P_r(\theta-\phi)f(e^{i\phi})d\phi$. Positivity and unit integral of the Poisson kernel imply the solution stays between the boundary minimum and maximum. Uniqueness follows from the maximum principle.

---

---

## Radial Harmonic Functions

For a radial function $u(x)=v(r)$ in $\mathbb R^n$, $r=|x|$, the Laplacian is $\Delta u=v''(r)+(n-1)v'(r)/r$. Setting this to zero gives $v(r)=a+b r^{2-n}$ when $n\ne2$, and $v(r)=a+b\log r$ in two dimensions. These functions are harmonic away from the origin; the singularity at the origin explains the fundamental solution of the Laplacian.

The mean-value property implies the maximum principle: if a harmonic function attained a strict interior maximum, its average over every sufficiently small sphere would equal that maximum, forcing the function to equal it on those spheres and, by connectedness, throughout the domain. This is the strong maximum principle in its harmonic setting.

For Poisson's equation $-\Delta u=f$, the source term destroys the mean-value equality but retains comparison principles under suitable sign assumptions. Boundary data and domain regularity determine which existence theorem applies; uniqueness alone does not construct a solution.

---

## Practice Problems

1. Verify $u(x,y) = x^2 - y^2$ is harmonic in $\mathbb{R}^2$.
2. Prove the mean value property implies harmonic functions have no interior local maxima unless constant.
3. Explain the physical meaning of Poisson's equation in electrostatics.

---
