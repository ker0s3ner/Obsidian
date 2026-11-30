Related: [[Ergodic Theory]] · [[Invariant Measures]] · [[Ergodicity and Mixing]]

---

## Statement

Every invariant measure $\mu$ for a measure-preserving system $(X, T)$ can be written as an average (integral) over **ergodic** invariant measures:

$$\mu = \int_{\mathcal{E}} \nu \, d\lambda(\nu)$$

where $\mathcal{E}$ is the set of ergodic measures and $\lambda$ is a measure on $\mathcal{E}$.

---

## Interpretation

Ergodic measures are the "extreme points" of the (convex) set of invariant measures — a non-ergodic system is literally a mixture of ergodic ones, each living on its own invariant subset.

> [!tip] Why this simplifies things
> Any question about a general invariant measure reduces to the ergodic case: Birkhoff's theorem applies directly on each ergodic component, and the decomposition assembles the full picture.

---

## Decomposing invariant measures

Under standard hypotheses for a Borel action on a suitable space, an invariant probability measure can be represented as an integral of ergodic invariant measures. This expresses a nonergodic system as a statistical mixture of its ergodic components. The decomposition is unique up to measure-theoretic equivalence, but pointwise invariant functions and the underlying topology require care. Ergodic components are not necessarily closed invariant subsets.

## Invariant functions and components

The ergodic components can be viewed through the invariant sigma-algebra: conditional expectation onto this sigma-algebra gives the componentwise average of an observable. In an ergodic system the invariant sigma-algebra is trivial, so the conditional expectation is constant. This connects the decomposition theorem directly to Birkhoff’s theorem and explains why nonergodic time averages can depend on the component.

---

## Practice Problems

1. Explain why the set of invariant measures is convex.
2. Show that a system with exactly two disjoint invariant sets of positive measure has a nontrivial ergodic decomposition.
3. Relate the ergodic decomposition to extreme points of a convex set.

---
