Related: [[Ergodic Theory]] · [[Ergodicity and Mixing]] · [[Ergodic Decomposition]]

---

## Motivation

**Entropy** quantifies how fast a dynamical system generates information / "mixes up" its state space — it's the ergodic-theory analogue of Shannon entropy from information theory.

---

## Definition via Partitions

For a finite measurable partition $\mathcal{P}$ of $X$, define:

$$H(\mathcal{P}) = -\sum_{P \in \mathcal{P}} \mu(P) \log \mu(P)$$

The **entropy of $T$ relative to $\mathcal{P}$**:

$$h(T, \mathcal{P}) = \lim_{n\to\infty} \frac{1}{n} H\left(\bigvee_{k=0}^{n-1} T^{-k}\mathcal{P}\right)$$

and the **Kolmogorov–Sinai entropy** is $h(T) = \sup_{\mathcal{P}} h(T,\mathcal{P})$.

---

## Interpretation

$h(T)$ measures the exponential growth rate of distinguishable orbit segments — systems with $h(T) = 0$ are predictable in the long run, while $h(T) > 0$ indicates chaotic, information-generating behavior.

> [!example] Doubling map
> The map $x \mapsto 2x \bmod 1$ has entropy $\log 2$ — each iterate doubles the number of distinguishable binary digits revealed.

---

## Growth of information

For a finite measurable partition $\mathcal P$, its entropy is $H(\mathcal P)=-\sum_{A\in\mathcal P}\mu(A)\log\mu(A)$. The entropy rate measures the asymptotic information per iterate in the joined partitions $\bigvee_{k=0}^{n-1}T^{-k}\mathcal P$. Kolmogorov–Sinai entropy is the supremum over finite partitions. It is invariant under measure-theoretic isomorphism but can be infinite; logarithm base sets units.

## Bernoulli shift example

For a Bernoulli shift with symbol probabilities $p_1,\ldots,p_m$, the measure-theoretic entropy is $-\sum_i p_i\log p_i$. It is zero for a deterministic one-symbol process and maximal for a uniform distribution on the alphabet. Entropy is invariant under measure-theoretic conjugacy, making it a useful obstruction to isomorphism, but equal entropy does not imply isomorphism.

---

---

## Computing Entropy from a Partition

For a finite measurable partition $\mathcal P$, its Shannon entropy is $H(\mathcal P)=-\sum_{A\in\mathcal P}\mu(A)\log\mu(A)$. The joined partition $\mathcal P\vee T^{-1}\mathcal P\vee\cdots\vee T^{-(n-1)}\mathcal P$ records the length-$n$ name of an orbit. Its entropy per iterate tends to the entropy rate $h_\mu(T,\mathcal P)$; taking the supremum over finite partitions gives Kolmogorov–Sinai entropy.

For a Bernoulli shift with symbol probabilities $p_1,\ldots,p_m$, the coordinate partition is generating and $h(T)=-\sum_i p_i\log p_i$. The uniform $m$-symbol shift has entropy $\log m$. Entropy therefore measures average information production, not geometric distance between points.

The value depends on the logarithm base (bits for base 2, nats for base $e$), while zero versus positive entropy does not. Topological entropy is a related invariant defined without a chosen invariant measure; variational principles connect it to measure entropy under suitable compactness and continuity assumptions.

---

## Practice Problems

1. Compute $H(\mathcal{P})$ for a partition into $n$ equal-measure pieces.
2. Explain intuitively why entropy is an isomorphism invariant of measure-preserving systems.
3. Show that an isometry (e.g. a rotation) has zero entropy.

---
