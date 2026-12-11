# GRIS · What a reused sample must carry

Lin et al., SIGGRAPH 2022 · [Paper](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) · [PDF](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf) · [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) · [Home](../README.md)

A reservoir reaches your pixel after several frames of resampling. You know the selected path. Can you evaluate the probability density of that path winning over every possible history? Usually that would require integrating over the discarded candidates too.

Generalized Resampled Importance Sampling (GRIS) lets the renderer work with a **sample and a contribution weight**. The same paper uses that theory to build [ReSTIR PT](restir-pt.md).

## Start with Equation 8

Definition 4.1 calls $W$ an unbiased contribution weight (UCW) for $X$ when, for every integrable test function $g$ on the sample's support,

$$
\mathbb E[g(X)W] = \int_{\operatorname{supp}(X)} g(x)\,dx.
$$

For an ordinary draw with known density $p$, take $W=1/p(X)$. After resampling, two runs can return the same light with different weights because they saw different competitors. The identity concerns the average over those runs. The weight need not be determined by the winner alone.

A useful test is to let $g$ be one on a small patch of a light and zero elsewhere. With area as the integration measure, the weighted average should recover the area of the reachable part of that patch. If the proposal can never reach part of that patch, the identity makes no promise about the missing part.

## Read the derivation in three passes

1. **Selection (§4.2).** Condition on the candidates and their weights. Average over the random choice of winner first. This explains how a single selected sample can stand in for a weighted sum even when candidates share history.
2. **Moving a sample (§4.3).** Each source may have its own domain. A shift mapping pairs a valid subset of that domain with part of the receiver's domain, one to one. The absolute Jacobian determinant tells us how much a small region expands or shrinks. Think of reconnecting to [the same wall point](restir-gi.md) from two floor pixels.
3. **Sharing responsibility (§§4.3–4.4).** Several sources may cover the same region. At each receiver sample, the shares of the sources that can reach it must sum to one. Together they must cover every region that contributes to the integral. Any source with a nonzero share must have a chance to be selected. Equation 21 shows the extra factor when selection and contribution shares differ.

A fresh **canonical sample** in §5.5 uses the receiver's domain, target and identity map and covers the target's support. It can cover regions missed by shifted paths, provided the weights give it responsibility there.

## Why do I still see blotches?

Imagine copying one unbiased path estimate into a hundred identical pixels. Each pixel still has the right expectation. Averaging the copies gives you exactly the original estimate, including its noise. The variance analysis in §5 and the reuse chain in §6 explain why correlation and fresh input matter.

**Reading check.** A neighbor's shift misses paths through a window. How could a fresh local sample cover them? What would have to change to reuse those paths from the neighbor itself?

[Work through a UCW example](../math/unbiased-contribution-weights.md) · [Correlation and convergence](../math/correlation-and-convergence.md)

[Next: ReSTIR PT](restir-pt.md) · [Compare DI, GI and PT](../comparisons/di-vs-gi-vs-pt.md)
