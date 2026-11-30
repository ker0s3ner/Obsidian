Related: [[Cardinal Arithmetic]] · [[Ordinals and Cardinals]] · [[The Axiom of Choice]]

---

## Statement

The **Continuum Hypothesis (CH)** asserts there is no cardinal strictly between $\aleph_0$ and $2^{\aleph_0}$:

$$2^{\aleph_0} = \aleph_1$$

The **Generalized Continuum Hypothesis (GCH)** extends this to every infinite cardinal: $2^{\aleph_\alpha} = \aleph_{\alpha+1}$.

---

## Independence

Gödel (1940) showed CH is **consistent** with ZFC (via the constructible universe $L$); Cohen (1963) showed $\neg$CH is **also consistent** (via forcing). Together:

$$\text{CH is independent of ZFC}$$

— neither CH nor its negation can be proved from the ZFC axioms.

> [!tip] What "independent" means
> ZFC simply doesn't settle the question. Mathematicians can consistently work in a universe where CH holds or one where it fails; both are equally "valid" set theories.

---

## Independence and relative consistency

The continuum hypothesis asserts $2^{\aleph_0}=\aleph_1$. Gödel showed that if ZF is consistent, then ZFC plus CH is consistent by working in the constructible universe; Cohen showed that if ZFC is consistent, then ZFC plus not-CH is consistent via forcing. Thus CH is independent of ZFC, assuming consistency. Independence does not mean the statement has no truth value in a chosen model of set theory.

## Why CH matters

CH fixes the size of the continuum at the first uncountable cardinal, but Cantor’s theorem alone only implies $2^{\aleph_0}>\aleph_0$. Under GCH, every infinite cardinal has the least possible power-set size allowed by Cantor. CH’s independence shows that basic set-theoretic axioms leave room for multiple cardinal-arithmetic patterns, motivating additional axioms and inner-model or forcing techniques.

---

---

## Relative Consistency and Forcing

Gödel's constructible universe $L$ is an inner model of ZF in which the axiom of choice and GCH hold. Thus if ZFC is consistent, so is ZFC+CH. Cohen forcing constructs generic extensions in which the continuum is larger than $\aleph_1$; this gives relative consistency of ZFC+$\neg$CH, assuming ZFC is consistent. Independence is therefore conditional on consistency and on the chosen formal axioms.

Cantor's theorem gives only $2^{\aleph_0}>\aleph_0$; it does not determine whether the continuum is $\aleph_1$, $\aleph_2$, or a larger cardinal. Forcing changes the set-theoretic universe while preserving the axioms whose consistency is being analyzed. It is not a contradiction to have different models satisfying the same axioms with different continuum sizes.

CH is neither proved nor disproved by ZFC, assuming consistency. Additional axioms can settle it, but such principles extend the foundational assumptions and should be stated explicitly.

---

## Practice Problems

1. Explain what it means for a statement to be independent of an axiom system.
2. Why does Gödel's consistency result use the constructible universe $L$?
3. State GCH and explain how it generalizes CH.

---
