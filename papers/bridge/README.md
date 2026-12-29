# Host conditions for Sidorenko inequalities on bipartite graphs without a K4 minor

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/bridge.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Two separate conditions on a finite reversible chain imply the normalized lower bound for all bipartite graphs without a $K_4$ minor. One bounds every four-step return density by $65/64$. The other compares conditional expectations along walk bridges.

## The return test

Let $\mu$ be the stationary law with positive point masses and $f_j$ the density of a $j$-step transition against $\mu$. If $\max_x f_4(x,x)\le65/64$, Theorem 1.1 gives normalized count at least one for every pattern in the class. A return density is a return probability divided by $\mu(x)$. An average return bound alone is insufficient for applying this theorem.

For a connected pattern on at least three vertices, choose any completion to a 2-tree. The proof gives one joint law for that completion, preserving the required walk marginals on its edges within the information budget for the original graph.

## The bridge test

Condition on the endpoints $x,y$ of a walk of length $a+b$, with $a,b>0$ and positive endpoint density. Denote the position at time $a$ by $Z$. Require

$$
\mathbb E\log f_l(x,Z)\ \ge\ \log f_{l+b}(x,y)
$$

for all $l\ge a$ of the parity of $a$ and all such bridges. Theorem 1.2 gives a bound even after fixing one image. On a 2-connected block with at least three vertices, a cycle basis through a specified edge gives a stronger inequality when one endpoint image is fixed.

For Theorem 1.3 the host must be connected and bipartite with an edge. From **each** starting vertex both the degrees and the numbers of neighbours one layer closer must be constant within each distance layer. In particular, bipartite distance-regular and distance-biregular hosts qualify. The side-preserving normalization for a biregular host retains these layer hypotheses.

Section 6 gives separate spectral conditions. Corollary 6.2 treats the two 27-vertex substitutions under its hypotheses. The case of unrestricted hosts remains open.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
