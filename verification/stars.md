# Proof checks for “Star densities and cycle measures for reversible Markov chains”

**AI review of v1.0.0** · [Manuscript](../papers/stars/main.tex) · [Reading guide](../papers/stars/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `b54295c2c71361bdfbfd2708124ab6f5cd288267b65a1841eac6198180a8e83c`. It identifies the text. It does not establish any mathematical claim.

| Statement | Dependencies and checks |
|---|---|
| Definition 1.1 and Theorem 1.2, Lemmas 2.1 and 2.3, Proposition 2.2 | The approximation requires almost everywhere convergence and one eventual relative bound on the same space. Measurable separable feature vectors yield a positive rectangle above a strict threshold. Checked countable partitions, almost everywhere versions, projection with domination, conditional tail products and essential extrema on arbitrary rectangles. The reset term gives a strictly positive floor. |
| Section 2 norm argument and Corollary 2.4 | Finite-coordinate likelihoods are martingales. Uniform bounds at higher moments and conditional expectation give all finite exponents. Tensoring and projecting preserve the claimed moment profile. The impossibility statement assumes two-leaf absolute continuity there. |
| Remark 2.5 and Proposition 2.6 | The Rademacher test checks the order of the two limits in KLS (61). The incidence example checks reversibility, existence of the two-step density, refinement, the lower limit $1/4$, and the separate sequence that succeeds. These statements concern the endpoint $p=1$. |
| Proposition 3.1 | Direct counts conditional on the common centre, the number of distinct leaves, moment estimates, the collision events and the essential supremum were rederived. The lower bound $d!/d^d$ on the tail product gives the domination constant $d^d/d!$ for the prefix relative to the full density. This comparison applies with last retained coordinate $M\ge\max(2,d)$. |
| Theorem 1.3(1) | Schatten approximation on finite-rank operators, multiplication by box indicators, positivity, extension to a measure and total mass were checked separately. |
| Theorem 1.3(2), Remark 5.1, Lemma 6.1 | Reconstructed the induced three-vertex path and both disintegrations over nonadjacent endpoints relative to the product measure. Checked adjacent moves of cuts, consistency over larger separating sets and absolute continuity of projections. The endpoint star observation is conditional on including indices $(1,2)$ in the cited result. |
| Theorem 1.3(3) | The coordinate square root of a sign bias makes the two-step law singular while the singular values are summable to every power above four. A separate calculation tests the distance-two marginal of the box limit. |
| Section 6 and Proposition 6.2 | Cut measures are dominated by the box limit. Equality uses two Hilbert–Schmidt arcs, or a truncation estimate on the negative spectral part. The latter requires the displayed indices and Schatten hypothesis. |

## Changes and limits

The assessment concerns [arXiv:2206.04493v2](https://arxiv.org/pdf/2206.04493v2). Read its equation (9) with Remark 5.13 and the step just after Theorem 7.5. Scalar convergence does not supply the claimed two-step regularity. The box limit and its trace formula survive. The sign construction builds on [Schachermayer, Section 3](https://www.mat.univie.ac.at/~schachermayer/pubs/preprnts/30.pdf). No conclusion about uninspected journal passages or priority is intended.

The empty graph has just one labelling, of mass one. Section 5 specifies the singleton label space explicitly. This agrees with the disjoint-union convention following KLS (3) on p. 8 and the use of the product measure on independent sets. The family comparison uses that convention in addition to the vertex and edge laws.

The complete-graph product calculation and the comparison with Schachermayer arose in a subsequent AI review. During preparation, first-moment tests, an orientation check and a direct proof of compatibility were added. The final wording distinguishes conditional independence from unconditional dependence, the two different examples, and the distinction between a numerical first moment and existence of a density. The qualifications on KLS Lemma 6.12 and on its star theorem depend on the index ranges being read. The final abstract gives the cycle length range, the necessary and sufficient two-step condition and the precise scope of the preprint comparison.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
