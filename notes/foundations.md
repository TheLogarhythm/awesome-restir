# Resampling and reservoirs

[Home](../README.md) · [Prerequisites](before-restir.md) · [RIS in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=ris2005)

Suppose you can afford to score three lights but only trace one shadow ray. How do you spend it?

## Choose a candidate

**Resampled importance sampling (RIS)** draws candidates from a proposal distribution and then makes a second random choice among them. A cheap score can favor bright lights facing the surface, while a shadow ray for the selected light checks whether anything blocks it.

Keep three quantities separate. In the simplest case, all candidates come from one proposal.

| Symbol | Meaning | Example |
| --- | --- | --- |
| $p(x)$ | Probability mass or density used to draw the candidate | Pick one of ten lights uniformly |
| $\hat p(x)$ | Nonnegative target score | Estimated brightness here before tracing a shadow ray |
| $w(x)=\hat p(x)/p(x)$ | Weight used to select among candidates | A rarely proposed light gets credit for being hard to find |

The final estimate also needs the actual contribution and a normalization factor. Returning the winner's brightness alone would favor whichever lights tend to win.

## Keep one sample as the stream arrives

**Weighted reservoir sampling (WRS)** implements that second choice without keeping the whole list. Add each weight to the sum, then replace the current sample with probability equal to the new weight divided by the updated sum.

| Candidate | Weight | Running sum | Chance of replacing the current sample |
| --- | ---: | ---: | ---: |
| A | 2 | 2 | 1 |
| B | 1 | 3 | 1/3 |
| C | 3 | 6 | 1/2 |

B wins only if it replaces A and then survives C. Its final probability is $1/3 \times 1/2 = 1/6$. A and C finish with probabilities $2/6$ and $3/6$. With all weights zero, there is no winner.

A GPU thread can track a sample, the running sum and a count using constant storage. A renderer also needs enough information to reconstruct or store the winner's contribution weight.

## What changes at another pixel?

A light that scored well on a white wall can be useless on a mirror beside it. Geometry changes the distance and angles. Visibility can change across a single pixel. A receiver must score the proposed sample again and account for how it was selected.

For direct lighting, a candidate might identify just a light and a point on it. In path notation, a camera path visits a sequence of vertices. Replacing the first surface vertex can change the direction to the next vertex, the sampling density and even whether the connection exists.

When several strategies can produce the same path, the MIS balance heuristic assigns each strategy a share proportional to its sample count times its density at that path. This only makes sense when the densities refer to the same measure.

Work through [the RIS estimator](../math/ris.md) and [the streaming proof](../math/weighted-reservoir-sampling.md) to connect the selection rule to the final pixel value.

## Read next

- [Talbot, Cline and Egbert, Importance Resampling for Global Illumination](https://diglib.eg.org/items/7b8d7c38-ee96-4415-acdd-3dd164fa8fad) ([PDF](https://diglib.eg.org/server/api/core/bitstreams/0205c190-16aa-4f85-a26f-c7b3220683b9/content)). Read through §4.3 to see where the final normalization comes from.
- [Wyman, Weighted Reservoir Sampling](https://link.springer.com/chapter/10.1007/978-1-4842-7185-8_22). Trace the update when the largest weight arrives first.
- [PBRT, Sampling and Reconstruction](https://pbr-book.org/4ed/Sampling_and_Reconstruction). Review how sample placement affects visible noise.

**Try it.** Reverse the three candidates. Which replacement probabilities change? Which final probabilities stay the same? Then [follow a reservoir through ReSTIR DI](restir-di.md).
