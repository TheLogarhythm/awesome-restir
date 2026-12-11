# Resampled importance sampling

[Math guide](README.md) · [Previous: MIS](multiple-importance-sampling.md) · [RIS in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=ris2005)

Suppose estimating brightness is cheap and tracing a shadow ray is expensive. Resampled importance sampling (RIS) uses a cheap score to decide which candidate gets the expensive evaluation. How do we account for everything we discarded?

## Draw, select, evaluate

Take $M$ independent draws $X_i$ from one proposal $p$. Use a nonnegative target score $\hat p$ that need not integrate to one. Both $p$ and $\hat p$ must be positive wherever the integrand $f$ is nonzero, up to sets of measure zero. Assume finite weights.

$$
w_i = \frac{\hat p(X_i)}{p(X_i)}, \qquad S=\sum_{i=1}^{M}w_i.
$$

For $S>0$, choose index $J$ with probability $w_J/S$ given the candidates. Keep $Y=X_J$ and compute

$$
W=\frac{S}{M\hat p(Y)}, \qquad \widehat I=f(Y)W.
$$

If $S=0$, return zero without selecting a winner. Under the support assumption all those candidates have zero contribution.

## Why the correction works

For a fixed pool with $S>0$, average over the choice of winner. Terms with zero weight contribute zero.

$$
\mathbb E[\widehat I\mid X_1,\ldots,X_M]
=\sum_{i:w_i>0}\frac{w_i}{S}\frac{f(X_i)S}{M\hat p(X_i)}
=\frac{1}{M}\sum_i\frac{f(X_i)}{p(X_i)}.
$$

The right side is the usual importance sampling estimate. Averaging over the original draws gives the integral. The extra selection step can add variance. Its benefit is that we evaluate $f$ only once.

## Two lamps, one shadow ray

The true contributions are $f(A)=1$ and $f(B)=3$. Draw twice with equal probabilities and score A and B at 1 and 2. Suppose we drew one of each.

| Winner | Selection weight | Chance | Contribution weight $W$ | Estimate |
| --- | ---: | ---: | ---: | ---: |
| A | 2 | 1/3 | 3 | 3 |
| B | 4 | 2/3 | 3/2 | 9/2 |

The conditional mean is $3/3+(2/3)(9/2)=4$. Drawing A twice would give 2, and B twice would give 6. Those pairs occur with equal probability, so the overall mean is still 4.

**Try it.** Multiply both scores by ten. The selection probabilities stay fixed and the scale cancels in $W$. What breaks if you set A's score to zero?

[Original RIS paper, §§3–4](https://diglib.eg.org/items/7b8d7c38-ee96-4415-acdd-3dd164fa8fad) · [DI, Algorithm 1](https://research.nvidia.com/sites/default/files/pubs/2020-07_Spatiotemporal-reservoir-resampling/ReSTIR.pdf) · [Next: Weighted reservoirs](weighted-reservoir-sampling.md)
