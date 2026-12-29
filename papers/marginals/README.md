# Prescribing walk marginals on bipartite subdivisions

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/marginals.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Which finite simple graphs admit a joint law within the edge information budget on every bipartite subdivision for every finite reversible chain? Prescribing the edge laws and the shortest-walk endpoint laws on all pairs joined by three internally vertex-disjoint paths gives exactly the graphs excluding $K_4$ and the triangle with every edge doubled as minors. Multiplicities matter.

## Which requirements are imposed?

For a pattern with $m$ edges use a stationary chain with marginal $\mu$. Each vertex has law $\mu$ and every edge has the one-step pair law $M_1$. Let $I_j$ be the mutual information of two stationary labels $j$ steps apart. The relative entropy of the whole law from independent labels must be at most $m I_1$.

Proposition 2.1 relates this edge-only requirement, for every chain, to the ordinary Sidorenko property of a fixed bipartite graph. Theorem 1.1 adds a constraint. Whenever three internally vertex-disjoint paths join two vertices, give that pair the law of the endpoints of a walk of length equal to their distance in the completed pattern.

- With both minors excluded, **one law** works for all prescribed pairs and yields the cycle-basis bounds simultaneously. The surplus of the constructed law equals the sum of the half-length informations for each minimum cycle basis.
- If either minor is present, select a bipartite subdivision and three pairs. The edges and these three pairs are feasible together for every chain. By varying the chain, one can force an arbitrarily large cost overrun even for this smaller list. Feasibility of every remaining pair in that example is not asserted.
- The same graph class is detected by a separate test with one fixed binary chain. Theorem 1.2 uses only isometric cycles of lengths equal to the girth or two more than the girth, and no entropy bound.

## Local behaviour

Theorem 9.1 computes the leading minimum excess cost near the constant kernel for a fixed graph whose shortest cycle has even length. The list contains all edges, and any additional pairs have finite distance. Its error bound is independent of the number and masses of states. Example 9.2 shows that feasible pairs within budget and prescribed cycle laws can separate for one chain. The two-minor classification is quantified over **all** bipartite subdivisions.

Failure with extra requirements gives no counterexample to the ordinary inequality. In particular, the unrestricted ordinary problem for bipartite graphs without a $K_4$ minor remains unresolved here.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
