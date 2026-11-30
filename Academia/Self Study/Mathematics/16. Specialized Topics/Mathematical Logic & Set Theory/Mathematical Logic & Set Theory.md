Related: [[16. Specialized Topics]]

---

## Overview

Logic formalizes valid reasoning, while set theory supplies a foundational language for mathematical objects.

## Key Concepts

First-order logic uses variables, predicates, quantifiers, and interpretations. A formal theory is sound when its theorems are true in every model and complete when every valid sentence is provable. Set theory studies membership, functions, relations, ordinals, and cardinals.

## Major Results

The compactness theorem says that a first-order theory is satisfiable when every finite subset is satisfiable. The completeness theorem connects semantic truth and formal proof. Cantor's theorem shows $|X|<|\mathcal{P}(X)|$, and incompleteness limits what sufficiently expressive consistent theories can prove.

## A route through foundations

Propositional and predicate logic establish formal syntax and semantics; model theory studies structures satisfying theories, while proof theory studies derivations and normalization. Computability identifies algorithmic limits, including undecidability. Set theory formalizes infinite collections and cardinal arithmetic, then forcing and large-cardinal axioms explore independence and strength. Keep the metatheory distinct from the object theory being studied, especially in consistency and independence arguments.

## Related Topics

[[3. Algebra]] · [[17. Number Theory]] · [[20. Combinatorics]]

## Resources

- Herbert Enderton, *A Mathematical Introduction to Logic*
- Thomas Jech, *Set Theory*

---

## Study order and foundations

Start with formal languages and proof systems, then model theory and computability. Incompleteness links arithmetic to limits of formal proof. Set theory develops ZFC, ordinals, cardinals, and choice; constructibility and forcing then prove relative consistency and independence results. Keep assumptions visible: a theorem proved in ZFC may fail or change in ZF without choice.

---

---

## Syntax, Models, and Metatheory

A formal language specifies symbols and formation rules; a theory is a set of sentences in that language. A structure interprets the nonlogical symbols over a domain. A sentence is valid if true in every structure, satisfiable if true in at least one, and provable if derivable from stated axioms by a proof system. Soundness says provability implies semantic consequence; completeness says semantic consequence implies provability for first-order logic.

The compactness theorem says a first-order theory has a model whenever each finite subset has a model. It is a metatheorem about the logic, not the topological compactness of a particular set. For example, compactness can produce a nonstandard model of arithmetic by adding a constant larger than every standard numeral: each finite subset is satisfiable, so the whole theory is satisfiable.

When proving consistency or independence, state the metatheory and the axiom system under discussion. A model of a theory is an object studied in the metatheory; keeping these levels separate prevents circular arguments.

---

## Practice Problems

1. Translate a quantified English statement into first-order notation.
2. Distinguish validity, satisfiability, and provability.
3. Use Cantor's diagonal argument to show $\mathbb{N}$ is not equinumerous with $\mathcal{P}(\mathbb{N})$.
4. State the compactness theorem in your own words.
