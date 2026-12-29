# Three atoms that change a graph count under averaging

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

Start with two vertices joined by three internally disjoint paths of length three. Call the resulting graph $\Theta$. It has eight vertices and nine edges. A path from the first terminal to the second has a distinguished middle edge. In the uncorrected block $B$ below, averaging lets paths starting at $A$ use the large entry at $(E,E)$ for all three middle edges. Before averaging, those paths cannot reach $E$ in their first step. The corrected kernel $W$ is already positive at every pair.

See [Homomorphism densities under refining partitions of regular kernels](../papers/recovery/main.tex), Lemma 5.1, Proposition 7.1 and Corollary 7.2, for proofs. All integrals within a group use the actual atom masses. Renormalizing a group changes the construction.

## One group for each positive integer

Put $u=(1+\sqrt{13})/2$, $c=1/4$ and

$$
 p_j=u-\frac{u-9/4}{j+1},\qquad r_j=2^{-j^2-10}.
$$

Within group $j$ write $p=p_j$ and $r=r_j$. Put the indicated masses on the three atoms. The last three columns give the values of a symmetric kernel $B$.

| Atom | Mass | At $A$ | At $D$ | At $E$ |
|---|---|---|---|---|
| $A$ | $r^{p-1}$ | $0$ | $c/r$ | $0$ |
| $D$ | $r$ | $c/r$ | $0$ | $0$ |
| $E$ | $r$ | $0$ | $0$ | $c r^{-2/p}$ |

Between groups put zero. Add a single exterior atom of the remaining mass, at least one half, with zero row in $B$. Row integrals are at most $c$. With $d(x)=1-\int B(x,y)\,d\mu(y)$, set

$$
 W(x,y)=B(x,y)+\frac{d(x)d(y)}{\int d\,d\mu}.
$$

The correction has values between $1/4$ and $2$. It makes every row integrate to one. For each fixed $1\le q<u$, the group contributions $c^q(2r^{p-q}+r^{2-2q/p})$ to the $q$-moment of $B$ are summable. These are separate assertions for each $q$. No bound at $u$ is being used.

## Before and after merging

For $B$, within a group, a contributing map must alternate between $A,D$ or stay entirely at $E$. The contribution of the group is

$$
 c^9\left(2r^{4p-9}+r^{8-18/p}\right).
$$

Both exponents are bounded away from zero. Every proper subgraph has at most one cycle, and $B\in L^2$. Integrating leaves and then a possible cycle proves finiteness for the proper subgraphs. Expand the product with the bounded correction to obtain finiteness for every subgraph with $W$.

Now merge $D$ and $E$. The averaged edge from $A$ to the merged cell has value $c/(2r)$, while the averaged edge inside that cell has value $c r^{-2/p}/4$. Place both terminals at $A$ and all six other vertices in the merged cell. Their contribution for the averaged $B$ alone is

$$
 \frac{c^9}{64}\,r^{\,2(p-1)-6/p}.
$$

The exponent vanishes at $u$ and has derivative greater than two. Its negative value at $p_j$ has magnitude at least $2(u-9/4)/(j+1)$. Since $-\log r_j$ grows quadratically, this lower bound on the count diverges. The correction is nonnegative.

## Two observation schedules on the same space

At stage $j$, keep every earlier group fully separated. Combine all groups after $j$ with the exterior atom in a single tail. First merge $D,E$ in the current group only, then separate them. Both sequences refine and generate the whole space. They even refine one another in the order just described.

At the separated stages, every average touching the tail is at most two by regularity and the exterior mass. Elsewhere the kernel is unchanged. The integrable edge product of $B+2$ dominates these stages. At the merged stages the single lower bound above suffices. Thus one sequence recovers the full label density in $L^1$, another gives counts tending to infinity and their interleaving oscillates.

On the interval one can vary the fraction merged, split the earlier groups without forgetting prior cuts and shrink the exterior part of the tail. The continuity argument in Lemma 5.1 even permits two distinct **finite** cluster values.

## What this witnesses

The graph still satisfies the ordinary Sidorenko bound by the path inequality and Jensen's inequality. All cycle counts for this particular $W$ recover along every exhausting sequence. The obstruction concerns recovery of the larger graph count. The [index of questions about Markov spaces](markov-problems.md) distinguishes the four consequences from the separate star exponent calculation.

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
