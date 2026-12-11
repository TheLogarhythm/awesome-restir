# The math behind ReSTIR

[Home](../README.md) · [Short introduction](../notes/foundations.md) · [GRIS reading guide](../notes/gris.md)

Two lamps contribute 1 and 3 units of light. Their sum is 4. You can afford one expensive visibility test. How do you choose a lamp and still get 4 on average?

## Start with the estimator

1. [Monte Carlo integration](monte-carlo.md) — Why can a correct estimate be too dark on one run?
2. [Importance sampling](importance-sampling.md) — What compensates for drawing the brighter lamp more often?
3. [Multiple importance sampling](multiple-importance-sampling.md) — How do two strategies share responsibility for the same light?

## Keep one winner

4. [Resampled importance sampling](ris.md) — Why does a cheap score work even when it predicts the wrong brightness?
5. [Weighted reservoir sampling](weighted-reservoir-sampling.md) — How can a stream produce the same selection probabilities as a stored list?
6. [Combining reservoirs](reservoir-combination.md) — What does a neighbor's count contribute to the merge?
7. [Unbiased contribution weights](unbiased-contribution-weights.md) — Why can two winners with the same identity carry different weights?

## Change the receiver

8. [Shift mappings](shift-mappings.md) — Which paths can move between pixels?
9. [Jacobians](jacobians.md) — What changes when the same wall patch covers four times the solid angle?
10. [Correlation and convergence](correlation-and-convergence.md) — How much noise remains after averaging a hundred frames?

## Notation at a glance

| Symbol | Meaning in the examples |
| --- | --- |
| $I$, $f$ | Integral or sum, and the function being integrated |
| $p$ | Proposal probability mass for discrete lights or density for continuous samples |
| $\hat p$ | Nonnegative target score used during resampling |
| $w_i$, $S$ | Selection weight of candidate $i$ and sum of selection weights |
| $M$ | Number of candidates in the basic RIS examples. Generalized reuse can use a confidence weight instead. |
| $Y$, $W$ | Selected sample and contribution weight. The estimate is $f(Y)W$. |

The RIS pages use unnormalized weights $w_i=\hat p(X_i)/p(X_i)$ and divide the sum by $M$ when computing $W$. [GRIS, Equation 1](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf) puts $1/M$ inside each weight. Either convention works if you apply that factor exactly once.
