# Proof checks for “Vertex weights and operator norms in Sidorenko inequalities”

**AI review of v1.0.0** · [Manuscript](../papers/weights/main.tex) · [Reading guide](../papers/weights/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `c70810ee4fd83ea9b5e6ed2842201e111ab3f4c91e8e6f2ca8f11cc935c80898`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1, Corollary 1.2 | The tensor powers create polynomially many pairs of levels. A pair of exchanged rectangles gives a principal restriction. The finite-space transitive test, the endpoint $p=\infty$, sampling simple hosts and conversion to counting measure were checked separately. |
| Theorem 2.1, Corollary 2.2 | Separate restrictions use distinct exponents. Indicator tests on one side give the two necessary size bounds. Zero reciprocal exponents include equality. |
| Theorem 3.1, Corollary 3.2 | For a regular graphon the mean-zero subspace gives the equivalence with local density at the same degree. The proof preserves positive semidefiniteness under the orbit construction. The check tracks isolated vertices separately in the geometric mean. |
| Theorem 4.1 | The polynomial is in cell averages for a fixed representation. All types are combined with nonnegative weights. The logarithmic comparison uses only the non-isolated vertices and the same sequence for each fixed positive-density pattern. |
| Theorem 5.1, Lemma 5.2 and Remark 5.3 | The two orientations pay an average relative entropy cost. Both enter the symmetric kernel. Approximation, finite-mass compactness and the obstruction to lowering the test exponent were checked in their respective kernel classes. |
| Theorem 6.1 | The gain assumption, positive normalization, symmetric test comparison, passage from finite to general spaces and the equality argument for bounded weights are essential. The exponent depends on the gain hypothesis. |

## Changes and limits

The paper uses and compares results of Zhao, Szegedy, Li–Lin–Liu–Zhang, Coregliano and others. The operator certificate is considered as a universal property. The argument does not assert equality with an edge-spectral expression at each host. The inclusive size condition in [Kaskosz and Thoma](https://dml.cz/handle/10338.dmlcz/147745), pp. 572–574, was checked on the printed symbols after ambiguous text extraction. The terminology for strong Sidorenko properties differs between sources.

The polynomial construction is one answer to a construction question. It does not classify all possible constructions. No general entropy surplus is inferred merely from the unweighted lower bound.

The fixed-side proof uses [Coregliano, Definition 2.1](https://arxiv.org/abs/2205.14703v2) and independent left and right tests. The right-space weight in the related formulation is evaluated at the right variable, as in Kaskosz and Thoma (1.3). In the cited preprint's Appendix B, p. 40, the corresponding factor is printed with the left variable in (11) although its domain is the right space. No argument here relies on that displayed factor.

The abstract states the positive-density restriction for the polynomial construction and the hypotheses for the mixed-kernel compactness and stability results. The reading guide also identifies where the Sidorenko assumption is needed. In Theorem 6.1 both $Z$ and the norm $\lambda$ must be positive and finite to form the logarithmic deficit.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
