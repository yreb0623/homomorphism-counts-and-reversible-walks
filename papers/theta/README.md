# Theta graph bounds and moments of reversible walks

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/theta.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

Fix integers $r\ge2$ and $b\ge1$. Among finite simple graphs with no $K_4$ minor, cycle rank $b$ and girth at least $2r$, a theta graph of $b+1$ paths of length $r$ maximizes the homomorphism density for every symmetric Markov density. Its count is a moment of an endpoint density.

## An upper bound

Let $W$ be a symmetric Markov density with respect to a probability measure $\mu$. Write $f_r$ for the density of the endpoints of a stationary $r$-step walk relative to $\mu^2$. Take integers $r\ge2$ and $b\ge1$. If a finite simple graph $H$ has no $K_4$ minor, cycle rank $b$ and girth at least $2r$, then

$$
 t(H,W)\ \le\ \int f_r^{b+1}\,d\mu^2 .
$$

The graph of $b+1$ paths of length $r$ sharing only their two endpoints gives equality. Bipartiteness and connectedness are optional. This bound leaves the lower-bound problem open.

## When one moment is enough

For real $2\le p<\infty$, the least one-step exponent $q\ge2$ guaranteeing $f_r\in L^p$ satisfies $2(q-1)^j=p$ for $r=2j$, and $q(q-1)^j=p$ for $r=2j+1$. Norm continuity holds at the threshold.

Consider reversible transitions on one fixed probability space. In the first test the $r$-step density $f_r$ belongs to $L^p$. Average the transition on finite partitions whose projections tend strongly to the identity, then take $r$ steps and test for convergence to $f_r$ in $L^p$. In the second test assume the $r$-step densities $f_{r,n}$ and $f_r$ all belong to $L^p$. Starting with weak operator convergence and convergence of the $p$-th moment, ask for strong operator convergence and $L^p$ convergence of the densities. Theorem 1.3 shows that each test succeeds universally exactly for $p=2$, or for two steps and integral $p$. These tests permit singular one-step transitions.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
