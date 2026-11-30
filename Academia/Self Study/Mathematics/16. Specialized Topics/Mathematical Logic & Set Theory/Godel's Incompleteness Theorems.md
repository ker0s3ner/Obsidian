Related: [[Propositional and Predicate Logic]] · [[ZFC Axioms]] · [[18. Mathematical Logic/18.3 Computability Theory]]

---

## First Incompleteness Theorem

Any consistent, effectively axiomatized theory $F$ strong enough to represent basic arithmetic has a sentence independent of $F$ (Rosser’s refinement gives this under consistency alone). Under soundness assumptions, the independent sentence is true in the standard model:

$$F \nvdash G \quad \text{and} \quad F \nvdash \neg G$$

$G$ is constructed to (informally) assert "this sentence is not provable in $F$" — a diagonalization analogous to the liar paradox, made rigorous via Gödel numbering.

---

## Second Incompleteness Theorem

If $F$ is consistent, $F$ cannot prove its own consistency:

$$F \nvdash \text{Con}(F)$$

> [!example] Consequence for ZFC
> ZFC cannot prove Con(ZFC) — any proof that ZFC is consistent must use tools strictly stronger than ZFC itself.

---

## Arithmetization and consistency

Gödel encodes formulas and proofs as natural numbers so a theory can reason about its own syntax. The first incompleteness theorem applies to consistent, effectively axiomatized theories that represent enough arithmetic: some sentence is undecidable in that theory. For Gödel’s original sentence, deriving unprovability of its negation requires a stronger assumption such as $\omega$-consistency; Rosser’s refinement reduces the requirement to consistency. The second theorem says such a theory cannot prove its own formalized consistency under standard derivability conditions. Neither result prevents stronger theories from proving statements independent of weaker ones.

## Gödel sentence and theory dependence

A Gödel sentence is constructed to assert, in a coded way, that it is not provable in a specified theory. If the theory is consistent and satisfies the required representability conditions, the sentence is independent under the standard strengthened hypotheses. The sentence is theory-relative: a stronger theory may prove it. Rosser’s refinement weakens the consistency assumption for the first theorem.

---

---

## Hypotheses and the Meaning of Truth

The first incompleteness theorem applies to a consistent, effectively axiomatized theory that can represent enough elementary arithmetic. Rosser's refinement yields an independent sentence under consistency alone. Gödel's original self-referential sentence requires a stronger assumption, such as $\omega$-consistency, to guarantee that its negation is not provable. If the theory is sound for arithmetic, the independent sentence is true in the standard natural numbers, but truth in the standard model is not the same as provability from the theory.

The second theorem requires the theory to formalize its own proof predicate and satisfy standard derivability conditions. It then cannot prove its arithmetized consistency statement if it is consistent. A stronger metatheory may prove the weaker theory consistent, but that shifts the question to the stronger theory's own consistency.

These theorems do not say that every mathematical question is undecidable or that formal proof is useless. They identify a limit for each sufficiently expressive consistent effective system; adding the independent sentence as an axiom creates a stronger system with new limits.

---

## Practice Problems

1. Explain the role of Gödel numbering in constructing the sentence $G$.
2. Why must $F$ be able to express arithmetic for the theorems to apply?
3. Discuss why the second theorem is a strengthening rather than a separate result from the first.

---
