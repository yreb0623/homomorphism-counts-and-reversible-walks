# Order bounds for Sidorenko's inequality in bipartite graphs with no K4 minor

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/order.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Every finite simple bipartite graph with no $K_4$ minor on at most 26 vertices satisfies Sidorenko's inequality. At order 27 any violation in this class must be one of two specified graphs. A separate argument gives bounds in terms of cycle rank.

## The scope of the bounds

For every finite simple host $G$ of positive order, the desired inequality is $t(H,G)\ge t(K_2,G)^{e(H)}$. Homomorphisms can identify vertices. The following table assumes throughout that $H$ is finite, simple, bipartite and has **no $K_4$ minor**. Cycle rank is the number of edges minus the number of vertices plus the number of components.

| Cycle rank | Range in which the inequality is proved | Necessary form of a possible failure at the next orders |
|---|---|---|
| Unrestricted | At most 26 vertices | At 27 vertices the graph itself must be one of the two oriented constructions in Definition 1.1. |
| At most three | Every order | No exceptions in this range. |
| At most four | At most 33 vertices | Through 38 vertices the 2-core must be $R$ of order 34. At 39 vertices it must be $R$ or $R'$ of order 39. |

The 2-core is what remains after repeatedly deleting vertices of degree zero or one. The table makes no assertion that any of the candidates fails. In the last row it is the second candidate $R'$ that has 39 vertices.

## How to read the proofs

Sections 2–4 give the host reductions, the cost of attaching paths and a tree representation of the graph. Section 5 proves two statements by simultaneous induction. One starts with endpoints of a walk. The other starts with vertices on different halves of a cycle. Section 6 counts the vertices that obstruct such attachments. Section 7 removes a second possible type of branch by integrating a network before choosing a coupling of its terminals.

Section 8 proves the rank bound independently of the order bound. Sections 7 and 9 give four trace inequalities whose universal validity remains undecided here. In particular, the ordinary lower bound for all bipartite graphs with no $K_4$ minor remains unresolved.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
