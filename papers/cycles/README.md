# Inequalities for the homomorphism counts of even and odd cycles

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/cycles.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For finite simple hosts a substitution into Sağlam's weighted walk inequality answers Problem 6 of Blekherman, Raymond, Razborov and Wei affirmatively. The paper describes the scaled logarithms of even and odd cycle counts jointly and proves an upper bound for domination exponents between odd cycles.

## The short argument

Use a finite simple host with adjacency matrix $A$. Write $h_j=\operatorname{Tr}(A^j)$ for the number of homomorphisms from a cycle of length $j$. At length two use the convention $C_2=K_2$. For even $a$ and odd $j,k$ with $2\le a<j<k$, Theorem 1.1 gives

$$h_a^{k-j}h_k^{j-a}\ge h_j^{k-a}.$$

Stack the columns of $A^{a/2}$ to get one vector, and repeat $A$ along a block diagonal. The resulting quadratic forms are exactly the three counts. [Sağlam's Theorem 1.3](https://arxiv.org/pdf/1808.06717v1#page=3) applies because the two new walk lengths are positive and odd. Setting $k=j+2$ gives [Problem 6](https://arxiv.org/pdf/2506.12151v2#page=16). The vertex totals balance, so the inequality also holds for densities. The edge convention at length two uses simplicity of the graph.

## Other results

- Theorem 3.1 describes the closed cone of scaled log counts from length two through an arbitrary even cutoff, **without** a coordinate for the number of vertices. A finite set of linear inequalities and an explicit construction by coordinatewise maxima give the same set.
- Corollary 4.1 includes the support conditions for products with zero counts. The graph consisting of one edge illustrates why a test on positive counts alone can miss a failure.
- Proposition 5.1 reduces tests of products of densities to hosts with bounded numbers of automorphism orbits and gives an entropy correction. Corollary 5.2 treats bounded graphons.
- Theorem 6.1 extends the second upper bound of [Blekherman and coauthors, Theorem 4.6](https://arxiv.org/pdf/2506.12151v2#page=12) to all pairs of distinct odd lengths in the stated order. The optimal exponent in general is left open.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
