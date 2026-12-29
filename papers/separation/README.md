# Uniform homomorphisms and the entropy cost of prescribed walk marginals

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/separation.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Four bipartite patterns have many more homomorphisms than the ordinary Sidorenko bound on a common sequence of connected regular graphs. For each pattern all the prescribed walk marginals are feasible. Even a small fixed error leaves every law meeting those prescriptions over the usual information budget.

## Three distinct questions

The patterns have no $K_4$ minor. Two have 27 vertices, one has 34 and one has 39. On each host of order $N$ and positive degree, use the uniform vertex law $\mu$ and the endpoint law $M_j$ of a stationary $j$-step walk. For a pattern with $n$ vertices and $m$ edges, the budget is $mD(M_1\Vert\mu^2)$, compared with the cost $D(\Gamma\Vert\mu^n)$ of a law on maps.

| Requirements on the maps | On the hosts of Theorem 1.1 |
|---|---|
| The law on every edge is $M_1$. | Choosing uniformly among all homomorphisms works and costs at least $c\log N$ less than the budget. |
| Also require the shortest-walk law at every nonadjacent pair joined by three internally vertex-disjoint paths. | All requirements are jointly feasible. A uniform law on a nonempty subset works exactly. |
| Meet all pair requirements and stay within budget. | Impossible. Even if every required pair, edges included, has a sufficiently small fixed total variation tolerance, the cost exceeds the budget by at least $c\log N$. |

The host sequence works for all four patterns at once and the nonconstant walk operator has norm at most $N^{-\delta}$ for some fixed $\delta>0$. The obstruction concerns a particular way to prove a lower bound. Whether the ordinary inequality holds on every host remains unresolved here.

## A route through the proof

Section 1 specifies the patterns. Sections 2–3 reduce the problem to two strict signs for finite kernels. Sections 4–6 handle the two longer central cycles. Sections 7–8 give the separate six-cycle argument, including the exact repair of edge marginals. Section 9 chooses the factors in an order that preserves all the signs.

Section 10 treats a different regime in which the **host itself** has girth greater than the number of pattern edges. The extra cost can still diverge, while the full exact cost lies below budget. This hypothesis is not imposed on the hosts of Theorem 1.1.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
