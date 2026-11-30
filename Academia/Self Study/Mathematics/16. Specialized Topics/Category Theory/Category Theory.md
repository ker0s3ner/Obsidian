## Category Theory

Related: [[16. Specialized Topics]]

---

## Overview

Category theory studies mathematical objects through the structure-preserving maps between them. It is a common language for algebra, topology, logic, and computer science.

| Topic | Focus |
|---|---|
| [[16.CT.1 Categories & functors]] | Objects, morphisms, composition, and structure-preserving translation |
| [[16.CT.2 Natural transformations]] | Maps between functors and categorical equivalence |
| [[16.CT.3 Limits & colimits]] | Universal constructions that organize diagrams |
| [[16.CT.4 Adjunctions]] | Pairs of functors related by a universal bijection |
| [[16.CT.5 Monads]] | Composable algebraic structure and effects |

---

## Key Concepts

A category has objects, morphisms, identities, and associative composition. A functor maps objects and morphisms while preserving identities and composition. Universal properties characterize constructions uniquely up to unique isomorphism.

## Major Results

Yoneda's lemma identifies an object by the morphisms into or out of it. Adjunctions generalize free constructions, and limits and colimits include products, equalizers, pullbacks, coproducts, and coequalizers.

## Resources

- Tom Leinster, *Basic Category Theory*
- Emily Riehl, *Category Theory in Context*
- Saunders Mac Lane, *Categories for the Working Mathematician*

---

## A Useful Order of Study

Start with categories and functors, then natural transformations, since the latter compare functors. Limits and colimits describe universal constructions; adjunctions express universal relationships between functors. Monads package an adjunction's repeated structure. Yoneda turns natural transformations from representable functors into elements, while equivalences identify categories that have the same structure up to isomorphism. Monoidal categories add a coherent tensor product, and Kan extensions generalize the process of extending a functor.

For each definition, translate the universal property into a concrete example in sets, groups, or vector spaces. Draw the relevant diagram and verify that each path has matching source and target. Distinguish equality from canonical isomorphism, and covariant from contravariant dependence; these bookkeeping steps prevent many sign and direction errors.

---

## Practice Problems

1. Define a category from sets and functions and verify the axioms.
2. Describe products through their universal property.
3. Explain the difference between equality and natural isomorphism.
4. Find a familiar free-forgetful adjunction.
