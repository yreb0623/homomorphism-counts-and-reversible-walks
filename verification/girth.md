# Proof checks for “Shortest cycles and Sidorenko bounds for bipartite subdivisions”

**AI review of v1.0.0** · [Manuscript](../papers/girth/main.tex) · [Reading guide](../papers/girth/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `36c1db048c8c4e944a2e16bbe9a1fd929bf1cd36fcd9116ab7b7dc2ef32238ca`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Theorem 1.1, Lemma 2.1 | Checked minor models, preservation under subdivision, retention of existing reference paths, and addition of paths within components including trees and isolated vertices. |
| Lemma 3.1 | [Li, Lemma 5.3 (10)](https://arxiv.org/pdf/2612.09732v1#page=21) gives the reciprocal comparison with a degree factor. The proof tracks normalization, varying degrees, zero sets and conversion to absolute error on endpoint laws. |
| Lemma 3.2 and positive direction | Checked accumulation of errors for a fixed pattern, conditioning on already added paths, and multiplication on product hosts to obtain the linear estimate. No positive lower bound uniform in the edge density is needed. |
| Negative direction of Theorem 1.1 | Verified the length and parity conditions of [Li and Xu, Theorems B and D](https://hexagonmath.org/pdf/2612.01621v1#page=3), the proper edge subgraph condition for a shortest cycle, the order of choosing paths, stretch, kernel and tensor exponent, and passage to simple hosts. The original host sizes can depend on the normalization. |
| Proposition 4.1 | Applied Theorem B with lengths 3, 4 and 5. The 24-edge pattern has a proper 12-cycle. First fix the allowed error below both the displayed cap and half the limiting deficit. Then fix the large-set threshold and only then take the index large. This order makes the cut and rectangle bounds simultaneous. |
| Section 4, proof comparison | Checked the class of bounded kernels and the constants in the regularity and counting estimates. For a small block of mass $u$, every equipartition with a bounded number of cells has four-cycle count tending to one after averaging, whereas the original count is two. This controls the absolute-error objection independently of Li and Xu. |
| Lemmas 5.1–5.3 and Proposition 5.4 | Reconstructed the signed expansion, the treatment of leaves and the joint lower bound on complete bipartite contributions at girth four. The proof needs the sum of those terms, without imposing a separate sign on each. |
| Theorem 1.2 and Corollary 6.1 | Checked the truncation threshold, row correction, uniform error with fixed moment bound, equivalence with cut convergence, and the two sharp examples. The fair-sign perturbation also checks the obstruction for odd shortest cycle length. |

## Changes and limits

The manuscript separates the positive estimate from its external converse, and the two-block proof check from the conditional contradiction to the statement. Uniformity over all bounded-size equipartitions was added during preparation. The argument does not refute Corollary 5.3 of the cited journal article. The converse and Proposition 4.1 are deductions from the specified Li–Xu preprint theorem. They are not independent reconstructions of all its inputs.

There are several local tests. In [Lovász’s author-hosted book text, §16.5.3, pp. 296–297](https://lovasz.web.elte.hu/bookxx/hombook-almost.final.pdf#page=308), Theorem 16.26 uses a uniform bound on the distance from the constant kernel for bipartite graphs of positive size. For the mean-one normalization on p. 295, Proposition 16.27 gives the forest or even-girth classification for perturbations in a fixed direction. The size of that perturbation may depend on the direction. Theorem 1.2 here controls varying kernels under one common finite moment bound and compares the density increment with the shortest-cycle excess.

The [Fox–Wei published abstract](https://collaborate.princeton.edu/en/publications/on-the-local-approach-to-sidorenkos-conjecture/) reports the qualitative local and forcing classifications. The relative cut and uniform bounds were compared with [Král’ and coauthors, Theorem 8 and its definition, v7](https://arxiv.org/pdf/2006.09422v7#page=8). In the same preprint, [Lemma 12, p. 10](https://arxiv.org/pdf/2006.09422v7#page=10) gives another local result for a particular family formed using a complete bipartite graph and a five-cycle. Its threshold works across that family at a fixed positive lower density. Our moment theorem fixes the pattern. [Wei’s publication list](https://sites.google.com/view/fan-wei/) distinguishes the short conference version from a longer project. We could not check the full quantitative scope of the Fox–Wei paper. The moment order here is sufficient. We have no minimality result for that order.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
