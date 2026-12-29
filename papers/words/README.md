# Prescribing traces of matrix words with transposes

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/words.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Nonempty matrix words outside the cyclic squares can be assigned arbitrary real traces simultaneously, subject to equality on equivalent classes. For a nonempty finite list, the sum of the lengths of the distinct classes suffices as the dimension.

## Which words can be prescribed?

Use real square matrices. Letters are paired by transpose, and a letter fixed by the pairing represents a symmetric matrix. The trace is the ordinary sum of diagonal entries. The two restrictions are easy to test.

1. Cyclic shifts and reversal with every letter transposed have the same trace. Merge such words before prescribing values.
2. A word that reads $uu^*$ after cyclic shift has nonnegative trace. Exclude these classes if every real assignment is to be possible.

Theorem 1.1 proves sufficiency for nonempty words. A single fixed letter is allowed. With no constraints one may use dimension one. Theorem 1.2 gives a separate sign test in dimension $n$ for a linear combination whose highest remaining degree is $n>0$ and contains no cyclic square.

## Two ways to use the proof

Section 2 starts from the one-word criterion of [Garbe and Wei](https://arxiv.org/abs/2605.02314v2). It constructs zeros one at a time. Direct sums add traces and tensor products multiply them. This gives a short existence proof.

Sections 3–4 obtain a dimension bound without that criterion. Local reflection counts order the words. A weighted circle suppresses the contributions to earlier words. A contraction then gives the required traces exactly. The matrices need not be positive, stochastic or integral. Minimal dimension is left open.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
