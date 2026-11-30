Related: [[Ergodic Theory]] · [[Invariant Measures]] · [[Ergodicity and Mixing]]

---

## Definition

A system $(X,T)$ (with $X$ compact) is **uniquely ergodic** if it has exactly one $T$-invariant Borel probability measure.

---

## Consequence: Uniform Convergence

If $(X,T)$ is uniquely ergodic and $f$ is continuous, then the Birkhoff averages converge **uniformly** (not just a.e.):

$$\frac{1}{n}\sum_{k=0}^{n-1} f(T^k x) \to \int f \, d\mu \quad \text{uniformly in } x$$

This is strictly stronger than what ergodicity alone guarantees.

> [!example] Irrational rotation
> Rotation of the circle by an irrational angle is uniquely ergodic — Lebesgue measure is the only invariant measure, and orbit averages converge uniformly for every continuous $f$ (this is equidistribution).

---

## Consequences for averages

A topological dynamical system $(X,T)$ is uniquely ergodic when it has exactly one $T$-invariant Borel probability measure $\mu$. For continuous $f$ on compact $X$, the averages $\frac1N\sum_{k=0}^{N-1}f(T^kx)$ converge uniformly in $x$ to $\int f\,d\mu$. This uniform conclusion is stronger than the almost-everywhere convergence supplied by the pointwise ergodic theorem for a fixed invariant measure.

Unique ergodicity does **not** imply minimality in general: a system can have a unique invariant measure supported on a proper closed invariant subset. Minimal uniquely ergodic systems are the common setting in which every orbit is dense and time averages converge uniformly. Conversely, minimality alone does not guarantee uniqueness of the invariant measure.

To use the uniform convergence criterion, verify compactness, continuity of $T$, and continuity of the observable. For rotations of a compact abelian group, Fourier characters often reduce the problem to checking averages of geometric progressions.
## Practice Problems

1. Show every uniquely ergodic system is ergodic.
2. Explain why unique ergodicity gives uniform (not just pointwise) convergence.
3. Give an example of an ergodic system that is not uniquely ergodic.
