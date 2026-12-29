# When does a finite homomorphism density force compactness?

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/compactness.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For a finite connected simple bipartite graph with a cycle, Sidorenko's inequality is equivalent to a compactness test using the full edge-product integral of symmetric Markov densities. For the related KLS problem, finiteness of this integral alone and finiteness on all induced subgraphs in a compatible family give opposite answers.

## Two ways to read a finiteness question

[Problem 10 of Kunszenti-Kovács, Lovász and Szegedy](https://arxiv.org/pdf/2206.04493v2#page=64) asks about all even cycles and compactness. The answers depend on what must be finite.

| Hypothesis for one connected bipartite non-tree | Consequence |
|---|---|
| Its own edge-product integral is finite, following [Corollary 5.4](https://arxiv.org/pdf/2206.04493v2#page=31). | Both proposed implications fail using the finite witness from [Li and Xu, Theorem B](https://hexagonmath.org/pdf/2612.01621v1#page=3). There is a noncompact operator with every even-cycle density infinite. |
| A compatible normalized decreasing Markov family has finite mass on every induced subgraph. | Both implications hold, even for a singular one-step law. A shortest cycle of length $2s$ has finite mass and the transition is in Schatten class $S_{2s}$. |

The countable construction can have arbitrarily small positive density for the specified graph, positivity at each pair, and a simple eigenvalue at one. The values of the kernel have no positive uniform lower bound. Its supremum of partition densities is infinite.

## How the proof works

Section 2 tests the fraction of transition mass that stays inside small sets. A second route to the positive implication uses [Zhao's spectral transfer theorem](https://arxiv.org/abs/2607.02260v2). Section 3 puts tensor powers of a finite violation on separate blocks and adds a positive rank-one kernel. The choice of its weights controls contributions from every disconnected piece that appears on expanding the product.

The equivalence requires a one-step density and uses no particular published counterexample. Only Corollary 4.1 invokes Li and Xu for a specific graph. The discussion concerns arXiv v2 of the problem paper. The later journal sections were unavailable for comparison.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
