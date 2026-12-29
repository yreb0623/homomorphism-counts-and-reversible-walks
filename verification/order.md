# Proof checks for “Order bounds for Sidorenko's inequality in bipartite graphs with no K4 minor”

**AI review of v1.0.0** · [Manuscript](../papers/order/main.tex) · [Reading guide](../papers/order/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `a24458f4da4e106691c36a765e6e77da9d380ea8256db86a2ed6b3d98da3b656`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Definition 1.1 and Theorems 1.2–1.3 | Recounted the vertex and edge totals, checked the degree distinction of the two orientations, path parities and exclusion of the minor. The conclusion at order 27 concerns the whole graph. The rank-four conclusions concern the core. |
| Lemma 2.1 and Corollary 2.2 | The oriented-edge type construction, isolated vertices, sign of the entropy coefficient, random simple graph approximation of weighted kernels and transitivity at an adjacent separating pair were checked. |
| Lemmas 2.3 and 2.5, Definition 2.4 | The entropy cost of conditionally independent gluing subtracts the common marginal exactly once. The checks include repeated attachments, support at zero entries and the non-strict path length threshold. |
| Lemmas 3.1–3.3, Remark 3.4 and Lemma 3.5 | Reconstructed the two conditional mutual informations, simultaneous matching across copies, moving the two joins and protecting two arcs. Individual piece laws suffice only where the cited argument uses them. |
| Lemmas 4.1–4.2 | Verified suppression with a specified edge, real and virtual edges, the running intersection property and the count of unused interiors along a shortest representative. |
| Lemma 5.1 and Proposition 5.2 | Checked the two inductions with strict descent in the number of internal vertices. The reference path can be forgotten by a one-sided entropy bound. The bound of 16 is for the walk-law part. The other part has distinct restrictions. The exceptional cases at half-lengths three and four were reconstructed separately. |
| Proposition 6.1 | Checked the central cycle selection, nested intervals, budget counts at equality and that it suffices to treat one of the three positions by a midpoint cut. |
| Lemmas 7.1–7.2 and Theorem 1.2 | The exponents add correctly under series and parallel composition. A common posterior sample supplies the needed pair laws on the other two sides. It is used after the remaining side has been integrated. No extra edge-law extension of this sample is required. |
| Lemmas 8.1–8.3, Remark 8.4 and Theorem 1.3 | Checked cancellation of the bond costs by distinct cycles, extraction at rank four, pruning to the 2-core, cuts restricted to the opposite gap and the parity bounds. At 39 vertices a different core requires equality at half-length six. Three equal arcs of length four allow midpoint cuts, leaving lengths 3, 4, 5 and partners 11, 10, 9. |
| Sections 7 and 9 | Verified the four density identities, including the transpose for the transitive orientation and the distinction between pointwise multiplication and composition. The four universal inequalities are questions. |

## Changes and limits

The original work identified the 39-vertex example as a test case. A reading during preparation drew the rank-four consequence at order 39 from the equality conditions. The manuscript includes the deduction. The final source was then checked in full by a separate AI reader who did not propose that addition.

[Li and Xu](https://hexagonmath.org/pdf/2612.01621v1) give the contrasting results allowing a $K_4$ minor. No external counterexample is needed in these proofs. [Koch's reference 3](https://hexagonmath.org/pdf/2612.08764v1#page=13) mentions a planar 17-vertex example. Equation (1.1) of [Le’s preliminary v1](https://doi.org/10.5281/zenodo.25264258) describes a subdivision of the triangular prism. Shortening the nine paths to edges and contracting either triangle gives a $K_4$ minor. This comparison uses only the graph definition. We have not checked the entire proof of Le’s result. The order thresholds are sufficient bounds, with no optimality claim.

Another small example is the incidence graph on twelve vertices in [Mira, Hexagon 2612.02907v1, p. 1, (1)](https://hexagonmath.org/pdf/2612.02907v1#page=1). It too has a $K_4$ minor. In that notation contract the four disjoint incidence edges $0F_0$, $1F_2$, $2F_3$ and $5F_1$. Call the resulting vertices $A,B,C,D$ respectively. The incidences $0F_2$, $2F_0$, $0F_1$, $1F_3$, $5F_2$ and $2F_1$ give $AB,AC,AD,BC,BD,CD$ respectively. This check uses only the pattern definition. It makes no use of the proposed host or violation.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
