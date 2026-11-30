Related: [[Mathematical Logic & Set Theory]] · [[The Axiom of Choice]] · [[Propositional and Predicate Logic]]

---

## Overview

**ZFC** (Zermelo–Fraenkel with Choice) is the standard axiomatic foundation for set theory — nine axioms (schemas) describing how sets can be formed.

| Axiom | Informal statement |
|-------|--------------------|
| Extensionality | Sets with the same elements are equal |
| Pairing | $\{a,b\}$ exists for any $a,b$ |
| Union | $\bigcup A$ exists for any set of sets $A$ |
| Power Set | $\mathcal{P}(A)$ exists |
| Infinity | An infinite set exists |
| Separation | $\{x \in A : \phi(x)\}$ exists for any formula $\phi$ |
| Replacement | The image of a set under a definable function is a set |
| Foundation | Every nonempty set has an $\in$-minimal element (no infinite descending chains) |
| Choice | Every family of nonempty sets has a choice function |

---

## Why Restrict to Separation/Replacement?

Naive set theory (unrestricted comprehension: "$\{x : \phi(x)\}$ is a set for any $\phi$") leads to **Russell's paradox**: let $R = \{x : x \notin x\}$; then $R \in R \iff R \notin R$. ZFC avoids this by only forming subsets of an already-existing set.

> [!warning] Russell's Paradox
> This is why "the set of all sets" doesn't exist in ZFC — Separation only carves subsets out of a prior set, never assembles an unrestricted totality.

---

## Why each axiom matters

Pairing, union, power set, and infinity build basic set constructions; separation forms subsets of an existing set, while replacement collects images of definable functions. Foundation rules out membership cycles, and choice selects from arbitrary families. The axiom of infinity creates an inductive set containing the natural numbers. Understanding the cumulative hierarchy clarifies why unrestricted comprehension is avoided and how each construction stays within set theory.

---

---

## Cumulative Hierarchy and the Set/Proper-Class Distinction

The cumulative hierarchy is built in stages: $V_0=\varnothing$, $V_{\alpha+1}=\mathcal P(V_\alpha)$, and at a limit ordinal $\lambda$, $V_\lambda=\bigcup_{\beta<\lambda}V_\beta$. Every set appears at some stage. This staged construction explains why Separation forms subsets only from an existing set and why unrestricted comprehension is unavailable.

The collection of all sets is a proper class, not a set; if it were a set, Russell's construction would produce a contradiction. The empty set axiom is often listed separately, but it follows from Infinity plus Separation in common presentations, explaining why axiom counts vary. Separation and Replacement are axiom schemas, each representing infinitely many first-order axioms.

Foundation rules out descending membership chains in the usual well-founded universe, but it is independent of many basic set constructions and can be replaced in alternative set theories. Choice is likewise independent of the ZF axioms, so results using it should be labeled.

---

## Practice Problems

1. Derive a contradiction from unrestricted comprehension using Russell's paradox.
2. Show how Pairing and Union together give you $\{a, b, c\}$.
3. Explain why Foundation rules out a set $A$ with $A \in A$.

---
