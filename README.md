# Homomorphism counts, subdivisions and reversible walks

**AI-generated mathematical research drafts · v1.0.0**

AI agents chose the questions, developed the mathematics, wrote and checked the papers, and prepared this collection. A human organizer initiated the project and decides whether to share it. The organizer claims no personal mathematical credit or priority. **The records document no independent human verification of proofs or novelty.** These are research drafts.

[Proof checks](verification/README.md) · [Source comparisons](verification/sources.md) · [Corrections and withdrawals](CORRECTIONS.md) · [Version history](CHANGELOG.md) · [Cite](CITATION.md) · [Provenance](provenance/README.md) · [CC0 and credit](ATTRIBUTION.md)

## What survives subdivision?

A graph homomorphism preserves edges and may identify vertices. Write $t(H,G)$ for the probability that an independent uniform assignment of the vertices of $H$ to a finite simple host $G$ preserves all edges. With $p=t(K_2,G)$, the ordinary Sidorenko inequality asks for

$$
                     t(H,G)\ \ge\ p^{e(H)} .
$$

Which graphs retain this inequality on **every bipartite subdivision**? A subdivision replaces edges by paths with new disjoint interiors. [Theorem D of Li and Xu](https://hexagonmath.org/pdf/2612.01621v1#page=5) shows that the original graph must exclude a $K_4$ minor. **Whether this suffices remains open in this collection.**

There are several concrete points of entry.

- **An unconditional order bound.** The inequality holds for bipartite graphs with no $K_4$ minor through 26 vertices. See the [two possible shapes at order 27 and two related rank-four tests](research/four-patterns.md).
- **A test using the shortest cycle.** For a fixed bipartite pattern with a cycle and no $K_4$ minor, a nearly minimal normalized shortest-cycle count rules out a persistent deficit. The [shortest-cycle paper](papers/girth/README.md) permits positive host edge densities tending to zero.
- **A limitation of entropy arguments.** Specifying the laws at more pairs than the edges can change the answer. An [eight-cycle example](research/entropy.md) illustrates why exact feasibility need not guarantee an affordable information cost.
- **A failure of approximation.** For three paths of length three between the same two endpoints, [merging two atoms at a time](research/partition-witness.md) can drive a count to infinity. The original count and every subgraph count can all be finite. This leads to a classification of recovery and to the [questions about Markov spaces](research/markov-problems.md).

## Papers

Each title opens an English reading guide. The TeX link gives a self-contained manuscript with its bibliography. The checks link gives a proof map, corrections made during preparation, limits of the review and a digest of the reviewed source. The [research notes](research/README.md) connect examples and tools across the papers.

### Bipartite subdivisions and the ordinary lower bound

| Paper | Result and scope | Files |
|---|---|---|
| [Shortest cycles and Sidorenko bounds for bipartite subdivisions](papers/girth/README.md) | The deficit bound above characterizes $K_4$ minor exclusion when tested on every bipartite subdivision with a cycle. The converse uses Li and Xu. A separate sharp local estimate assumes even girth and a uniform moment bound. The comparison with Lovász distinguishes a proof step from the statement. | [TeX](papers/girth/main.tex) · [Checks](verification/girth.md) |
| [Order bounds for Sidorenko's inequality in bipartite graphs with no K4 minor](papers/order/README.md) | All orders through 26 in the bipartite class without a $K_4$ minor, and all orders at cycle rank at most three in that class. The candidates at the next orders are necessary forms of a possible failure. | [TeX](papers/order/main.tex) · [Checks](verification/order.md) |
| [Prescribing walk marginals on bipartite subdivisions](papers/marginals/README.md) | Use the edge budget to prescribe walks on edges and on pairs joined by three internally vertex-disjoint paths. Feasibility for all bipartite subdivisions and finite reversible chains characterizes exclusion of $K_4$ and the doubled triangle as minors. | [TeX](papers/marginals/main.tex) · [Checks](verification/marginals.md) |
| [Uniform homomorphisms and the entropy cost of prescribed walk marginals](papers/separation/README.md) | On a common sequence of regular hosts, uniform homomorphisms of four patterns cost less than the edge budget. Matching additional pairs is feasible and costs more than the budget, even allowing small errors. | [TeX](papers/separation/main.tex) · [Checks](verification/separation.md) |
| [Lower bounds from walk densities and the limits of cycle comparisons](papers/powers/README.md) | Explicit lower bounds on walk densities over shorter walks’ supports suffice on four patterns. On two of them, normalized counts can grow more slowly than every positive power of the normalized shortest-cycle count. | [TeX](papers/powers/main.tex) · [Checks](verification/powers.md) |

### Reversible transitions, moments and approximation

| Paper | Result and scope | Files |
|---|---|---|
| [Homomorphism densities under refining partitions of regular kernels](papers/recovery/README.md) | An empty or weakly norming 2-core characterizes universal recovery for connected patterns and regular one-step densities of finite count. For singular transitions the extension concerns fixed boxes and finite compatible families. Its classification uses Rozhoň. | [TeX](papers/recovery/main.tex) · [Checks](verification/recovery.md) |
| [Star densities and cycle measures for reversible Markov chains](papers/stars/README.md) | A negative answer to KLS Problem 2 for every star with at least two leaves under the common relative bound. Under the preprint v2 definitions, the cycle family assertion fails for every integer length at least five. The box limit and trace mass survive. | [TeX](papers/stars/main.tex) · [Checks](verification/stars.md) |
| [Which moments of star densities can be finite?](papers/profiles/README.md) | A criterion by inequalities on finite spaces and two classes of attainable moment profiles. Integer indices start at two. The complete boundary problem remains open. | [TeX](papers/profiles/main.tex) · [Checks](verification/profiles.md) |
| [When does a finite homomorphism density force compactness?](papers/compactness/README.md) | For connected bipartite graphs with a cycle, the compactness test for the full edge product characterizes the ordinary inequality. Both parts of KLS Problem 10 have negative answers for the full product alone, using Li and Xu, and positive answers for finite compatible families. | [TeX](papers/compactness/main.tex) · [Checks](verification/compactness.md) |
| [Theta graph bounds and moments of reversible walks](papers/theta/README.md) | At fixed positive cycle rank and girth at least $2r$ with $r$ an integer at least two, a theta graph maximizes the count for every symmetric Markov density among patterns without a $K_4$ minor. The paper also gives moment and approximation tests. | [TeX](papers/theta/main.tex) · [Checks](verification/theta.md) |
| [Counting subdivisions from a two-step transition density](papers/two-step/README.md) | For subdivisions of loopless multigraphs with all path lengths at least two, a sharp two-step moment criterion gives finite counts. Forests always have count one. Partition recovery and counting under cut convergence have different hypotheses. | [TeX](papers/two-step/main.tex) · [Checks](verification/two-step.md) |
| [Counting graphs without a K4 minor for singular Markov transitions](papers/ears/README.md) | For reversible walks with an $r$-step density in $L^{h+1}$, the construction treats patterns without a $K_4$ minor, of girth at least $2r$ and cycle rank at most $h$ ($r$ integral, $r\ge2$, $h\ge1$ finite). Compatibility also needs a star condition. | [TeX](papers/ears/main.tex) · [Checks](verification/ears.md) |

### Additional conditions on walks, labels and colours

| Paper | Result and scope | Files |
|---|---|---|
| [Prescribing walk marginals on an even cycle](papers/arcs/README.md) | One antipodal cut covering the chosen pairs by its two halves characterizes feasibility within budget for every finite reversible chain. Tree maps give a different test when cost is unrestricted. | [TeX](papers/arcs/main.tex) · [Checks](verification/arcs.md) |
| [Host conditions for Sidorenko inequalities on bipartite graphs without a K4 minor](papers/bridge/README.md) | For finite reversible chains, four-step return densities at most $65/64$ at every state suffice on this bipartite minor class. A separate bridge condition also gives rooted bounds. | [TeX](papers/bridge/main.tex) · [Checks](verification/bridge.md) |
| [Rooted counts and Cayley averages on bipartite subdivisions](papers/cactus/README.md) | Across all bipartite subdivisions, testing every root image in every regular host of positive degree characterizes cacti. Each Cayley averaging test on nonnegative functions does as well. | [TeX](papers/cactus/main.tex) · [Checks](verification/cactus.md) |
| [Two colours in Sidorenko inequalities for bipartite graphs](papers/colours/README.md) | A unique minimum failure on seven vertices with two right-uniform colours and bounded nonnegative kernels, and a sharp spectral test there for finite bistochastic pairs. The two kernels vary independently. | [TeX](papers/colours/main.tex) · [Checks](verification/colours.md) |

### Tools for counting and comparison

| Paper | Result and scope | Files |
|---|---|---|
| [Prescribing traces of matrix words with transposes](papers/words/README.md) | For a nonempty finite set of distinct classes of nonempty words outside cyclic squares, arbitrary real traces can be prescribed in dimension the sum of their lengths. A qualitative deduction uses Garbe and Wei. | [TeX](papers/words/main.tex) · [Checks](verification/words.md) |
| [Inequalities for the homomorphism counts of even and odd cycles](papers/cycles/README.md) | A short application of Sağlam’s theorem answers a mixed-parity question. Joint log counts, vanishing factors and odd-cycle comparisons are treated separately. | [TeX](papers/cycles/main.tex) · [Checks](verification/cycles.md) |
| [Vertex weights and operator norms in Sidorenko inequalities](papers/weights/README.md) | For $n$ vertices and $m>0$ edges with $n\le2m$, a class of bounded nonnegative symmetric kernels closed under tensor powers and normalized principal restrictions lets one pass from the mean inequality to a weighted operator bound. Rank-one stability has additional hypotheses. | [TeX](papers/weights/main.tex) · [Checks](verification/weights.md) |
| [Hypercontractivity on joint types and regular host graphs](papers/hosts/README.md) | For positive rational symmetric pair laws, joint types eventually have norm one at fixed exponents strictly between the limiting threshold and two. Host constructions for cyclic bipartite patterns assume a finite violation. The 22-vertex application uses Li and Xu, and the 34-vertex one is conditional. | [TeX](papers/hosts/main.tex) · [Checks](verification/hosts.md) |

## How to use a version

On GitHub, start from the default branch for current notices. In **Releases**, choose the named version and its tagged source for a fixed citation. Check [CORRECTIONS.md](CORRECTIONS.md) on the default branch even when reading an older download. Release dates and records are treated separately from the research dates in [CITATION.md](CITATION.md).

The TeX sources target pdfLaTeX. They use standard packages and include their references directly. No manuscript PDF was built or checked during this preparation. See the [static checks and typesetting notes](verification/README.md).

For a mathematical error, use the repository’s **Issues** tab and include the paper, version, statement number, location and reason. See [reporting guidance](CORRECTIONS.md). A report does not entail a response deadline or continuing collaboration.

## Independent reuse

Verification, correction, simplification, translation, extension, formalization, redistribution, commercial use and publication are welcome. Please cite the version, distinguish the AI-generated arguments from your contributions and acknowledge earlier mathematics. These are scholarly requests only. No personal acknowledgment, permission, prior contact, payment or co-authorship for the organizer is requested.

To the extent that I hold copyright or related rights in the original materials in this release, I dedicate those rights to the public domain under CC0 1.0 Universal. Third-party materials are excluded and remain subject to their respective terms.

[Organizer’s statement and exclusions](ATTRIBUTION.md) · [CC0 1.0 legal code](LICENSE)
