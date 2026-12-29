# Hypercontractivity on joint types and regular host graphs

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/hosts.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For a strictly positive rational symmetric pair law on a finite alphabet, the least symmetric hypercontractive exponent is the limit of the exponents on its joint types. A finite violation of Sidorenko's inequality for a bipartite graph with a cycle, if available, yields regular hosts with small centred walk norms.

## Exact inequalities on type classes

Let $(X,Y)$ have a law $Q$ on a finite alphabet. Its exponent is the least $p$ in $[1,2]$ for which $\mathbb E f(X)g(Y)\le\|f\|_p\|g\|_p$ for all nonnegative functions. A pair of words has joint type $Q$ if its coordinate frequencies are exactly $Q$.

For strictly positive rational symmetric $Q$, Theorem 1.1 treats the uniform law on each admissible type. For every fixed $p$ strictly between the limiting exponent and two, the norm is exactly one at every sufficiently large admissible length. There is no assertion of eventual equality at the limiting exponent.

## If a finite violation exists

The pattern is finite, simple and bipartite. Theorems 1.2–1.4 each **assume** a violation. They give different conclusions under different graph and exponent hypotheses.

- With no isolated vertices and $m\ge v>0$, a suitable $p<2$ gives an exact norm bound on vertex- and arc-transitive graphs on which the normalized count tends to zero.
- For a cyclic pattern, let $\ell$ be the maximum fundamental cycle length for a chosen spanning forest. For $2-1/\ell<p<2$, on regular graphs both the normalized count and the centred $L^p$ to $L^{p'}$ walk norm can decay as powers of the order.
- For a connected cyclic pattern, put $\beta=1-(v-2)/(m-1)$. With $p$ also above $2-\beta$, and integral $s\ge2$ satisfying $(s-1)\beta<1$, every sufficiently large order admits a regular graph of girth greater than $s$ with no injective copy, a power gain over the deletion exponent and a vanishing centred norm.

The 22-vertex application uses a violation from [Li and Xu](https://hexagonmath.org/pdf/2612.01621v1). The 34-vertex application is conditional on a violation that is unresolved here. A homomorphism need not be injective.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
