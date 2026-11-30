Related: [[Mathematical Logic & Set Theory]] · [[ZFC Axioms]] · [[18. Mathematical Logic]]

---

## Propositional Logic

Built from atomic propositions and connectives $\neg, \land, \lor, \implies$. A formula is a **tautology** if it is true under every truth assignment.

$$p \implies q \quad \equiv \quad \neg p \lor q$$

---

## Predicate Logic

Extends propositional logic with **quantifiers** over a domain:

$$\forall x \, \phi(x), \qquad \exists x \, \phi(x)$$

A **first-order language** consists of constants, function symbols, relation symbols, plus logical connectives and quantifiers.

> [!note] Semantics
> A **structure** interprets the symbols of a language; a sentence is **satisfied** in a structure if it holds under that interpretation. This is the foundation for model theory (see [[18. Mathematical Logic/18.1 Model Theory]]).

---

## Soundness and Completeness

Gödel's completeness theorem: a first-order sentence is provable from a set of axioms iff it is true in every model of those axioms — syntax and semantics coincide exactly.

---

## Syntax, semantics, and quantifiers

Propositional logic treats whole statements as variables and combines them with connectives; predicate logic adds variables, relations, and quantifiers over a domain. A formula with free variables expresses a property, while a sentence has no free variables and can be evaluated as true or false in a structure. Quantifier order matters: $\forall x\exists y$ does not generally imply $\exists y\forall x$. Bound-variable renaming preserves meaning when capture is avoided.

---

## Quantifier Order and Negation

The statements $\forall x\,\exists y\,R(x,y)$ and $\exists y\,\forall x\,R(x,y)$ express different claims: in the first, the witness may depend on $x$; in the second, one fixed witness works for every $x$. Over the integers, $\forall x\,\exists y\,y>x$ is true, while $\exists y\,\forall x\,y>x$ is false.

Negating a quantified formula switches quantifiers: $\neg\forall x\,P(x)$ is equivalent to $\exists x\,\neg P(x)$, and $\neg\exists x\,P(x)$ to $\forall x\,\neg P(x)$. Bound variables may be renamed, but free variables cannot be captured; this is why substitution must be done carefully.

A tautology is true under every truth assignment, whereas satisfiability asks only whether some assignment makes a formula true. First-order validity quantifies over all structures and domains, a stronger semantic setting than a truth table for propositional variables.

---

## Practice Problems

1. Show $\neg(p \land q) \equiv \neg p \lor \neg q$ (De Morgan) via truth tables.
2. Translate "every prime greater than 2 is odd" into first-order logic.
3. Explain the difference between a tautology and a sentence that is merely satisfiable.
