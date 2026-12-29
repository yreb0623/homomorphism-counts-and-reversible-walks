# Proof checks for “Counting graphs without a K4 minor for singular Markov transitions”

**AI review of v1.0.0** · [Manuscript](../papers/ears/main.tex) · [Reading guide](../papers/ears/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `8cf9a34d3af659754f35964845f1a3afb425c72502f5898e6b25efc99066ce90`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Lemmas 2.1–2.2 | For an added path of length $j$ and a reference route of length $d$, the condition $j+d\ge2r$ gives absolute continuity at the last bridge. The short reference uses the walk law. The cycle comparison allows reversal and splitting at either end. |
| Lemmas 3.1–3.2 and 4.1, Theorem 1.1 | The mixed-norm bounds and structural reduction supply an ear when needed. Checked the projection onto a shortest path, changes in the reference at successive deletions, cut vertices, product components, independence of the order and the theta graph at equality. |
| Lemma 5.1, Theorem 1.2 and Example 5.2 | Reconstructed both orders for the complete bipartite case, then the sequential attachment and the comparison with the ear measures for adjacent and nonadjacent endpoints. The independent-sign example separates two-step singularity from higher-step integrability. |
| Lemmas 6.1–6.2 and Theorem 1.3 | One rectangle approximation works against varying endpoint laws. Moving tests are handled by weak-star subsequences. Checked the reverse tests using an edge, a path and one theta mass, and the restriction to integer $h$ for the equivalence. |

## Changes and limits

The proof includes the complete bipartite comparison developed in earlier internal checks. The family condition uses [Kunszenti-Kovács, Lovász and Szegedy, v2](https://arxiv.org/abs/2206.04493v2), equation (9), with the finiteness requirement stated here. The paper distinguishes the existing uniqueness and sequential arguments from the identification with the long-path construction. No identity of the later journal definitions is assumed.

The [theta](../papers/theta/README.md) and [star and cycle](../papers/stars/README.md) papers of v1.0.0 share some arguments. The proofs needed here are included. The convergence statements concern a fixed labelled space and do not supply a rate uniform in the graph.

An independent reader also noted that the cycle case of Example 5.2 conflicts with the family assertion in KLS v2, Theorem 1.5, which is not an input. See the [separate review of that claim](stars.md). The example does not contradict the trace mass or the box limit.

The abstract specifies finite rank parameters, the fixed common probability space and the distinction between fixed boxes and uniform control over product tests. The reading guide states the $L^{h+1}$ condition explicitly. An $L^1$ density alone would not suffice. For the identity chain on countably infinitely many atoms of positive mass, every step density is zero off the diagonal and equals the reciprocal atom mass on it. Its integral is one. On $C_{2r}$ each constant labelling contributes one after multiplication by its product mass, so the count is infinite.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
