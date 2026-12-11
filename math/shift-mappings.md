# Shift mappings

[Math guide](README.md) · [Previous: Unbiased contribution weights](unbiased-contribution-weights.md)

Two pixels can have different sampling domains. In the [ReSTIR GI wall scene](../notes/restir-gi.md), floor point A samples the direction to wall point C. To reuse the sample at floor point B, keep C and the path beyond it, and replace the direction from A with the direction from B. The shift $y=T(x)$ turns donor sample $x$ into a receiver sample $y$. On a patch visible from both points, the reverse shift traces the new direction to recover C and reconnects A. See [Ouyang et al., Figures 6–7 and Algorithm 4](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing).

## Valid shifts and coverage

GRIS requires a bijection between the valid subset of a donor domain and its image. If two donor samples map to the same receiver sample, the shift needs a restriction or a different construction to admit an inverse. A shift can fail and leave the candidate with zero selection weight. A visibility test asks whether a proposed segment carries light. If B-to-C is blocked, the shifted path contributes zero. A map defined only on visible paths can also make that shift undefined. See [Lin et al., §4.3, Definition 4.2 and Equations 13–16](https://graphics.cs.utah.edu/research/projects/gris/sig22_GRIS.pdf#page=6).

Let $R_i$ be the receiver region that source $i$ can reach via its shift. Its contribution share $c_i(y)$ is zero outside $R_i$. If the shares sum to one wherever the receiver integrand $f(y)$ contributes, then

$$
\sum_i \int_{R_i} c_i(y)f(y)\,dy
= \int_{\Omega_B} f(y)\,dy.
$$

For resampling, a source assigned a nonzero contribution must have a chance to be selected. A fresh canonical sample at B with full support for the target can cover holes left by the shifts. See [GRIS, §5.5](https://graphics.cs.utah.edu/research/projects/gris/sig22_GRIS.pdf#page=9).

GRIS also illustrates a hybrid shift that replays random numbers through early glossy interactions and reconnects later. If the donor and receiver paths disagree on the first suitable reconnection vertex, the shift fails. This restriction makes the reverse mapping well-defined. See [GRIS, Figure 5 and §7.4](https://graphics.cs.utah.edu/research/projects/gris/sig22_GRIS.pdf#page=13).

## Try a one-dimensional example

Let $f(y)=2$ on $[0,1]$. Both sources draw uniformly on $[0,1]$. The donor shift $T(x)=x$ works only on $[0,0.5]$, and the local shift is the identity everywhere. Split the contribution equally on $[0,0.5]$ and give the local source all of $(0.5,1]$. The donor contributes $0.5\times1=0.5$ in expectation. The local source contributes $0.5\times1+0.5\times2=1.5$. Their sum is the exact integral, $2$.

**Reading check.** What would the estimator average if the local source kept its share at $1/2$ over all of $[0,1]$ and the donor still stopped at $0.5$?

[Next: Jacobians](jacobians.md) · [GRIS paper notes](../notes/gris.md)
