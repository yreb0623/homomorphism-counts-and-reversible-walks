# Star densities and cycle measures for reversible Markov chains

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/stars.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

One reversible chain has star densities in every finite $L^p$ yet fails dominated almost everywhere approximation for every star with at least two leaves. For another chain, convergence on boxes for cycles of length at least five coexists with failure of the compatible-family requirement in the KLS preprint v2.

## The two tests

* Draw a common centre from stationarity, then draw $d$ leaves independently **conditional on the centre**. The first test concerns the density of the joint leaf law relative to independent stationary labels. Theorem 1.2 answers [KLS Problem 2](https://arxiv.org/pdf/2206.04493v2#page=62) negatively for every $d\ge2$. One chain works for all these $d$, even with an arbitrarily prescribed reset probability strictly between zero and one. Every refining, generating sequence gives convergence in each finite $L^p$. A common bound by a constant times the target, together with almost everywhere convergence, is impossible.
* Fix a cycle length $k\ge4$ and assume the transition belongs to Schatten class $S_k$. Theorem 1.3 constructs the limit on boxes for finite partition projections tending strongly to the identity. Its mass is $\operatorname{Tr}(P^k)$. A normalized decreasing Markov family on all induced subgraphs exists precisely when the two-step law is absolutely continuous with respect to the independent product. One positive semidefinite example belongs to every $S_q$ for $q>4$ but has singular two-step law. Thus the family conclusion of [KLS Theorem 1.5](https://arxiv.org/pdf/2206.04493v2#page=10) fails for every integer $k\ge5$ under the definitions of arXiv v2.

## Where to look

Sections 2 and 3 contrast a rectangle obstruction with an example that admits the relative bound. In particular the product of complete graphs in KLS Example 6.20 has unbounded densities for $d\ge2$ and still admits dominated approximation. Section 2 also treats a separate first-moment failure for actual two-leaf densities.

Sections 4–6 give the box limit, the obstruction on three vertices and the comparison of the two measures. When the family exists its cycle measure is bounded above by the box limit. Equality holds for even lengths and under additional hypotheses for odd lengths. The general odd case remains open here.

The [journal preview](https://www.sciencedirect.com/science/article/abs/pii/S0001870823005571) was available only in part. Applying the family objection to that edition would require the same induced-subgraph condition as in the preprint.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
