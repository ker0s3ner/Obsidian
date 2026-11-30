Related: [[Laplace's Equation and Harmonic Functions]] · [[The Heat Equation]] · [[PDEs]]

---

## Elliptic Maximum Principle

If $u$ is harmonic on a bounded domain $\Omega$ and continuous on $\overline{\Omega}$, then $u$ attains its max and min on the **boundary**:

$$\max_{\overline\Omega} u = \max_{\partial\Omega} u$$

**Consequence — uniqueness**: the Dirichlet problem $\Delta u = 0$, $u|_{\partial\Omega} = g$ has at most one solution.

---

## Parabolic Maximum Principle

For the heat equation on $\Omega \times (0,T]$, the maximum is attained either at $t=0$ or on the lateral boundary — heat cannot spontaneously develop a new interior hot spot.

> [!example] Uniqueness for heat equation
> Applying the maximum principle to $u_1 - u_2$ for two solutions with the same data shows $u_1 = u_2$ — maximum principles are the standard route to uniqueness for both elliptic and parabolic problems.

---

## Interior extrema constrain solutions

For elliptic operators with appropriate sign conditions, a solution cannot attain a strict interior maximum unless it is constant; parabolic maximum principles control extrema over space-time. These yield uniqueness, comparison, and bounds from boundary or initial data. The sign of the zeroth-order coefficient and boundary regularity matter. Weak maximum principles allow non-strict extrema; strong versions add connectedness and regularity hypotheses.

---

## Operator Conditions and Comparison

For a second-order elliptic operator $Lu=a^{ij}u_{ij}+b^iu_i+cu$, a weak maximum principle requires uniform ellipticity and an appropriate sign condition on $c$ (with convention-dependent signs). If $Lu\ge0$ and boundary values are controlled, the interior maximum is bounded by the boundary maximum. The strong maximum principle adds connectedness and regularity and forces an interior maximum of a solution to imply constancy.

The comparison principle follows by applying the maximum principle to the difference of two functions. If $Lu\le Lv$ and $u\le v$ on the boundary, then $u\le v$ inside, under the same operator hypotheses. This yields uniqueness by taking both inequalities for two solutions with identical data, and gives stability bounds when the data change.

For parabolic equations, extrema are controlled on the parabolic boundary: the initial time face and the lateral spatial boundary. The terminal-time face is not interchangeable with the initial face because diffusion evolves forward in time.

---

## Practice Problems

1. Use the maximum principle to show the Dirichlet problem for $\Delta u = 0$ has a unique solution.
2. Explain why the maximum principle fails for the wave equation (hyperbolic case).
3. Prove a strong form: if the max is attained at an interior point, $u$ is constant.
