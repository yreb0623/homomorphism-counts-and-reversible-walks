# Rooted counts and Cayley averages on bipartite subdivisions

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/cactus.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Three tests each characterize cacti when required on all bipartite subdivisions of a finite simple graph. One fixes any root image in a regular host of positive degree. The other two compare Cayley counts for nonnegative functions on finite groups before and after averaging over conjugacy classes or cosets of a normal subgroup.

## Three choices of root

In a regular host of positive degree, fix the image of one vertex and count homomorphisms of the pattern. Divide by the number of all assignments of the remaining labels times the edge density to the number of edges.

1. **Root on a theta graph.** Take at least two internally vertex-disjoint paths of a common parity between two vertices, with at most one path of length one. An interior root can make the normalized count arbitrarily small exactly when the absolute difference between its two distances along its own path is positive, smaller than every other path length, and the other paths have at least two distinct lengths. Endpoints always have a lower bound of one.
2. **One original root.** For a connected base graph, enter each block from the chosen root. Every block must become a forest on deleting its entry vertex. This is the criterion for the lower bound on every bipartite subdivision.
3. **Every root, including new vertices.** The base must be a cactus, meaning that each edge lies in at most one simple cycle.

## A comparison on groups

Choose either bipartition in each component and label all vertices independently and uniformly in a finite group. Use a nonnegative function $a$ on the group and the edge factor $a(x^{-1}y)$ from left to right. Requiring that conjugacy averaging never increase this count, for every bipartite subdivision and all the choices just described, characterizes cacti. The same holds if the average is over cosets of any normal subgroup. These are universal tests over subdivisions. A failure of either comparison on one graph can coexist with its ordinary lower bound.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
