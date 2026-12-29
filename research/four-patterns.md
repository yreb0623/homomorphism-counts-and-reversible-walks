# Four finite patterns and the trace tests they leave open

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

The tests in this note concern the ordinary Sidorenko inequality. They are **open in this collection**. Each graph is finite, simple, bipartite and has no $K_4$ minor. See [Order bounds, Definition 1.1 and Theorems 1.2–1.3](../papers/order/main.tex), with the trace identities in Sections 7 and 9.

## How to form the four graphs

For each arrow $x\to y$ of an oriented triangle, replace the edge by the following three pieces, with all new vertices private to this replacement.

1. A path of length two joins $x$ and $y$.
2. A new vertex $z$ is adjacent to $y$.
3. Two paths of lengths three and five join $x$ to $z$.

All path interiors are fresh. The original vertices have degrees four plus their outdegrees. Their degrees are $5,5,5$ in the cyclic orientation and $6,5,4$ in the transitive orientation. All other degrees are at most three. These are the first two graphs.

For $R$, divide a ten-cycle into arcs of lengths $3,3,3,1$. Across each of the first three arcs add a path of length nine. For $R'$ divide a twelve-cycle into arcs of lengths $3,4,5$ and add parallel paths of lengths $11,10,9$, in that order. Use fresh disjoint interiors throughout.

## Which product to take

Let $P$ be any symmetric Markov density on a finite probability space with positive point masses $\mu(x)$. Thus a step from $x$ to $y$ has probability $P(x,y)\mu(y)$. Denote ordinary operator composition by juxtaposition, so $UV(x,y)=\sum_z U(x,z)V(z,y)\mu(z)$. Use $\circ$ for pointwise product. Trace means $\operatorname{Tr}(U)=\sum_x U(x,x)\mu(x)$ in this kernel notation. Let $f_j=P^j$.

$$
 K=f_2\circ((f_3\circ f_5)P),\qquad
 A=f_3\circ f_9,\qquad B_i=f_i\circ f_{14-i}.
$$

Integrate a path first to obtain $f_j$. Multiply parallel path values pointwise. In the arrow construction the paths of lengths three and five reach the same vertex $z$. A single edge from $z$ to $y$ completes both routes. Compose with $P$ only once, after multiplying their two values. Reversing an arrow transposes the resulting kernel. There is no assumption that $K$ is symmetric.

| Pattern | Vertices | Edges | Name in the cost paper | Normalized count to compare with one |
|---|---:|---:|---|---|
| Cyclic triangle | 27 | 33 | Cyclic $H_6$ | $\operatorname{Tr}(K^3)$ |
| Transitive triangle | 27 | 33 | Transitive $H_6$ | $\operatorname{Tr}(K^\top K^2)$ |
| $R$ | 34 | 37 | $H_{10}$ | $\operatorname{Tr}(PA^3)$ |
| $R'$ | 39 | 42 | $H_{12}$ | $\operatorname{Tr}(B_3B_4B_5)$ |

The subscript in the cost paper gives the central cycle length. By Lemma 2.1 of the order paper, the inequality for the pattern on all finite simple hosts is equivalent to the corresponding trace being at least one for every such $P$.

## What a positive answer would imply

- The ordinary inequality holds through 26 vertices without any rank restriction in this minor class. At 27 vertices a violation must be one of the first two graphs. Both trace bounds together would extend the conclusion to 27 vertices.
- With cycle rank at most four the inequality holds through 33 vertices. Up to 38 vertices the 2-core of a violation must be $R$. At 39 vertices it must be $R$ or $R'$. The third trace bound alone would reach 38 under this rank restriction. The third and fourth together would reach 39. A bipartite graph without a $K_4$ minor and of rank at most three satisfies the inequality at every order.

The second statement refers to the graph after iterated deletion of isolated vertices and leaves. It leaves room for trees attached to a smaller core. The alternatives at a given size are necessary conditions for failure, with no claim that failure occurs.

## Why natural strengthenings can be misleading

The [common-host result](../papers/separation/main.tex), Theorem 1.1, constructs **one sequence** of connected simple regular graphs for all four patterns. On this sequence each count in the table is at least $N^c$ for some $c>0$ and host order $N$. Uniform homomorphisms have the correct law on every edge. The additional shortest-walk pair requirements are jointly feasible too. But meeting all of them, even approximately, forces an information cost above the edge budget. The argument cannot be turned into an ordinary counterexample by keeping just the cost obstruction.

For a positive result at restricted hosts, see [Host conditions, Corollary 6.2](../papers/bridge/main.tex). Under the odd-length hypotheses of Theorem 6.1 there, the first two counts are at least $(\operatorname{Tr}P^6+\operatorname{Tr}P^8+\operatorname{Tr}P^{10}-2)^3$. The spectral and edge-constancy hypotheses of that theorem suffice. The proof of the corollary uses the bridge comparison only for $a=3$, $b=1$ and $l=5$. It does not claim that these hypotheses are necessary for the numerical lower bound.

The [walk density bounds](../papers/powers/main.tex), Theorem 1.1, supply different tests. A five-step density at least $1/2$ on the three-step support suffices for both orientations. A nine-step density at least $3/8$ on that support suffices for $R$. For $R'$ it suffices that $f_{14-i}\ge7/10$ on $\{f_i>0\}$ for each $i=3,4,5$. These are sufficient conditions. Theorem 1.2 shows that without such a condition, for $R$ and $R'$ even a fixed positive power of the normalized shortest-cycle count can be too large as a lower bound. In that result the pattern count itself tends to infinity.

The [regular-host construction](../papers/hosts/main.tex), Section 7, gives consequences **if** $R$ admits a violation. It supplies no such violation. The [two-colour counterexample](../papers/colours/README.md) also leaves these tests open, since it permits independent kernels while all the powers here come from one $P$.

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
