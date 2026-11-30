Related: [[16. Specialized Topics]]

---

## Overview

Spectral theory generalizes eigenvalue methods from matrices to operators on infinite-dimensional spaces.

## Key Concepts

The spectrum of $T$ is $\sigma(T)=\{\lambda:T-\lambda I\text{ is not invertible}\}$. The resolvent is the inverse where it exists. Point, continuous, and residual spectrum distinguish different failures of invertibility. Compact operators often have matrix-like discrete spectra.

## Major Results

The spectral theorem gives a functional calculus for normal operators. The spectral radius satisfies $r(T)=\lim_n\|T^n\|^{1/n}$. Compact self-adjoint operators have orthonormal eigenbases on the relevant subspace, with eigenvalues tending to zero.

## Spectrum versus eigenvalues

The spectrum consists of scalars for which $T-\lambda I$ is not boundedly invertible. Eigenvalues are only the point spectrum; operators may have continuous or residual spectrum without eigenvectors. For a bounded operator on a complex Banach space, the spectrum is nonempty and compact. Spectral theory relates these sets to operator behavior, but the decomposition depends strongly on normality, self-adjointness, compactness, and the space.

## Related Topics

[[9. Linear Algebra]] · [[12. Analysis]] · [[16. Specialized Topics/Operator Algebras]]

## Resources

- John B. Conway, *A Course in Functional Analysis*
- Michael Reed and Barry Simon, *Methods of Modern Mathematical Physics I*

---

## How the hypotheses guide the theorem

Use the bounded-operator spectrum as the starting point, then add structure: compactness makes nonzero spectrum discrete; self-adjointness forces real spectrum and orthogonal eigenspaces; normality gives a projection-valued spectral measure. Functional calculus turns scalar functions into operators. For unbounded operators, domain and closedness become part of the spectral problem. Identify which structural hypothesis is available before selecting a spectral theorem.

---

## Three model operators

These examples separate the main spectral notions. A diagonal matrix has only point spectrum and an orthonormal eigenbasis. The unilateral shift on $\ell^2$ has spectrum the closed unit disk but no eigenvalues. Multiplication by $x$ on $L^2([0,1])$ is self-adjoint with spectrum $[0,1]$ and no eigenvectors. Thus spectral theorem, compactness, and eigenvector decompositions are related but not interchangeable.

A useful workflow is to check first whether the space is complex and whether the operator is bounded. Then identify normality or self-adjointness (for a projection-valued spectral theorem), and compactness (for discrete nonzero spectrum). For an unbounded operator, specify its domain and prove it is closed or self-adjoint before invoking the corresponding theorem. These checks determine whether to use eigenvectors, resolvents, or a spectral measure.

---

## Practice Problems

1. Compute the spectrum of a triangular matrix.
2. Explain why eigenvalues belong to the spectrum.
3. Compare the spectrum of a finite-dimensional operator with that of a shift.
4. State the spectral theorem for a self-adjoint matrix.
