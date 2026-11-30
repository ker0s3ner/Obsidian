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

Unique ergodicity does **not** imply minimality in general: its unique invariant measure can have proper support, and some orbits can fail to be dense. Full support follows when the system is minimal. Minimal uniquely ergodic systems are the common setting in which every orbit is dense and time averages converge uniformly. Conversely, minimality alone does not guarantee uniqueness of the invariant measure.

To use the uniform convergence criterion, verify compactness, continuity of $T$, and continuity of the observable. For rotations of a compact abelian group, Fourier characters often reduce the problem to checking averages of geometric progressions.

---

## Support, Minimality, and Uniform Averages

The support of an invariant measure is a closed invariant subset. Unique ergodicity alone does not force this support to be all of $X$, and it does not imply minimality. A Denjoy circle homeomorphism is uniquely ergodic while its unique invariant probability is supported on a proper invariant Cantor set. If the system is minimal, however, the support of any invariant probability is a nonempty closed invariant set and therefore equals $X$.

For compact $X$, continuous $T$, and unique invariant probability $\mu$, Birkhoff averages of every continuous $f$ converge uniformly to $\int f\,d\mu$. The integral is the only possible limit because any sequence of empirical measures has weak-* limit points and each such limit is invariant; uniqueness forces all limit points to equal $\mu$.

Uniform convergence of averages is a strong diagnostic for unique ergodicity. It concerns continuous observables; for merely integrable functions, the pointwise ergodic theorem gives almost-everywhere convergence under measure-theoretic hypotheses, not uniform convergence.

---

## Practice Problems

1. Show every uniquely ergodic system is ergodic.
2. Explain why unique ergodicity gives uniform (not just pointwise) convergence.
3. Give an example of an ergodic system that is not uniquely ergodic.
