# Counting graphs without a K4 minor for singular Markov transitions

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/ears.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For a reversible transition, an $r$-step density in $L^{h+1}$ suffices to construct labelled measures on graphs with no $K_4$ minor, girth at least $2r$ and cycle rank at most $h$. Here $r\ge2$ is an integer and $h\ge1$ is finite. Compatibility on induced subgraphs requires an additional star condition.

## Choosing the measure at the ends of a path

Fix an integer $r\ge2$ and a finite real $h\ge1$. Suppose the stationary $r$-step pair law has a density $f_r\in L^{h+1}(\mu^2)$. Take a finite simple graph with no $K_4$ minor, girth at least $2r$ and cycle rank at most $h$. Forests are allowed.

When a path of length at least $r$ is added, its endpoints may already be joined by a shorter route. Using a density known only for independent endpoints can then be ambiguous. Theorem 1.1 uses the length of an existing route to choose a reference measure. The result is independent of the allowed choices and satisfies a weighted upper bound.

## Two further tests

- For a graph of maximum degree $\Delta$, a compatible finite family on all induced subgraphs exists exactly when the joint law of $\Delta$ conditionally independent one-step leaves at a common stationary centre is absolutely continuous relative to $\mu^\Delta$. See Theorem 1.2 for the precise compatibility rules. Example 5.2 separates a single graph measure from such a family.
- For integral $h$, on a fixed space, convergence on boxes for the entire class is equivalent to convergence on boxes for an edge and a two-edge path together with convergence of the total mass of the theta graph of $h+1$ paths of length $r$. For each fixed graph this implies convergence uniform over products of real vertex functions each bounded by one in absolute value. Theorem 1.3 gives the direction from strong operator and moment convergence also for real $h$.

The construction makes no assertion of convergence in total variation.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
