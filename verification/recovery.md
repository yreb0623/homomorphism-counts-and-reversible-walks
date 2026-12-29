# Proof checks for “Homomorphism densities under refining partitions of regular kernels”

**AI review of v1.0.0** · [Manuscript](../papers/recovery/main.tex) · [Reading guide](../papers/recovery/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `7c06ac3b4818b1afe0ee98ca3b99e3bdd3f766da69170cfe7c4750d87561ae32`. It identifies the text. It does not establish any mathematical claim.

The initial English text and the subsequent clarifications were checked against the finite witnesses, integral estimates, partition construction and relevant source statements.

| Statement in this version | Dependencies and checks |
|---|---|
| Theorem 2.1 | Theorem 4.1, Lemmas 5.1 and 6.1, and the construction of Section 6. Pruning uses equality of total integrals. Convergence in measure and of the masses on the original graph yields $L^1$ convergence. The forest and single-vertex cases are included. |
| Theorem 2.2 | Lemmas 3.1–3.3 and the constructions in Section 3. The endpoint gives finiteness and norm continuity, while cut counting for varying kernels needs a strict inequality. Checked the finite, infinite, and varying-space quantifiers. |
| Lemmas 3.1–3.2 | Strong separation gives nonnegative weights. Cancelling a directed cycle, including two opposite arrows, does not increase any load. A pure arrow after cancellation would force an endless backward chain in the 2-core. The sum of loads at each vertex must be at most one. The earlier variable is integrated first. Only the other edges are truncated in the cut argument. |
| Lemma 3.3 and lower bounds | Compactness on the simplex for an exponent above two, and uniform weights on a cycle at two. The outside and designated configurations are disjoint. Below the threshold the construction for a fixed infinite integral is distinguished from the moving sequence of bounded kernels. |
| Theorem 4.1 | The tensor expansion keeps a separate maximizing colour in each other component. The norm argument handles zero entries by a limit. Replication controls diagonal cells. Regular embedding uses the small-mass limit before increasing the number of copies. |
| Lemma 5.1 | A single rank-one correction works for all subgraphs. The tail attached to the exterior is controlled even when that exterior portion shrinks. Retaining past cuts preserves refinement. Interpolating with a common fraction preserves cell proportions, including the vanishing-cell limits. |
| Lemma 6.1 and Section 6 | Every nonzero critical equality has full support by load saturation. Strictness is on the domain of the type assignment. Repeated, equal and nonadjacent types are allowed. For a fixed subcritical exponent the negative quadratic exponent beats the linear terms. No rate uniform up to the threshold is needed. Odd cycles use separate pairs of atoms. |
| Proposition 7.1 and Corollary 7.2 | Recomputed the three atom masses, row sums and the $c^9/64$ factor after merging. The graph still satisfies the ordinary inequality. Checked normalization, projection, gluing and failure on the full box, and both kinds of refining sequences. |
| Proposition 8.1 and Corollary 8.2 | Tonelli exchanges the two integer indices. Row interpolation reaches the endpoint. Unequal atom masses give the lower examples, including the constant per-pair contribution when both indices are two. |
| Corollary 9.1 | The single-edge derivative is the mean derivative over all edges. The two-point perturbation tests the sums of endpoint degrees. Subdividing all edges by sufficiently long even paths separates the cases. |
| Theorem 10.1 | Checked the disintegrations on the fixed vertices of a fold, the exact induced edge factors, the order of the two partition limits, recovery of box coefficients by independent labels, uniform absolute continuity of the one-point marginals and reattachment of leaves. The cell table is used pointwise, including on product-null pairs. |
| Corollary 10.2 | [Rozhoň, Theorem 1.1 and Definition 1.6](https://hexagonmath.org/pdf/2612.00836v1#page=2), (iii) to (v), gives the folds from the ordinary symmetric step inequality. The statement and hypotheses were checked in the cited version. A further independent reading traced the direction used here through both papers on cut-percolation. The complete classification was not reproved. |
| Proposition 10.3 | Checked the five folds on the cube, the diagonal block exponents, a product of complete graph walks and extension masses as products of normalized martingale factors. Null choices at early coordinates with no valid extension do not contribute. The proof does not use the independence assertion at issue in KLS Example 6.20. |

## Changes and limits

The proof of [the connected step criterion](https://arxiv.org/pdf/1809.03797v5#page=39) supplies the background for the finite amplification. The single regular kernel, full sequence and endpoint distinctions require additional arguments. The diagonal construction below exponent two is close to [KLS Examples 5.8–5.9](https://arxiv.org/pdf/2206.04493v2#page=32). The elementary sufficient star estimate uses Lemma 5.5 on printed page 32. A separate short deduction concerning Problem 5 cites [Li and Xu, Theorem B](https://hexagonmath.org/pdf/2612.01621v1#page=3). The three-atom example and main proofs do not require it.

An earlier AI review proposed the common tensor construction in Section 6. The final argument retains the strictness lemma and treats odd cycles separately. Moving the reduction to the 2-core before the mixed estimate was an editorial-stage simplification. The English revision makes the universal quantifier over spaces explicit, excludes a single isolated vertex from the connected graph norm comparison, and restricts the explanation about an unavailable path to the uncorrected block.

The mixed Hölder lemma now states the capacity condition explicitly. Edgewise interpolation without the vertex constraint would allow all the unit loads at one vertex. Every use of the lemma was checked with the constraint. A separate reader checked the full revised source after this clarification.

The KLS problem numbers and wordings used here were checked in [arXiv v2, pp. 62–64](https://arxiv.org/pdf/2206.04493v2#page=62). No identity of the later journal text with those pages is presumed. The classification for a one-step density is for connected graphs on standard Borel probability spaces. Sections 7 and 10 assign mass one to the unique labelling of the empty graph. The extension in Section 10 assumes a finite compatible family and concludes box convergence. The cube example came from internal checks during the original investigation. The argument constructing the singular factor's compatible family directly was added during preparation.

The final abstract and guide specify that the integrability and cut thresholds are for graphs containing a cycle. The [note on the folding implication](folds.md) explains how the symmetric partition test connects to the external classification.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
