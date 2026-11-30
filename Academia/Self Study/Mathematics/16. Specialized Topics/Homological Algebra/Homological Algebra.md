Related: [[16. Specialized Topics]]

---

## Overview

Homological algebra studies algebraic invariants built from complexes, exact sequences, and derived functors.

## Key Concepts

A chain complex has maps $d_n$ with $d_{n-1}d_n=0$; its homology is $H_n=\ker d_n/\operatorname{im}d_{n+1}$. Exactness means each kernel equals the preceding image. Derived functors measure the failure of an additive functor to preserve exactness.

## Major Results

The snake lemma and five lemma organize diagram chases. Projective and injective resolutions define derived functors such as $\operatorname{Tor}$ and $\operatorname{Ext}$. Spectral sequences filter complicated computations through successive pages.

## Related Topics

[[14. Algebraic Topology]] · [[15. Abstract Algebra]] · [[16.CT.3 Limits & colimits]]

## Resources

- Charles Weibel, *An Introduction to Homological Algebra*
- Joseph Rotman, *An Introduction to Homological Algebra*

---

## From exact sequences to derived methods

Review chain complexes and homology before learning diagram lemmas and resolutions. Compare projective and injective resolutions, then compute Ext, Tor, and group cohomology. Long exact sequences turn short exact input into calculable relations; spectral sequences organize filtrations when one exact sequence is not enough. Keep chain versus cochain grading and variance explicit, and verify exactness at every term in diagram chases.

---

## A worked computation route

To compute a derived functor, choose a projective or injective resolution, apply the functor degreewise, and compute homology. Use a short exact sequence to obtain a long exact sequence and reduce unknown terms. Spectral sequences enter when a filtration or double complex has multiple layers. Check resolution exactness and grading before interpreting the resulting groups.

---

## Practice Problems

1. Compute the homology of a short complex of vector spaces.
2. Explain why every short exact sequence of vector spaces splits.
3. Compare projective and injective resolutions.
4. Describe what a spectral-sequence page records.
