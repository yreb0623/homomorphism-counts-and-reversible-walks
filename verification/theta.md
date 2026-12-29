# Proof checks for “Theta graph bounds and moments of reversible walks”

**AI review of v1.0.0** · [Manuscript](../papers/theta/main.tex) · [Reading guide](../papers/theta/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `edcac1ca88574f885e7c330347cb406e742ab07ea0b297b8240d9511453c6c7a`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorem 1.1, Lemmas 2.1–2.3 and Proposition 2.4 | The order of the endpoint integrations, available exponents after attaching a network, the specified outside edge and allocation of the weight at a cut vertex were checked. Components contribute multiplicatively. The theta graph has the required girth and rank. |
| Theorem 1.2 and Section 3 | Separate even and odd paths are integrated from the middle. The estimates at equality imply norm continuity. Restoring row sums in the small-set construction leaves the divergent contribution and the required subcritical moments. |
| Theorem 1.3 and Section 4 | For the second moment the finite-rank estimate controls the Schatten tail. For two steps the positive semidefinite comparison uses an integer entrywise power. The argument treats compression and weak operator convergence separately. |
| Sections 5–6 | The good and bad refining sequences in the first test use the same density. The noninteger two-step obstruction uses a strict increase after column averaging. The second test uses bounded coordinate pullbacks, equal prescribed moments and different second moments. |

## Changes and limits

The direction of a mixed-norm integration was corrected during the original checks. The proof here uses the order comparison for both positive two-step assertions. [Kunszenti-Kovács, Lovász and Szegedy, v2](https://arxiv.org/abs/2206.04493v2), Lemma 6.12, already covers the integer two-step case with exhausting partitions in the range used here. The proof does not rely on an assertion at $p=1$.

The examples with additional integrability of $f_r$ and with all subcritical one-step exponents may differ. The threshold is universal over the stated graph class. A particular graph can require less.

For FitzGerald and Horn the direct check was limited to bibliographic information and the abstract. The theorem was checked in the restatement by [Guillot, Khare and Rajaratnam, Theorem 2.1](https://arxiv.org/abs/1311.1581v2). The centred example needed here is proved in Section 5.

The extremum in the reading guide is over the stated pattern class at fixed positive cycle rank, and uses a symmetric Markov density. The approximation assertions in the abstract specify a fixed probability space and strong convergence of the partition projections to the identity.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
