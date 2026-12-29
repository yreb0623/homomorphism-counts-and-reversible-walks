# Proof checks for “Counting subdivisions from a two-step transition density”

**AI review of v1.0.0** · [Manuscript](../papers/two-step/main.tex) · [Reading guide](../papers/two-step/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `64a09ef0b2361c253a12141785d9bf83c11b91c99931985ab43ca87134e8630f`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1, Example 1.2 and Lemmas 2.1–2.2 | Eliminating the internal weights gives the path formula. Reallocating endpoint loads on cycles permits a common order of integration. The normalization and length-three threshold were checked in the two-vertex example. |
| Lemmas 3.1–3.3 and Section 4 | The mixed-norm polygons use the indicated variable order. The lower examples complete row sums while retaining a positive lower bound on one-step densities. The endpoint integral uses distinct variables, even for parallel edges. |
| Theorem 1.3, Lemmas 4.1–4.2 and Section 6 | Strong operator convergence plus two-step norm convergence and the direct partition estimates are distinct arguments. Conditional bridge laws are only needed off a null set for their own endpoints. The estimates are uniform over products of real measurable vertex functions each bounded by one in absolute value. No convergence in total variation of the labelled measures is claimed. |
| Theorem 5.1 | The star representation, two retained leaves, compression before and after the middle step, endpoint mixed-norm convergence and the example above the outer exponent were checked. The inner exponent is integral. |
| Theorem 1.4 and Section 7 | Checked changing probability spaces between pairs, telescoping the products and the extra uniform integrability at the critical exponent. Critical weights yield concentration on small sets. Independent signs give a separate four-cycle obstruction for every finite exponent. |

## Changes and limits

The estimates allow the test functions to vary with the partition subject to the common bound in Theorem 1.3. The integer approximation case is proved directly and overlaps the two-leaf case in [Kunszenti-Kovács, Lovász and Szegedy, v2](https://arxiv.org/abs/2206.04493v2). Neither bipartiteness nor a one-step density is required. The paper does not give a consistent family for every induced subgraph, a result for length-one replacements or a classification of all noninteger partition cases.

The final abstract separates forests, whose count is one, from the cut continuity criterion for patterns containing a cycle. The introduction to Section 5 now states what the proof requires at a noninteger exponent. For a separate obstruction concerning the two-step moment itself see [Theta graph bounds, Theorem 1.3 and Section 5](../papers/theta/main.tex), v1.0.0. The obstruction is not used here.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
