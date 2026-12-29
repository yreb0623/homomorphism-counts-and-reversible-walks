# Counting subdivisions from a two-step transition density

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/two-step.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Replace every edge of a loopless multigraph by a path of length at least two. For patterns with a cycle the paper characterizes the two-step moment bounds that force a finite count for every reversible chain. Forests have count one. Recovery by partitions and stability under cut convergence use different hypotheses.

## Finiteness, recovery and stability

The transition is reversible on a standard Borel probability space. Only the two-step law needs a density $Q$. The count integrates one endpoint density per replacement path. The original labels determine a product of conditional walk laws for the internal labels. This also defines a labelled measure when the count is finite.

- **Finiteness.** Forests have count one. For a graph with a cycle, Theorem 1.1 gives the least exponent $p_2(H)\ge2$ for which $Q\in L^p$ suffices. It includes the endpoint. The test can be made either on the smaller multigraph with the path lengths or on all vertices of $H$. For three internally vertex-disjoint paths of length three between the same two vertices, the answer is $(3+\sqrt{57})/4$.
- **Approximation.** Suppose $2\le p<\infty$, $Q\in L^p$ and the vertex-weight criterion of Theorem 1.1 holds. Theorem 1.3 gives recovery along finite partitions whose projections tend strongly to the identity if $p$ is an integer, if all replacement paths have length at least four, or if they all have length at least three and $p\ge3$. The product tests may vary with the partition. Each factor must be a measurable real vertex function bounded by one in absolute value.
- **Cut convergence.** For a cyclic pattern and uniform finite-exponent bounds on the two-step densities, labelled cut convergence forces convergence of finite counts universally exactly for $p>p_2(H)$ with no four-cycle in $H$. Uniform integrability of the endpoint powers suffices at equality when there is no four-cycle. An essential bound works even with a four-cycle.

Theorem 5.1 is a separate tool. It gives the sharp outer exponent in a mixed norm for an integer moment within a row. The general noninteger partition problem for shorter paths remains open here.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
