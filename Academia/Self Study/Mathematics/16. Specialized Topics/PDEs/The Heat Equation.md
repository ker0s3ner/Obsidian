Related: [[Classification of Second-Order PDEs]] · [[PDEs]] · [[Maximum Principles]]

---

## The Equation

$$u_t = \alpha \Delta u$$

models diffusion of heat (or concentration). On $\mathbb{R}^n$ with initial data $u(x,0) = f(x)$, the solution is given by convolution with the **heat kernel**:

$$u(x,t) = \int_{\mathbb{R}^n} \Phi(x-y,t) f(y)\, dy, \qquad \Phi(x,t) = \frac{1}{(4\pi\alpha t)^{n/2}} e^{-|x|^2/4\alpha t}$$

---

## Smoothing Property

Even if $f$ is only bounded and measurable, $u(x,t)$ is $C^\infty$ for any $t > 0$ — the heat equation instantly smooths out irregularities. This is a hallmark of **parabolic** equations.

> [!warning] Irreversibility
> The heat equation is not time-reversible: running $t \to -t$ makes the kernel blow up. Heat flow destroys information about the initial data as $t$ increases.

---

## Smoothing and energy decay

On a bounded domain, the heat equation $u_t=\kappa\Delta u$ with homogeneous Dirichlet boundary data can be expanded in Laplacian eigenfunctions, each mode decaying as $e^{-\kappa\lambda t}$. The maximum principle prevents new interior extrema, and energy decreases over time. On $\mathbb R^n$, convolution with the Gaussian heat kernel gives the solution for suitable initial data. Boundary conditions change the eigenbasis and long-term behavior.

## Fundamental solution

On $\mathbb R^n$, the heat kernel is $G_t(x)=(4\pi\kappa t)^{-n/2}e^{-|x|^2/(4\kappa t)}$. The solution is $u(t)=G_t*f$, so initial data are smoothed instantly for every $t>0$. The kernel has total mass one and satisfies the semigroup law $G_t*G_s=G_{t+s}$. Boundary conditions alter this representation.

---

---

## Kernel Checks and the Semigroup Law

The heat kernel $G_t(x)$ is nonnegative and integrates to one, so convolution preserves constants and averages initial data rather than creating mass. Its variance grows like $2\alpha t$ in each coordinate, describing the spreading scale. Differentiating the Gaussian verifies $\partial_tG_t=\alpha\Delta G_t$ for $t>0$.

The identity $G_t*G_s=G_{t+s}$ follows because independent Gaussian increments add their variances. It gives the solution operators a semigroup structure and explains the Markov property of diffusion. As $t\downarrow0$, $G_t*f\to f$ in suitable norms or at continuity points; for positive time the convolution smooths even rough data.

On a bounded domain, eigenfunction expansion replaces the whole-space Gaussian. With Dirichlet Laplacian eigenvalues $\lambda_j>0$, each coefficient decays as $e^{-\alpha\lambda_jt}$. Boundary conditions therefore affect both the long-time equilibrium and the rate at which modes disappear.

---

## Practice Problems

1. Verify $\Phi(x,t)$ solves the heat equation for $t > 0$.
2. Show $\int_{\mathbb{R}^n} \Phi(x,t)\,dx = 1$ for all $t > 0$ (conservation of total heat).
3. Explain why solving the heat equation backward in time is ill-posed.

---
