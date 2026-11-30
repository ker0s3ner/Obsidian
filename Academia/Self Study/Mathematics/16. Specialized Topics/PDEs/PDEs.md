Related: [[16. Specialized Topics]]

---

## Overview

Partial differential equations describe functions of several variables through their partial derivatives. They model diffusion, waves, transport, fluids, and fields.

## Key Concepts

The heat equation $u_t=\kappa\Delta u$ is parabolic, the wave equation $u_{tt}=c^2\Delta u$ is hyperbolic, and Laplace's equation $\Delta u=0$ is elliptic. Boundary and initial conditions select a well-posed problem. Weak solutions permit derivatives to be interpreted through integration by parts.

## Major Results

The maximum principle controls extrema of many elliptic and parabolic equations. Energy estimates establish uniqueness and stability. Fourier series, Green's functions, separation of variables, and the method of characteristics provide core solution techniques.

## Classifying and solving a PDE

A PDE relates a function of several variables to its partial derivatives. Record the order, linearity, coefficients, domain, initial data, and boundary conditions before selecting a method. Separation of variables is effective on domains with compatible boundaries; characteristics solve many first-order equations; energy methods establish uniqueness and stability. A formal solution is not a complete initial-boundary value solution until the data and regularity conditions are checked.

## Related Topics

[[6. Calculus]] · [[12. Analysis]] · [[9. Linear Algebra]]

## Resources

- Lawrence C. Evans, *Partial Differential Equations*
- Walter A. Strauss, *Partial Differential Equations: An Introduction*

---

---

## Well-Posedness and Choosing a Method

Hadamard well-posedness asks for existence, uniqueness, and continuous dependence on the data. A formal expression satisfying the differential equation may still fail one of these requirements. The same PDE with different boundary or initial conditions can define a different problem or no solution at all.

Use the principal part to identify likely behavior, then match the data to the equation: elliptic problems typically prescribe boundary values; parabolic problems prescribe initial data and spatial boundary conditions; hyperbolic problems require displacement and velocity (or equivalent characteristic data). Methods include separation of variables on compatible geometries, Fourier transforms on translation-invariant domains, energy estimates for uniqueness/stability, and weak formulations for low regularity.

**Example — heat equation mode**

On $0<x<\pi$ with zero Dirichlet boundary conditions, a separated mode $u(x,t)=X(x)T(t)$ yields $X_n=\sin(nx)$ and $T_n=e^{-\kappa n^2t}$. The higher spatial frequencies decay faster, illustrating parabolic smoothing. Superposition is justified for data in the appropriate function space.

---

## Practice Problems

1. Classify the heat, wave, and Laplace equations.
2. Solve the one-dimensional heat equation using separation of variables for homogeneous boundary data.
3. Derive the characteristic curves for $u_t+cu_x=0$.
4. Explain the difference between a classical and a weak solution.
