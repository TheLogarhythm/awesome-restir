# Correlation and convergence

[Math guide](README.md) · [Previous: Jacobians](jacobians.md) · [GRIS guide](../notes/gris.md)

A bright path survives a hundred frames. Does averaging those frames cut the variance by a factor of a hundred? It depends on how often new information enters the estimate.

## What survives averaging?

Take $N$ estimates $Z_i$ of the same fixed scalar quantity $I$, each with mean $I$ and finite variance $\sigma^2$. Their average $\bar Z$ still has mean $I$, even when the estimates depend on each other. Expanding the square of the centered sum gives

$$
\operatorname{Var}(\bar Z)=
\frac{N\sigma^2+2\sum_{i<j}\operatorname{Cov}(Z_i,Z_j)}{N^2}.
$$

For an illustration, give every distinct pair the same correlation $\rho$. There are $N(N-1)/2$ such pairs, so

$$
\operatorname{Var}(\bar Z)=\sigma^2\frac{1+(N-1)\rho}{N}.
$$

| Relationship between 100 estimates | Variance of the mean relative to one estimate |
| --- | ---: |
| Independent | 0.010 |
| Every pair has correlation 0.1 | 0.109 |
| Copies of the same estimate | 1.000 |

With a fixed positive $\rho$, this model leaves a variance floor of $\rho\sigma^2$. For example, all samples might contain the same random offset plus independent noise. Averaging removes the independent part in the limit. The offset survives.

## What does this say about ReSTIR?

The table describes an average of estimates of one quantity. Neighboring pixels generally have different integrals, and the candidates in a reservoir have unequal weights. You cannot plug the reservoir's count into this table to predict its variance.

In [GRIS §4.4 and §5](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf), look for the variance of the **sum of resampling weights**. Watch the normalization in Equations 1 and 19. For the single-proposal [RIS example](ris.md), the paper's sum corresponds to $S/M$ here. With independent, identically distributed weights of variance $v$, the raw sum has variance $Mv$ while its average has variance $v/M$.

Under the paper's assumptions, concentration of the scaled sum helps explain convergence toward the normalized target distribution. Even a perfect draw from that distribution can give a noisy integral estimate if the target only roughly tracks the true contribution.

**Try a diagnostic.** Compare two static renders with matching exposure. One flickers frame to frame. The other has a persistent bright patch. Check both against a reference over several independent runs. Does the patch move between runs? Shared noise can persist in time, while systematic bias shifts the mean across runs.

[Return to the math guide](README.md) · [See the final gather in Conditional RIS](../notes/conditional-ris.md)
