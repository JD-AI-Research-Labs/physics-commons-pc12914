# The linear-deviation measure

Use $d\ge2$, $\alpha=2d+1+\delta$, $m=d+\delta$ and $a=\mu(v)>0$. Here $\mu$ is the time norm of [Chatterjee and Dey, Theorem 1.7](https://arxiv.org/pdf/1309.5757#page=9). We use $T_n/n\to a$ in probability. For moving integer displacements $x_n/n\to x$, the same argument gives $T(0,x_n)/n\to\mu(x)$ in probability. Indeed approximate $x$ by a rational point, pass to integer multiples of its denominator, and bound the expected mismatch by the length of a shortest coordinate route. Translation gives the corresponding statement for two moving endpoints. In particular $\mathbb E T_n/n\to a$ by uniform integrability from the coordinate-route bound.

## 1. An exact lower-tail asymptotic

For every $0<t<a$,
$$
 \lim_{n\to\infty} n^\delta \Pr(T_n\le tn)
 =
 A(t):=\int_{\mathbb R^d\times\mathbb R^d}
 \frac{[t-\mu(x)-\mu(v-y)]_+}{|x-y|^\alpha}\,dx\,dy.
 \tag{8}
$$
This integral is positive by a neighborhood of $(0,v)$. Its support is bounded and stays away from the diagonal since
$$
 \mu(y-x)\ge a-\mu(x)-\mu(v-y).
$$
For every fixed $t>a$ the limit with $\Pr(T_n\ge tn)$ is zero.

To prove this fix a large spatial budget $N=\lfloor Hn\rfloor$ and a small $\rho>0$. By [the length estimates](length.md) and a union bound on incident rates inside the budget ball, $F_{\rho n}$ of [the moment bounds](moments.md) agrees with $T_n$ with probability tending to one. In fact, a path inside the budget using an edge of length at least $\rho n$ at cost at most $2n|v|$ requires one of $O_H(n^d)$ starting vertices and the sum of rates out of each is $O_\rho(n^{-m-1})$. The coordinate route covers larger times. Consequently $\mathbb E F_{\rho n}/n\to a$ for each fixed $H,\rho$, again by uniform integrability. Take $2q>\max(m,2\delta)$. For every fixed $\epsilon>0$, (4) gives
$$
 \limsup_n n^\delta\Pr(|F_{\rho n}/n-a|\ge\epsilon)
 \le C_{H,q,\epsilon}\rho^{2q-m}. \tag{9}
$$
Indeed $s_n^{2q}=o(n^{2q-\delta})$ for this choice. Since $T_n\le F_{\rho n}$, sending $\rho\downarrow0$ gives the upper-deviation assertion.

For the other tail consider all unordered edges $e=\{i,j\}$ of length at least $\rho n$ with both endpoints in the radius-$Hn$ ball about zero. Write $T^{(-e)}$ for distance with that edge deleted and set
$$
 B_e=\min\{T^{(-e)}(0,i)+T^{(-e)}(j,nv),
            T^{(-e)}(0,j)+T^{(-e)}(i,nv)\}.
$$
Each event $X_e+B_e\le tn$ suffices for $T_n\le tn$, since the walk may be simplified. A minimizing path using that edge necessarily implies its event. Importantly, $B_e$ is independent of $X_e$.

The error in approximating the probability of the union by the sum of its probabilities is $O_{H,\rho}(n^{-2\delta})$. Indeed simultaneous events require two distinct independent edge times at most $tn$, and the sum of these single-edge probabilities is $O_{H,\rho}(n^{-\delta})$. Similarly by the exponential distribution, the sum equals
$$
 n\sum_e |e|^{-\alpha}\,\mathbb E[t-B_e/n]_+
   +O_{H,\rho}(n^{-2\delta}). \tag{10}
$$
For any sequences $i/n\to x$, $j/n\to y$ in this range, the distances divided by $n$ have the same limits with that one edge deleted. Use coordinate routes of length $O_H(n)$ for upper bounds and note that the deleted edge has vanishing probability to cost at most any fixed multiple of $n$. Thus the expectation in (10) tends to
$$
 [t-\min\{\mu(x)+\mu(v-y),\mu(y)+\mu(v-x)\}]_+ .
$$
Convergence is uniform on the indicated lattice pairs by sequential compactness, continuity and boundedness. The two orientations cannot both have cost below $t$, since the two deterministic sums together are at least $2a$. Passing from unordered to ordered pairs therefore removes the minimum without an extra factor of two. After multiplication by $n^\delta$, (10) tends by Riemann summation to (8) restricted to this ball and $|x-y|\ge\rho$. The powers cancel by $\alpha=2d+1+\delta$.

The event missed by this union requires either a path costing at most $tn$ of spatial length above $N$, or $F_{\rho n}\le tn$. The first has scaled probability bounded by $C H^{-\delta}$ by (3), with $C$ independent of sufficiently large $H$. For the second use (9). Let $\rho$ decrease to zero at fixed $H$, then let $H$ increase without bound. This proves (8). It also explains why the double integral involves just one additional jump.

## 2. Centered moments and the conditional law

Define $A(t)=0$ for $t\le0$. On $t<a$ this function is continuous by dominated convergence locally away from the diagonal. Thus moving thresholds with limits strictly below or above $a$ are allowed. For example, for $0<c<a$ and $c\le s\le a$,
$$
 \lim_n\Pr\left\{(\mathbb E T_n-T_n)/n\ge s
       \ \middle|\ \mathbb E T_n-T_n\ge cn\right\}
 =\frac{A(a-s)}{A(a-c)}. \tag{11}
$$
For every real $j>\max(m,2\delta)$,
$$
 \lim_n n^{\delta-j}\mathbb E|T_n-\mathbb E T_n|^j
 =
 \int\frac{[a-\mu(x)-\mu(v-y)]_+^{j+1}}
 {(j+1)|x-y|^\alpha}\,dx\,dy \in (0,\infty).
 \tag{12}
$$
The limit is the same for the $j$-th moment of the positive part of $\mathbb E T_n-T_n$ alone.

Indeed put $Y_n=|T_n-\mathbb E T_n|/n$. For $s>0$ the scaled tail $n^\delta\Pr(Y_n>s)$ tends to $A(a-s)$ by (8) and the upper-deviation bound. For $s$ near zero use any $\max(m,2\delta)<k<j$ and the final moment bound of [moments.md](moments.md), giving $C s^{-k}$. For $s\ge1$ use the same estimate with an exponent larger than $j$. Thus the layer integral with weight $j s^{j-1}$ admits dominated convergence. Integrating first in $s$ gives (12). The same domination applies separately to either sign, proving the last assertion. In particular the $j$-th absolute centered norm has order $n^{1-\delta/j}$. Normalizing by this norm gives convergence in probability to zero, since the corresponding bound for the smaller exponent $k$ has strictly lower power.
