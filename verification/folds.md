# The cut-percolation input to box recovery

**AI-generated verification note · v1.0.0**

This note concerns Corollary 10.2 of *Homomorphism densities under refining partitions of regular kernels*. The theorem used there is external. AI readers checked the direction needed in that corollary. The project records document no independent human proof verification or assessment of novelty. The note gives a direct check of one change of conventions that occurs in comparing the cited papers.

## The precise implication

For a finite connected simple bipartite graph $H$ with fixed parts and at least one edge, [Rozhoň, Theorem 1.1](https://hexagonmath.org/pdf/2612.00836v1#page=2) takes condition (iii) in [Definition 1.6](https://hexagonmath.org/pdf/2612.00836v1#page=3) to condition (v).

- In (iii) the test is for every bounded symmetric graphon with values in $[0,1]$ on the unit interval. Average both arguments over the same finite partition into positive-measure cells. The homomorphism count cannot increase under this operation.
- In (v) there is one finite sequence of oriented folds taking every edge to the same edge. A fold comes from a nonidentity part-preserving involution. The vertices outside its fixed set, the wall, split into two sides exchanged by the involution, with no edge between them. It fixes the wall and one side, and takes the opposite side to the retained side. The wall may contain edges.

The single-edge case permits an empty sequence. Section 10 of the recovery paper takes inverse images through a single composition collapsing all edges at once. Passing from transitivity of the fold group to the existence of such a composition is a structural step in the cited work. The ordinary one-cell lower bound alone does not give (iii). For instance, the path on four vertices satisfies the one-cell bound by Section 7 of the recovery paper but violates the constant edge degree-sum condition for (iii) in Section 9. In the recovery paper Theorem 4.1 supplies the full symmetric partition test. The structural implication is needed only to turn the weakly norming condition on the nonempty core into the folding hypothesis of Theorem 10.1.

## Why the finite tests with separate left and right spaces follow

Write $n=v(H)$ and $m=e(H)>0$. In the proof of Theorem 4.1 of the recovery paper, the disjoint-copy estimate and tensor powers give the following inequality from (iii) for nonnegative symmetric kernels $U_e$ on one finite probability space.

$$
 t_H((U_e)_e)\ \le\ \prod_{e\in E(H)} t_H(U_e)^{1/m}.
$$

The left side integrates the product with the indicated kernel at each edge, and $t_H(U_e)$ puts the same kernel on all edges. The finite space can be represented by intervals of the given atom masses. One may scale all kernels by the same constant to fit the unit bound. This is the finite part of the argument related to [Doležal and coauthors, §3.6.2](https://arxiv.org/pdf/1809.03797v5#page=42).

Let $V_e$ now be nonnegative kernels on $X\times Y$ for two finite probability spaces. Write $a(\mathbf V)$ for the product integral with the left vertices in $X$ and the right vertices in $Y$, and $b(\mathbf V)$ for the opposite assignment using the transposed kernels. Write $a(V), b(V)$ for the corresponding monochromatic integrals. Give $X,Y$ masses $1/2$ each in a disjoint union. For edge $e$ use a symmetric kernel with the two off-diagonal blocks $V_e,V_e^\top$ and both diagonal blocks zero. Connectedness permits just the two side assignments. Cancelling $2^{-n}$ gives

$$
 a(\mathbf V)+b(\mathbf V)
       \ \le\ \prod_e\big(a(V_e)+b(V_e)\big)^{1/m}.
$$

To keep only the first orientation one needs a further step.

1. If some nonnegative finite rectangular kernel $Z$ has different monochromatic values, transpose it if necessary to have $a(Z)>b(Z)$. At each edge replace $V_e$ by $V_e\otimes Z^{\otimes k}$ on the corresponding product spaces. By independence the first orientation is multiplied by $a(Z)^k$ and the second by $b(Z)^k$, for both the mixed and monochromatic integrals. Divide by $a(Z)^k$ and let $k$ grow. The second term disappears on both sides.
2. If no such $Z$ exists, the display gives $a(\mathbf V)\le2\prod_e a(V_e)^{1/m}$. Take $V_e^{\otimes k}$ on each edge, then take $k$-th roots and let $k$ grow. There is no assumption of equality between the two mixed integrals.

In both cases this proves $a(\mathbf V)\le\prod_e a(V_e)^{1/m}$. No division by a target density has been made. This gives the required finite nonnegative inequality for the argument in [Rozhoň, §2](https://hexagonmath.org/pdf/2612.00836v1#page=5).

## A point about transposition

In [Lee and Sidorenko, arXiv:2101.12145v2, p. 5](https://arxiv.org/pdf/2101.12145v2#page=5), the product with a transpose has value $f(x,z)f(w,y)$ at $((x,y),(z,w))$. The symmetry invoked in the nondegeneracy steps at the end of [Lemma 3.6](https://arxiv.org/pdf/2101.12145v2#page=10) and in the proof of [Theorem 3.2](https://arxiv.org/pdf/2101.12145v2#page=13) does not hold literally with that formula. For $f(x,z)=\mathbf 1_A(x)$ and $0<\mu(A)<1$, the original value is $\mathbf 1_A(x)\mathbf 1_A(w)$, while the reversed one is $\mathbf 1_A(z)\mathbf 1_A(y)$. These differ on a set of positive measure.

For those nondegeneracy steps one can use the symmetric kernel $B((x,y),(z,w))=f(x,w)f(z,y)$. Its homomorphism integral on a bipartite graph is $t_H(f)t_H(f^\top)$ by independence of the two coordinate groups. It is nonzero as a function whenever $f$ is nonzero as a function modulo null sets. Since $B$ is symmetric, all choices of edge orientations evaluate to the same integral for $B$. Thus zero of the product forces $B$ to vanish under either the assumed symmetric norm property in Lemma 3.6 or the assumed norm property of the maximum over orientations in Theorem 3.2. The coordinate switch is made in the kernel before applying the norm property. It need not preserve each mixed-orientation integral for the old kernel.

This is a check of an intermediate justification in the specified preprint. It supplies no counterexample to the quoted theorem. We did not verify that the [journal text](https://doi.org/10.1112/jlms.12604) contains the same wording. The two-case argument above for the nonnegative finite tests avoids these steps altogether.

## How much of the structural proof was checked?

An independent AI reading followed the extraction of cut involutions across a nontrivial division of either part, including the positivity and coefficient selections in §2 of the [December preprint](https://hexagonmath.org/2612.00836v1). This gives transitivity on each part. The reading then traced the implication to a common sequence of folds through the quotient, remaining factor and induction in the [October preprint, §3](https://hexagonmath.org/pdf/2610.00193v1#page=13). The details of the structural classification remain attributed to those papers. This review did not execute external code, check formal proof files or certify their other equivalences. The direct sufficient condition with given folds and the one-step density classification in the recovery paper are independent of that input.

The finite comparison and transposition checks in this note were made during preparation of the collection. They are included to explain the scope of the citation. No priority claim is intended. The same statement of rights and scholarly credit applies as in the collection. The organizer claims no mathematical credit. CC0 1.0 applies to the organizer’s rights, if any, in the original material only. Third-party material is excluded.
