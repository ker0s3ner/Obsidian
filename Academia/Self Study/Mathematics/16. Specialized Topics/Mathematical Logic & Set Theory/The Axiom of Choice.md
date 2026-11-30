Related: [[ZFC Axioms]] · [[The Continuum Hypothesis]] · [[Mathematical Logic & Set Theory]]

---

## Statement

The **Axiom of Choice (AC)**: for any family $\{A_i\}_{i \in I}$ of nonempty sets, there exists a **choice function** $f$ with $f(i) \in A_i$ for every $i$.

---

## Equivalent Forms

| Statement | Content |
|-----------|---------|
| Zorn's Lemma | Every poset in which every chain has an upper bound has a maximal element |
| Well-Ordering Theorem | Every set can be well-ordered |
| Tychonoff's Theorem | An arbitrary product of compact spaces is compact |

All are provably equivalent to AC over ZF.

> [!warning] Non-constructive
> AC guarantees existence of a choice function without specifying one — this is why AC-based proofs (e.g. existence of a Hamel basis, or a non-measurable set) can't produce explicit examples.

---

## Equivalent principles and consequences

The axiom of choice selects one element from each member of an arbitrary family of nonempty sets. In ZF it is equivalent to Zorn’s lemma, the well-ordering theorem, and the statement that every vector space has a basis. Weaker forms, such as countable choice or dependent choice, have different consequences. Many familiar compactness and cardinal arithmetic results use choice, so identify the exact form required.

---

## A Choice Principle in a Concrete Proof

Let $V$ be a vector space and consider the partially ordered set of linearly independent subsets, ordered by inclusion. The union of every chain is linearly independent, so Zorn's lemma gives a maximal linearly independent set. Maximality forces it to span $V$, producing a basis. For arbitrary vector spaces, the existence of such a basis is equivalent over ZF to the axiom of choice.

For finite or countable families with explicit enumerations, one can often choose elements recursively without full AC. The strength of the axiom is choosing from an arbitrary family of nonempty sets with no specified rule. Countable choice and dependent choice are weaker principles used in parts of analysis and topology.

Equivalent forms of AC are equivalent over ZF, but their use in a proof should be recognized. For example, Tychonoff's theorem for arbitrary products of compact spaces is equivalent to AC; restricted products or special classes may follow from weaker principles.

---

## Practice Problems

1. Show that Zorn's Lemma implies every vector space has a basis.
2. Explain how AC is used to construct a non-measurable set (the Vitali set).
3. Prove the Well-Ordering Theorem implies AC (the choice function comes from well-ordering each $A_i$).
