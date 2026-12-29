# Proof checks for “Lower bounds from walk densities and the limits of cycle comparisons”

**AI review of v1.0.0** · [Manuscript](../papers/powers/main.tex) · [Reading guide](../papers/powers/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `531ac818d2bd6abe339e428375901e30e74244ac710ecc122116568a3ea770eb`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1, Lemma 2.1 and Proposition 2.2 | The support convention and reciprocal Jensen bound survive zeros. The expansion keeps the quadratic terms after symmetrization. The two choices of truncation, scalar inequalities and final constants are checked independently. |
| Section 3 and Proposition 3.1 | Reversing all arrows gives a geometric mean bound. The second argument changes the reference law using nonconstant diagonal values. Checked row-by-row estimates, cancellation around the triangle and the auxiliary factorization on the positive support. |
| Proposition 4.1 | The three lengths can coincide. The half-length is integral. A zero exponent uses the identity operator. Checked the Hilbert–Schmidt pairing, cubic remainder, tail restoration and the scalar bound on both sides of the cutoff. |
| Lemmas 5.1 and 6.1 | The rank estimates include a zero increment. The subgraph bound allows bridges between the remaining cycles. The odd return estimate and the simultaneous nonzero-difference bound use distinct arguments. The marked triples survive the choice of multipliers. |
| Lemmas 7.1–7.2 | Checked the exceptional return, entropy cost of the cycle edge law, the conditional independence of coordinates on a single-colour cycle and the constant independent of the number of coordinates. |
| Lemmas 8.1–8.2 and Theorem 1.2 | The projected tensor bound controls the part orthogonal to functions of few coordinates. The cycle lower rate and pattern upper rate use the same positive rational edge type. The final complete-graph product ensures growth of the numerator and preserves the norm bound and transitivity. |

## Changes and limits

The preparation combined two estimates, also treating a zero gap for the reciprocal bound and stating the alternative positive semidefinite setting for both bounds. In that setting an extra reciprocal condition is explicit. The proof deals directly with the two hypotheses. The reciprocal comparison is a regular specialization of [Li's Lemma 5.3 (10)](https://arxiv.org/pdf/2612.09732v1#page=21).

An earlier ten-cycle argument used an insufficient bound on the cube root of a third moment. That step was corrected during the original checks. The proof here uses a later subgraph estimate, requiring edge-disjoint arcs, and does not rely on the earlier step. It gives no general result for overlapping arcs or for an even minimum added length. The correlation result overlaps [Braverman and coauthors, Theorem 3.10](https://arxiv.org/abs/2110.10725v2) and the [joint types paper](../papers/hosts/README.md), v1.0.0, Section 3. The needed version is proved here.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
