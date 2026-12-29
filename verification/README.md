# How the drafts were checked

**AI review of mathematical research drafts · v1.0.0**

AI agents developed the mathematical arguments and wrote the papers. Different AI readers examined the retained proofs. A human organizer initiated the project and decides whether to share it, without a claim of mathematical authorship. **There is no record of independent human proof verification, external peer review or a human assessment of novelty.** The mathematical checks are deductive readings. The file checks are separate.

[Collection](../README.md) · [Edition-specific source checks](sources.md) · [Corrections](../CORRECTIONS.md) · [Provenance](../provenance/README.md) · [Citation](../CITATION.md)

## How to locate a claim

Select a title below for its verification note. Use the links at the top of that note to read the exact source and the paper guide. The middle column gives starting points. Each individual note also covers the auxiliary statements and dependencies. Numbering is local to each paper. The full SHA-256 digest refers to the bytes of the reviewed TeX source before any line-ending conversion. A matching digest identifies a version and says nothing about the validity of a proof.

| Proof checks by paper | Main places to start | Source |
|---|---|---|
| [Shortest cycles and Sidorenko bounds for bipartite subdivisions](girth.md) | Theorems 1.1–1.2 and Proposition 4.1 | [TeX](../papers/girth/main.tex) |
| [Order bounds for Sidorenko's inequality in bipartite graphs with no K4 minor](order.md) | Theorems 1.2–1.3 and Sections 7–9 | [TeX](../papers/order/main.tex) |
| [Prescribing walk marginals on bipartite subdivisions](marginals.md) | Theorems 1.1–1.2, Proposition 2.1 and Theorem 9.1 | [TeX](../papers/marginals/main.tex) |
| [Uniform homomorphisms and the entropy cost of prescribed walk marginals](separation.md) | Theorem 1.1, Corollary 1.2 and Theorem 10.1 | [TeX](../papers/separation/main.tex) |
| [Lower bounds from walk densities and the limits of cycle comparisons](powers.md) | Theorems 1.1–1.2 and Propositions 2.2, 3.1 and 4.1 | [TeX](../papers/powers/main.tex) |
| [Homomorphism densities under refining partitions of regular kernels](recovery.md) | Theorems 2.1–2.2, 4.1 and 10.1, Corollary 10.2 | [TeX](../papers/recovery/main.tex) |
| [Star densities and cycle measures for reversible Markov chains](stars.md) | Theorems 1.2–1.3 and Proposition 6.2 | [TeX](../papers/stars/main.tex) |
| [Which moments of star densities can be finite?](profiles.md) | Theorems 1.1–1.3 and Corollary 2.3 | [TeX](../papers/profiles/main.tex) |
| [When does a finite homomorphism density force compactness?](compactness.md) | Theorem 1.1, Corollary 4.1 and Proposition 4.2 | [TeX](../papers/compactness/main.tex) |
| [Theta graph bounds and moments of reversible walks](theta.md) | Theorems 1.1–1.3 | [TeX](../papers/theta/main.tex) |
| [Counting subdivisions from a two-step transition density](two-step.md) | Theorems 1.1, 1.3–1.4 and 5.1 | [TeX](../papers/two-step/main.tex) |
| [Counting graphs without a K4 minor for singular Markov transitions](ears.md) | Theorems 1.1–1.3 and Example 5.2 | [TeX](../papers/ears/main.tex) |
| [Prescribing walk marginals on an even cycle](arcs.md) | Theorems 1.2–1.4 and Proposition 3.2 | [TeX](../papers/arcs/main.tex) |
| [Host conditions for Sidorenko inequalities on bipartite graphs without a K4 minor](bridge.md) | Theorems 1.1–1.3 and 6.1, Corollary 6.2 | [TeX](../papers/bridge/main.tex) |
| [Rooted counts and Cayley averages on bipartite subdivisions](cactus.md) | Theorems 1.1–1.3 | [TeX](../papers/cactus/main.tex) |
| [Two colours in Sidorenko inequalities for bipartite graphs](colours.md) | Theorems 1.2–1.4 | [TeX](../papers/colours/main.tex) |
| [Prescribing traces of matrix words with transposes](words.md) | Theorems 1.1–1.2 and Lemma 3.1 | [TeX](../papers/words/main.tex) |
| [Inequalities for the homomorphism counts of even and odd cycles](cycles.md) | Theorems 1.1, 3.1 and 6.1, Proposition 5.1 | [TeX](../papers/cycles/main.tex) |
| [Vertex weights and operator norms in Sidorenko inequalities](weights.md) | Theorems 1.1, 2.1, 3.1, 4.1, 5.1 and 6.1 | [TeX](../papers/weights/main.tex) |
| [Hypercontractivity on joint types and regular host graphs](hosts.md) | Theorems 1.1–1.4 and Section 7 | [TeX](../papers/hosts/main.tex) |

## Review process and its limits

1. The original investigation included checks of individual claims, counterexamples to attempted arguments and revised proof records. A separate AI review then concentrated on selected results and literature. The papers draw on that work. They do not reproduce or certify the entire research archive.
2. In preparing the English version, the editor compared the sources, statements, earlier proofs and suggested changes. For the main challenges to statements in the literature, an additional reader first examined the specified original passages. The comparison then addressed the strongest interpretation that might preserve each original claim.
3. Readers examined manuscripts without the drafting discussion. They tried to construct counterexamples, reconstructed arguments and reported which inputs they had and had not checked. After the initial records were fixed, specific issues were compared with earlier proofs and review material. Changes were assessed with their effects on downstream conclusions.
4. For each retained TeX version, a reader who had neither drafted it nor proposed the relevant revisions examined the complete mathematical argument. The per-paper notes summarize the proof checks and important changes. Some readers saw general background or a short account of the research question and earlier scope in their initial context. A reader sometimes checked several papers in succession. Related AI systems may share systematic blind spots.

An open problem in a paper is a boundary of the result, even when nearby cases were proved. An implication depending on a named preprint requires that input. We did not independently certify every theorem or every computation in outside literature. The [source guide](sources.md) lists the most consequential distinctions. Failure to locate an earlier result is insufficient evidence of priority.

The [supplementary verification note about folding](folds.md) explains the passage from a symmetric partition inequality to separate left and right spaces. It also checks a transposition in an earlier preprint. The note was reviewed against the sources and the recovery paper. Its SHA-256 digest is `77a1fa77b8ace104c425a0449eee1f1b9a1ccabb78860d518196b348b34acbac`.

## Repeated arguments and distinct claims

- The signs and counts of walks use some common arguments in [the even-cycle paper](arcs.md) and [the common-host paper](separation.md). The general dimension estimate in [Matrix words](words.md) has a different purpose from the bounds on denominators in the even-cycle construction.
- The proofs for [theta graphs](theta.md), [host conditions](bridge.md) and [singular transitions](ears.md) share parts of the decomposition of a graph avoiding a minor. Ordinary edge products, disintegrated path measures and compatible induced families have different assumptions.
- The group of four patterns links [order bounds](order.md), [support conditions](powers.md) and [cost separation](separation.md). An order reduction, a sufficient condition on a host and the failure of an extra budget constraint are three different statements.
- The type arguments in [joint types](hosts.md) and [cycle comparisons](powers.md) use different parts of a related spectral proof. The correlation comparison has a prior source. Exact hypercontractivity needs more.

The papers supply the arguments they need from this collection. A companion reference identifies overlap or context. It does not require reading an unpublished appendix elsewhere.

## Source checks and typesetting

Each paper has one TeX file. Static checks cover the source structure, declared commands, packages, labels and references, inline bibliographies, links within this collection, attribution, version indicators and files intended for distribution. They cannot establish that TeX accepts the files, that a formula fits its line, that a hyperlink will remain available or that a proof is correct.

**No PDF of these manuscripts was built or inspected for this edition.** The target is a standard pdfLaTeX installation with the article class, T1 font encoding, geometry, amsmath, amssymb, amsthm and hyperref. Most files also use mathtools. The common-host paper uses lmodern and booktabs. There are no external figure, bibliography or data files to fetch.

For local typesetting, place one source in its own clean directory. After inspecting the source, a reader can run the following command there at least twice, until the references stabilize.

```text
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

Check the log for errors, missing packages, unresolved references, missing glyphs and overfull boxes. Inspect wide displays, tables, the first-page disclosure, references and document properties before distributing a rendered copy. If altering the source, record the new version and distinguish it from the digest above.

[Research notes](../research/README.md) · [Rights and scholarly credit](../ATTRIBUTION.md) · [CC0](../LICENSE)
