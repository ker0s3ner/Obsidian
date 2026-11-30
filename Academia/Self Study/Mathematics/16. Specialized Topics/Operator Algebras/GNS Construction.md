Related: [[C-star Algebras]] · [[States and Representations]] · [[Operator Algebras]]

---

## Motivation

Gelfand–Naimark–Segal (GNS) shows every abstract C\*-algebra can be concretely realized as operators on a Hilbert space, built directly from a chosen **state**.

---

## Construction

Given a state $\varphi : A \to \mathbb{C}$ (positive linear functional with $\varphi(1) = 1$), define a sesquilinear form on $A$:

$$\langle a, b \rangle = \varphi(b^*a)$$

Quotienting by the null space $N = \{a : \varphi(a^*a) = 0\}$ and completing gives a Hilbert space $H_\varphi$. The algebra acts on $H_\varphi$ by left multiplication, giving a representation $\pi_\varphi : A \to B(H_\varphi)$ with a **cyclic vector** $\Omega$ satisfying:

$$\varphi(a) = \langle \pi_\varphi(a)\Omega, \Omega\rangle$$

> [!tip] Why it's foundational
> Combined with Gelfand–Naimark, GNS shows *every* C\*-algebra embeds in $B(H)$ — abstract axioms alone force a concrete Hilbert-space picture.

---

## Cyclic representation from a state

Given a state $\varphi$ on a unital $C^*$-algebra, define a positive semidefinite form $\langle a,b\rangle=\varphi(b^*a)$, quotient by its null space, and complete to a Hilbert space. Left multiplication induces a representation $\pi_\varphi$ with a cyclic vector $\xi_\varphi$ such that $\varphi(a)=\langle\pi_\varphi(a)\xi_\varphi,\xi_\varphi\rangle$. This turns abstract positive functionals into concrete operator models.

## Example: evaluation on continuous functions

For $C(X)$ and a point $x\in X$, evaluation $\varphi(f)=f(x)$ is a pure state. Its GNS Hilbert space is one-dimensional and the representation acts by evaluation at $x$. A probability measure instead gives a state $\varphi(f)=\int f\,d\mu$ and an $L^2(X,\mu)$ representation by multiplication operators. This recovers the classical measure model.

---

---

## Why the Quotient Is Needed

The form $\langle a,b\rangle=\varphi(b^*a)$ is positive semidefinite but may vanish on nonzero elements. Cauchy–Schwarz for positive functionals shows its null space is a left ideal, so left multiplication descends to the quotient. Completing that quotient produces $H_\varphi$, and the vector represented by the identity is cyclic because the orbit of $1$ contains the dense image of every algebra element.

For $A=C(X)$ and a probability measure $\mu$, the state $\varphi(f)=\int f\,d\mu$ gives the Hilbert space $L^2(X,\mu)$ and representation by multiplication: $(\pi(g)h)(x)=g(x)h(x)$. The cyclic vector is the constant function $1$. Point evaluation is the special case of a point mass and gives a one-dimensional representation.

Equivalent cyclic representations with the same vector state are unitarily equivalent. The construction is canonical up to this equivalence, not a preferred choice of coordinates.

---

## Practice Problems

1. Verify $\langle a,b\rangle = \varphi(b^*a)$ is positive semi-definite using positivity of $\varphi$.
2. Explain the role of the cyclic vector $\Omega$ in recovering $\varphi$ from $\pi_\varphi$.
3. Compute the GNS representation for $A = \mathbb{C}^2$ and the state $\varphi(a,b) = a$.

---
