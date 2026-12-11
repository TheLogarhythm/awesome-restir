# Unbiased contribution weights

[Math guide](README.md) · [Previous: Combining reservoirs](reservoir-combination.md) · [GRIS guide](../notes/gris.md)

Suppose you store only the winning lamp and a weight. Two runs can store lamp B with different weights. Can both records still be useful?

## Test the pair

Let $X$ be the selected sample. A random weight $W$ is an unbiased contribution weight (UCW) for $X$ if, for every integrable test function $g$,

$$
\mathbb E[g(X)W]=\int_{\operatorname{supp}(X)}g(x)\,dx.
$$

The support is the region the sampler covers. The integral uses the same measure as the sampling problem. For discrete lights it is a sum. An ordinary draw with known density $p$ has $W=1/p(X)$. A reservoir can compute a valid weight without evaluating the winner's marginal density.

## Count the ways B wins

Use [the two-lamp example](ris.md). Two independent uniform draws give the following cases. The middle row groups both possible orders.

| Candidate pool | Probability of pool | Chance B wins given pool | $W$ when B wins |
| --- | ---: | ---: | ---: |
| AA | 1/4 | 0 | — |
| AB or BA | 1/2 | 2/3 | 3/2 |
| BB | 1/4 | 1 | 2 |

The marginal probability of B is $1/2 \times 2/3 + 1/4 = 7/12$. Neither stored weight equals its reciprocal $12/7$.

Choose $g$ to be one on B and zero on A. Its integral is 1. The weighted expectation is

$$
\frac12\frac23\frac32+\frac14(1)(2)=1.
$$

For A, the AA and mixed cases contribute $1/4 \times 2 + 1/2 \times 1/3 \times 3=1$. Every function on these two lamps is a linear combination of those two indicator functions. That proves the identity for the whole example.

**Check.** If A never enters a reservoir, can this identity recover its contribution at another pixel? A separate source must cover A, with the contributions combined using valid shares. For path suffixes, also check [what is being conditioned on](../notes/conditional-ris.md) before multiplying weights.

[GRIS, Definition 4.1 and Equation 8](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf) · [Next: Shift mappings](shift-mappings.md)
