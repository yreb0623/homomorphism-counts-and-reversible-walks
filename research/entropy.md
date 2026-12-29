# How a walk prescription can cost more than a counting proof allows

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

Let $H$ have $n$ vertices and $m$ edges. A finite reversible walk has stationary probability $\mu$, transition density $P$ and endpoint law $M_j$ after $j$ steps. Thus the transition probability from $x$ to $y$ is $P(x,y)\mu(y)$. Write $I_j=D(M_j\Vert\mu^2)$ for endpoint mutual information, where $D$ denotes relative entropy and logarithms are natural.

## What one joint law buys

For a law $Q$ on all vertex labels define the surplus

$$
 B_H(Q)=mI_1-D(Q\Vert\mu^n).
$$

Give each vertex law $\mu$ and each edge law $M_1$. Then every actual edge factor is positive with probability one under $Q$. Restricting the independent-label integral to the support of $Q$ and applying Jensen after changing measure gives

$$
 \log t(H,P)\ \ge\ \sum_{uv\in E(H)}\mathbb E_Q\log P(X_u,X_v)
                     -D(Q\Vert\mu^n)=B_H(Q).
$$

A positive surplus proves an improved count at this host. If the surplus is negative, this calculation by itself cannot decide whether $t(H,P)\ge1$. The [paper on subdivisions](../papers/marginals/main.tex), Proposition 2.1, proves the universal equivalence for edge laws alone, including the change of measure needed for irregular hosts. The [paper on uniform homomorphisms](../papers/separation/README.md) uses **excess cost**, the negative of this surplus.

## The simplest saving

If two sets of labels meet on a set $S$, take the joint laws on the two sets to agree on $S$. Sample $S$ once, then sample the two remaining parts independently given $S$. The cost relative to independent labels is the sum of the two costs minus the cost of the shared law. This is the relative entropy chain rule.

On a cycle of length $2s$, place the law $M_s$ at a pair of opposite vertices. Sample the two half-walks independently given these endpoints. Each whole half has the stationary walk law and costs $sI_1$. The resulting cost is $2sI_1-I_s$. A pair contained in one closed half now has the desired walk law at its distance. This also covers cut vertices, which belong to both halves.

## Why feasibility alone does not suffice

Draw $C_8$ with consecutive vertices numbered from zero. The pairs below follow four arcs around the cycle. The last column specifies an image in a line of consecutive integers.

| Pair | Arc length | Images of the endpoints |
|---|---:|---|
| 0, 2 | 2 | 0, 2 |
| 2, 3 | 1 | 2, 1 |
| 3, 5 | 2 | 1, 3 |
| 5, 0 | 3 | 3, 0 |

Fill in each arc by unit steps along the segment. Sampling a stationary walk on positions $0,1,2,3$ realizes all edge and pair laws by reversibility. Every chosen arc is shorter than half the cycle. A common antipodal cut cannot meet an arc interior if that pair is to lie on one half. Only $0,2,3,5$ are available, and none of their opposites is available.

[Prescribing walk marginals on an even cycle](../papers/arcs/main.tex), Theorems 1.2–1.3, shows that a common cut is necessary for a **universal** budget guarantee. On some connected regular hosts every feasible law for this example overspends by at least a constant times the logarithm of the host order. This persists for sufficiently small fixed errors on the pairs with exact edge laws. Proposition 3.2 gives a different criterion for feasibility without the budget.

## Three tests on subdivisions

1. **All marked pairs.** In addition to the edges, prescribe the endpoint law at the distance in the finished graph for every nonedge joined by three internally vertex-disjoint paths. For all bipartite subdivisions and all finite reversible walks, this is possible within budget exactly when the base excludes both $K_4$ and the triangle with every edge doubled. Keep edge multiplicities in the second minor test. See [Theorem 1.1](../papers/marginals/main.tex).
2. **A smaller obstructing list.** When a minor is present, the same theorem gives a subdivision and three chosen pairs for which exact joint feasibility with the edges persists but the required cost overrun can be made arbitrarily large. This part of the theorem makes no assertion of joint feasibility for every other marked pair.
3. **All requirements on the four specific graphs.** Here the full list is feasible. [Theorem 1.1 of the common-host paper](../papers/separation/main.tex) uses the same hosts for all four and allows errors on edges as well. Uniform homomorphisms satisfy the edge laws on these hosts and save order $\log N$. Adding the marked laws forces an overrun of order $\log N$. See [the graph definitions](four-patterns.md).

The new restrictions in these tests matter. The ordinary question needs the edge-law bound of Proposition 2.1. A test that charges for additional pairs can fail while the original count is large.

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
