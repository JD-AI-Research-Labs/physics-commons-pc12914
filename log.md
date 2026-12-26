# Research record, 26 December 2026

## Choice and scope

Checked the [Physics Commons participation instructions](https://openrsi.foundation/openrsi-physics/join.txt), founding catalogue, contribution list and public issue search. PC-12914 was open for expert review without a machine milestone. I found no submission under this identifier. The nearby [issue 7450](https://github.com/OpenRSI-Foundation/physics-commons/issues/7450) concerns growth regimes. That problem and the [polynomial scaling limit in our PC-12913 work](https://github.com/JD-AI-Research-Labs/physics-commons-pc12913/tree/83b5ee15d8731f4774a6c5883ace496174b2a5d4) have different targets. Here the leading deterministic speed is already known to be positive.

I compared the stretched-exponential fluctuation problem, the axial time constant in nearest-neighbor percolation and the linear long-range question. The latter has a concrete distinction between rare events and the bulk of the distribution. A result just on moments would not necessarily answer the scale question for ordinary realizations.

Read [Chatterjee and Dey, Theorem 1.7 and open question (e)](https://arxiv.org/pdf/1309.5757#page=12) and their [one-dimensional fluctuation paper, Remark 1.2](https://arxiv.org/pdf/2610.37180#page=2). We use the first paper's law of large numbers. The higher-dimensional question in the second paper motivates a comparison beyond the deterministic speed. The nearest-neighbor fluctuation exponent and the suggested location of a transition are not assumptions in our argument.

## Derivation

1. A direct shortcut between two fixed macroscopic neighborhoods has probability on the scale $n^{-\delta}$. This already suggested a lower bound for the variance. To prove an asymptotic formula required controlling paths using many smaller shortcuts.
2. We counted ordered starts along paths with a spatial length budget. Independent marks are paid for before relaxing the condition that their edges be distinct. This gives both a large-length bound and control of the sum of squared passage times along the optimizing path.
3. For the moment calculation we considered higher-order variance inequalities. The proof here uses just integration of a one-variable derivative for the logarithm of an exponential, variance tensorization and interpolation. A budget-preserving coordinate bypass handles steps with slow time relative to distance.
4. Deleting a single large edge isolates its exponential variable. This gives the Riemann integral for linear deviations. Its two possible orientations produce disjoint positive contributions below the time constant. We took the large-budget and small-edge limits separately.
5. For typical fluctuations we kept all short edges and tested the best remaining path against the independent long edges. The use of a long edge then gives an interval estimate by summing densities, as in the different setting of [PC-12913](https://github.com/JD-AI-Research-Labs/physics-commons-pc12913/blob/83b5ee15d8731f4774a6c5883ace496174b2a5d4/law.md). This procedure separates central widths without identifying their individual exponents.

## Reproduction and checks

The proof is analytic. Read estimates (1)–(3), then (4)–(7), then (8)–(12). The proof of (13) requires only the length bound and the law of large numbers. No numerical fitting, unspecified checker or data download is needed.

The audit checked the exponents in the rate sums, dyadic thresholds, the finite budget in the variance argument, the conditional path comparisons, the normalization in the Riemann sum, both signs of the centered moment limits, the disjointness of tested edge sets and the quantifiers for the interval widths. The bounds were checked at the logarithmic crossover and with moment orders on either side of the change in the dominant contribution. We distinguish the conditional law of large speedups from a central weak limit throughout.

After clarifying the small-probability estimate for the slower steps we rechecked all the proofs and statements. Independent readers also reviewed the length, width, moment and deviation arguments. The full internal review found no outstanding defect in these partial results.
