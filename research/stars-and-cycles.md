# Three examples for stars and cycles

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

All three examples below concern reversible transitions. The first two have star densities in every finite $L^p$, yet behave differently under approximation. In the third example even the two-leaf law is singular. The detailed proofs and definitions are in [Star densities and cycle measures for reversible Markov chains](../papers/stars/main.tex). The observations about KLS refer to [arXiv:2206.04493v2](https://arxiv.org/pdf/2206.04493v2).

## 1. A shared centre changes joint uniformity

Take an independent product of simple walks on the loopless complete graphs of orders $n=2,3,\ldots$. Conditional on a centre, sample $d$ leaves independently. In coordinate $n$, a specified leaf tuple with $a$ distinct values excludes exactly $a$ choices for that centre. Its density relative to independent uniform labels is

$$
 F_{d,n}=\frac{1-a/n}{(1-1/n)^d}.
$$

For two leaves the probability of agreement is $1/(n-1)$. Averaging out the centre leaves dependence even when $n>d$. This is the step at issue in Example 6.20 on p. 59.

The variance is $O_d(n^{-3})$ for large $n$. The density martingale has all finite moments. On the cylinder on which all leaves agree in each coordinate through $M$, the prefix product is $M^{d-1}$. For $M\ge\max(2,d)$ the whole remaining product is bounded below almost everywhere by

$$
 \prod_{n>M}\frac{1-d/n}{(1-1/n)^d}
 =\frac{M!}{(M-d)!\,M^d}
 \ \ge\ \frac{d!}{d^d}.
$$

Thus the density is essentially unbounded for $d\ge2$. At the same time this lower bound gives a common relative upper bound for the finite prefixes in terms of the limit. Refreshing the omitted coordinates produces the required approximation. The finite-moment conclusion of the example survives, and the example does **not** give a negative answer to Problem 2.

## 2. An obstruction on every rectangle

On a product of independent fair signs, multiply coordinate $i$ by a fresh sign of mean $r_i=(i+1)^{-1/3}$ at each step. The two-leaf density is

$$
 Q(x,y)=\prod_{i\ge1}(1+r_i^2 x_i y_i).
$$

Here $\sum_i r_i^4<\infty$ gives finite moments of all the star densities. On every positive-measure rectangle $Q$ has essential infimum zero and essential supremum infinity. One can force agreement or opposition for a long finite block between a prescribed prefix and an independent tail. The middle product is controlled by $\sum_i r_i^2=\infty$.

With probability $0<c<1$ refresh the whole state instead of taking this step. The new two-leaf density is $b+(1-c)^2Q$, where $b=1-(1-c)^2$. It has the same finite essential infimum $b$ on every positive-measure rectangle.

For any graphon approximation, a strict upper level set of its two-leaf density of positive measure contains a positive-measure rectangle up to a null set. Lemma 2.1 proves this by truncating rows before taking inner products. Under a common relative bound $C$ the approximating densities are therefore at most $Cb$ almost everywhere. This precludes almost everywhere convergence to the unbounded target. Integrating out leaves extends the obstruction to all $d\ge2$. Norm convergence at every finite exponent is still possible.

## 3. A trace can exist without a compatible family

Use the sign product again, this time without refresh and with means $r_i=(i+1)^{-1/4}$. This choice takes the coordinatewise square root of the biases $a_i=(i+1)^{-1/2}$ of the type used in [Schachermayer, §3](https://www.mat.univie.ac.at/~schachermayer/pubs/preprnts/30.pdf#page=13). Two steps have biases $a_i$. Walsh characters diagonalize the walk. The sum of the $q$-th powers of its singular values is $\prod_i(1+r_i^q)<\infty$ for each $q>4$.

The statistic $\sum_{i\le n}a_i x_i y_i/\sum_{i\le n}a_i^2$ separates the two-step law and the independent law. Along a subsequence it converges almost surely to one under the former and zero under the latter. The two-step law is singular.

For any cycle of length $k\ge5$, three consecutive vertices induce a path. Its endpoints have the two-step law. The induced graph on the endpoints alone has product measure. Projection onto them cannot be absolutely continuous with respect to that product. This is the obstruction to the family conclusion of KLS Theorem 1.5 under equation (9), p. 14. The inference after Theorem 7.5 on p. 62 would require the fourth Schatten condition to obtain $(2,2)$-looseness. Membership in the $k$-th class does not give it for $k>4$.

**What remains true.** For any reversible $P$ in the $k$-th Schatten class with $k\ge4$, the partition cycle measures have a box limit of mass $\operatorname{Tr}(P^k)$. For the compatible family one must add absolute continuity of the two-step law. With this added condition its cycle measure is bounded above by the box limit. Equality follows for even $k$, and for odd $k$ under the extra hypotheses of Theorem 1.3 or Proposition 6.2. The general odd case is left open.

## Other endpoints and editions

Remark 2.5 gives the failure of the general first-moment convergence step near KLS (61). Proposition 2.6 gives a separate two-leaf example if one includes the first moment in Lemma 6.12. Remark 5.1 explains why the two orientations with indices one and two need care. None of these observations challenges the integer two-leaf approximation at exponents at least two.

The [journal preview](https://www.sciencedirect.com/science/article/abs/pii/S0001870823005571) does not suffice to check all later definitions and proofs. The family objection would apply there under the same induced-subgraph requirement. For other questions see the [problem index](markov-problems.md).

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
