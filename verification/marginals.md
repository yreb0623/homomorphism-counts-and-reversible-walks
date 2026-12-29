# Proof checks for “Prescribing walk marginals on bipartite subdivisions”

**AI review of v1.0.0** · [Manuscript](../papers/marginals/main.tex) · [Reading guide](../papers/marginals/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `ddd828a9c2d39636c08e686a48cbe42ddd075b949c89570138aeab9a3fb1377f`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Theorem 1.1 and Proposition 2.1 | Distinguished edges alone from simultaneous additional pair laws. Checked entropy signs, zero rows, isolated vertices, approximation on finite alphabets and the passage from oriented pair types to simple hosts. |
| Lemma 3.1 and Section 3 | Checked which branch sets survive subdivision, parallel multiplicities in a doubled triangle, suppression of degree-two vertices and the common-terminal decomposition. The structural class is known. The proof does not use invariance of counts under a change of 2-isomorphism representative. |
| Lemma 4.1 and Corollary 4.2 | Each negative term is charged to a distinct cycle node. The remaining paths give a spanning tree and a minimum cycle basis. Checked simultaneous comparison with other bases, the entropy to cut norm estimate and the sharp local exponent in the finite-kernel formulation. |
| Lemma 5.1, Theorem 1.2 and Example 7.1 | Reconstructed the description of isometric cycles, the walk laws on shortest paths and the simultaneous bridge representation. Sections 6–7 test the short isometric cycles for the binary chain. Example 7.1 demonstrates the need to exclude cycles with shortcuts. |
| Lemma 8.1 and Section 8 | Verified the three intervals, even individual gaps, the bound $a\ge4b+2$, the order of field-size choices, the common space of increments and the entropy lower bound. The extension to a fixed subdivision preserves joint feasibility of the edges and the three distinguished pairs using a tripod. The two negative arguments do not need an external Sidorenko counterexample. |
| Theorem 9.1 and Example 9.2 | Checked the expansion with all edges in the prescribed set, uniform estimates under small entrywise perturbations, the exact corrections and the count of shortest paths. The trace coefficient uses the square of the number of excess shortest paths for each prescribed diametral pair at half-girth. The example concerns the two different tests at one input. |

## Changes and limits

The type proof uses the method in [Szegedy, proof of Theorem 1](https://arxiv.org/pdf/1504.00858v1#page=14). The symmetric-host formulation is proved here. The structural comparison uses [Truemper, Theorem 4.2.11](https://ftp.gwdg.de/pub/misc/EMIS/monographs/md/matroiddecompositionbook.pdf). The connection between short cycles and minimum bases was compared with [Narayanaswamy and Ramakrishna](https://arxiv.org/abs/1302.5889v1). These references supply perspective on which ingredients have precedents.

The English text specializes the gap assumption in the three-interval construction to what is needed for the explicit feasible law and gives the forcing corollary for finite kernels. It includes the original local expansion as a separate result. The binary obstruction has different quantifiers from the growing entropy deficit. A separate AI reader reconstructed all three main theorems from this final text.

The final abstract specifies distances in the finished graph, the isometric cycle test and the even-girth assumption in the local expansion.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
