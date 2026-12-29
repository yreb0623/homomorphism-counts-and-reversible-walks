# Two colours in Sidorenko inequalities for bipartite graphs

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/colours.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Assign a bounded nonnegative kernel to each colour and give all edges at each right vertex the same colour. With two colours the first failure of the colour-Sidorenko inequality has seven vertices. The paper identifies the pattern and gives a sharp spectral criterion there for pairs of finite bistochastic kernels.

## The seven vertices

The left vertices are $x,y,z$. On the right, two red vertices have neighbourhoods $\{x,y\}$ and $\{y,z\}$, and two blue vertices have neighbourhoods $\{x,y\}$ and $\{x,z\}$. Each right vertex uses its own independent label, with the same kernel for its colour. This is a theta graph with path lengths $2,2,4$.

For a graph with $m>0$ edges, let $m_i$ be the number of edges of each colour $i$ actually used and $d_i(x)$ the row integral of its bounded nonnegative measurable kernel. The left probability space is common to the colours, and the right spaces may differ. An edgeless graph passes by convention. The proposed lower bound is $(\int\prod_i d_i(x)^{m_i/m}\,d\mu)^m$. It is one for bistochastic kernels. Even two strictly positive symmetric positive semidefinite Markov densities arbitrarily close to one on three points can give a count below one.

## Three questions with different answers

- At most two colours give just this minimum failure up to side-preserving isomorphism and colour exchange. With three colours a six-cycle already fails.
- Testing all permitted two-colour assignments on all bipartite subdivisions characterizes forests. Requiring a single colour on each replacement path gives exactly graphs whose simple cycles are all triangles. Allowing at least three colours restores the forest criterion even under that restriction.
- For paired finite bistochastic kernels with centred Schatten norms tending to zero at exponents $p,r\ge2$, the seven-vertex lower limit is universally at least one exactly when $1/p+1/r\ge1/2$. Theorem 1.4 treats a more limited range for the nine-vertex extension.

Both kernels can vary independently. In particular, failure gives no counterexample to the ordinary single-kernel inequality.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
