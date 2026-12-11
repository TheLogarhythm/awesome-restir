# Multiple importance sampling

[Home](../README.md) · [Math guide](README.md)

In direct lighting, sampling emitters helps find small lights. Sampling the surface's scattering distribution helps find directions along a sharp reflection. Multiple importance sampling (MIS) combines proposals by giving each a share of the contribution at each sample location.

## Share the contribution

Draw a fixed count $N_i>0$ from each proposal $p_i$, with $X_{ij}$ denoting draw $j$ from proposal $i$. The proposals must use the same measure, such as solid angle, and together cover every point where the integrable $f$ is nonzero. The balance heuristic assigns the shares

$$
b_i(x)=\frac{N_i p_i(x)}{\sum_k N_k p_k(x)}.
$$

Set all shares to zero where the denominator vanishes. Use the shares to combine the estimates.

$$
\widehat I=\sum_i\frac{1}{N_i}\sum_{j=1}^{N_i}
b_i(X_{ij})\frac{f(X_{ij})}{p_i(X_{ij})}.
$$

The average for proposal $i$ has expectation $\int b_i(x)f(x)\,dx$ because $p_i$ cancels and its share is zero where it cannot sample. The shares sum to one wherever $f(x)\ne 0$, so the combined expectation is $I$.

## Two lamps

Let $f(A)=1$ and $f(B)=3$, so $I=4$. Take one draw from the uniform proposal $p_1$ and two from the proportional proposal $p_2$, with $p_2(A)=1/4$ and $p_2(B)=3/4$.

- At $A$, the count-weighted probability sum is $1/2+2(1/4)=1$. Each proposal has share $1/2$.
- At $B$, the sum is $1/2+2(3/4)=2$. The shares are $1/4$ and $3/4$.

Substituting the balance shares into the estimator leaves each draw contributing $f(x)/\sum_k N_k p_k(x)$. If the uniform draw is $A$ and the proportional draws are $A,B$, the estimate is $1+1+3/2=7/2$.

**Try it.** What is the uniform proposal's share at $B$ if you take two uniform draws and one proportional draw?

In ReSTIR, a locally generated candidate and one from a neighbor can have different sampling laws. MIS introduces the idea of weighting a contribution using the strategies that could have produced it.

[PBRT 4e §2.2.3, Multiple Importance Sampling](https://pbr-book.org/4ed/Monte_Carlo_Integration/Improving_Efficiency#MultipleImportanceSampling)

Next · [Resampled importance sampling](ris.md)
