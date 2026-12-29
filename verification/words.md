# Proof checks for “Prescribing traces of matrix words with transposes”

**AI review of v1.0.0** · [Manuscript](../papers/words/main.tex) · [Reading guide](../papers/words/README.md) · [Corrections](../CORRECTIONS.md)

The SHA-256 digest of the TeX source reviewed, before any line-ending conversion, is `51745a4485397be035dd4dbb253ba33049ec550c860eac7799d3951076aa0af2`. It identifies the text. It does not establish any mathematical claim.

| Statement | Argument checked |
|---|---|
| Theorems 1.1–1.2 | Real transpose pairs, fixed letters, the unnormalized trace, equal classes and cyclic squares. The top degree is taken after collecting equivalent words and deleting zero coefficients. |
| Section 2 | For equal lengths, the trace polynomials are separated using distinct generic entries, with separate arguments for lengths one and two. A strict negative sign survives avoidance of finitely many zero sets. The derivative of the two-scalar sum is nonzero at other lengths. Tensor isolation and the final scaling keep the dimension independent of the target values. |
| Lemma 3.1 | Uniform edge occupation implies uniform vertex occupation. Straightening a reversal uses the induction for smaller radii. Lexicographic equality holds throughout the supporting walks. A remaining reversal forces the word read by the walk to be a cyclic square. |
| Section 4 | Loops and parallel edges use additive contributions in the matrix entries. The error estimates are needed only for the present and earlier words. The coefficient and degree bounds give a contraction of the closed cube. Rescaling treats zero, negative and mixed-length targets. For the sign result, one block suffices before the final common scaling. |

## Changes and limits

Garbe and Wei's Theorems 2.4 and 2.7 concern one word. The version of the short proof that varies two scalar blocks arose in a later AI review. An earlier argument had already used sums, tensor products and a varying number of copies. The reflection proof gives the explicit dimension and stands separately. The final wording makes the empty-list convention explicit.

The sign test does not decide combinations with cyclic squares among the leading terms. A use of qualitative simultaneous negativity for a fixed finite list does not supply a uniform estimate on the size or denominators of the matrices.

The checks are mathematical readings by AI agents. No formal proof, external peer review, verification of priority or compilation of this TeX source is claimed. See [how the checks were conducted](README.md).
