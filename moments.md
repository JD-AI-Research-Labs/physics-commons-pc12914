# Moment bounds that retain the rarity of the longest steps

Use the [length estimates](length.md). Fix $N=\lfloor Hn\rfloor$ with $H$ a large constant as there. Write $F_R$ for passage time from zero to $nv$ restricted to paths of spatial length at most $N$ and individual edge lengths strictly below $R$, $2\le R\le 2N$. Write $F=F_{2N}$. These are finite minima of sums of independent exponential variables. Define
$$
 u_n=n^{d/m},\qquad
 s_n=\begin{cases}
 u_n,&\delta<d,\\
 \sqrt{n\log(2n)},&\delta=d,\\
 \sqrt n,&\delta>d .
 \end{cases}
$$
We will prove
$$
 \operatorname{Var} F_R\le C s_n^2,\qquad
 \mathbb E|F_R-\mathbb E F_R|^{2q}
 \le C_q\big(s_n^{2q}+n^d R^{2q-m}\big)
 \quad(2q>m,\ q\ge1).
 \tag{4}
$$
Constants may depend on $H$. For passages on a full graph without a length budget we will separately control the removal of restrictions.

## 1. An exponential inequality with the actual times

For independent exponentials $X_i$ of arbitrary rates and a finite minimum $f$ of costs of simple paths in those variables,
$$
 \operatorname{Var} f\le C\mathbb E V,\qquad
 \mathbb E|f-\mathbb E f|^{2q}\le C_q\mathbb E V^q,\qquad
 V=\sum_{i\text{ on minimizer}}X_i^2. \tag{5}
$$
Here and below constants are finite and need not be optimal.

For the proof first use one variable of mean one and set $Y=\log X$. Its density is $w(y)=e^y\exp(-e^y)$. For $y\ge0$ the right tail is at most $w(y)$, and for $y\le0$ the left tail is at most $e\,w(y)$. For an absolutely continuous test $h$, integrate the absolute derivative of $(h-h(0))^2$ between 0 and $Y$, and use these tail bounds and Cauchy–Schwarz. This gives
$$
 \mathbb E(h(Y)-h(0))^2
 \le 2e \left(\mathbb E(h(Y)-h(0))^2\right)^{1/2}
            \left(\mathbb E h'(Y)^2\right)^{1/2}.
$$
The application has all required moments. Thus the variance bound with derivative in $X$ has weight $4e^2 X^2$, unchanged by rescaling to any rate. Tensorize by the variance inequality for independent coordinates (or reveal one coordinate at a time and use conditional Jensen on each martingale difference). The derivative of the finite minimum is the indicator of using the edge, off a null set. This gives the first inequality.

For $Z=f-\mathbb E f$ apply the same bound to $|Z|^q$, $q>1$. With $U=\|Z\|_{2q}$ and $W=\|V^{1/2}\|_{2q}$ this gives
$$
 U^{2q}\le \|Z\|_q^{2q}+4e^2 q^2 U^{2q-2}W^2 .
$$
For $q\le2$ use $\|Z\|_q\le 2eW$. For $q>2$ interpolate between $\|Z\|_2\le2eW$ and $U$, with strictly positive weight on the former. Dividing by $U^{2q}$ when nonzero gives $U\le C_q W$. This proves (5).

## 2. Contributions along the minimizing path

Let $V$ be as in (5) for $F_R$. Group edges by **time**, $t\le X_e<2t$, $t=1,2,4,\dots$. The contribution from times below one is at most $N$.

First consider an edge in this time band of spatial length at least $t/8$. The sum of the probabilities for such edges out of any site is at most
$$
 C t\sum_{k\ge t/8,\ k\ge1} k^{d-1-\alpha}\le C t^{-m}.
$$
There can be none for $t>8R$. By (2), the $L^q$ norm of the number used is at most
$$
 C_q
 \begin{cases}
 n t^{-m/d},& t\le u_n,\\
 (n^d t^{-m})^{1/q},&t>u_n .
 \end{cases} \tag{6}
$$
The harmless fixed factors in the crossover can be absorbed in $C_q$.

Now consider slower edges of length less than $t/8$. At the starting site $x$ of such a traversal there exists a $y$ at distance less than $t/8$ with a specified shortest coordinate path from $x$ to $y$ costing at least $t$. Indeed, otherwise replacing the edge by that path, and erasing loops, would improve the minimum. The spatial budget is preserved and all unit edges are allowed. Mark sites having this property. By the rate-one exponential moment at parameter $1/2$ and a union bound, the marking probability is at most $C e^{-c t}$. These marks depend only on unit edges in the radius-$t$ neighborhood. On a simple path with $k$ distinct marked starts one can greedily choose at least $k/(Ct^d)$ mutually separated by more than $2t+2$. Apply the vertex version of (2) to this selection. The $L^q$ norm of the number of these slower traversals is at most $C_q t^d n e^{-c_q t}$, using $a^{d/q}\le a^{1/q}=N^{1/q}p^{1/(dq)}$ for $a=Np^{1/d}<1$ in (2). Their squared-time total has norm $O_q(n)$ by summing $4t^2$ times this bound.

Combining the two cases gives
$$
 \|V\|_q\le C_q\left(
 n + n\sum_{t\le u_n} t^{2-m/d}
 + n^{d/q}\sum_{u_n<t\le 8R} t^{2-m/q}
 \right)
$$
with dyadic sums. The first two terms are $O(s_n^2)$. At $q=1$ the last sum also contributes $O(s_n^2)$ since $m>2$. When $2q>m$ it contributes at most $C_q(n^d R^{2q-m})^{1/q}$. This proves (4).

## 3. Restoring all paths

Write $T_n=T(0,nv)$. On the event $F\ne T_n$, of probability $O(n^{-\delta})$ by (3), the difference is bounded by the coordinate-route time. That time is at most $2n|v|$ except on an event with exponentially small contribution to every fixed moment. Hence
$$
 \mathbb E |F-T_n|^j\le C_j n^{j-\delta}\qquad(j\ge1).
$$
In particular $\operatorname{Var} T_n\le C s_n^2$, since $n^{2-\delta}\le s_n^2$ for $d\ge2$.

For $0<\delta<d$ we also have the tail bound
$$
 \Pr(|T_n-\mathbb E T_n|>t)\le C n^d t^{-m},
 \qquad u_n\le t\le n. \tag{7}
$$
Indeed, the unrestricted-in-edge-size minimizer under budget $N$ uses some edge of spatial length at least $t$ with probability at most $C n^d t^{-m}$. For each of its possible starts inside the budget ball, sum the probabilities that an edge of length $k\ge t$ costs at most $8k$, or that the specified coordinate route costs more than $8k$. This gives the bound by summing rates in the first case and exponential tails in the second. Thus $F_t$ and $T_n$ coincide except with probability at most $C n^d t^{-m}+O(n^{-\delta})$, using (3). For $t\ge C_0 u_n$ with $C_0$ large this is below $1/4$. The two variance bounds and Chebyshev then give $|\mathbb E F_t-\mathbb E T_n|\le C u_n$ by intersecting the equality event with two events of probability at least $3/4$. For sufficiently large multiples of $u_n$ use (4) with $2q>m$ and Markov at $t/2$ to conclude (7). For bounded multiples enlarge $C$.

Finally for every $j>\max(m,2\delta)$ the $j$-th absolute centered moment of $T_n$ is $O(n^{j-\delta})$ by (4) and the difference estimate. For $0<\delta<d$ we will use the stronger information (7) to identify its leading coefficient.
