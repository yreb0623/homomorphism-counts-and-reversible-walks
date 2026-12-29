# Proof checks for “Uniform homomorphisms and the entropy cost of prescribed walk marginals”

**AI review of v1.0.0** · [Manuscript](../papers/separation/main.tex) · [Reading guide](../papers/separation/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `bc6b9573f244a7a8ed981ce14b56548acfa37f0c71b33c5995d7a6cac0d02e31`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Theorem 1.1 and Corollary 1.2 | Reconstructed the additional pair lists for the four patterns and the subset-size bounds. Checked the same host sequence, fixed tolerance and gap constants for all four. The approximate statement allows laws on all maps. |
| Lemmas 2.1–2.3 | Checked feasible tree images, the exact laws on the additional pairs and all edges, projection, tensor additivity, zero supports and the cost allowed by extra paths. A bound concerning three pairs alone is used only where it is sufficient. |
| Proposition 3.1, Lemmas 3.2–3.3 | The type construction fixes the source kernel before word length grows. The auxiliary graph construction controls the number and disjointness of short cycles before switching. Checked changes of coordinates on tree images, the loss from conditioning on invalid maps, the total variation error and the nonconstant spectrum after the transfer. |
| Lemmas 4.1–4.2 | The sign of one word is proved by reflection and separation. Simultaneous trace $-1$ follows by deleting the same one-dimensional block from every letter of a tensor product. Checked the transpose conventions, binary character spaces, the effect of collisions and the logarithmic size estimate. |
| Lemma 5.1 | Reconstructed the congruence orbits, rank and determinant sign, Fourier normalization and constraints on frequencies. In particular, the cyclic integral after normalizing each orbit uses estimates uniform in the specified orbits. |
| Proposition 6.1 | Checked the order of base degree, amplification and field size, the treatment of repeated vertices, recovery of increments and exact edge laws. The loss constant for each length is independent of the later amplification parameter. |
| Lemmas 7.1–7.2 | Recounted inner projections and the contributions to three-, five- and six-step estimates. The separate upper and lower estimates are used with the indicated signs. |
| Proposition 8.1 | The entropy obstruction on three pairs and the savings from added paths were checked separately. For the opposite sign we checked the truncation through six edges, exceptional mass, nonnegativity, the exact marginal corrections and the entropy error. The coefficient left on the positive side is $1/18-o(1)$. |
| Lemma 9.1 and Theorem 1.1 | Checked the binary perturbation, subsequent tensor factors, integer repetition and transfer of all strict inequalities, including both orientations at girth six. |
| Theorem 10.1 | Reconstructed both tree-image maxima for each pattern. Rechecked the subset proportions for small tolerance, the cost difference as degree grows, and the all-degree estimate including degrees one and two. |

## Changes and limits

The account expands the orbit argument and the marginal corrections from internal research checks. During preparation the auxiliary graph proof made the required cap on short cycles explicit. The trace proof now includes the single-word argument, and uses the common scalar block already present in the original research checks. The more general interpolation problem for different lengths is unnecessary here. A separate AI reader checked this final source as a standalone paper.

[Szegedy's type method](https://arxiv.org/pdf/1504.00858v1#page=14), the [matrix word criterion](https://arxiv.org/pdf/2605.02314v2#page=6), the [rank and sign construction](https://github.com/openai/math/tree/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/A-counterexample-to-Sidorenkos-conjecture-September-23-2026) and [Li and Xu's finite-field method](https://hexagonmath.org/pdf/2612.01621v1#page=9) give background. After an initial comparison with a public copy, the [repository PDF](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/A-counterexample-to-Sidorenkos-conjecture-September-23-2026/paper.pdf) dated 23 September 2026 was checked directly. Equation (3.1) on p. 9 fixes rank $D/2$ and a determinant sign. Section 4.1 on p. 17 spells out the quotient by the radical. Section 5 of this draft uses rank $2D/g$ and supplies the estimates for that different setting. No external numerical computation or formal proof is used as a certificate.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
