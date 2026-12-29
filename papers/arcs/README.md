# Prescribing walk marginals on an even cycle

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/arcs.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For a finite list of pairs of distinct vertices of an even cycle, a common antipodal cut characterizes universal feasibility of the edge and shortest-walk laws within the edge budget for finite reversible chains. Without the budget the criterion is a map to a tree preserving the edges and the listed distances.

## A cut that every pair can use

On $C_{2s}$, choose a finite list of pairs of distinct vertices. One cut means two opposite vertices and the two closed paths of length $s$ between them. Each listed pair must be contained in at least one of those paths. Different pairs may use different halves.

Theorem 1.2 proves that this is equivalent to each of three universal properties. The first prescribes every edge law and every listed walk law while keeping the relative entropy against independent labels at most $2sI_1$, where $I_1$ is the mutual information of a stationary step. The other two concern positive weights on the pairs and deletion of events of vanishing walk probability.

## A test on eight vertices

Take the consecutive boundary pairs of arcs of lengths $2,1,2,3$ on $C_8$. Only vertices $0,2,3,5$ can be cut points, and no two are opposite. Map them in that order to positions $0,2,1,3$ on a line, extending each arc by unit steps along the interval. A stationary walk there realizes every required pair law.

Thus feasibility is universal in this example. Theorem 1.3 still forces a cost at least $c\log N$ above the edge budget on a sequence of connected simple regular hosts with $N$ vertices, even with small fixed errors on the chosen pairs and exact edge laws. Proposition 3.2 gives the tree test and the worst excess over a spanning-tree cost in general.

Theorem 1.4 treats added paths under parity and length conditions. Failure after deleting rare events does not imply any deficit in the full untrimmed count.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
