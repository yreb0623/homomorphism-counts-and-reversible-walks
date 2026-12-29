# Homomorphism densities under refining partitions of regular kernels

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/recovery.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Averaging a symmetric Markov density over finer partitions can distort a count even if every subgraph has finite density. For a connected graph, recovery for every such kernel and every exhausting sequence is equivalent to having an empty or weakly norming 2-core.

## The example to start with

Join two vertices by three paths of length three with disjoint interiors. The resulting graph has eight vertices, nine edges and girth six. Its density is the integral of the cube of a three-step density. Jensen gives the usual Sidorenko lower bound. Yet one can observe the same kernel through two refining sequences with sharply different outcomes.

| What is observed | What happens |
|---|---|
| The fine stages | The full density on vertex labels converges in $L^1$. |
| The coarse stages | The total mass tends to infinity. |
| The two stages interleaved | The total mass oscillates, although each partition refines the last. |

Section 7 gives the construction with three atoms per group. In the uncorrected block, merging two atoms lets a path from the first atom use a previously inaccessible large entry on its middle step. The corrected kernel is positive everywhere in this example and still gives divergent counts at the coarse stages. On the interval, Section 5 also lets one prescribe the whole nonempty closed set of subsequential limits in the extended interval above the original count.

## What the thresholds say

For graphs containing a cycle, Theorem 2.2 gives a vertex-weight test for the critical exponent $p_*$. Forests always have count one for a regular kernel. At $p_*$ a fixed regular kernel in $L^{p_*}$ is recovered. For pairs of regular kernels with finite counts and a uniform $L^q$ bound, vanishing cut difference forces the count difference to vanish universally exactly for $q>p_*$ on a graph containing a cycle. For the eight-vertex example, $p_*=(1+\sqrt{13})/2$.

The one-partition criteria in Theorem 4.1 apply component by component. The necessity argument for recovery along entire sequences in Theorem 2.1 assumes connectedness. Theorems 2.1–2.2 concern one-step densities, which may be unbounded.

## If one step is singular

Section 10 instead assumes a compatible family of **finite measures on every induced subgraph**. Theorem 10.1 gives convergence on fixed measurable boxes for trees and for cores that can be folded to one edge. The converse uses the earlier counterexample. With [Rozhoň’s classification](https://hexagonmath.org/pdf/2612.00836v1#page=2), Corollary 10.2 identifies the same empty or weakly norming core criterion in this setting. The direct sufficient condition and the earlier theorems do not need that classification.

Proposition 10.3 gives a singular example for the cube in which the third moment of the three-leaf density is infinite. A finite family and convergence on boxes still hold. The result does not imply convergence in total variation for a singular transition.

## Questions in the literature

Numbers refer to [Kunszenti-Kovács, Lovász and Szegedy, arXiv v2](https://arxiv.org/pdf/2206.04493v2#page=62).

- Corollary 7.2 gives negative answers to Problems 5, 6 and 7, and positive answers to both existence questions in Problem 16.
- Proposition 8.1 gives the exact threshold for one-step integrability to imply an integer star moment. Corollary 8.2 answers both proposals in Problem 4 negatively for each integer $p\ge2$. For $p=1$ the density of every such star has integral one.
- The [paper on star moments](../profiles/README.md) studies simultaneous finiteness for integer indices at least two. The full profile question and recovery under merely sigma-finite induced measures remain outside these results.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
