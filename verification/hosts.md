# Proof checks for “Hypercontractivity on joint types and regular host graphs”

**AI review of v1.0.0** · [Manuscript](../papers/hosts/main.tex) · [Reading guide](../papers/hosts/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `6705b32e378cf5004f08f90a7c345429bbb68516b506407fa0c0562647f6cd41`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1, Lemma 2.1 and Lemmas 3.1–3.2 | The entropy duality treats zero tests by limits. Checked the correlation bound, continuity at positive laws, dimension-free comparison up to a constant, transfer of two functions and the separate argument removing the norm error near constants. Strict positivity and the divisibility of the length are used. |
| Theorem 1.2 and Lemmas 4.1–4.2 | The minimizer has a strict exponent gap. The proof handles the two orientations, changes to a positive rational symmetric law, and counts homomorphisms by coordinate entropy. The fixed exponent survives these choices. |
| Theorem 1.3, Lemma 5.1 and Section 5 | Checked the high-girth construction, normalization of the walk, the changes of coordinates over base edges and the distinction between the polynomial rate on regular hosts and convergence on a separate transitive sequence. |
| Theorem 1.4 and Section 6 | The thinning, removal of short cycles and copies, treatment of vertices with many deletions, and final regularization must respect the same degree, norm and girth estimates. The argument treats all sufficiently large orders. |
| Section 7 | Checked the graph sizes, the spanning-tree choice and the admissible exponents. The concrete first application uses Li and Xu's preprint. The second is a conditional implication. |

## Changes and limits

The two-function comparison overlaps [Braverman, Khot, Lifshitz and Minzer, Theorem 3.10](https://arxiv.org/abs/2110.10725v2). The paper supplies a direct proof and handles the exact norm separately. The power gain alone is available from [Conlon, Lee and Sidorenko, Theorem 1.1](https://doi.org/10.1093/imrn/rnae071), with a [published correction](https://doi.org/10.1093/imrn/rnae131). The additional conclusions concern exact regularity, order, girth and the centred norm together.

The implications are one-way. The absence of an injective copy neither forces zero homomorphism density nor establishes a violation by the pattern.

The abstract specifies both strict limits on the test exponent for the type assertion, and retains the violation hypothesis in the connected-pattern application.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
