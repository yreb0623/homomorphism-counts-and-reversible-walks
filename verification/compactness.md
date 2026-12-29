# Proof checks for “When does a finite homomorphism density force compactness?”

**AI review of v1.0.0** · [Manuscript](../papers/compactness/main.tex) · [Reading guide](../papers/compactness/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `3a93331444c43928a4e5c4c4af57ad858eb1cc2823aa0e723f35b613ca78d130`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Theorem 1.1, forward direction and Lemma 2.1 | Checked weak convergence of normalized indicators, the layer integral for a nonnegative tail, operator-norm approximation and the normalized restriction to a small set. The unicyclic case uses absolute continuity of the integral even when the set-size exponent vanishes. |
| Second proof in Section 2 | [Zhao, Theorem 1.3, equation (3)](https://arxiv.org/pdf/2607.02260v2) applies after truncation, rescaling and an optional atomless lift. Checked closure of the class, the power of the edge mass and the order of limits. The tail integrand tends to zero. The dominating full product is fixed. |
| Corollary 2.2 | Checked both exponents in the truncation estimate, singular-value approximation and leaf integration. When edges outnumber vertices this proof requires an extra moment to obtain a finite Schatten exponent. |
| Lemma 3.1 and converse of Theorem 1.1 | The regular reduction counts oriented-edge types with the correct sign of the entropy term. The construction controls pure tensor costs first, then each component touching a connecting edge, including isolated vertices. Checked positive entries, row sums, preservation of positive semidefiniteness when available, finite extra moment, noncompactness, even cycles and simplicity at one. |
| Corollary 4.1 | Checked bipartiteness and the length conditions for the three opposite pairs of lengths 3, 4 and 5 in [Li and Xu, Theorem B](https://hexagonmath.org/pdf/2612.01621v1#page=3). One finite example suffices. Checked sigma-finite disintegration on the countable space and divergence for the partition supremum. |
| Proposition 4.2 and Remark 4.3 | A shortest cycle is induced. The two half-paths give the squared norm of the endpoint density. Separately, the example with a fixed point and swaps tests a general passage about induced subgraphs. That graph contains an odd cycle. |

## Changes and limits

The forward implication has a short derivation from spectral transfer. Regular host reductions and the use of diagonal blocks have precedents. A nonnegative direct sum with zero entries between blocks gives a simpler converse if pointwise strict positivity is dropped. The connected construction and the full equivalence are proved in the text.

The spectral comparison and the nonbipartite check were added in AI review. The English text distinguishes vanishing integrands from dominating functions, and identifies which result needs Li and Xu. We rely on the cited preprint theorem there. The two readings are kept separate throughout because [arXiv v2](https://arxiv.org/pdf/2206.04493v2) uses both finite-measure notation and provisions for infinite densities. The journal preview does not resolve the wording of its later sections.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
