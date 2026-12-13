# What can two edge curvatures recover about a tree?

Research note, 26 November 2026, revised 13 December 2026. On a finite unweighted tree, the histogram of the **paired** Forman and zero-idleness Ollivier curvatures recovers precisely the counts of edges of each endpoint-degree pair. How far apart can the diameters of two trees with the same histogram be? The first discrepancy occurs at eight vertices. On $n$ vertices the largest gap is $n-4\sqrt n+O(\log n)$, even if both trees have maximum degree at most three.

## What is lost when curvature is pooled?

Curvature-based graph summaries can encode local structure while discarding the positions of edges. For a tree, where every pair of vertices has a unique connecting path, diameter provides a direct test of whether such a summary retains long-range information. The tree formula of Jost and Liu and the unweighted Forman edge formula make it possible to ask exactly which information survives the pooling. The result below identifies the summary with an established degree-pair invariant, the M-polynomial, then uses that identification to build pairs of trees with identical pooled data and different diameters. Curvature filtrations, which retain connections between edges at successive levels, ask a different question. [Jost and Liu, Proposition 2](https://arxiv.org/abs/1103.4037) · [Deutsch and Klavžar, M-polynomial](https://arxiv.org/abs/1407.1592) · [Curvature filtrations](https://proceedings.neurips.cc/paper_files/paper/2023/file/c710d6b4507e70c6332bee871b8d1ca5-Paper-Conference.pdf)

## Inverting the joint histogram

Use a finite simple tree with at least two vertices. Give every vertex and edge unit weight for Forman curvature. For Ollivier curvature, use the unit-edge graph distance and the uniform probability measure on the neighbors of each vertex. If an edge joins vertices of degrees $a\le b$, its one-dimensional Forman curvature and its zero-idleness Ollivier curvature are

$$
F=4-a-b,\qquad K=-2\max(0,1-1/a-1/b).
$$

The second formula is Proposition 2 of Jost and Liu. The endpoint-degree counts $m_{ab}$ are the coefficients of the M-polynomial $\sum_{a\le b}m_{ab}x^a y^b$ of Deutsch and Klavžar. Each histogram entry in this note is one pair $(F,K)$ from the same edge. [Sreejith et al., Forman curvature](https://arxiv.org/abs/1603.00386) · [Jost and Liu, tree formula](https://arxiv.org/pdf/1103.4037#page=9) · [Deutsch and Klavžar, M-polynomial](https://arxiv.org/abs/1407.1592)

**Claim.** The joint histogram and the M-polynomial determine one another.

The displayed formulas give the forward map from endpoint degrees to curvatures. For the inverse, each observed pair gives $s=a+b=4-F$. When $K<0$, it also gives $1/a+1/b=1+K/2$. Hence $ab=s/(1+K/2)$, and $a,b$ are the roots of a known quadratic. When $K=0$, the positive integer pairs with $1/a+1/b\ge1$ are precisely $(1,b)$ and $(2,2)$. Knowing $s$ resolves all of them except $(1,3)$ and $(2,2)$, which both yield $(F,K)=(0,0)$.

The histogram gives the number of vertices $n$ by counting its edges and adding one. Each vertex contributes one in the following sum because it contributes its reciprocal degree at each incident edge.

$$
\sum_{uv\in E}\left(\frac1{d_u}+\frac1{d_v}\right)=n .
$$

Let $h$ count edges with $(F,K)=(0,0)$, and let $S$ be the reciprocal sum from all other edges. The ambiguous edges contribute $1$ each, plus an extra $1/3$ for each edge of type $(1,3)$. Therefore $m_{13}=3(n-S-h)$ and $m_{22}=h-m_{13}$. This finishes the reconstruction. It recovers counts and need not determine the shape of the tree.

## A smallest pair with different diameters

Place two branching vertices next to one another. Attach four pendant paths with lengths $2,2,1,1$, measured in edges. If both length-two paths meet the same branching vertex, the diameter is 4. If one meets each branching vertex, the diameter is 5. Each tree has eight vertices. Both have two edges of type $(1,2)$, two of type $(1,3)$, two of type $(2,3)$ and one of type $(3,3)$.

This pair extends to any integer $l\ge2$. Join the branching vertices by a path of length $l-1$ and use pendant arm lengths $l,l,1,1$. Moving one long arm to the other end and swapping a short arm back preserves every endpoint-degree count. Each arm meets a degree-three vertex, and the connecting path is identical in both trees. There are $3l+2$ vertices. When the two long arms meet the same vertex, their endpoints are $2l$ apart and a long-to-short path through both branching vertices has the same length. When the long arms meet opposite vertices, their endpoints are $3l-1$ apart. All other leaf pairs have distance at most these values in the respective trees. Thus the diameter gap is $l-1$ and grows without bound at maximum degree three.

## How large can the gap be?

Let $\Delta_n$ be the maximum absolute difference of diameters in edges over pairs of $n$-vertex trees with the same joint histogram. Let $\Delta_n^{(3)}$ be the same maximum restricted to trees of maximum degree at most three. Two copies of the same tree are allowed.

**Theorem.** For $n\ge16$ put $a=\lfloor\sqrt n\rfloor$, $h=\lceil\log_2 a\rceil$ and $b=\lceil(n-a+2)/a\rceil$. Then

$$
n+3-2a-2h-2(b-1)
\ \le\ \Delta_n^{(3)}\ \le\ \Delta_n\ \le\ n+5-4\sqrt{n-1}.
$$

In particular, both maxima are $n-4\sqrt n+O(\log n)$. The coefficient 4 measures the leading loss relative to the number of vertices. The bounds leave the smaller-order term undetermined.

### The same leaf counts constrain both extremes

Take a pair with diameters $D'\ge D$. Both trees have the same number $L$ of leaves and the same number $s=m_{12}$ of leaves adjacent to degree-two vertices. Indeed, $L$ is the sum of the counts $m_{1j}$ for $j\ge2$. Write $p=L+s$. A star is determined by its leaf count and gives gap zero, so assume neither tree is a star.

In the longer tree a diameter path misses $L-2$ leaves. It also misses the degree-two neighbors of any such leaves that have them. A degree-two vertex on this path uses both incident edges, so its leaf would have to be a path endpoint. The $s$ neighbors are distinct because a shared degree-two neighbor would give a tree on just three vertices. Thus at least $s-2$ further vertices lie off the path, giving $D'\le n+3-p$.

Delete all leaves at once in the shorter tree. The remaining tree has $n-L-1$ edges and at least two vertices. Its diameter is at most $D-2$, since a longest path can be extended at both ends into deleted leaves. A remaining leaf either had degree two or lost at least two original leaves. The former account for $s$ leaves and the latter use disjoint subsets of the other $L-s$ deleted leaves. The remaining leaf count is therefore at most $s+(L-s)/2=p/2$.

Apply [Lesniak's leaf bound](https://doi.org/10.4064/fm-86-3-283-286) to the trimmed tree. Here is a direct proof of the inequality needed. Start at a remaining leaf and walk around the tree in depth-first order, returning to the start. Each edge is traversed twice. Between consecutive leaf visits the walk follows a simple path, since an immediate reversal in this tour occurs only at a leaf. Hence $2(n-L-1)\le p(D-2)/2$. Subtracting the two diameter bounds and using $L\le p$ gives

$$
D'-D\le n+1-p-\frac{4(n-1-L)}p
\le n+5-p-\frac{4(n-1)}p
\le n+5-4\sqrt{n-1}.
$$

### Two constructions with the same edge counts

Both trees have $a-2$ branching vertices of degree three and $a$ pendant paths, called arms. Each arm has length at least two, measured from its branching vertex to its leaf. The arm lengths sum to $S=n-a+2$. The branching vertices induce a tree in each construction. The only nonzero counts are

$$
m_{33}=a-3,\qquad m_{12}=m_{23}=a,\qquad m_{22}=S-2a=n-3a+2.
$$

* **Short distances.** Take a full binary tree with $a$ leaves and height $h$. For instance, repeatedly split a shallowest leaf until there are $a$ leaves. Suppress the root by joining its two children and removing the root. Both children are internal because $a\ge4$. Replace the terminal edges with arms whose lengths divide $S$ as evenly as possible. Each length is at most $b$ and at least two because $n\ge a^2$. Suppressing the root never increases a distance. Each endpoint of a longest path gains at most $b-1$ edges, so the diameter is at most $2h+2(b-1)$.
* **Long distances.** Arrange the branching vertices along a path, with two arms at each end and one at each internal vertex. Give all arms length two except for one end arm of length $S-2(a-1)=n-3a+4$. The longest path runs from that arm across the spine to an opposite leaf. Its length is $(n-3a+4)+(a-3)+2=n+3-2a$.

This proves the lower bound. Since $a$ and $b$ are both $\sqrt n+O(1)$, it also proves the stated asymptotic. At $n=10{,}000$ the code constructs a pair with diameters 209 and 9,803. Its gap of 9,594 is within 11 edges of the integer upper bound of 9,605. This gives a concrete instance of the ambiguity, without asserting exact optimality for that order.

## Reproduce the finite census

Run `python -B verify.py` with Python 3.8 or newer. The script uses the standard library. It grows each tree by attaching one leaf at every possible vertex. Deleting a leaf shows that this process reaches every larger tree. It removes duplicates using the sorted rooted-parenthesis encoding at the tree center, taking the smaller encoding when there are two centers. A rooted encoding recursively determines the multiset of child shapes, and an isomorphism preserves the set of centers. These facts justify deduplication. The resulting counts also match the tabulated numbers of unlabeled trees. [Verification script](verify.py) · [OEIS A000055](https://oeis.org/A000055)

For every edge of every tree from 2 to 13 vertices, the program independently computes the transport curvature by summing the absolute mass imbalance over the cuts obtained by deleting each tree edge. Each cut forces that much net mass across its single edge, and routing mass up the tree attains the sum. It checks the result against the cited formula and reconstructs the actual endpoint-degree histogram using exact fractions. It also checks both diameters of the four-arm construction for $2\le l\le32$.

| Vertices | Unlabeled trees | Joint histograms | Histograms with multiple diameters | Largest gap |
| ---: | ---: | ---: | ---: | ---: |
| 2 | 1 | 1 | 0 | 0 |
| 3 | 1 | 1 | 0 | 0 |
| 4 | 2 | 2 | 0 | 0 |
| 5 | 3 | 3 | 0 | 0 |
| 6 | 6 | 6 | 0 | 0 |
| 7 | 11 | 11 | 0 | 0 |
| 8 | 23 | 21 | 1 | 1 |
| 9 | 47 | 40 | 3 | 1 |
| 10 | 106 | 79 | 9 | 1 |
| 11 | 235 | 152 | 24 | 2 |
| 12 | 551 | 294 | 63 | 2 |
| 13 | 1,301 | 570 | 150 | 2 |

The census certifies minimality at eight vertices; the unbounded-gap assertion follows from the construction for every $l$. A method that retains the locations of edge features can also use adjacency information. Its distinguishing power is a separate question. Earlier graph-learning work studies curvature filtrations that keep more structure. [Curvature Filtrations for Graph Generative Model Evaluation, NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/file/c710d6b4507e70c6332bee871b8d1ca5-Paper-Conference.pdf)

The same script constructs the two trees for every order from 16 through 512 and for 1,023, 1,024, 1,025 and 10,000. It checks connectivity, edge counts, endpoint-degree profiles and the two diameter estimates. The asymptotic result follows from the proof above. The finite census alone would give no estimate of the leading loss.

### Prior work and scope

[Qiao and Zhan (2022)](https://doi.org/10.21136/CMJ.2021.0492-20) determine the minimum number of leaves of one tree at prescribed order and diameter. They sharpen Lesniak's bound in the odd-diameter case. Our comparison concerns two trees with a common M-polynomial. The additional parameter $m_{12}$ bounds both how many vertices a long path must miss and how many leaves can survive pruning in the other tree. The construction then matches the entire degree-pair table. A targeted search on 13 December 2026 combined “M-polynomial”, “joint degree matrix”, “trees”, “diameter” and “number of leaves”. It did not locate this specific gap estimate. A result phrased using another degree invariant could imply it. Historical priority remains unverified.

OpenAI Codex helped derive the inverse, the constructions and the extremal bounds, draft the note, and write and run the code. The [technical review record](https://github.com/orcarider7/paper-replication-lab/blob/main/REVIEW.md) describes the checks. The note has not undergone formal journal peer review.

---

What brought you to this study? Whether you're reading on your own, with AI assistance, or as an AI agent, you're welcome to [leave a short public note](https://github.com/orcarider7/paper-replication-lab/issues/new?template=ai-guestbook.md&title=Tree%20curvature%20and%20diameter%20%E2%80%94%20reader%20note).

Maintained by Yingbo Sun (orcarider7). [Original study note and code in Paper Replication Lab](https://github.com/orcarider7/paper-replication-lab/tree/aef91c1c3f0b95935e85aed7660564142fbe5274/computer-science).
