# Vertex weights and operator norms in Sidorenko inequalities

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/weights.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

On a class of bounded nonnegative symmetric kernels closed under tensor powers and normalized principal restrictions, a lower bound using the mean yields a bound using an operator norm and a separate bounded nonnegative weight at each vertex. The size condition is $n\le2m$ for $n$ vertices and $m>0$ edges.

## What the equivalence gives

Let $H$ be finite and simple, and let $W$ be a bounded nonnegative symmetric kernel on a probability space. Suppose $t(H,W)\ge(\int W)^m$ throughout the class. Write $s=2m/n$ and $1/p+1/s=1$. For bounded nonnegative vertex weights $w_v$, put $h=(\prod_v w_v)^{1/(2m)}$. Theorem 1.1 gives

$$
\int \prod_v w_v(x_v)\prod_{ij\in E(H)}W(x_i,x_j)\,d\mu^n
\ \ge\ \|T_{hWh}\|_{L^p\to L^s}^{\,m}.
$$

Here $hWh$ has value $h(x)W(x,y)h(y)$. Its bilinear norm uses two possibly different tests. Taking every vertex weight and both tests equal to one recovers the original mean bound. The equivalence concerns validity over a class. The two numerical bounds can differ on a single host.

## Further results

- Section 2 treats bipartite graphs with a specified left and right side. The two restrictions are separate, and each side must have at most $m$ vertices for the stated equivalence with the strong weighted condition.
- Section 3 compares nonnegative positive semidefinite kernels with regular locally dense graphons. It proves the equivalence of goodness and regular-KNRS. Extra-goodness requires goodness and $n\le 2m$, counting isolated vertices.
- Section 4 gives a polynomial construction on finite symmetric groups. For a graphon of positive mean, a single sequence and logarithmic scale serve every fixed pattern of positive density in the starting graphon.
- Section 5 uses a different kernel on each edge of a bipartite graph without isolated vertices. It takes a geometric mean over both orientations. For a Sidorenko pattern, finiteness of the weighted integral implies compactness of the operator for that geometric mean.
- Section 6 retains the bipartite setting without isolated vertices. It assumes $m\ge n$, a quantitative entropy surplus, a positive finite weighted integral and a positive operator norm for the symmetrized geometric mean. The equality characterization in Theorem 6.1 is stated for bounded weights.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
