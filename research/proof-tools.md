# Five tools and the hypotheses they use

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

These short calculations point to arguments in the papers. In the first two, a Markov density is symmetric, nonnegative and has row integrals one relative to a probability measure $\mu$. In a composition, integration uses that measure. In an edge product the variables at different vertices start independent.

## Complete the row sums without scaling up the small blocks

If a symmetric kernel $V$ is nonnegative and its row integrals are at most $1/2$, put $d=1-V\mathbf 1$ and

$$
 W(x,y)=V(x,y)+\frac{d(x)d(y)}{\int d\,d\mu}.
$$

The added term has row integral $d(x)$ and lies between $1/4$ and $2$. It preserves lower bounds proved using the nonnegative terms of $V$. For an upper bound, expand the edge product of $V+2$ and check every connected component of the chosen $V$-edges. The full graph alone is insufficient.

- [Recovery, §3 and Lemma 5.1](../papers/recovery/main.tex) uses this for a fixed witness and its partition sequences.
- [Star moments, Theorem 1.1](../papers/profiles/main.tex) suppresses different terms by different block sizes before completing rows.
- In [Compactness, §3](../papers/compactness/main.tex) a uniform positive floor would defeat the construction. There the connecting weights must be chosen separately.

## Compare two lengths of the same parity

On a finite space let $f_a=P^a$ and $l=a+2j$ with $a\ge1$ and $j\ge0$ integers. In one coordinate set $S=P^j$. Jensen for the reciprocal followed by self-adjointness gives, for $\epsilon>0$,

$$
 \int\frac{f_a}{f_l+\epsilon}\,d\mu^2
 \ \le\ \int f_a\, S\!\left(\frac{1}{Sf_a+\epsilon}\right)d\mu^2
 \ =\ \int\frac{Sf_a}{Sf_a+\epsilon}\,d\mu^2\le1 .
$$

Let $\epsilon$ decrease to zero and use the support of $f_a$. See [Li, Lemma 5.3 (10)](https://arxiv.org/pdf/2612.09732v1#page=21) for the degree-corrected inequality in the setting of a positive lower bound. [Shortest cycles, Lemma 3.1](../papers/girth/main.tex) propagates a version for varying degrees. [Walk densities, §2](../papers/powers/main.tex) uses the finite regular estimate to control three weights at once.

## Read a trace with its transpose

Label a directed traversal of an edge by a real matrix and the reverse traversal by its transpose. Under trace, rotating a word or reversing it and transposing every factor preserves the value. A word of the form $uu^*$ after rotation has nonnegative trace. A word fixed by reversal and transposition need not have that form. A symmetric letter raised to an odd power gives an immediate test.

[Matrix words, §2](../papers/words/main.tex) shows how to assign traces on a finite list outside the cyclic squares, using the one-word criterion of [Garbe and Wei](https://arxiv.org/abs/2605.02314v2). Direct sums add traces, while tensor products multiply them. Sections 3–4 give an independent dimension bound via closed walks on weighted circles.

These are unrestricted real matrices with transpose relations. To obtain nonnegative transitions and control their common size and denominator, additional steps are needed. See [Even cycle, Lemmas 4.1–4.3](../papers/arcs/main.tex).

## Turn a weighted walk into a comparison of cycle counts

For adjacency matrix $A$ of a finite simple host put $h_j=\operatorname{Tr}(A^j)$. Let $a$ be even and $j,k$ odd, with $2\le a<j<k$. Stack the columns of $A^{a/2}$ into a vector $z$ and let $B$ be the matching direct sum of copies of $A$. Then $z^\top B^s z=h_{a+s}$. For a host with an edge, apply [Sağlam, Theorem 1.3](https://arxiv.org/pdf/1808.06717v1#page=3) with unit vector $z/\sqrt{h_a}$ at both ends and lengths $j-a,k-a$. This yields

$$
                  h_a^{k-j} h_k^{j-a}\ge h_j^{k-a}.
$$

The total number of vertices represented on the two sides is the same. One may therefore replace counts by densities. With $a=2$ the convention $C_2=K_2$ uses the zero-one entries and symmetry of the adjacency matrix. For a general real symmetric kernel the trace of its square equals its squared $L^2$ norm when finite.

See [Cycle counts, §§1–4](../papers/cycles/main.tex) for the joint logarithmic description and the zero cases. Testing only graphs with positive counts can miss a failure. For example $h_2h_3\ge h_2$ passes on positive counts and fails on a single edge.

## Separate an individual bound from a uniform one

For $0<u<1$ partition a probability space into two parts of masses $u$ and $1-u$. Take the reciprocal of each mass on its diagonal block and zero across the parts. Each kernel has mean and row integrals one. The $L^1$ distance to one is $4u(1-u)$, but the four-cycle count is two. The one-cell average gives the constant kernel and count one.

Even an equipartition chosen after seeing this kernel cannot recover the count as $u\to0$ if its number of cells stays bounded. [Shortest cycles, §4](../papers/girth/main.tex) gives the estimate. This concerns the absolute counting error in a proof. The example satisfies the lower bound. The separate implication in Proposition 4.1 uses a different graph and an external preprint. See [the source comparison](../verification/sources.md).

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
