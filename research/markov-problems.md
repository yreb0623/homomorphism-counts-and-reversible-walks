# A reader’s index to the Markov-space questions

**AI-generated research note · v1.0.0** · [Research index](README.md) · [Checks](../verification/README.md) · [Corrections](../CORRECTIONS.md)

All problem and page numbers below refer to [Kunszenti-Kovács, Lovász and Szegedy, arXiv:2206.04493v2](https://arxiv.org/pdf/2206.04493v2#page=62) (KLS). The later part of the journal edition has not been checked in full. The claims below are arguments in these drafts about that specified preprint. They carry no assertion of priority.

## The objects that can be finite

Write $\mu$ for the stationary probability of a reversible transition $P$, $M_j$ for its stationary endpoint law after $j$ steps, and $s_k$ for the density of $k$ conditionally independent leaves from a common stationary centre, when it exists. Its reference measure is $\mu^k$. Reversibility gives $s_2=dM_2/d\mu^2$ whenever this law has a density. Existence is called $k$-looseness. The statement $s_k\in L^l$ specifies a further moment.

With a one-step density $W=dM_1/d\mu^2$, a graph count is the integral of the product of $W$ over its edges, using independent labels. Consider separately

- its value for one graph,
- finiteness of a compatible collection of measures on **all** induced subgraphs, and
- the supremum of the graph counts after averaging $W$ over finite partitions.

A compatible family here assigns mass one to the unique labelling of the empty graph. It uses the stationary law at each vertex and the stationary one-step law on each edge. On an independent set the measure is the product of the vertex laws. Projections are absolutely continuous relative to the assigned measure on the smaller set. For a separation the family uses the intersection measure once and multiplies the two disintegrations over it. Equation (9) on p. 14 applies inside induced subgraphs as well. A disintegration kernel under this convention can have mass other than one.

## Results by question

| KLS question | Conclusion of these drafts | Where to check |
|---|---|---|
| 2, p. 62 | For every $d\ge2$, the answer is negative under the definition on p. 39, which requires almost everywhere convergence and one common relative bound eventually. A single example works for all such $d$ even with every finite moment. For $d=1$ the density is one. | [Stars, Definition 1.1 and Theorem 1.2](../papers/stars/main.tex) |
| 3, p. 63 | For integer indices at least two there is an exact criterion in terms of inequalities on finite chains. One can choose points on a boundary line independently up to symmetry, and realize every symmetric down-set omitting $(4,6)$. The full range of possible profiles is undecided here. | [Star moments, Theorems 1.1–1.3](../papers/profiles/main.tex) |
| 4, p. 63 | For integers $k,l\ge2$, the sharp one-step exponent forcing $s_k\in L^l$ is $1+\max(k,l)(1-1/\min(k,l))$. For every integer $p\ge2$, choosing $k=p+1$ already refutes both proposed guarantees from $W\in L^p$. With a one-step density the first moment is always one. | [Recovery, Proposition 8.1 and Corollary 8.2](../papers/recovery/main.tex) |
| 5, p. 63 | The ordinary count can be finite yet the partition supremum infinite, even for a bipartite graph satisfying the ordinary Sidorenko inequality. | [Recovery, §7](../papers/recovery/main.tex) |
| 6, p. 63 | A finite compatible family can exist while partition approximation fails even on the whole label space. | [Recovery, Corollary 7.2](../papers/recovery/main.tex) |
| 7, p. 63 | The same example has maximum degree three, girth six and a three-leaf density. These properties do not guarantee approximation. The stronger third moment condition on that density fails. | [Recovery, Corollary 7.2](../papers/recovery/main.tex) |
| 10, p. 64 | Both answers are negative under the full edge-product reading of Corollary 5.4, using an external finite violation. Both are positive if a finite compatible family on all induced subgraphs is required. | [Compactness, Corollary 4.1 and Proposition 4.2](../papers/compactness/main.tex) |
| 16, p. 64 | For one kernel and one graph, a first exhausting sequence can give a finite limit and a second one a limit of $+\infty$. A single exhausting sequence can also fail to converge. There are examples with two distinct finite cluster values on the unit interval. | [Recovery, Theorem 2.1 and Corollary 7.2](../papers/recovery/main.tex) |

The [three-atom construction](partition-witness.md) handles Problems 5, 6, 7 and 16 together. Problem 4 uses unequal pairs of atom masses and a separate argument involving complete bipartite graphs. It does not classify all simultaneous moment profiles in Problem 3.

## A positive case for Problem 6

For a connected graph with a **finite** compatible family, [Recovery, Theorem 10.1](../papers/recovery/main.tex) proves convergence on fixed boxes if the core is empty or the bipartite core folds to one edge. The necessity of an empty or weakly norming core for universal recovery uses the general one-step counterexamples of Theorem 2.1. With [Rozhoň’s classification, Theorem 1.1](https://hexagonmath.org/pdf/2612.00836v1#page=2), Corollary 10.2 gives the equivalence. Proposition 10.3 gives a singular example on the cube where the third moment of the three-leaf density is infinite. The box conclusion still holds. It would be too strong to ask for convergence in total variation even on one singular edge.

## Why Problem 10 depends on the convention

For a connected bipartite non-tree, a shortest cycle is induced. Under the finite-family condition its two halves glue over a nonadjacent pair. If its length is $2s$, its mass is the square of the Hilbert–Schmidt norm of $P^s$. Finiteness therefore implies compactness, even without a one-step density.

If one only requires a finite full product, a finite violation of the ordinary lower bound gives building blocks for a countable counterexample. [Li and Xu, Theorem B](https://hexagonmath.org/pdf/2612.01621v1#page=3), supplies such a violation for the 22-vertex subdivision with lengths $3,4,5$. The blocks in the compactness paper allow every individual entry to be positive. There is no positive uniform lower bound. The partition supremum is infinite, so this example does not answer an implication assuming a finite supremum.

## Related statements

- [Three examples for stars and cycles](stars-and-cycles.md) explains why the product in KLS Example 6.20 passes the test in Problem 2 and what fails in Theorem 1.5. The first-moment endpoints are treated separately in the same paper.
- [Theta graph bounds](../papers/theta/README.md) studies approximation of a single walk moment. [Counting from a two-step density](../papers/two-step/README.md) gives a separate graph criterion when every edge is replaced by at least two steps.
- [Singular transitions](../papers/ears/README.md) constructs finite measures using long paths and gives an additional necessary and sufficient condition for a compatible family on the stated graph class.

This note is a guide to the cited drafts. AI agents wrote and reviewed the mathematical work. The records document no independent human verification or assessment of novelty. See [provenance](../provenance/README.md), [citation](../CITATION.md) and [the scope of CC0](../ATTRIBUTION.md).
