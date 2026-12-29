# Proof checks for “Inequalities for the homomorphism counts of even and odd cycles”

**AI review of v1.0.0** · [Manuscript](../papers/cycles/main.tex) · [Reading guide](../papers/cycles/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `e6aab0bc22656ffbc348d2b0dbc1b9266d03792137016a767a70ea24142d9904`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Theorem 1.1 | Verified the block-diagonal identity, normalization by the squared Euclidean norm, parity of both walk lengths, the edgeless case and balance of vertex powers. |
| Lemma 2.1 and the endpoint factor estimate | Rebuilt the weighted walk proof with the reversed transition. Both endpoint marginals persist when inserting two steps. Their joint law need not persist. Checked the relative entropy estimate, division by the endpoint norms and the limit at zero entries. |
| Theorem 3.1 and Remark 3.2 | Checked convexity on the evens, the secants from earlier even coordinates to an odd one, nonnegative intercepts, the extreme coordinates and smallest cutoff. Blow-ups, a triangle and disjoint unions realize the required maxima. |
| Corollary 4.1 | The edgeless and bipartite tests, odd girth, empty products and the use of a triangle after large direct powers were verified. Under vertex balance the threshold vectors recover the support condition. |
| Proposition 5.1 and Corollary 5.2 | The type host has no isolates, and words and ordered word pairs give the orbit bounds. Verified the sign of the host-order term, conversion to relative entropy, common finite approximation and passage of rooted label densities to the limit. |
| Theorem 6.1 | Verified the vertex slack, the two walk factors on arcs, elimination of the common edge density, and the exact comparison of exponents on both ranges of the earlier theorem. |

## Changes and limits

[Blekherman and Raymond](https://arxiv.org/pdf/2108.06377v2#page=8) treat the even list starting at four and the odd list separately. The joint description is motivated by [Section 6.3 of the later paper](https://arxiv.org/html/2506.12151v2#S6.SS3). Its display before Lemma 6.2 has an index outside the stated coordinates and a line missing a comparison sign. The proof here uses no presumed correction of that display or appeal to that lemma. A coordinatewise maximum is needed in addition to ordinary nonnegative combinations.

The joint-type argument builds on [Szegedy's construction](https://arxiv.org/pdf/1504.00858v1#page=14). The first theorem is a short application. Its entropy proof also credits the transition method in Sağlam's Section 3.3. The bound for adjacent odd lengths was already anticipated conditionally in the question paper.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
