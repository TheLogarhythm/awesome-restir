# Monte Carlo integration

[Home](../README.md) · [Math guide](README.md)

A surface may receive light from thousands of emitters. Testing every light for visibility can cost thousands of shadow rays. Monte Carlo integration estimates the total from random draws, with weights that account for how each sample was drawn.

## Estimate the total

Let $I=\int f(x)\,dx$, where $f(x)$ is the contribution at $x$. For a discrete set of lights, replace the integral with a sum. Draw $N$ independent samples $X_1,\ldots,X_N$ from a proposal $p$. Here $p(x)$ is a density for a continuous domain or a probability mass for a discrete domain. Assume $f$ is integrable and $p(x)>0$ wherever $f(x)\ne 0$.

$$
\widehat I=\frac{1}{N}\sum_{i=1}^N\frac{f(X_i)}{p(X_i)}
$$

In expectation, the density of the draw cancels the denominator. The integral below is over the support of $p$.

$$
\mathbb E\left[\frac{f(X_i)}{p(X_i)}\right]
= \int \frac{f(x)}{p(x)}p(x)\,dx = I
$$

Averaging preserves that expectation, so $\widehat I$ is unbiased. With independent draws and finite variance, the variance of the average is the single-draw variance divided by $N$. Quadrupling the sample count halves the standard deviation.

## Two lamps

Lamps $A$ and $B$ contribute $f(A)=1$ and $f(B)=3$, so $I=4$. Draw one lamp uniformly. Picking $A$ gives $1/(1/2)=2$, while picking $B$ gives $3/(1/2)=6$. Their expected value is $\tfrac12(2)+\tfrac12(6)=4$. With two draws, $(A,B)$ gives $4$ and $(B,B)$ gives $6$.

**Try it.** What is the expected value if you return the raw contribution $f(X_1)$ from one uniform draw? Which factor recovers the total?

ReSTIR also estimates a lighting integral from sampled contributions. Once it selects or reuses a candidate, its estimator needs to account for that selection.

[PBRT 4e §2.1.3, The Monte Carlo Estimator](https://pbr-book.org/4ed/Monte_Carlo_Integration/Monte_Carlo_Basics#TheMonteCarloEstimator) · [§2.1.4, Error in Monte Carlo Estimators](https://pbr-book.org/4ed/Monte_Carlo_Integration/Monte_Carlo_Basics#ErrorinMonteCarloEstimators)

Next · [Importance sampling](importance-sampling.md)
