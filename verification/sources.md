# Which editions support which claims?

**AI source checks for v1.0.0 · 28 December 2026 UTC** · [Review method](README.md) · [Collection](../README.md) · [Corrections](../CORRECTIONS.md)

This is a guide to the comparisons most sensitive to definitions, earlier results or the version available. The individual papers give their own references. The records document no independent human verification of proofs or priority. Searching for a correction and finding none in the checked sources does not establish that none exists.

## Markov spaces

The reference for theorem, equation and problem numbers is the **complete preprint** of Kunszenti-Kovács, Lovász and Szegedy (KLS), [arXiv:2206.04493v2, 10 November 2023](https://arxiv.org/pdf/2206.04493v2). The [journal record](https://doi.org/10.1016/j.aim.2023.109414) is for *Advances in Mathematics* 437 (2024), 109414. We could check [publisher excerpts](https://www.sciencedirect.com/science/article/abs/pii/S0001870823005571), including the introductory theorem statements. The [institutional copy](https://real.mtak.hu/191162/1/2206.04493v2.pdf) has the preprint v2 identifier. We did not verify the later journal text in full. The [Crossref record](https://api.crossref.org/works/10.1016/j.aim.2023.109414) and searches for errata did not resolve that limitation.

| Location in v2 | What was checked | Scope of the conclusion |
|---|---|---|
| pp. 8, 10–14, in particular (3) and (9) | The introductory separation covers the full graph. Equation (9) applies to arbitrary subsets with the stated separation. The text following (3) specifies product measures on disjoint unions. We assign mass one to the unique labelling of the empty graph in accordance with that convention. | We state the measure rules explicitly. Vertex and edge normalizations alone are not a substitute for the disjoint-union convention. We do not assume that the journal's later definitions can be inferred from its opening formula. |
| pp. 10–14 and 30–32 | The notation for finite measures occurs on p. 10, extended derivatives on p. 11, and disintegration for sigma-finite measures on pp. 13–14. Theorem 5.3 and Corollary 5.4 give the edge product. Lemma 5.5 starts on p. 32. | [Compactness, §4](../papers/compactness/README.md) states both readings of Problem 10. [Recovery, §8](../papers/recovery/README.md) uses the row estimate and a separate sharpness example. |
| p. 39, §6.1, and p. 59, Example 6.20 | Conditional on the common centre the leaves are independent. Averaging it out makes the agreement probability of two leaves $1/(n-1)$ in coordinate $n$. | The finite-prefix and boundedness assertions fail for two or more leaves. All finite moments and dominated approximation survive. A different example is needed for Problem 2. See [the three constructions](../research/stars-and-cycles.md). |
| pp. 46–50, Lemmas 6.9, 6.11 and 6.12, (61) | A limit for a fixed partition need not control the approximation of each moving function. A sign-coordinate example tests the general assertion at the first moment. A separate example tests the two-leaf density. | [Stars, Remark 2.5 and Proposition 2.6](../papers/stars/main.tex) distinguish the endpoint reading of Lemma 6.12 from the integer range at least two used elsewhere. |
| pp. 9–10, 36 and 54–55 | Reversing the two parts can require a density whose existence is lost at a first-moment endpoint. | [Stars, Remark 5.1](../papers/stars/main.tex) concerns the reading that includes the indicated orientation with indices one and two. [Singular transitions, Lemma 5.1](../papers/ears/main.tex) proves the needed comparison on complete bipartite graphs directly for indices at least two. |
| p. 10, Theorem 1.5, p. 36, Remark 5.13, pp. 60–62, Theorems 7.1 and 7.5 | The step after Theorem 7.5 needs a two-step square-integrable density, equivalent to the fourth Schatten condition. A higher Schatten index alone does not imply this. An induced path of two edges already requires absolute continuity of its endpoint law. | Under (9), [Stars, Theorem 1.3](../papers/stars/main.tex) contradicts the family assertion for every integer $k\ge5$. The box limit and scalar trace result survive. The journal comparison is conditional on the same induced-subgraph requirement. |
| pp. 62–64, Problems 2–7, 10 and 16 | The star exponent, profile, partition supremum, finite family, ordinary integral and limit on boxes have separate quantifiers. | See the [problem index](../research/markov-problems.md). The profile constructions treat integer indices at least two. |

[Schachermayer’s 1986 construction, §3](https://www.mat.univie.ac.at/~schachermayer/pubs/preprnts/30.pdf#page=13) already exhibits the underlying sign convolution. The cycle example takes square roots of the individual biases so that two steps reproduce that type of convolution. This is a particular Markov square root. No general theorem about positive square roots of transitions is used.

## A local counting statement

The comparison in [Shortest cycles, §4](../papers/girth/main.tex) concerns [Lovász, *Electronic Journal of Combinatorics* 18 (2011), P127](https://www.combinatorics.org/ojs/index.php/eljc/article/view/v18i1p127), specifically [Theorem 5.2, p. 20](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v18i1p127/pdf/#page=20), with the class of kernels and cut norm on pp. 4–5. The [earlier preprint](https://arxiv.org/pdf/1004.3026v1#page=18) uses different numbering and thresholds. Two claims need different evidence.

1. **The error estimate in the proof.** The weak regularity and counting estimates in [Borgs and coauthors, Lemma 3.3, Corollary 3.4 and Theorem 3.7(a)](https://renyi.hu/~sos/2008_Convergent_sequences_of_dense_graphs_I.pdf#page=16) include norm or height dependence. The [two-block example](../research/proof-tools.md) tests the asserted absolute counting error even for arbitrary equipartitions of bounded size. It satisfies the lower bound.
2. **The implication itself.** With the input from Li and Xu described below, take their $24$-edge pattern. Choose $\epsilon$ strictly below both $2^{-193}$ and half the limiting deficit. Fix $\delta=2^{-64/\epsilon^2}$ next. Eventually the cut difference is at most both $2^{-193}$ and $\delta^2$, making every required large-rectangle estimate hold at once. The count still falls below $1-\epsilon$. This uses boundedness of each individual kernel. No contradiction to the height-restricted Theorem 4.1 or to Corollary 5.3 is asserted.

A sufficient replacement with a different threshold is [Theorem 1.2 of the draft](../papers/girth/main.tex), under a uniform high finite moment bound and even girth. The qualitative classification and local forcing were reported in [Fox and Wei’s published abstract](https://collaborate.princeton.edu/en/publications/on-the-local-approach-to-sidorenkos-conjecture/). We also checked [Král’ and coauthors, v7, p. 8, Theorem 8 and the preceding definition](https://arxiv.org/pdf/2006.09422v7#page=8). The full [2017 publication](https://doi.org/10.1016/j.endm.2017.06.074) was unavailable for a complete quantitative comparison. No claim of improvement over every estimate in that article is made.

## External inputs and nearby constructions

| Source and location | Use in the collection | What is independent |
|---|---|---|
| [Li, arXiv:2612.09732v1, Lemma 5.3 (10), p. 21](https://arxiv.org/pdf/2612.09732v1#page=21) | The reciprocal walk comparison includes degree factors in the general case. The hypotheses of the separate local-density estimate (11) are different. | The drafts derive the versions they need and track the next endpoint laws, a deletion cost or several weights jointly. |
| [Li and Xu, Hexagon 2612.01621v1, Theorems B and D, pp. 3–5 and §10.2](https://hexagonmath.org/pdf/2612.01621v1#page=3) | The converse for the shortest-cycle test uses the same sequence for a strict deficit, all proper edge-subgraph limits and the uniform long-walk limit, for fixed lengths $3d,4d,5d$. The host sequence may change with $d$. A finite violation for $d=1$ gives [the full-product application](../papers/compactness/README.md) and a separate one-partition comparison. Theorem A and Corollary 1.1 give the [22-vertex application](../papers/hosts/README.md). | The forward stability bound, the general compactness equivalence, the three-atom example and the type and regularization theorems have separate proofs. The preprint statements and the steps needed in the scaled case were examined. There was no execution of external formalizations or blanket certification of all results. |
| [Rozhoň, Hexagon 2612.00836v1, pp. 2–4](https://hexagonmath.org/pdf/2612.00836v1#page=2) | In [Recovery, Corollary 10.2](../papers/recovery/main.tex), Theorem 1.1 takes condition (iii), the symmetric step inequality, to condition (v), collapse by folds. The classification is an external theorem. See the [note on its precise use and a transposition issue in earlier literature](folds.md). | The density case, necessity for the finite-family case and sufficiency with given folds are proved directly. |
| [Koch, Hexagon 2612.08764v1, p. 13, reference 3](https://hexagonmath.org/pdf/2612.08764v1#page=13) and [Le, preliminary v1, §1, (1.1)–(1.2)](https://doi.org/10.5281/zenodo.25264258) | The located 17-vertex, 20-edge graph is a subdivision of the triangular prism. Shortening the paths and contracting one triangle gives a $K_4$ minor. | [Order bounds, §9](../papers/order/main.tex) uses only the graph definition for this comparison. The proof of the proposed violation is not an input. |
| [Garbe and Wei, v2, Theorems 2.4, 2.7 and 2.8](https://arxiv.org/pdf/2605.02314v2#page=6) | The one-word result gives short qualitative arguments. Positive semidefinite substitutions are a separate case used for comparison on coloured cycles. | The explicit dimension bound in [Matrix words](../papers/words/README.md) and the sign constructions used for walk marginals have direct proofs. |
| [Sağlam, Theorem 1.3](https://arxiv.org/pdf/1808.06717v1#page=3) and [Blekherman and coauthors, v2, Problem 6](https://arxiv.org/pdf/2506.12151v2#page=16) | The cross-parity inequality is a short substitution into a known weighted walk result. | [Cycle counts](../papers/cycles/README.md) includes the walk proof, treats zero factors and supplies the joint count and orbit arguments. |
| [Braverman and coauthors, v2, Theorem 3.10](https://arxiv.org/pdf/2110.10725v2#page=21) and [Conlon, Lee and Sidorenko, Theorem 1.1](https://www.its.caltech.edu/~dconlon/ExtremalSidorenko.pdf#page=2) with [correction](https://doi.org/10.1093/imrn/rnae131) | Two-function comparison and the extremal power improvement alone have precedents. | [Joint types](../papers/hosts/README.md) treats the exact norm near constants separately and gives regularity, girth, size and a centred norm bound together. |

## Fixed versions for arXiv links

Some bibliography links open an arXiv record without a version suffix. That page can change. For those links, the following table gives the specific editions used in the checks. The short names link to the corresponding paper guides. For a reference carrying a version in its own link, use that version.

| Fixed edition | Papers with a general record link |
|---|---|
| [0805.4300v1](https://arxiv.org/abs/0805.4300v1) | [arcs](../papers/arcs/README.md) |
| [0811.3574v1](https://arxiv.org/abs/0811.3574v1) | [marginals](../papers/marginals/README.md) |
| [1001.3679v1](https://arxiv.org/abs/1001.3679v1) | [words](../papers/words/README.md) |
| [1107.1153v1](https://arxiv.org/abs/1107.1153v1) | [arcs](../papers/arcs/README.md), [cactus](../papers/cactus/README.md) |
| [1207.3410v1](https://arxiv.org/abs/1207.3410v1) | [compactness](../papers/compactness/README.md) |
| [1304.2905v3](https://arxiv.org/abs/1304.2905v3) | [bridge](../papers/bridge/README.md) |
| [1304.6133v1](https://arxiv.org/abs/1304.6133v1) | [hosts](../papers/hosts/README.md) |
| [1311.1538v1](https://arxiv.org/abs/1311.1538v1) | [words](../papers/words/README.md) |
| [1406.6738v3](https://arxiv.org/abs/1406.6738v3) | [arcs](../papers/arcs/README.md) |
| [1504.00858v1](https://arxiv.org/abs/1504.00858v1) | [marginals](../papers/marginals/README.md), [separation](../papers/separation/README.md), [compactness](../papers/compactness/README.md), [arcs](../papers/arcs/README.md), [colours](../papers/colours/README.md), [cycles](../papers/cycles/README.md), [weights](../papers/weights/README.md), [hosts](../papers/hosts/README.md) |
| [1510.06533v2](https://arxiv.org/abs/1510.06533v2) | [arcs](../papers/arcs/README.md) |
| [1702.06260v3](https://arxiv.org/abs/1702.06260v3) | [hosts](../papers/hosts/README.md) |
| [1805.02238v1](https://arxiv.org/abs/1805.02238v1) | [bridge](../papers/bridge/README.md) |
| [1808.06717v1](https://arxiv.org/abs/1808.06717v1) | [cycles](../papers/cycles/README.md) |
| [2006.09422v7](https://arxiv.org/abs/2006.09422v7) | [girth](../papers/girth/README.md) |
| [2102.00668v5](https://arxiv.org/abs/2102.00668v5) | [hosts](../papers/hosts/README.md) |
| [2110.10725v2](https://arxiv.org/abs/2110.10725v2) | [hosts](../papers/hosts/README.md) |
| [2406.12418v1](https://arxiv.org/abs/2406.12418v1) | [weights](../papers/weights/README.md) |
| [2408.03491v2](https://arxiv.org/abs/2408.03491v2) | [cactus](../papers/cactus/README.md) |
| [2606.15368v1](https://arxiv.org/abs/2606.15368v1) | [cactus](../papers/cactus/README.md) |
| [math/0312022v3](https://arxiv.org/abs/math/0312022v3) | [arcs](../papers/arcs/README.md) |

The bibliographies give authors, titles and source identifiers. Some author manuscripts do not include a revision date. For the OpenAI preprint cited in the [common-host paper](separation.md), the [PDF at a fixed repository commit](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/A-counterexample-to-Sidorenkos-conjecture-September-23-2026/paper.pdf) is dated 23 September 2026. Its SHA-256 digest is `0c0d7b5eb1ed43c00ed2f60d2347b7d5511bad2218efe12c28fd9968ee549b0f`. Searches included publishers, preprints, author and institutional pages, references, indexed citing works and recent records on Hexagon and Zenodo. Indexing delays and inaccessible texts leave gaps. These checks cannot establish the absence of other solutions, corrections or equivalent formulations.

[Checks by paper](README.md) · [Research notes](../research/README.md) · [Provenance](../provenance/README.md) · [Rights and credit](../ATTRIBUTION.md)
