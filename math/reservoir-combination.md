# Combining reservoirs

[Math guide](README.md) · [Previous: Weighted reservoirs](weighted-reservoir-sampling.md) · [DI guide](../notes/restir-di.md)

A neighbor sends one light sample drawn from a pool of twenty. Your pixel has one fresh sample. Flipping a coin between them ignores how each was selected. What should the neighbor send with its winner?

## Start with the same domain and full support

Let $f_r$ be the lighting contribution at the receiving pixel. Each source draws a random stream of fixed length $M_i>0$. Its winner $Y_i$ and weight $W_i$ must give an unbiased estimate of the receiver's whole integral. This assumes every source can reach all contributing regions.

Use finite, nonnegative $W_i$ and receiver scores $\hat p_r$. The scores must be positive wherever $f_r$ is nonzero. There are no path shifts or history caps in this example.

Give each incoming reservoir a selection weight $a_i$. After choosing index $J$ in proportion to these weights, store the combined count and final contribution weight.

$$
a_i=M_i W_i\hat p_r(Y_i),\qquad
M=\sum_i M_i,\qquad
W=\frac{\sum_i a_i}{M\hat p_r(Y_J)}.
$$

If a source has no winner because all its scores were zero, it contributes zero selection weight. In this fixed-count setup its draws still count. Treat an absent winner's term in the sum below as zero. If every selection weight is zero, return zero before choosing an index.

Average over the merge choice, keeping the incoming reservoirs fixed. The same cancellation as in [RIS](ris.md) leaves

$$
\mathbb E[f_r(Y_J)W\mid\text{inputs}]
=\sum_i\frac{M_i}{M} f_r(Y_i)W_i.
$$

Each source estimates the receiver integral in expectation. The fixed shares sum to one. The proof does not require independent sources, though shared ancestry affects variance.

## A merge you can check

Return to the two lamps in [RIS](ris.md). The receiver uses scores 1 and 3. Its fresh uniform draw is A. A neighbor drew A and B, scored them at 1 and 2 and kept B.

| Source | Winner | $M_i$ | $W_i$ | Receiver score | $a_i$ |
| --- | --- | ---: | ---: | ---: | ---: |
| Local | A | 1 | 2 | 1 | 2 |
| Neighbor | B | 2 | 3/2 | 3 | 9 |

B wins with probability $9/11$. If it wins, $W=11/9$. If A wins, $W=11/3$. Here the receiver scores happen to equal the true contributions, so either choice returns $11/3$. This is one realization. Averaging over the initial draws and both selections gives 4.

## Where this shortcut fails

If the donor threw away a light hidden behind a railing, it may never supply a light visible to the receiver. The full-support assumption fails. Simply increasing $M$ cannot repair this. The [DI paper, Algorithm 4 and §4](https://research.nvidia.com/sites/default/files/pubs/2020-07_Spatiotemporal-reservoir-resampling/ReSTIR.pdf) discusses the correction. [GRIS, §6](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) also explains why a capped confidence weight no longer counts actual draws.

[Next: Unbiased contribution weights](unbiased-contribution-weights.md)
