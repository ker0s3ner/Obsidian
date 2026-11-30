Related: [[PDEs]] · [[The Heat Equation]] · [[The Wave Equation]]

---

## General Form

A second-order linear PDE in two variables:

$$A u_{xx} + B u_{xy} + C u_{yy} + \text{(lower order)} = 0$$

is classified by the sign of the discriminant $B^2 - 4AC$, exactly as for conic sections.

| Type | Discriminant | Prototype |
|------|--------------|-----------|
| Elliptic | $B^2 - 4AC < 0$ | Laplace's equation |
| Parabolic | $B^2 - 4AC = 0$ | Heat equation |
| Hyperbolic | $B^2 - 4AC > 0$ | Wave equation |

---

## Behavioral Signature

- **Elliptic**: smoothing, steady-state, no characteristic curves — solutions are as smooth as the data allows.
- **Parabolic**: irreversible smoothing forward in time, one family of characteristics.
- **Hyperbolic**: finite propagation speed, two families of characteristics, information travels along them.

> [!tip] Why classification matters
> The type determines which boundary/initial conditions make the problem well-posed — Dirichlet data suits elliptic problems, initial data suits parabolic/hyperbolic ones.

---

## Principal symbol and type

For $Au_{xx}+2Bu_{xy}+Cu_{yy}$ in two variables, the sign of $B^2-AC$ classifies the principal part as elliptic, parabolic, or hyperbolic, respectively. This is invariant under nonsingular coordinate changes up to scale. Elliptic equations model equilibrium, parabolic equations diffusion, and hyperbolic equations wave propagation. Lower-order terms and boundary conditions still affect solvability even after type is identified.

---

## Discriminant Convention and Example

Write the principal part as $Au_{xx}+2Bu_{xy}+Cu_{yy}$. Its type is determined by $B^2-AC$: negative is elliptic, zero parabolic, positive hyperbolic. If the mixed term is instead written $bu_{xy}$, then $b=2B$ and the equivalent discriminant is $b^2-4AC$. State the convention before classifying; mixing these formulas produces factor-of-four errors.

For $u_{xx}+2u_{xy}+u_{yy}=0$, the coefficient matrix has determinant $1-1=0$, so the equation is parabolic. The principal symbol is $(ξ_x+ξ_y)^2$, showing only one distinguished direction; a coordinate change aligned with $x+y$ and $x-y$ reduces the principal part to a single second derivative.

In more than two variables, classify the principal coefficient matrix by its signature: elliptic when definite, hyperbolic or ultrahyperbolic according to the number of positive and negative directions. Variable-coefficient equations can change type across the domain, requiring local analysis.

---

## Practice Problems

1. Classify $u_{xx} - 4u_{xy} + 4u_{yy} = 0$.
2. Explain why mixed-type equations (changing sign across a domain) are subtle to analyze.
3. Relate the classification to eigenvalues of the associated quadratic form matrix.
