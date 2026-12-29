# Proof checks for “Which moments of star densities can be finite?”

**AI review of v1.0.0** · [Manuscript](../papers/profiles/main.tex) · [Reading guide](../papers/profiles/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `a425316e22a72fe28aa39a2da03508bb3ca16344d05fb338c3307662439565b4`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Lemma 2.1 | Averaging the output contracts a star moment. Transposition interchanges the sides. If a lower limit is finite, weak compactness identifies the leaf density by tests on boxes, including for a singular step. |
| Lemma 2.2 | Two applications of Hölder give the complete bipartite bound for a subgraph. The exponent uses the number of edges remaining. A side with only one vertex gives a star. |
| Theorem 1.1 and Corollary 2.3 | Checked empty and full sets of indices, tensor amplification, testing each excluded pair infinitely often, block masses without compensating rescaling and all terms created by restoring row sums. The graph target may be disconnected. |
| Lemma 3.1 and Theorem 1.2 | The projective count includes isotropic points and dimension two. The two copy masses, the identity tensor factor and a common scale select exactly one index on the boundary up to transposition. The reverse assignment, equal masses and proper edge subgraphs are included. |
| Lemma 4.1 and Theorem 1.3 | Both rectangular orientations are retained in the symmetric kernel. Degree-one terms vanish and the higher centred moments are positive eventually. The comparison uses a fixed finite list of indices at a time. In the case $(4,6)$ a varying exponent separates the competing $(5,5)$ term. |

## Changes and limits

Approximation and symmetry are compared with [Kunszenti-Kovács, Lovász and Szegedy, Lemma 6.9 and Theorem 6.10](https://arxiv.org/pdf/2206.04493v2#page=46). Their [spherical example](https://arxiv.org/pdf/2105.03657v1#page=9) uses a condition on the sum of the two indices. Section 3 distinguishes points on the same line. The complete bipartite inequality is a known weak Hölder bound.

During review the two copies in Section 3 were identified by order, covering the case of equal masses explicitly. The countable construction preserves the integer profile. It need not reproduce singularities of the starting transition. There is no uniform bound on the size of a test or on moments across an infinite row.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
