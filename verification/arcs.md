# Proof checks for “Prescribing walk marginals on an even cycle”

**AI review of v1.0.0** · [Manuscript](../papers/arcs/main.tex) · [Reading guide](../papers/arcs/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `5c85e5a6baa9b5074f0daa3e0d7f07771244e9e529a8db326407b5da4647f68d`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Definition 1.1, Theorem 1.2 and Section 2 | The cut vertices belong to both halves. Two conditionally independent bridges save the common endpoint information once. Checked overlapping pairs, repeated pairs, the weight inequality and the loss after deletion. |
| Lemma 3.1 and Proposition 3.2 | Checked the short-cycle deletions by switching, the centred spectral bound and the distance constraints on tree images. The entropy formula uses the largest attainable image and positive one-step conditional entropy in the supremum. |
| Lemmas 4.1–4.3 | Checked the fixed alphabet construction, reversal of directed letters, removal of the common scalar block, reduction to small alphabets, and the bounds on both dimension and denominator. Small traces are required only outside the cyclic squares. |
| Theorem 1.3, Sections 5–6 and Lemma 6.1 | The covering obstruction for square walks and the trace bound for the others are distinct. The weights have vanishing logarithmic moments under the prescribed walk laws. Checked the size dependence giving a fixed error and a logarithmic excess, including Lemma 6.1 on simple regular hosts. |
| Theorem 1.4 and Section 7 | The positive assertion uses $l\ge d_i$ and matching parity. The negative assertion uses the strict inequality $l>2s-d_i$ and matching parity. The choice of hosts can be shared by fixed lists of added paths for a given cycle and given pairs. |

## Changes and limits

The regular reciprocal path estimate is covered by [Li, Lemma 5.3 (10)](https://arxiv.org/pdf/2612.09732v1#page=21). The fixed-alphabet argument and the auxiliary graph proof overlap Sections 3–4 of [Uniform homomorphisms and the entropy cost of prescribed walk marginals](../papers/separation/README.md), v1.0.0. Both proofs are supplied here.

Universal feasibility alone cannot replace the common cut. Infeasibility for a particular host can also make a cost implication vacuous, which is why the explicit eight-cycle example matters. The deletion examples leave the ordinary lower bound untouched.

The final abstract makes the finite list, distinct endpoints, exact edge laws and the existence of a sequence of regular hosts explicit.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
