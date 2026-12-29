# Proof checks for “Host conditions for Sidorenko inequalities on bipartite graphs without a K4 minor”

**AI review of v1.0.0** · [Manuscript](../papers/bridge/main.tex) · [Reading guide](../papers/bridge/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `4a322f2a9cbca3c01a4ece1bd17eff4b13b38999fd8ac176cae8010e90bb61ed`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1 and Lemmas 2.1–2.2 | Checked completion on the given vertices, multiplicities of the extra pairs, the cancellation of shared information on the triangles and the support in Jensen's bound. The choice of joint law may depend on the completion. |
| Proposition 3.1 | The three corrected pair laws must hold simultaneously. The checks include nonnegativity of the corrected law and the two distinct return thresholds and gains. |
| Theorem 1.2 and Lemmas 4.1–4.2 | The terminal estimate applies successively to a network and to the chosen cycles through an edge. The proof of minimal lengths is among bases through that edge. The trace product requires the additional constancy of odd walk densities on the support. |
| Theorem 1.3 and Section 5 | The distance-layer argument uses both layer conditions and parity. The stationary measure is proportional to degree. Conditional uniformity on each side for a biregular host changes each return factor by a factor of one half. |
| Theorem 6.1 and Corollary 6.2 | The odd-length conclusion counts only absolute eigenvalues strictly between zero and one. The even-length conclusion needs an extra condition. The two orientations require only the odd case, with $a=3,b=1,l=5$. |

## Changes and limits

This version states the layer assumptions again at the side-preserving comparison. Biregularity alone does not justify using the proof. The paper compares existing tree gluing and rooted cycle basis results and proves the needed graph reduction. The latter is also given in [Theta graph bounds and moments of reversible walks](../papers/theta/README.md), v1.0.0, Section 2.

The return test concerns every starting point. The bridge condition is separate. The bound for the two orientations cannot be applied to an arbitrary regular host without checking the hypotheses.

The abstract distinguishes the connected pattern used for completion from the 2-connected pattern in the cycle basis estimate, and specifies which image can be fixed in that estimate.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
