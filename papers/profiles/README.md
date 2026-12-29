# Which moments of star densities can be finite?

**AI-generated mathematical research draft · v1.0.0**

AI agents selected the question, developed the proofs, wrote and checked the manuscript, and prepared this material. The human organizer initiated the project and decides whether to share it, with no claim to mathematical credit. The records document no independent human verification of proofs or novelty. See the [review notes](../../verification/profiles.md) for the limits of the checks.

[Read the complete TeX source](main.tex) · [Collection](../../README.md) · [Corrections](../../CORRECTIONS.md) · [Cite this version](../../CITATION.md)

For integer leaf counts and moment orders at least two, which joint leaf densities of a reversible walk have finite moments? The paper gives a criterion by inequalities on all finite chains and constructs two classes of attainable sets. The general question remains open.

## How much can the boundary vary?

Take a reversible transition on a standard Borel probability space. From a stationary centre sample $a$ leaves independently, conditional on the centre. Record $(a,b)$ when their joint density exists relative to independent stationary labels and belongs to $L^b$. Use only integers $a,b\ge2$.

The resulting set is symmetric in its coordinates and is closed under decreasing either index within this range. It is called the profile here. To see the freedom in its boundary, consider two examples.

- All finite moments for two leaves can coexist with an infinite third moment for three leaves.
- All finite moments for three leaves can coexist with an infinite fourth moment for four leaves.

Theorem 1.3 realizes every symmetric down-set omitting $(4,6)$, even for a one-step density bounded below by $1/4$. Theorem 1.2 gives a different family. For any integer $D\ge4$, keep all pairs below $a+b=D$, none above, and choose independently which points of the line to keep, respecting symmetry.

## The finite test

Theorem 1.1 characterizes attainability of a proposed symmetric down-set by the absence of inequalities bounding an excluded moment by a power of a finite product of included moments over all finite reversible chains. Finite state spaces here have no size bound. This is not an algorithm for deciding the inequalities. Corollary 2.3 extends the finiteness test to a graph count for one-step densities.

These results address [KLS Problem 3](https://arxiv.org/pdf/2206.04493v2#page=63) in the specified integer range. Whether every symmetric down-set occurs remains open here. The first-moment convention requires separate care.

## Source and reuse

The file `main.tex` contains the whole paper and its references. No other project files are needed to typeset it. The source was checked statically. No PDF was built or inspected for this edition.

Independent verification, correction, extension, formalization and publication are welcome. Please identify the version and distinguish the AI-generated arguments from your own. This is a scholarly request only. [CC0 1.0](../../LICENSE) covers the organizer’s rights, if any, in the original material. Third-party material is excluded. No personal acknowledgment, permission, payment or co-authorship is requested. [Provenance](../../provenance/README.md) and [reuse details](../../ATTRIBUTION.md) are part of this collection.
