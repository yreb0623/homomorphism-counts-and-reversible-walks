# Shortest cycles and Sidorenko bounds for bipartite subdivisions

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/girth.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For a fixed bipartite pattern with a cycle and no $K_4$ minor, a nearly minimal normalized shortest-cycle count prevents a persistent deficit in Sidorenko's inequality, even at positive edge densities tending to zero. Tested on every bipartite subdivision containing a cycle, this property characterizes exclusion of a $K_4$ minor. The converse uses Li and Xu's Theorem B.

## Two regimes

For a finite simple host of edge density $p>0$, set $T_H=t(H,G)/p^m$ and $S_g=t(C_g,G)/p^g-1$, where $m$ is the number of pattern edges. Here $g$ is the length of a **shortest cycle of either parity**.

1. For every fixed bipartite $H$ with a cycle and no $K_4$ minor, Theorem 1.1 gives $T_H\ge1-C_H S_g$ with a host-independent constant. If a graph has a $K_4$ minor, [Li and Xu's preprint, Theorem B](https://hexagonmath.org/pdf/2612.01621v1#page=3) supplies the input for the converse. One can choose a bipartite subdivision with an arbitrarily prescribed minimum replacement length for which every fixed uniform stretch admits hosts with $S_g\to0$ and $T_H\to0$, using the stretched graph and its own girth. The hosts may change with the stretch.
2. Suppose the shortest cycle has even length $g$. For a nonnegative symmetric kernel normalized to mean one assume a fixed bound $M>1$ on its moment of order $32gm+2$. Theorem 1.2 gives the sharp leading lower coefficient of $T_H-1$ relative to $S_g$ as $S_g\to0$. It is $\min(N_g,(2m-n)/g)$, where $n$ counts nonisolated vertices and $N_g$ counts shortest cycles as edge sets. For unit row integrals it is $N_g$. This theorem also allows nonbipartite patterns and uses no minor condition.

The first result permits a deficit when $S_g>0$. The second requires a moment bound common to the whole sequence. Neither settles the ordinary inequality on all hosts for all bipartite graphs without a $K_4$ minor.

## Reading the comparison with Lovász

Section 4 gives a two-block example testing an absolute error estimate in the proof of [the journal Theorem 5.2](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v18i1p127/pdf/#page=20). The example satisfies the proposed lower bound. A separate argument in Proposition 4.1 uses the Li–Xu input to contradict the implication as stated with boundedness imposed on each kernel separately. No contradiction to the height-restricted Theorem 4.1 is asserted.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
