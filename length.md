# Counting fast edges on paths with a length budget

Use the [model and notation](README.md). Write $|z|=|z|_1$, $\delta=\alpha-2d-1>0$, $m=d+\delta$. Thus $\alpha=d+1+m$. Write $X_e$ for the independent exponential passage times of rates $|e|^{-\alpha}$, with $|e|$ the lattice distance between the endpoints. By spatial length we mean the **sum** of these distances along a path. Unqualified costs are sums of passage times. Constants may depend on $d,\alpha$ and the fixed nonzero integer vector $v$.

We may restrict the graph to edges of length below a deterministic cutoff larger than one, or delete one specified edge longer than one. The bounds here are uniform under such restrictions. Minima between fixed sites exist and are almost surely unique. The total rate out of any site is at most $\Lambda=\sum_{z\ne0}|z|^{-\alpha}<\infty$. The expected number of simple paths of $k$ edges from any prescribed site costing at most $t$ is at most $(\Lambda t)^k/k!$, by integrating over a time simplex. Summing over $k$ gives finiteness of the path count almost surely, and distinct simple paths with given endpoints have distinct costs almost surely.

## 1. Counting selected edges

Consider simple paths starting at zero of spatial length at most $N\ge1$. Suppose the edges are marked independently with sum of incident marking probabilities at each vertex at most $p$. For the maximum $K$ of the number of marked edges used by any such path,
$$
 \Pr(K\ge k)\le (C p (N/k)^d)^k,\qquad 1\le k\le N. \tag{1}
$$
Indeed, the ordered starting sites $z_i$ of the first $k$ chosen traversals obey $\sum_i |z_i-z_{i-1}|\le N$ with $z_0=0$. Multiplying by $\exp(k-(k/N)\sum_i|z_i-z_{i-1}|)$ and summing bounds the number of lists by $(C(N/k)^d)^k$. For each list first multiply probabilities for distinct unordered edges, then relax the distinctness restriction in the numerical sum, giving $p^k$. This order permits paths selected using the environment.

Consequently, for every fixed $q\ge1$, with $a=N p^{1/d}$,
$$
 \mathbb E K^q\le C_q(a^q+a^d). \tag{2a}
$$
We will use the sharper split
$$
 \|K\|_q\le C_q
 \begin{cases}
 a,&a\ge1,\\
 a^{d/q},&a<1 .
 \end{cases} \tag{2}
$$
For $k>C'a$ the right side of (1) is at most $2^{-k}$. For $a<1$ extract $a^d$ from (1) and sum the remaining superexponential tail. The same proof applies to visits to marked vertices if the tested distinct vertices are required to be mutually separated by a given distance and their marking events are independent for such lists. In that case $p$ bounds one vertex probability.

## 2. Unusually cheap long paths

There are constants $b>0,C$ such that
$$
 \Pr\{\exists\text{ simple path from zero of spatial length at least }N
                 \text{ and cost at most } b N\}\le C N^{-\delta}.
 \tag{3}
$$
In fact, when all edges of that path are required to have length below $\rho N$, the upper bound can be taken to be $o(N^{-\delta})$ for **every sufficiently small fixed** $\rho>0$.

Here are details. First bound paths of lengths in $[L,2L]$, with $L$ large. In dyadic bands $r\le |e|<2r$ for $1\le r\le 2L$ mark edges of cost at most $b' |e|$. The sum of their probabilities out of one point is at most $C b' r^{-m}$ by summing rates. For a path in the range with cost at most $b'L/2$, the marked edges carry at least $L/2$ of its length. Fix $\eta=\delta/(2d)$, choose $c_0>0$ sufficiently small and put
$$
 k_r=\left\lceil c_0(L/r)\left(r^{-\eta}+\sqrt{r/L}\right)\right\rceil .
$$
Some band has at least $k_r$ marked traversals, since the total possible length with fewer than these counts is bounded by $2c_0 L\sum_r (r^{-\eta}+\sqrt{r/L})< L/2$. Apply (1) with budget $2L$ and take $b'$ small after choosing $c_0$. The bound for any such band is at most
$$
 (C b' c_0^{-d}r^{-\delta+d\eta})^{k_r}
 \le (r^{-\delta/2}/2)^{k_r}.
$$
For $r\le\sqrt L$, $k_r\ge c_0 L^{1/4}$, which gives a negligible sum. For $\sqrt L< r\le\rho_0 L$, choose $\rho_0$ so small that $c_0/\sqrt{\rho_0}>8$. Then the sum is $O(L^{-2\delta}\log L)$. Finally for $r>\rho_0 L$ simply use (1) with $k=1$ to get $O(L^{-\delta})$ over these boundedly many bands. They are absent under the cutoff $\rho N$ if $L\ge N$ and $\rho\le\rho_0$. Sum over $L=2^j N$, $j\ge0$, with $b=b'/2$. This proves both estimates.

## 3. Restrictions on the minimizing path

Let $G_n$ be any of the graphs in the introduction to this file, in particular the full graph. The direct nearest-neighbor coordinate route from zero to $nv$ has cost given by the sum of $n|v|$ rate-one exponentials. Its chance of exceeding $2n|v|$ is exponentially small. Choose a fixed $H>2|v|/b+2|v|$. By (3), a minimizing path in $G_n$ has spatial length at most $Hn$ except with probability $O(n^{-\delta})$. With edge lengths restricted to $<\rho n$ for sufficiently small fixed $\rho$ this probability of failure is $o(n^{-\delta})$.

The same counting bound gives a convenient large-jump estimate. A path from zero up to the **first** step of length at least $R$ has a tail vertex somewhere in a box of radius $Hn$ if its spatial length before that step is at most $Hn$. The chance of even one edge of length at least $R$ incident to this box with cost at most $C n$ is at most
$$
 C_H n^{d+1}R^{-m-1}.
$$
These estimates do not require any shape theorem with an error rate.
