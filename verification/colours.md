# Proof checks for “Two colours in Sidorenko inequalities for bipartite graphs”

**AI review of v1.0.0** · [Manuscript](../papers/colours/main.tex) · [Reading guide](../papers/colours/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `c55e639faa49fb4cd79ec2bb64108d5bf30af2ca9771aad9750252564e8a2df3`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Definition 1.1, Proposition 2.1 | Checked the two counts after integrating the right labels and the use of a common left type for all colours. The entropy test gives the row-degree geometric mean in the definition. |
| Theorem 1.2 and Section 3 | The three-state perturbation preserves positivity, row sums and positive semidefiniteness. The analysis of the smaller cases includes the two-state restriction, isolated vertices, the two side sizes and the different three-colour minimum. |
| Lemma 4.1 and Theorem 1.3 | Reflection of the circular colours, doubling of letters, the constant eigenvector, permissible changes of colour on a path and the reduction to even lengths were checked separately. |
| Proposition 5.1 and the positive part of Theorem 1.4 | The trace norm controls integration against a bounded pair marginal. The trace-norm bound uses the product of the squares of the two centred Schatten norms. Theorem 1.4 classifies the pairs of exponents for the stated implication. It does not assert that both norms must tend to zero for the lower bound to hold. The range for the extension singles out the red exponent. |
| Sections 6–8 and the converse to Theorem 1.4 | Checked the two observations of a shared input, the incidence construction, the common choice of permutations, the two spectra, the integration of proper edge subgraphs and the passage to symmetric regular loopless hosts. The extra factor for the larger pattern is treated only where required. |

## Changes and limits

The cycle comparison specializes a trace criterion of [Garbe and Wei](https://arxiv.org/abs/2605.02314v2), Theorem 2.8. The paper includes the argument in the present setting. [Coregliano](https://www.ias.edu/sites/default/files/Co22.pdf), Definition 6.1 and Lemmas 6.2–6.3, supplies the context for right-uniform colouring. Only actual vertex multiplicities are used.

The abstract and reading guide require bounded nonnegative kernels for the colour inequality. Signed kernels would change the minimum order. For a three-leaf star with its centre on the right, let the kernel depend only on the right variable, taking values $-5$ and $3$ with probabilities $1/4$ and $3/4$. Each row then has mean one. All three edges share the right label, so the count is the integral of the cube, $(-125+3\cdot27)/4=-11$.

The simultaneous proper-subgraph limit refers to the seven-vertex graph. The nine-vertex threshold is given for $2\le p\le4$, with additional negative examples for $p,r>4$. The case $p>4$, $r\le4$ is not classified here.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
