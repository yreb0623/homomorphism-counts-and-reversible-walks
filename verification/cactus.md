# Proof checks for “Rooted counts and Cayley averages on bipartite subdivisions”

**AI review of v1.0.0** · [Manuscript](../papers/cactus/main.tex) · [Reading guide](../papers/cactus/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `bf4a2afc7e20c91a7c9a64456585c0e12f781d443e7e6b25f0afcabfb55c8598`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1 and Section 2 | The two distances are measured on the distinguished path. The checks include equality with another length, equal other lengths, a midpoint root, endpoint roots and a graph with only two paths. |
| Section 3 and Lemma 3.1 | The construction prescribes projected powers before adding a rare root state. Rational approximation, splitting atoms and transfer to simple regular hosts preserve a small rooted count for a suitable image. |
| Lemma 4.1 and Theorem 1.2 | The forest after removing the entry vertex permits simultaneous gluing. The use of positive semidefiniteness for equal levels, the block structure and the disjoint paths needed when the criterion fails were checked. The negative subdivisions can have all lengths even and arbitrarily long. |
| Theorem 1.3 and Section 5 | The positive comparison uses the cycle factors of a cactus. For the converse the first nonzero term comes from the chosen theta graph. Checked the coset average, the conjugation action, the connected-component factor and the inverse-pair collision bound in passing to indicators. |

## Changes and limits

[Im, Li and Liu, Proposition 4.3](https://arxiv.org/abs/2408.03491v2) gives the ordinary lower bound for odd generalized theta graphs. [Zhao, Theorem 1.3](https://arxiv.org/abs/2606.15368v1) gives a sufficient comparison via conjugacy. The more restricted comparison in the discussion following that theorem is outside the negative result here.

The order bounds of 32 and 8 for the two groups refer to strictly positive real functions. The indicator construction can enlarge the group. A single low-probability root image gives no upper bound on the average over all images.

The abstract and guide specify positive host degree, nonnegative functions, normal subgroups for the coset comparison and the root conventions for the two fixed-pattern results. The sign restriction matters. Take a square with a pendant edge, and let $a$ be minus the indicator of the identity on the two-element group. Before averaging, precisely the two constant labellings out of 32 contribute, each with value $-1$. For the coset comparison take the normal subgroup to be the entire group. Averaging gives $-1/2$ on each of the five edges, so the count increases from $-1/16$ to $-1/32$. This falls outside the theorem. Conjugacy averaging does nothing in this abelian example.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
