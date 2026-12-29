# Lower bounds from walk densities and the limits of cycle comparisons

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/powers.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Four open counting tests admit sufficient lower bounds on walk densities. For two of these patterns, the normalized pattern count can tend to infinity yet grow more slowly than every fixed positive power of the normalized shortest-cycle count on connected regular hosts.

## Sufficient pointwise conditions

Let $P$ be a symmetric Markov density on a finite probability space, $f_i=P^i$ its walk densities and $R_g=\operatorname{Tr}(P^g)$. See [the four patterns](../../research/four-patterns.md) for the graphs and their trace tests. Each row is a separate sufficient condition in Theorem 1.1.

| Graph | Condition | Lower bound for the normalized count |
|---|---|---|
| Both 27-vertex graphs | $f_5(x,z)\ge\max(4/9,1/(2f_6(x,x)))$ wherever $f_3(x,z)>0$ | One, with a refinement in Proposition 3.1. The simpler floor $1/2$ on that support suffices. |
| 34 vertices | $f_9\ge3/8$ wherever $f_3>0$ | $1+(R_{10}-1)/1000$ |
| 39 vertices | For $i=3,4,5$, $f_{14-i}\ge7/10$ wherever $f_i>0$ | $1+31(R_{12}-1)/800$ |

The conditions do not require upper bounds on the densities. They are not claimed to be necessary.

## What fails without a lower bound

For a cycle of length $g=2s\ge6$ add a path across each of some edge-disjoint arcs of lengths $1\le a_i\le s$. The path lengths $l_i$ must have the parity of their arcs, satisfy $l_i\ge g+2-a_i$ and have odd minimum strictly less than $g$. Use disjoint new interiors. This includes the 34- and 39-vertex graphs.

For each such pattern Theorem 1.2 gives connected simple regular hosts transitive on ordered edges. The normalized count and $R_g$ both tend to infinity, but the ratio of their logarithms tends to zero. The walk norm off constants tends to zero. The theorem concerns an actual count. It leaves the ordinary lower bound of one unresolved for the four tests.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
