# Typical spread, not just rare events

Use the [model](README.md) with $m=d+\delta$. Put
$$
 \gamma=\frac{m+1}{1+\delta}-d
 =\frac{1-(d-1)\delta}{1+\delta}.
$$
For each $\eta>0$ there is $C_\eta$ such that for every interval $I$ and all sufficiently large $n$,
$$
 \Pr(T_n\in I)\le\eta+C_\eta n^{-\gamma}|I|. \tag{13}
$$
This is useful for $\gamma>0$. The argument forces a long jump on the minimizing path by testing a path that has not seen any of the long edges.

## 1. The probability of a long traversal

Fix a small $h>0$ and let $r=h n^{1/(1+\delta)}$. Find the best path using only edges shorter than $r$, revealing just these times. With probability tending to one the following assertions all hold in this restricted environment.

* The path has spatial length at most $Hn$ with $H$ a sufficiently large fixed constant, by [the length estimate](length.md). Its cost is at least $a n/2$ with $a=\mu(v)>0$, by comparison to the full distance.
* For every pair $x,y$ in the radius-$(H+1)n$ ball, the time of a prescribed shortest coordinate path is at most $C(|x-y|+\log n)$, for an absolute-in-$n$ constant $C\ge1$. This follows from the rate-one exponential moment at $1/2$ and a union bound over polynomially many pairs. Only unit edges are consulted. Enlarge $C$ once if necessary.

Thus each step on the restricted minimizing path costs at most $2Cr$ for large $n$, by comparison to its coordinate bypass. Partition the path successively by accumulating cost until the first time at least $10Cr$ has accumulated since the last cut, and discard the unfinished tail. There are at least $c n/r$ full pieces, each costing between $10Cr$ and $12Cr$. At least $c n/(2r)$ have spatial length at most $Kr$ for a sufficiently large fixed $K$, since the total is at most $Hn$. Every two distinct cut sites are at least $9r$ apart for large $n$. Indeed the intervening subpath is minimizing and costs at least $10Cr$, so the coordinate bound gives the claim.

For each of those shorter full pieces with endpoints $x,y$, take all edges joining the radius-$r$ balls at $x,y$. The balls about distinct cut sites are disjoint, and the unordered pair of balls is different for each piece even when two pieces share a cut site. The proposed edge sets are disjoint. All these edges have length between $7r$ and $(K+2)r$, so their times have not been exposed. Each set has total rate at least $c' r^{2d-\alpha}$. A single edge in it of cost at most $Cr$ gives a strict improvement, since its endpoints are accessible from the two cut sites at cost at most $2Cr$ each. The concatenated walk need not be simple.

Conditional on the revealed field on this good event, the probability of no such improvement is at most
$$
 \exp(-c''(n/r)r^{2d+1-\alpha})
 =\exp(-c''h^{-(1+\delta)}).
$$
All constants here are independent of fixed $h$ for large enough $n$. The event that the full minimizing path contains no edge of length at least $r$ requires no improvement. Taking $h$ small makes its probability smaller than any prescribed positive constant for large $n$.

## 2. Passing from long traversals to intervals

Except on an event of probability below $\eta$ for a suitable $h$, the full minimizing path stays inside the radius-$Hn$ ball and uses an edge of length at least $r$. For any fixed such candidate $e$, the infimum over simple paths containing $e$ is $X_e$ plus the infimum of all their remaining costs, which depends only on the other edges. Thus the probability that a minimizing path uses $e$ and $T_n\in I$ is bounded by $|I||e|^{-\alpha}$. Sum over all candidates to obtain
$$
 \Pr(T_n\in I)\le \eta+C n^d |I|\,r^{d-\alpha}
 =\eta+C_h |I|\,n^{-\gamma}.
$$
No conditional independence of edges on a selected path was used.

Every deterministic interval carrying probability at least a fixed $p>0$ therefore has length at least $c_p n^\gamma$, by taking $\eta=p/2$. In particular this applies to the interquartile range and to intervals centered at the mean. It is also a necessary lower bound on the normalization for any tight family with deterministic centering. The variance estimate in [moments.md](moments.md) supplies the corresponding upper order $O(s_n)$ for intervals carrying any fixed fraction less than one, with a choice of center at the mean. Consequently any normalization yielding a nondegenerate weak limit about the mean must be $O(s_n)$ as well, or along a subsequence the limit would be zero.
