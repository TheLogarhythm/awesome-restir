# Importance sampling

[Home](../README.md) · [Math guide](README.md)

At a point on a wall, one lamp may contribute much more than the others. If a cheap signal helps predict that contribution, a renderer can sample the lamp more often and spend fewer shadow rays on dim lights.

## Choose the proposal

The [Monte Carlo estimator](monte-carlo.md) still averages $f(X_i)/p(X_i)$ over $N$ draws from $p$. Each sample's probability cancels in expectation. Keep $p(x)>0$ wherever $f(x)\ne 0$ so every nonzero contribution is represented.

For one draw $X$ from $p$, the variance comes from the second moment minus the squared mean. Assuming the second moment is finite, multiply the squared contribution by the sampling density to get

$$
\operatorname{Var}\left[\frac{f(X)}{p(X)}\right]
= \int_{\{p>0\}}\frac{f(x)^2}{p(x)}\,dx - I^2
$$

A large contribution with a tiny sampling probability can drive up this variance. If $f$ is nonnegative and $I>0$, the ideal proposal is $p(x)=f(x)/I$. This is normalized because $\int f(x)\,dx=I$. Every draw then gives $f(X)/p(X)=I$, so the variance is zero. In rendering, a proposal often approximates the contribution using light power or geometry because computing the contribution can require tracing a shadow ray.

## Two lamps

For $f(A)=1$ and $f(B)=3$, the total is $4$. Uniform probabilities give one-draw estimates of $2$ and $6$, each with probability $1/2$. The variance is $4$. With proportional probabilities $p(A)=1/4$ and $p(B)=3/4$, the estimates are $1/(1/4)=4$ and $3/(3/4)=4$. Both proposals have mean $4$.

**Try it.** Swap the proportional probabilities. How large is the estimate when you draw $B$, and how often does it occur?

ReSTIR uses a related idea in its resampling step. A target score can favor promising candidates before an expensive contribution is evaluated.

[PBRT 4e §2.2.2, Importance Sampling](https://pbr-book.org/4ed/Monte_Carlo_Integration/Improving_Efficiency#ImportanceSampling)

Next · [Multiple importance sampling](multiple-importance-sampling.md)
